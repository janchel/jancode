# jancode — Lightweight AI Coding Agent

A minimal, single-crate Rust agentic coding CLI. Built for **DevOps engineers and
SREs** who want an AI pair-programmer that stays out of the way — **fast to
build, small on disk, low in overhead**, and easy to run anywhere a Linux
terminal exists.

**Who it's for:** DevOps teams living in Ubuntu/Debian/RHEL workspaces, remote
boxes, containers, and jump hosts. It installs as one binary (no Python, no
Node, no database), spawns a daemon on demand, and shuts itself down when idle —
so it works in ephemeral CI runners and tiny VMs where heavyweight agentic CLIs
don't fit.

## Why jancode

jancode is deliberately lean compared to heavier agentic CLIs. It strips away the bloat that inflates build times, runtime footprint, and dependency surface:

- **Single crate, no workspace** — one `cargo build` produces one binary, not a 94-crate dependency graph.
- **Plain JSON, no database** — sessions and state live in JSON files, not SQLite.
- **One HTTP client** — a single OpenAI-compatible provider client replaces 10+ vendor-specific runtimes.
- **Daemon with idle shutdown** — a lightweight server spawns lazily on demand and exits after minutes of inactivity. No permanent background process.
- **Parallel tool execution** — read-only tools (`read`, `list_dir`, `glob`,
  `agentgrep`, `fetch_url`) run concurrently in a single turn, so multi-tool
  exploration is faster than running each tool one at a time.
- **Quiet by default** — tool activity renders as one `[tool] <name> <target>`
  line; status and tool output are suppressed so the terminal stays readable.
- **Local-first, no telemetry** — your prompts and sessions never leave the box
  except the API call you configure.
- **No extras** — deliberately omits a TUI, embeddings, PDF parsing, Bedrock, and browser automation. What remains does the core job well.

## Install

For Ubuntu / Debian / Fedora / RHEL (or any Linux with a Rust toolchain):

```bash
git clone <repo-url> && cd jancode
./install.sh                          # build + install to /usr/local/bin
./install.sh --service=user           # build + install + systemd user service
./install.sh --prefix "$HOME/.local"  # user-prefix install (no sudo)
```

The script detects the OS, ensures a Rust toolchain (searches `~/.cargo/bin`
for rustup installs, or offers to install the distro `cargo`/`rust` package),
builds in release mode, installs to your prefix, copies the versioned
`config.example.toml` to `$JANCODE_HOME/config.toml` on first install (it never
overwrites an existing file), and with `--service` also creates
`$JANCODE_HOME/service.env`, writes the unit, runs `systemctl daemon-reload`,
enables and starts it (`systemctl enable --now jancode`), then prints
`systemctl status`.

> **Toolchain requirement: Rust ≥ 1.88.** The repo's `Cargo.lock` uses lock file
> **version 4**, and the dependency set (`reqwest` → `url`/`idna` → `icu_*`)
> requires a recent compiler. Distro packages are often older (e.g. Ubuntu 24.04
> ships cargo 1.75), so install Rust via **rustup** if your system cargo is too
> old (`install.sh` checks this and, when run as root, bootstraps a current
> rustup toolchain automatically; non-root runs print the same guidance):
>
> ```bash
> curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
> . "$HOME/.cargo/env"   # or open a new shell
> ```

> **Installing to `/usr/local/bin` needs `sudo` — use `sudo -E`.** Plain `sudo`
> resets `$HOME` and `PATH`, so the script can't find the rustup toolchain in
> `~/.cargo/bin` and falls back to the (older) distro cargo, which fails on the
> v4 lock file. `-E` preserves your environment so the rustup cargo is used:
>
> ```bash
> sudo -E ./install.sh
> ```
>
> If you'd rather avoid sudo entirely, install under a user prefix:
> `./install.sh --prefix "$HOME/.local"` (then add `$HOME/.local/bin` to your
> `PATH`).

| Flag | Meaning |
| --- | --- |
| `--prefix <dir>` | Install under `<dir>/bin` (default `/usr/local/bin`) |
| `--skip-build` | Use an existing `target/release/jancode` |
| `--service=system` | Also install `/etc/systemd/system/jancode.service` |
| `--service=user` | Also install `~/.config/systemd/user/jancode.service` |
| `--uninstall` | Remove the binary and systemd units (keeps config/state) |

Set your provider key before first use; see [Provider setup](#provider-setup).

## Build

```bash
cargo build --release
```

## Run daemon

**You normally don't need to start the daemon yourself.** `jancode connect` and
`jancode run` spawn it lazily on demand, and it auto-shuts down after
`server.idle_timeout_secs` (default 300s) of inactivity — no permanent
background process.

If you want the daemon always-on as a service, use the installer's
`--service` flag instead of running `serve` manually:

```bash
sudo -E ./install.sh --service=system   # systemd system service
./install.sh --service=user             # systemd user service
```

then start it with:

```bash
sudo systemctl enable --now jancode     # system service
systemctl --user enable --now jancode   # user service
```

> **Daemon secrets.** The installer creates `$JANCODE_HOME/service.env`
> (e.g. `/root/.jancode/service.env`, chmod 600) and wires it into the unit via
> `EnvironmentFile=`. It is an **environment file for secrets, not a replacement
> for `config.toml`** (which still holds `base_url`, model, tools, etc.). systemd
> services **don't** inherit your shell environment, so put env-sourced keys
> there, one `KEY=VALUE` per line, no quotes/export:
>
> ```bash
> OPENAI_API_KEY=sk-...
> GROQ_API_KEY=gsk_...
> OPS_MCP_KEY=your-mcp-bearer-token   # referenced by an MCP server's bearer_env
> ```
>
> Then reference them with `api_key_env = "OPENAI_API_KEY"` (and MCP
> `bearer_env = "OPS_MCP_KEY"`) in `config.toml`, and
> `sudo systemctl restart jancode`. Inline `api_key = "sk-..."` in
> `config.toml` also works if you prefer not to use env vars. (MCP servers can
> likewise use an inline `bearer = "..."` — see
> [MCP servers](#mcp-model-context-protocol-servers).)

The `serve` command below is only for **advanced/foreground** use — e.g. running
the daemon under a custom process manager, or overriding the default data/socket
paths. It is not required for normal use:

```bash
JANCODE_HOME=/data JANCODE_RUNTIME_DIR=/run/jancode ./target/release/jancode serve
```

## Usage

### Interactive Client

```bash
jancode connect
```

In interactive mode, use these commands:
- `/tools` — Toggle tool-calling (enabled/disabled).
- `/tools <message>` — Force tools ON and send `<message>` in one step (e.g.
  `/tools analyze this project`). When tools are enabled, the model is given
  discovery tools (`list_dir`, `glob`, `read`, `agentgrep`, `bash`) and
  instructed to explore the working directory itself rather than asking the
  user for file paths.
- `/spawn <prompt> [--label <name>] [--model <name>]` — Spawn a headless
  agent **from this chat**: the current session is the parent automatically, so
  you never type a session id. Prints `spawned agent <id> (<label>) — status:
  running`, shows a `[report] from agent-…` here when it finishes, and the agent
  inherits this chat’s working directory.
- `/swarm` — List swarm members and their status in-chat (same as
  `jancode swarm list`).
- `/session` — List saved sessions for the current folder with numbers
  (`[1]`, `[2]`, ...), including model, message count, and last-updated time.
- `/session <number>` — Print one session's **full** message history (roles,
  timestamps, complete content, tool calls) without switching to it.
- `/resume <number>` — Resume a session listed by `/session`: print its history
  (each message truncated to 120 chars), then continue that conversation. Saved
  back to the same session file on each turn.
- `/export [number] [path]` — Write a session as Markdown (default
  `./jancode-session-<id>.md`). Without a number, exports the current session.
- `/search <text>` — Case-insensitive search across all stored sessions, with a
  snippet around each match.
- `/compact` — Summarize older messages now (auto-compact also runs when the
  context gets large).
- `/image <path> [path...]` — Attach image(s) to the next message.
- `/plan` — Toggle plan mode (read-only: mutating operations are auto-denied).
- `/model` — List available models with numbers and switch (the prompt shows
  the current model, e.g. `gpt-4o>`). Also accepts `/model <number>` to pick
  from the last listed catalog, `/model 0` to return to the config default,
  `/model grep <term>` / `/model search <term>` to narrow the catalog by
  substring (handy with hundreds of models), and `/model <name>` to set an
  explicit model id (warns if it isn't in the fetched catalog). The catalog is
  fetched live from the provider's `GET /models` endpoint, or taken from a
  `models` list under `[provider]` in `config.toml`. Note: some models don't
  support tool calling and every turn will error while tools are enabled.
- `/memory` — List auto-captured memory notes for the current folder.
- `/forget <number>` — Delete a memory note listed by `/memory`.
- `/mcp` — List configured MCP servers **and check connectivity** (connect +
  initialize), showing `[ok]` or `[OFFLINE]` per server, with a hint to run
  `/mcp_reconnect` if any are down.
- `/mcp <message>` — Send `<message>` with MCP tools enabled **for that turn
  only** (built-in + MCP). MCP servers are connected on demand, so ordinary
  messages never pay MCP latency.
- `/mcp_tools` — Connect to each configured MCP server and list the tools it
  exposes (name + one-line description). Read-only; never executes tools.
- `/mcp_status` — Show per-server connection status: `[ok]` with the tool
  count, or `[FAILED]` with the error from the connect/initialize handshake.
- `/mcp_reconnect` (alias `/mcp_restart`) — Reload `config.toml` from disk and
  reconnect to every MCP server, then print the new status. Use this after
  editing MCP config (e.g. adding a bearer token) — no daemon restart needed.
  In fact MCP servers are re-read from disk and reconnected on every
  tool-enabled turn, so config edits also apply on your next message.
- `/diff` — Show the workspace's modified lines with `git diff` (colourised on
  a terminal). Extra arguments pass straight through: `/diff --staged`,
  `/diff HEAD`, `/diff src/main.rs`. Read-only; runs locally in the client, so
  it needs no approval and costs no tokens.
- `/help` — List available slash commands.
- `/quit`, `/exit`, `/q` — End the session (handled locally, never sent to the
  model).

#### Sessions: resume, inspect, export

```text
LongCat-2.5-Preview> /session
  [1] agent-1795482386628245513 | model: LongCat-2.5-Preview | msgs: 12 | updated: 2026-11-24 01:07
  [2] session-1795481768579468320 | model: LongCat-2.5-Preview | msgs: 94 | updated: 2026-11-24 01:03

LongCat-2.5-Preview> /session 1          # full transcript of session 1 (read-only)
LongCat-2.5-Preview> /resume 2           # continue session 2 from here on
resumed session: session-1795481768579468320 (94 messages, model: LongCat-2.5-Preview)
LongCat-2.5-Preview> /export 2 result.md # write a session to Markdown without switching
exported 94 messages to result.md
```

- `/session <n>` inspects without switching; `/resume <n>` switches and continues
  that conversation (each turn is saved back to the same file).
- `jancode run` is always a fresh one-shot; use `connect` to resume earlier work.
- Transcripts are JSON under `$JANCODE_HOME/sessions/` (`~/.jancode/sessions/` by
  default); `/search <text>` scans them all.

Tool-calling is **enabled by default** in interactive mode. Tool activity is
shown compactly as `[tool] <name> <target>` lines (e.g. `[tool] read
package.json`); full tool output is fed back to the model but suppressed from
the terminal so only the AI's final response is prominent. Changes the model
makes are shown as a few diff lines under the tool call — see
[Modified lines](#modified-lines).

#### Response border

To make the model's replies easy to tell apart from tool output and your own
input in long sessions, responses get a subtle left gutter (like other CLI
agents), and you can optionally wrap them in a full-width box:

```
auto/best-free> refactor the parser
────────────────────────────────────────
│ I'll start by reading src/parser.rs to see the current structure.
│ Then I'll extract the tokenizer into its own module.
────────────────────────────────────────

auto/best-free>
```

- Configure with `[server] response_border`:
  - `"gutter"` (default) — the dim `│ ` left border.
  - `"box"` — the gutter **plus** top/bottom `─` rules (chat-bubble look).
  - `"none"` — plain output (old behavior).
- `[server] dim_tool_lines` (default `true`) dims the `[tool]`/`[approval]`/
  `[thinking]` status lines so they recede behind the reply.
- The box rules are sized to `$COLUMNS` (fallback 60) — no terminal-size
  dependency.
- All of this is **terminal-only**: piped or redirected output
  (`jancode ... > file`, `| grep`) stays clean, with no ANSI codes or bars.
  Pure client-side string handling — no extra tokens, provider calls, or
  measurable CPU.

#### Waiting indicator

While a turn is in flight, a dim `⠋ thinking…` spinner is shown on stderr as
soon as you send a message, and it animates through any silent stretch (a slow
provider, or a reasoning model that hasn't emitted a token yet). It disappears
the moment real output, a tool call, or an approval prompt appears, so you can
always tell the agent is still working. Terminal-only: piped/redirected output
stays clean, and `jancode run` gets the same indicator.

#### Image input

In `jancode connect`, attach local images to the next message with
`/image <path> [path...]` (PNG/JPEG/GIF/WebP/BMP, up to 15 MB each). The files
are read server-side and sent as multimodal `image_url` parts alongside your
text, so the model can read screenshots, diagrams, and UI captures. Attachments
apply to the next message only.

#### Context compaction

Long sessions auto-compact when the estimated context exceeds
`[server] compact_threshold` (default `0.8`) of the provider's `context_window`:
the older messages are summarized by the model and the most recent
`[server] compact_keep` (default 6) are kept verbatim. Run `/compact` to trigger
it on demand; `/export` still writes the full transcript.

#### Modified lines

Whenever the model changes a file, jancode prints **just the lines it changed**
right below the tool call, so a turn reads like a reviewable diff instead of a
wall of tool chatter:

```
[tool] edit src/parser.rs
  @@ -40,1 +40,1 @@
  -let tokens = lex(src);
  +let tokens = lex(&src, &opts)?;
  @@ -44,1 +44,1 @@
  -    return parse(&tokens);
  +    let ast = parse(&tokens)?;
  +    return Ok(ast);
[tool] write theme.css
  @@ -1,0 +1,1 @@
  +theme = espresso
```

- Only the **modified** lines are shown — removed lines as `-`, added lines as
  `+`, hunk headers as `@@`. Unchanged context lines are dropped, and each file
  is capped at 60 changed lines (the rest is summarised as
  `... (+N more changed lines)`).
- Removed lines are **red**, added lines **green**, hunk headers **cyan** — on a
  terminal only. Redirected output stays plain text.
- Lines appear only after the daemon reports the call **succeeded**, so denied
  approvals and failed edits show nothing. A call that changes nothing shows
  nothing.
- **What's covered:** every tool that writes a file — `edit`, `apply_patch`,
  `write`, and file-writing `bash` commands (`sed -i`, `perl -pi`, `tee`,
  `cat > f`, `>>`). Creating a file shows as all-additions, deleting as
  all-removals.
- **How it works:** the moment the model asks for a call, jancode snapshots the
  files that call will touch, then diffs them against the result once the call
  succeeds. That means it works in **any directory — no git repository
  required** — and shows only what *this call* changed, so several edits to one
  file each display their own delta instead of a growing cumulative diff.
- Rendered client-side on **stderr** alongside the other `[tool]` lines: no extra
  tokens, no provider calls, no subprocesses, and stdout stays clean for piping.
- Turn it off with `[server] show_diffs = false`. For a whole-workspace view
  (including changes jancode didn't make), use the `/diff` command.

### Built-in tools

jancode ships with these tools (plus any discovered via [MCP servers](#mcp-model-context-protocol-servers)):

- `list_dir` / `glob` / `read` / `agentgrep` — explore the working directory.
- `bash` — run git, cargo, tests, or any command.
- `write` / `edit` — single-file writes and exact-string edits.
- `apply_patch` — apply a git-style unified diff to **multiple files** in one
  call (create, modify, delete). The workhorse for coordinated multi-file
  changes.
- `plan` — maintain a persistent step checklist in `.jancode-plan.md`
  (`create` / `append` / `complete` / `show`) so multi-step work stays on track
  across turns.
- `git` — manage the repo in the working directory: `status`, `branch`,
  `checkout`, `diff`, `log`, `add`, `commit`, `push`, `pull`, `fetch`,
  `merge`, `rebase`, `reset`, `remote`, `stash`. Handles local sync (merge/
  rebase/reset, including resolving conflicts from the remote) and remote
  push/pull. Mutations (`add`/`commit`/`push`/`pull`/`checkout`/`merge`/
  `rebase`/`reset`) require approval; read-only actions
  (`status`/`log`/`diff`/`fetch`/remote/branch list) run freely. Conflict
  markers can be fixed with `read`/`edit`/`apply_patch`, then
  `git add` + `rebase --continue` (or `merge` commit) to finish.
- `fetch_url` — fetch a URL and return its text content (read docs, check
  pages, pull API data). Read-only, ungated. SSRF-guarded: hosts that are (or
  resolve to) loopback, private, link-local, or CGNAT addresses — e.g.
  `169.254.169.254` — are refused.
- `http_request` — raw HTTP calls (GET/POST/PUT/PATCH/DELETE/HEAD) with
  headers, JSON or string body. GET/HEAD/OPTIONS run freely; other methods
  require approval. Same SSRF guard as `fetch_url`.
- `docker` — manage local containers/images: `ps`, `images`, `logs`,
  `inspect`, `stats` (read-only), and `exec`, `run`, `build`, `stop`, `rm`,
  `pull`, `compose` (require approval).
- `sql` — run queries against sqlite (file path), PostgreSQL, or MySQL
  (connection URL) via the `psql`/`mysql`/`sqlite3` binaries. Read-only
  statements (SELECT/WITH/SHOW/EXPLAIN/PRAGMA) are ungated; anything else
  requires approval. Default target comes from `[database]` url in
  `config.toml`.
- `jq` — query JSON/JSONL with a jq filter, from a file (`path`) or inline
  text (`json`). Read-only; in-workspace files and inline text are ungated,
  outside paths require approval.
- `gh` — run the GitHub CLI: pull requests, issues, actions runs, and repo
  queries. Read actions (`pr_list`, `issue_view`, `run_list`, …) run freely;
  `pr_create`/`pr_merge`/`pr_comment`/`issue_create`/`run_rerun`/`api` and
  other remote mutations require approval. Requires `gh` installed and
  authenticated.
- `test` — run the project’s test suite (`cargo`, `npm`, `pnpm`, `yarn`,
  `pytest`, `go`, or a `custom` command) and return a condensed summary
  (failing tests + tail) instead of raw output. Known runners are ungated;
  `custom` requires approval.
- `sandbox` — run commands in an ephemeral, isolated Docker container:
  `run` (one-shot, auto-removed), plus `create` / `exec` / `copy_in` /
  `copy_out` / `destroy` / `list` for a multi-step sandbox. Containers get no
  network, dropped capabilities, and memory/CPU/PID limits; only allow-listed
  images can be pulled, anything else must already be local. Host paths for
  mounts/copies are confined to the workspace. `create`/`run`/`copy_in`/
  `copy_out`/`destroy` require approval; `list`/`exec` run freely.
- `ssh` — run a shell command on a remote host over SSH (uses `~/.ssh/config`
  and key auth, `BatchMode=yes`), with optional remote `cwd` and stdin. Always
  approval-gated because it executes remote code.
- `ssh_copy` — copy files with `scp`: `copy_to` (workspace → remote) and
  `copy_from` (remote → workspace), with `recursive` for directories. Local
  paths are workspace-confined; always approval-gated.
- `download` — download a URL to a workspace file (binary-safe, streamed,
  500 MB cap) with optional headers. Internal hosts must be listed in
  `[tools] allowed_private_hosts`. Approval-gated (writes to the workspace).
- `jenkins` — read Jenkins job info (`/api/json`), console log
  (`/consoleText`), and artifact lists; download artifacts. Basic auth from
  `JENKINS_API_TOKEN` + `JENKINS_USER` (or `token_env`/`user`); internal hosts
  honor `[tools] allowed_private_hosts`. GET actions are ungated; artifact
  download is gated.
- `note` — persistent freeform notes in `.jancode-notes.md`
  (`create` / `append` / `show` / `clear`). Ungated; it only touches its own
  file.

### Project instructions (AGENTS.md / CLAUDE.md / skills)

Before each turn, jancode reads instruction files from `AGENTS.md`, `agents.md`,
`AGENT.md`, `CLAUDE.md`, `SKILLS.md`, `skills.md`, `.claude/CLAUDE.md`, and
`.claude/AGENTS.md` and injects them into the system prompt:

- A **global** file at `~/.config/jancode/AGENTS.md` (machine-wide rules),
- Every instruction file found while walking **up from the working directory**
  to the filesystem root; the closest file wins on conflicts.

It also discovers **skill directories** — `<dir>/<name>/SKILL.md` under
`skills/`, `.claude/skills/`, `.kilo/skills/`, or `.jancode/skills/` in the
workspace, plus `~/.config/jancode/skills/`, `~/.config/kilo/skills/`, and
`~/.config/claude/skills/`. Names/descriptions come from YAML frontmatter
(`name:`, `description:`); an index is injected into the system prompt and the
model reads a matching skill's `SKILL.md` with `read`.

Put build/test commands, project conventions, and operational rules there and
the agent will follow them in every session, `run`, and swarm spawn in that
directory.

### Approval (safe file changes)

File **modifications** (`write`, `edit`, `apply_patch`) require consent and
are confined to the workspace (an outside path needs explicit approval; see
[Workspace confinement](#workspace-confinement)). **Reads that resolve outside
the working directory** (`read`, `list_dir`, `glob`, `agentgrep`) require
consent before the daemon executes them:

- In `jancode connect` you get an interactive prompt: `[approval] <tool> —
  <reason>` then `allow? [y/N]`. Answering `n` sends `APPROVAL_DENIED` to the
  model, which will adapt (and the file is untouched). If the model keeps
  retrying gated operations after repeated denials, jancode aborts the turn
  early with a clear message instead of looping through the whole tool budget.
- Headless one-shots (`jancode run --tools`) and swarm agents auto-approve — no
  human is attached.
- `plan`, `note`, and `fetch_url` are intentionally ungated: `plan`/`note` only
  touch their own bookkeeping files, and `fetch_url` only reads. Other tools
  gate selectively: `git` mutating actions, `http_request` non-GET/HEAD
  methods, `docker` state-changing actions, non-read-only `sql` statements,
  `gh` mutating actions, `test` with a custom command, `sandbox`
  create/run/copy/destroy actions, every `ssh` call, every `ssh_copy`
  transfer, `download`, and `jenkins` artifact downloads require approval.

- **Plan mode** (`/plan` in `connect`) lets read-only tools run freely and
  auto-denies every gated operation, so the model can investigate and plan
  without modifying anything.
- **`[security]` rules** in `config.toml` reduce prompt fatigue or block tools:
  `allow_tools` (never prompt), `deny_tools` (always deny),
  `allow_bash_patterns` (regexes that skip the bash gate), and `allow_hosts`
  (SSH hosts that never prompt).

  **`bash` is gated when it escapes the workspace OR modifies files.** Because
  `bash` can read, search, or write anywhere on the host, jancode scans the
  command and asks for approval when it:
  - references files or directories **outside the working directory** —
    absolute paths (`cat /etc/hosts`), home-dir shortcuts (`ls ~/sysadmin-mcp`,
    `cat $HOME/.claude/...`), parent-directory walks (`cd ..`, `grep -r x ../`),
    or a leading `cd` out of the workspace; or
  - **modifies files in place** — `sed -i`, `awk -i`, `perl -i`, `tee`,
    `touch`, `rm`/`mv`/`cp`/`truncate`/`unlink`/`dd`, `mkdir`, `chmod`/`chown`,
    or a write redirection (`>`, `>>`). Clustered short flags count too, so
    `perl -pi` and `sed -ni` are caught just like `sed -i`. The approval reason
    names the target file(s), e.g. `modifies file(s) on styles.css via sed`.

  In-workspace read-only commands (`ls`, `cargo test`, `grep -r alpha src`,
  `sed -n '1,5p' file`) run freely. This is a best-effort heuristic, not
  a sandbox — it flags obvious escapes but can't parse arbitrary shell.

  The aggressiveness of this scan is controlled by `[server] bash_gate`:

  ```toml
  [server]
  bash_gate = "basic"   # "off" | "basic" (default) | "strict"
  ```

  - `"off"` — never gate `bash` (old behavior).
  - `"basic"` — gate on obvious escapes (absolute paths, `~`, `$HOME`, `..`,
    a leading `cd` out of the workspace) **and on in-workspace file mutations**
    (`sed -i`, `rm`, `mv`, `cp`, `touch`, `tee`, write redirection, ...).
  - `"strict"` — also gate on any `cd`, `$PWD`/`$OLDPWD` references, and
    commands that read env vars pointing outside.

The policy lives in `$JANCODE_HOME/config.toml` under `[server]`:

```toml
[server]
idle_timeout_secs = 300
approve_mode = "prompt"   # "prompt" | "auto" | "deny"
response_border = "gutter" # "gutter" (default) | "box" | "none"
dim_tool_lines = true      # dim [tool]/[approval] status lines
show_diffs = true          # show the lines each edit/patch changed
max_tool_loops = 50        # model turns per request (default 50)
max_total_tool_calls = 75  # total tool calls per request (default 75)
```

- `"prompt"` (default) — interactive sessions ask; headless sessions auto-allow.
- `"auto"` — always allow risky calls (no prompts).
- `"deny"` — always block risky calls with `APPROVAL_DENIED`.

#### Tool loop limits

Analyzing large projects (or tracing a pipeline across several repos) can need a
lot of read/grep turns. Two `[server]` settings bound how far the agent may go in
a single request:

```toml
[server]
max_tool_loops = 50        # model turns (tool-calling iterations) per request
max_total_tool_calls = 75  # total tool calls per request
```

- Raise them for big-codebase analysis; lower them to fail fast.
- These are **safety caps, not the only guard** — jancode still stops early on
  real loops: repeating an identical call several times in a row, issuing the
  **same call too many times** across the turn (e.g. re-reading one file),
  consecutive tool errors, or repeated denials. So a higher cap enables longer
  *useful* work without enabling runaway loops.
- When a cap is hit, the error message says so explicitly (and, for the total
  cap, suggests raising these settings).

### Workspace confinement

Each session is anchored to the folder you launched it from (its **workspace**),
following the same convention as other CLI agents (opencode, antigravity):

- The agent is told to use **relative paths** from the workspace root and to
  stay inside it. A leading `cd /abs/path` in a `bash` command that targets the
  workspace itself is normalized to a relative form (e.g. `cd /home/u/proj/src`
  → `cd src`) so commands read cleanly — but a `cd` that leaves the workspace
  is left untouched so the approval gate still sees it.
- Reads and bash commands that stay inside the workspace run freely (subject to
  the mutation gate above); anything that touches a location **outside** the
  workspace requires approval.
- **Writes are confined.** `write`, `edit`, and `apply_patch` resolve and
  lexically normalize their target (`..`/absolute paths included) and refuse
  anything outside the workspace unless you explicitly approve that exact path
  in an interactive session. Headless `run` and swarm agents never get an
  outside-write exception, so a spawned agent cannot escape its parent's
  workspace.
- Running `jancode connect` in different folders gives each its own isolated
  workspace, session history, and approval cache — you can work on multiple
  projects independently.

### Automatic project memory

jancode automatically remembers durable facts you mention and re-injects them
into later turns — no manual `/remember` needed.

- **Capture**: sentences containing preference/decision markers ("we use",
  "always", "prefer", "deployed to", "in this project", ...) are auto-saved to
  `~/.jancode/memory.json`, scoped to the folder you were in.
- **Injection**: before each response, up to 5 relevant notes are scored by
  token overlap and appended to the system prompt as "Project memory".
- **Scoping**: notes are scoped to a **directory**, never to keywords. A note
  applies to the folder it was saved in and to that folder's descendants (a note
  saved in `~/devops` covers `~/devops/proj`), but **never to a sibling
  project**. Keyword overlap alone is far too weak a gate — ordinary English
  ("can you … this … and … project") scores above the relevance threshold — so
  a note from one project would otherwise be injected into an unrelated one and
  send the model off to the wrong paths.
- **Limits**: this is keyword-based, not embeddings + reranking (that's what
  jcode does). It matches repeated wording well but misses paraphrase. A note
  saved in the *current* folder is always injected (the folder boost clears the
  relevance threshold), so local notes can outweigh a more relevant note from a
  parent directory.
- Manage with `/memory` and `/forget <number>`.

### MCP (Model Context Protocol) servers

jancode can expose tools from MCP servers to the model, alongside its built-in
tools. Supported transport: **HTTP streamable**. Legacy SSE and stdio transports
are not yet supported.

Configure servers in `$JANCODE_HOME/config.toml`:

```toml
[[mcp.servers]]
name = "ops"
url = "https://your-mcp-server.example.com/mcp"
transport = "http-streamable"
bearer = "your-token-here"     # inline token (easiest; read straight from config)
# bearer_env = "OPS_MCP_KEY"   # or: name an env var holding the token
```

- `name` — short label used in logs and `/mcp`.
- `url` — the MCP streamable-HTTP endpoint the server listens on.
- `transport` — currently only `http-streamable` (the default); `sse` is
  reserved for a future transport.
- `bearer` — inline bearer token, sent as `Authorization: Bearer <token>`.
  Simplest option: it lives in `config.toml`, which the daemon already reads,
  so it works regardless of how the daemon was started. Takes precedence over
  `bearer_env`.
- `bearer_env` — name of an environment variable holding the token (used when
  `bearer` isn't set). Read by the **daemon** process; export it before
  `run`/`connect` starts the daemon, or set it for the systemd service.

> **Running the daemon as a systemd service?** systemd services do **not**
> inherit your shell environment. Use the inline `bearer = "..."` field above
> (recommended), or add the token to the service secrets file the installer
> creates at `$JANCODE_HOME/service.env` (chmod 600) and restart:
>
> ```bash
> # ~/.jancode/service.env
> OPS_MCP_KEY=your-token-here
> # then
> sudo systemctl restart jancode
> ```
>
> If a `bearer_env` variable is missing, jancode logs a clear warning and the
> request is sent unauthenticated (the server replies `401`).

When tool-calling is enabled, jancode connects to each configured server,
runs the `initialize` handshake, discovers its tools via `tools/list`, and
registers them so the model can call them like built-in tools. Servers that
fail to connect are skipped (logged) without breaking the request.

> **MCP is opt-in per turn.** jancode does **not** connect to MCP servers at
> startup or on ordinary messages — they're contacted only when a turn
> explicitly asks for MCP tools:
> - interactive: `/mcp <message>` (or `/mcp`, `/mcp_status`, `/mcp_tools`,
>   `/mcp_reconnect` to probe);
> - one-shot: `jancode run "..." --tools --mcp`;
> - headless swarm agents: built-in tools only.
>
> This keeps every normal message fast and immune to a slow or down MCP server.
> Down servers are also detected quickly (5s connect timeout) and all servers
> are probed concurrently, so one bad server can't stall the others.

Quick start:

```bash
/mcp                               # list configured servers + check connectivity
/mcp_tools                         # list tools exposed by each server (read-only)
/mcp_status                        # per-server connection status
/mcp_reconnect                     # reload config + reconnect all MCP servers
/mcp check disk space on server1    # send with MCP tools enabled (this turn only)
jancode run "..." --tools --mcp    # one-shot with MCP tools available
```

**No daemon restart needed for MCP config changes.** MCP servers are re-read
from `config.toml` and reconnected on every tool-enabled turn, and on demand
with `/mcp_reconnect` (alias `/mcp_restart`). So after editing a token or
adding a server, just run `/mcp_reconnect` (or send your next message) — the
daemon picks up the change live.

### One-shot Prompt

```bash
jancode run "Explain this code" --model <model-name> --tools
```

- `--model <model-name>` — Override the default model (e.g., `gpt-4o`).
- `--tools` — Enable built-in tool-calling for this prompt. Like interactive
  mode, tool output is shown compactly (`[tool] ...`) and only the final
  response is printed in full.
- `--mcp` — Also enable MCP tools for this prompt (connects to the configured
  MCP servers). Off by default so a slow/down MCP server can't add latency.

### Swarm (multi-agent)

`connect` is the swarm entry point. Every interactive chat gets a swarm session
id you can address agents with:

```bash
# Terminal 1: start an interactive chat, note the printed swarm session id
jancode connect
# -> swarm session id: connect-... (spawn agents with `jancode swarm spawn --parent <id>`)
```

Keep that chat open — it is your swarm "hub". Spawn child agents from a
**separate terminal**. Each `swarm spawn` returns immediately; the agent runs
headless inside the daemon and reports back to its parent's chat when done.

**Prefer spawning from the chat itself:** `/spawn` uses the current chat as the
parent automatically, so there's no session id to copy:

```text
LongCat-2.5-Preview> /spawn Check nginx and the OS version, then write report.txt --label ops
spawned agent agent-1795... (ops) — status: running
you'll see a [report] here when it finishes; /swarm shows status, /session <n> shows logs

[report] from agent-1795...: Agent agent-1795... completed: ...
```

`/swarm` lists member status in-chat; `/session <n>` / `/export <n>` read an
agent's full transcript. The CLI `jancode swarm spawn --parent <id>` remains for
shell scripting.

If an agent finishes with a question, the report is marked `[question]` and the
question is injected into your chat’s context so the parent model is aware of it:

```text
[question] from agent-1795…: Agent … completed: … Want me to open a PR?
    the agent is waiting for your input — /resume it, or: jancode swarm dm --to agent-1795… "…"
```

The parent session’s next turn sees `[agent … is waiting for your input] …`, so
it can answer directly; you can also `/resume <n>` the agent or DM it with
`jancode swarm dm --to <id> "…"`.

```bash
# Terminal 2 (set SID to the id printed by your chat)
SID=connect-...
```

**Headless agents are autonomous** — they get the same agent tools
(read/write/edit/apply_patch/bash/plan/grep/glob/list_dir) and **auto-approve
every tool call**, no `[approval]` prompts. `approve_mode` only governs your
interactive `connect` chat.

```bash
# One agent does a full job
jancode swarm spawn "Create index.html with a red heading, then style.css to match" \
  --parent $SID --label builder

# Sequential chaining: spawn step 2 only AFTER step 1's [report] appears in the chat
jancode swarm spawn "Create index.html with a red heading" --parent $SID --label html-maker
# ...wait for [report] in the connect chat...
jancode swarm spawn "Create style.css with a red color rule" --parent $SID --label css-maker

# Parallel: both run at the same time
jancode swarm spawn "Create index.html with a red heading" --parent $SID --label html-maker &
jancode swarm spawn "Create style.css with a red color rule" --parent $SID --label css-maker &

# Pin a model for a specific agent (per-spawn override)
jancode swarm spawn "Refactor the parser" --parent $SID --model free-stack

# Detached agent (no --parent): returns immediately, runs in the daemon.
# Read the result later with `swarm status` or /session + /export.
jancode swarm spawn "Check whether the mail stack can add a new domain" --label mail-check
# -> spawned agent agent-... "(mail-check)"

# Manage swarm
jancode swarm list                       # all members and their status
jancode swarm status --session $SID      # one member (status + detail/report)
jancode swarm dm --to $SID "Message"     # DMs surface in that chat
jancode swarm stop $SID                  # stop one member (--force outside your subtree)
```

Status values you’ll see: `running` (spawned, in progress), `completed` /
`failed` (finished; the completion/failure report is kept as the member detail),
`idle` (a restored headless session), `active` (your interactive chat), and
`stopped`.

Completion reports (and DMs/broadcasts) surface in the parent's `connect` chat
as `[report] from agent-...` / `[DM] from ...` notifications on the chat's next
read from the daemon.

For a **detached** agent (no `--parent`), retrieve the result on demand:

```bash
jancode swarm status --session agent-...     # status + completion report
# or read/export the full transcript:
jancode connect                              # /session <n>, /resume <n>, /export <n> out.md
```

The daemon stays up while swarm agents are running (the idle timeout only
applies once they finish), so a detached agent survives closing the terminal
that spawned it. Each agent gets its own tool budget (`[server] max_tool_loops`
/ `max_total_tool_calls`); send `continue` in a session to resume after a limit.

#### Example: website + nginx agents on one host

Yes. Agents share the daemon and the host, run in parallel, and a child inherits
its **parent session’s working directory**. Start the hub chat in the project
directory, then spawn both children from anywhere:

```bash
# Terminal 1 — hub chat, started in the site directory
cd ~/Projects/CoffeeWebsite
jancode connect
# -> swarm session id: connect-...   (set SID to that)

# Terminal 2 — two agents at once, same server
jancode swarm spawn "Implement the homepage redesign in this directory" \
  --parent $SID --label website &

jancode swarm spawn "Set up nginx for this site on this host: write
  /etc/nginx/conf.d/coffee.conf, run 'nginx -t', then 'systemctl reload nginx'" \
  --parent $SID --label nginx &

jancode swarm list                        # both show [running], then [completed]
jancode swarm status --session agent-...  # status + report for one agent
```

Notes:
- Without `--parent`, a child gets the **daemon’s** cwd — with the systemd
  service that is usually `/`, so prefer spawning from a hub chat started in the
  project directory.
- `write`/`edit`/`apply_patch` are workspace-confined, so the nginx agent makes
  host changes via `bash` (headless agents auto-approve) or tests first in an
  isolated container: `sandbox run image=nginx command="nginx -t"
  mounts=["/etc/nginx:/etc/nginx:ro"]`.
- Give each agent a disjoint scope (`--label`) so they don’t edit the same
  files. Reports land in the hub chat; detached agents are read with
  `swarm status` / `/session` / `/export`.
- Pin a different model per agent with `--model <name>` if useful.

**Ending swarm sessions:**

```bash
# Stop every spawned agent
for id in $(jancode swarm list | awk '/agent-/ {print $2}'); do
  jancode swarm stop --force "$id"
done

# Or kill the daemon (agents run inside it, so this ends everything at once)
pkill -x jancode      # the next `jancode connect` lazily starts a fresh daemon
```

The roster is rebuilt at daemon start from persisted session files under
`$JANCODE_HOME/sessions/`. Dead sessions accumulate there across restarts; to
clear them:

```bash
rm ~/.jancode/sessions/*.json   # or $JANCODE_HOME/sessions/*
```

## Provider setup

Set an API key for your provider — either via an environment variable or
directly in the config:

```bash
export OPENAI_API_KEY=sk-...
```

Or edit `$JANCODE_HOME/config.toml` (defaults to `~/.jancode/config.toml`; the
installer copies the repo's versioned `config.example.toml` there on first run).

### Single provider (legacy)

```toml
[provider]
base_url = "https://api.openai.com/v1"
# Option A: inline key (easiest for single-user setups)
# api_key = "sk-..."
# Option B: name an env var to read the key from
api_key_env = "OPENAI_API_KEY"
default_model = "gpt-4o-mini"
# Optional: pin the model catalog shown by /model instead of the live GET /models
models = ["gpt-4o-mini", "gpt-4o", "gpt-5"]
# Optional: cap the model's response length (sent as max_tokens). 0 = no cap.
# max_tokens = 4096
# Optional: context window in tokens. When set, jancode trims the oldest
# conversation messages to fit this budget (reduces token usage / rate limits).
# context_window = 32768
```

### Multiple providers

Define named providers with `[[providers]]` and select the active one with
`default_provider`. When `providers` is non-empty it takes precedence over the
legacy `[provider]` table:

```toml
default_provider = "groq"

[[providers]]
name = "groq"
base_url = "https://api.groq.com/openai/v1"
api_key_env = "GROQ_API_KEY"
default_model = "openai/gpt-oss-20b"
tool_call_style = "openai"
max_tokens = 4096
context_window = 16000

[[providers]]
name = "lmstudio"
base_url = "http://192.168.5.39:1234/v1"
api_key = "dummy"
default_model = "qwen2.5-coder-7b-instruct"
tool_call_style = "flattened"
```

Each provider supports the same fields as `[provider]` (`base_url`, `api_key`/
`api_key_env`, `default_model`, `models`, `tool_call_style`, `max_tokens`,
`context_window`). Switch providers mid-chat with `/provider`:

```
/provider              # list providers
/provider groq         # switch by name
/provider 2            # switch by number
/provider 0            # back to default
```

The key is resolved in this order: `provider.api_key` (inline) → the env var
named by `provider.api_key_env` → `OPENAI_API_KEY`. If none is set, jancode
errors with a clear message.

`max_tokens` caps how many tokens the model can generate per response (sent as
`max_tokens` in the request). `context_window` sets a token budget for the
conversation history — when the accumulated messages exceed it, jancode trims
the oldest turns (keeping the system prompt and most recent messages) so the
request stays within the model's context. This is especially useful on
rate-limited providers like Groq, where smaller requests are less likely to hit
tokens-per-minute limits.

`/model` bulk-switches the model mid-chat; each message uses the session's
current model (also honored in `run --model` and `swarm spawn --model`).

### Optional: default `sql` target

```toml
[database]
url = "sqlite:$JANCODE_HOME/scratch.db"   # or postgres://user:pass@host/db or mysql://...
```

### Streaming stall detection

jancode reads provider responses chunk-by-chunk and only fails if **no chunk
arrives for 120 seconds** (a "stall"), rather than imposing a total deadline.
This lets long-context generations stream slowly without timing out. Override
the threshold for diagnosis with the `JANCODE_STREAM_STALL_SECS` env var:

```bash
JANCODE_STREAM_STALL_SECS=300 jancode connect
```

Some routers (e.g. rebelstack) send **keepalive chunks** (`delta:{}`) that reset
the per-chunk stall timer but never deliver a real response. jancode detects
keepalive-only streams and, if nothing but keepalives arrive for the whole stall
window, treats it as a stall and errors out (and retries) instead of hanging
forever. A real-content chunk resets the keepalive timer, so a slow-but-alive
stream still succeeds.

### Empty-response retry (proxy / routed providers)

Provider routers (like rebelstack) pick a different upstream model per request.
Occasionally the routed model returns **nothing at all** — no text and no tool
calls — usually a transient hiccup while the router switches models.

When that happens jancode does **not** dead-end. It:

- sleeps briefly (30s) and **retries the same conversation**, so the newly
  routed model reads the full history and continues where the last turn left
  off;
- **resets the tool-loop counters** so the retried model gets a fresh budget
  (it isn't penalized for the empty turn); and
- gives up after **3 retries**, then reports that the model produced no
  response.

This applies to both interactive `connect` chats and headless `run`/swarm
agents. In interactive mode you'll see a line like
`(the model returned no response; retrying with a fresh model in 30s — attempt 1/3)`.

## Core mechanics

- **Unix socket IPC** (`jancode.sock`) under `JANCODE_RUNTIME_DIR` — clients and the
  daemon communicate over a local socket, no HTTP port to manage. The socket is
  created owner-only (`0600`), and a second `serve` refuses to start while
  another live daemon owns the path. Session transcripts and `config.toml` are
  likewise written owner-only.
- **`JANCODE_HOME` sandboxing** — config and state are isolated to a single
  directory you control.
- **Lazy daemon spawn** — `run` and `connect` wake the daemon on demand, so
  there is no always-on server to start or stop manually.
- **Session persistence** — JSON sessions under `$JANCODE_HOME/sessions/` survive
  across connections, with context accumulated per `connect` session.
- **In-process swarm** — multi-agent coordination (spawn/DM/broadcast/stop/list/status)
  runs inside the daemon with no external orchestrator.
- **Soft-interrupt notifications** — completion reports from swarm agents surface
  as non-blocking notifications while you work.

## Performance

jancode is built on an async (tokio) runtime end-to-end, so it stays responsive
even under load:

- **Async file I/O** — session persistence (`save_session`/`load_session`/
  `list_sessions`) uses `tokio::fs`, so disk writes never block the runtime on
  a turn.
- **Async stdin** — the interactive client reads input with tokio's async
  reader, so it doesn't block the daemon while you type.
- **Parallel read-only tools** — in a single turn, independent (read-only)
  tools (`read`, `list_dir`, `glob`, `agentgrep`, `fetch_url`) execute
  concurrently via `futures::join_all`, then results are reassembled in the
  original order. Mutating tools (`write`, `edit`, `apply_patch`, `bash`,
  `git`, `docker`, `sql`, ...) still run sequentially to avoid write-after-read
  conflicts.
- **Streaming stall detection** — provider responses are read chunk-by-chunk
  with a 120s no-data stall timeout (see [Provider setup](#provider-setup)),
  so long generations don't hit a hard deadline.

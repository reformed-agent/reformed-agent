<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="github/assets/banner-phone-light.svg">
    <source media="(max-width: 600px)" srcset="github/assets/banner-phone.svg">
    <source media="(prefers-color-scheme: light)" srcset="github/assets/banner-light.svg">
    <img src="github/assets/banner.svg" width="100%" alt="Reformed Agent. A Rust port of Hermes Agent that runs without Python or Node.js. Pixel art of a hammer striking an anvil beside the Reformed Agent wordmark in slab-serif block letters.">
  </picture>
</p>

<div align="center">

[Install](#install) · [Use](#use) · [What Reformed changes](#what-reformed-changes) · [Runtime features](#runtime-features) · [Licence](#licence)

</div>

Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or through chat platforms. It installs as Rust binaries and needs no Python or Node.js runtime. It aims at functional parity with `NousResearch/hermes-agent` and includes controls for reliability, security and operator oversight. Upstream's source installer, by contrast, adds Python 3.14, Node.js, npm, pnpm, ripgrep and FFmpeg; tools that call another program, such as FFmpeg for video or `npx` for some MCP servers, still need it.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Reformed-Agent-x64.7z](../../releases) | Run installer → launch Reformed Agent |
| **Linux x64** | [Reformed-Agent-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Reformed-Agent-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

The desktop app draws its window with the system web view. On Windows it needs the WebView2 Runtime, which Windows 11 includes; if it is missing, the installer stops and says where to get it. On macOS no extra package is needed.

## Use

Setup:

```bash
reformed setup
```

Interactive session:

```bash
reformed
```

Interactive mode is single-instance per Hermes home by default (prevents accidental parallel TUI sessions sharing the same state).  
If you intentionally want parallel interactive sessions, run:

```bash
HERMES_ALLOW_PARALLEL_INTERACTIVE=1 reformed
```

One-shot query:

```bash
reformed chat --query "summarize this repository"
```

`chat --query-file <path>` reads the prompt from a UTF-8 file of at most 4 MiB, and `--query-file -` reads it from standard input, so a long prompt stays off the command line.

For scripts, add `--output-format json` to `-z`, `chat --query` or `chat --query-file`. The result includes the reply, model, turn count, completion and interruption flags, usage, estimated cost in USD and exit code. Usage and cost can be `null`. Text remains the default.

```bash
reformed chat --query-file task.txt --output-format ndjson
```

`ndjson` (alias `jsonl`) emits one JSON object per line. Each `tool_start` and `tool_complete` record names the tool and omits its arguments and output. The last record has `"type":"result"`. The reply itself can quote tool output. Diagnostics go to stderr. Check the process exit code and the final record. A provider failure can end the stream before a result arrives. Structured queries skip interactive sign-in repair and reject slash commands and the one-shot app runtime.

A one-shot run (`-z "<prompt>"`, `chat --query` or `chat --query-file`) can be capped for that run alone. `--max-turns <N>` overrides `max_turns`, `HERMES_MAX_TURNS` and `HERMES_MAX_TURNS_UNLIMITED`; `--max-cost <USD>` overrides `agent.max_session_cost_usd` and must be 0 or a positive number. 0 lifts either limit for the run (config takes 0 for the cost cap, not for `max_turns`). A command run without a query and slash commands such as `-z "/init"` refuse the flags. When a flag's limit stops the run, the reply so far is still printed and stderr names the limit:

```bash
reformed -z "fix the failing test" --max-turns 20 --max-cost 0.50
```

| Exit code | One-shot outcome |
| --- | --- |
| 0 | Finished, or stopped by a limit set only in config (a cost stop prints the guard's note on stderr) |
| 1 | Error; no reply text from a model that finished (not checked on a `-z` run under `HERMES_ONESHOT_APP_RUNTIME` or `HERMES_QUORUM_AUTO_ARM`); the flags outside a query run, on a slash command or on a `-z` run under `HERMES_ONESHOT_APP_RUNTIME` or `HERMES_QUORUM_AUTO_ARM`, which they do not cover; or `--max-cost` on a run whose estimated spend stayed $0 (no usage or price reported, or a $0 price), which it could not stop, even when `--max-turns` also stopped it (an interrupted run excepted) |
| 2 | Usage error, such as `--max-cost NaN` |
| 3 | Stopped by `--max-turns` or `--max-cost`, also when the reply that crossed the cost cap was the complete final answer; or the reply was still cut off at the model's output limit, wherever that is set, after up to 3 more requests for the rest, or reached that limit before any text, unless a cost cap set only in config stopped the run first, which is 0 (not detected on streamed Responses API replies) |

The cost cap is an estimate from each reply's reported usage and the model's listed price. It is checked after each reply, so spend can pass it by up to one reply; the reply that crosses it is kept and its text, if any, is printed, and the exit code is 3 even when that reply was the complete final answer (stdout then holds the whole answer). A reply with no usage or no listed price counts as $0, so a run that moves to such a model part way can pass the cap. At 80% of the cap the run switches to the first fallback model (`fallback_model`, `fallback_models` or `HERMES_FALLBACK_MODELS`), or to `openai:gpt-6-luna` on OpenAI when none is set. A `--max-turns` stop asks the model for a summary in one more request, which the cost cap does not count. The summary request after a tool-loop guard stop (tool calls failing turn after turn) is not counted either; it cannot follow a cost stop, so spend still passes the cap by at most one reply. A query run the flags accept starts no sub-agent: `delegate_task` returns a pending request and spends nothing. Either flag also turns off, for that run, the end-of-run memory and skill review and the running of cron jobs (due jobs and the `cronjob` tool's `run`, which is refused), as each runs its own loop, which the limits would not count. A slash command (such as `/init` or a skill command) and a `-z` run under `HERMES_ONESHOT_APP_RUNTIME` or `HERMES_QUORUM_AUTO_ARM` run in the app runtime, which can start one, so the flags refuse both. Requests a tool makes itself (`vision_analyze`, `video_analyze`, `browser_vision`, `image_generate`, `video_generate`, `text_to_speech`, `tts_premium`, `web_search`, `web_extract`, `web_crawl`, `session_search` summaries and `mixture_of_agents`) are not counted by either flag.

Gateway mode, in the foreground. `reformed gateway setup` enables chat platforms, except Google Chat, IRC, LINE and WhatsApp Cloud, which you turn on in `config.yaml`. Without any, the gateway serves only cron jobs and HTTP webhooks. The agent can receive messages from DingTalk, IRC, ntfy, Telegram, Weixin and WeCom (through its callback app), and the device changes you choose from Home Assistant. The other 14 platforms only send for now, for example cron results. To start the gateway:

```bash
reformed gateway run
```

On Windows, Linux and macOS, `reformed gateway run` also serves the local
desktop over loopback. For an existing profile, run
`reformed gateway ensure --json` to start the gateway if needed. It serves
one profile and issues a fresh one-use ticket for each connection.

On Windows the control channel is a local named pipe. Use a local profile
directory and run both programs under the same Windows sign-in and elevation.
On Linux and macOS the gateway holds `gateway.lock`, answers on `gateway.sock`
(mode 0600) and writes `gateway_state.json`. It warns and disables local mode
if the socket path is too long or it cannot safely lock the home. SIGTERM
stops it as Ctrl+C does. The local protocol also serves Hermes Desktop
on Unix. Creating, renaming and deleting profiles from the desktop remains
unsupported.

Deep diagnostics bundle:

```bash
reformed doctor --deep --snapshot --bundle
```

### Migrating from Hermes

`reformed migrate` moves a Hermes Agent home into Reformed's:

```bash
reformed migrate                            # plan only: lists each item and writes nothing
reformed migrate --apply                    # migrate into a new home
reformed migrate --apply --into-existing    # add to a home that already exists
```

- It reads `~/.hermes` (`%LOCALAPPDATA%\hermes` on Windows, with `HERMES_DATA_DIR_SUFFIX`) unless `--from` names another home or a profile, and writes Reformed's home unless `--to` names another.
- It moves `config.yaml`, `.env`, the sessions in `state.db`, `memories/`, `skills/`, `SOUL.md`, `plugins/`, `cron/jobs.json` and `scripts/`. It does not move `auth.json`: sign in to each provider again.
- A bot that answered in Hermes may only send here. Reformed does not yet receive messages from BlueBubbles, Discord, Email, Feishu, Google Chat, LINE, Matrix, Mattermost, QQ Bot, Signal, Slack, SMS, WhatsApp or WhatsApp Cloud, or from WeCom without its callback app.
- It replaces nothing. An item already in the Reformed home is listed and left unchanged, and a new home is removed again if the run fails. Links are neither followed nor copied, no file content is printed, and on Unix every file written is owner-only.
- Sessions convert as `import-hermes-sessions` converts an export. `state.db` is opened read-only; if it reports unapplied changes, stop Hermes, or start and stop it once.
- Cron jobs are written paused, because Reformed reads schedules in UTC. Cron expressions keep their fields, so check each one's time; interval and one-off jobs keep their times; a job Reformed cannot run the same way is skipped with its reason. Start each with `reformed cron resume <id>`.

### Importing from Claude Code or Codex

`reformed import-agent claude-code` or `reformed import-agent codex` brings that agent's setup into this home:

```bash
reformed import-agent claude-code            # plan only: lists each item and writes nothing
reformed import-agent claude-code --apply    # import
reformed import-agent codex --apply          # the same for Codex
```

- It reads `~/.claude` (Claude Code, with `~/.claude.json` beside it for MCP servers) or `~/.codex` (Codex, with MCP servers from `config.toml`) unless `--source` names another folder. It never reads either agent's credentials.
- `CLAUDE.md`, or Codex's `AGENTS.md` and `memories/*.md`, become entries in `memories/MEMORY.md`, within the memory tool's 2,200-character limit and scan; the old file is backed up first. MCP servers go into `config.yaml` (and `mcp_servers.json` for a command's arguments and environment); Codex's `env_http_headers` and `bearer_token_env_var` become `${VAR}` references. Each skill folder with a `SKILL.md` goes into `skills/claude-code-imports/` or `skills/codex-imports/`.
- It replaces nothing: a server or skill this home already has is listed and left alone. Environment variables and headers whose names look like secrets are left out and named, as are a memory entry or a skill that looks like it holds a credential; add them yourself. Permission rules and custom slash commands have no equivalent here and are listed as skipped.

### Embedding in another program

`hermes_agent::embed` runs the agent loop inside another Rust program, with that program's own provider and tools:

```rust
let agent = Agent::builder(provider)              // any LlmProvider
    .model("gpt-6-luna")
    .tool(schema, |args| Ok(answer(args)))        // the program's own tools
    .build()?;
let reply = agent.ask("What time is it?").await?; // reply.text, reply.ending
```

- By default the agent runs in its own empty home, removed when it is dropped, and reads nothing of the person running the program: no `SOUL.md`, memories or skills from `HERMES_HOME`, and no `AGENTS.md`, `@file:` references, code index or LSP notes from the working folder. It posts no checkpoint anywhere. `.home(path)` points it at a Hermes home instead.
- A model is required, and `max_turns` defaults to 30. `reply.ending` says whether the run finished or stopped at the turn limit, the cost cap, an interrupt or another reason.

## What Reformed changes

- `Reformation skin`: the default terminal theme, a palette for a pure black canvas
- `Hermes history import`: `reformed import-hermes-sessions <export.jsonl> --profile-dir <dir>` converts a Hermes JSONL session export into resumable, searchable sessions in a new profile
- `Hermes home migration`: `reformed migrate` (see Migrating from Hermes above)
- `Tool guard`: `security.tool_guard` names a program that speaks Claude Code's PreToolUse hook format; when it is set, local terminal commands, `write_file`, `patch` and cron scripts ask it first and run only on a clean allow
- `Stream lifetime cap`: `agent.stream_max_lifetime`, ported from Hermes
- `Pinned parity reference`: the parity gates compare against one recorded upstream revision, so a day's upstream commits cannot fail an unrelated change
- `Provider routing`: retries keep the configured endpoint and provider-specific credentials. Vertex AI supports service-account credentials and application default credentials.
- `Gateway replies`: API replies keep the final answer after tool progress messages and handle streaming previews and UTF-8 chunks.
- `Browser tools`: local and cloud browsers use Chrome DevTools Protocol, with HTTP discovery for cloud sessions and screenshot analysis through the configured vision model.
- `Windows`: cron scripts and local shell commands find `sh` through the inherited PATH, also when it lists only the `cmd` folder of Git for Windows, cron refuses rooted and drive-relative script paths, text-to-speech command providers run without a shell and debug builds of the CLI no longer overflow the stack.
- `Container image`: the Dockerfile builds with the pinned toolchain and the image runs as an unprivileged user.
- `Lint gate`: `cargo clippy --workspace --all-targets -- -D warnings` passes on Linux and Windows, and the warning allowlist is empty.

## Runtime features

### What You Get

- Fully Rust-native core runtime (agent loop, tools, gateway, skills, CLI/TUI)
- Multi-provider inference routing and OAuth-capable provider flows
- First-class local/self-host backends: Ollama, llama.cpp/llamafile, vLLM, MLX, Apple ANE endpoint, SGLang, TGI, LM Studio, LMDeploy, LocalAI, KoboldCpp, text-generation-webui, TabbyAPI
- Tool runtime with policy enforcement, MCP integration, cron, and memory backends
- Parity upkeep system for upstream drift triage and controlled roll-forward
- Production operations surface (`doctor`, replay traces, sync gates, parity artifacts)

### Upstream parity

`NousResearch/hermes-agent` is the canonical upstream product surface.  
Reformed Agent keeps that surface in scope while focusing on:

- deterministic Rust execution paths
- explicit safety and policy controls
- better observability and incident debugging
- easier operator workflows for long-running local and gateway sessions

### Differentiation vs Upstream

Reformed Agent keeps parity work separate from intentional extensions.

- `Runtime policy engine`: enforce/audit/simulate tool policy decisions at runtime
- `Session branching + time-travel`: checkpoint/rollback/replay navigation from the TUI
  - Keep the Git worktree below the filesystem root. Checkpoint capture, restore and rollback of pending file changes refuse drive, share and Unix roots. If a revert started in an older version is still pending at a root, preserve the journal and backup and review the affected files before resuming work.
- `Tool-call simulator`: preview policy allow/deny outcomes before running risky tool invocations
- `Adaptive repo-review budget controls`: tune discovery-loop trimming live (`balanced/aggressive/relaxed/off`)
- `Semantic repo graph`: inspect dependency hubs/edges with inline Mermaid preview
- `Provider QoS router controls`: inspect route learning/health and apply autotune from chat
- `Live session eval harness`: score real saved sessions and gate quality trends from actual usage
- `RTK raw-mode controls`: inspect unwrapped tool payloads when debugging integrations
- `Memory fusion`: ContextLattice + external memory providers with scoring/fusion logic
- `One-true-harness cockpit`: `/harness` and `harness_cockpit` unify skills, proof, OIDC, replay, objectives, onboarding, and chaos probes
- `Ultra autonomy cockpit`: `ultra_autonomy`, `/harness autonomy`, and `harness.autonomy` expose task boards, loop detection, resource-governed subagents, ContextLattice-first memory lifecycle, channel surfaces, and objective-to-board planning
- `One-command gateway service`: `reformed up` installs, starts and reports the gateway service on macOS; on Linux and Windows it prints how to start the gateway instead
- `Advanced sync gates`: differential parity checks, red-team/adversarial gating, elite sync gate
- `Operational tooling`: deep doctor snapshots, replay traces, queue-based upstream webhook sync
- `Rust-only implementation strategy`: parity in Rust first; no direct Python runtime vendoring

### Memory Setup

Mem0 memory setup supports cloud, self-hosted, and OSS-style endpoints:

```bash
reformed memory setup mem0 --mode selfhosted --host http://127.0.0.1:24220 -y
```

Add `--api-key ...` only when the self-hosted server requires auth; Hermes writes the host to `mem0.json` and the secret to `$HERMES_HOME/.env`.

### Skip API-key collection With Nous Portal

Reformed Agent still supports direct provider and per-tool keys. If you prefer one managed subscription for model access plus hosted tool backends, Nous Portal can cover:

- 300+ models, selectable with `/model <name>`.
- Tool Gateway routing for web search, image generation, text-to-speech, and cloud browser backends.

Fresh install path:

```bash
reformed setup --portal
```

That starts Nous OAuth setup, sets Nous as the provider, and enables Tool Gateway routing. Inspect the current state with:

```bash
reformed portal info
```

You can still bring your own keys for individual tools; gateway routing is per backend, not all-or-nothing.

### Operator Commands

Optional Sentrux MCP profile:

Full MCP guide: docs/mcp.md

```bash
reformed mcp sentrux
reformed mcp sentrux-status
```

With many MCP servers, set `mcp_tool_mode: gateway` in `config.yaml`. The model then sees one `mcp` tool that searches and calls the servers' tools, so its tool list stays the same as servers connect or change their tools, and the provider's prompt cache keeps hitting. The default, `direct`, lists every MCP tool. The mode covers the servers in `config.yaml`, not those an ACP client passes; with a tool policy allowlist, allow `mcp` as well as the MCP tools.

Key operator commands:

```bash
# Capability diagnostics for current or target model
/model explain
/model why-not --cap tools,reasoning --min-context 200000
/swarm status
/swarm plan graph
/swarm run 4

# Deterministic trace controls
/raw trace status
/raw trace verify
/raw trace export 200

# Runtime policy packs
/policy list
/policy strict
/policy standard
/policy dev

# Adaptive intelligence-performance autopilot
/ops autopilot status
/ops autopilot run
/ops autopilot recommend
/ops autopilot apply

# OpenHuman-derived P0/P1 operator control-plane
/commands search boot
/boot quick
/boot profile prod
/walkthrough start quick
/walkthrough insights
/integrations status
/integrations repair
/integrations snapshot
/triage eval webhook "secret leak panic outage"
/triage feedback webhook critical "secret leak panic outage"
/subconscious status
/subconscious profile strict
/subconscious run 2 --dry-run
/compress rules recommend
/compress rules autotune apply user

# Session time-travel + simulation
/timetravel list
/timetravel goto <snapshot>
/simulate terminal {"cmd":"ls -la"}

# QoS + eval runtime surfaces
/qos status
/qos health
/ops budget balanced
/ops eval run
```

### Local Backends

`reformed setup` now includes local/self-host provider options with no mandatory API key:

- `ollama-local` (default `http://127.0.0.1:11434/v1`)
- `llama-cpp` (default `http://127.0.0.1:8080/v1`)
- `vllm` (default `http://127.0.0.1:8000/v1`)
- `mlx` (default `http://127.0.0.1:8080/v1`)
- `apple-ane` (default `http://127.0.0.1:8081/v1`)
- `sglang` (default `http://127.0.0.1:30000/v1`)
- `tgi` (default `http://127.0.0.1:8082/v1`)
- `lmstudio` (default `http://127.0.0.1:1234/v1`)
- `lmdeploy` (default `http://127.0.0.1:23333/v1`)
- `localai` (default `http://127.0.0.1:8080/v1`)
- `koboldcpp` (default `http://127.0.0.1:5001/v1`)
- `text-generation-webui` (default `http://127.0.0.1:5000/v1`)
- `tabbyapi` (default `http://127.0.0.1:5000/v1`)

Override endpoint URLs via env vars:

- `OLLAMA_BASE_URL`
- `LLAMA_CPP_BASE_URL`
- `VLLM_BASE_URL`
- `MLX_BASE_URL`
- `APPLE_ANE_BASE_URL`
- `SGLANG_BASE_URL`
- `TGI_BASE_URL`
- `LMSTUDIO_BASE_URL`
- `LMDEPLOY_BASE_URL`
- `LOCALAI_BASE_URL`
- `KOBOLDCPP_BASE_URL`
- `TEXT_GENERATION_WEBUI_BASE_URL`
- `TABBYAPI_BASE_URL`

Detailed guide: docs/local-backends.md

### Built-In Context + Memory Behavior

Reformed Agent loads project and persona context:

- `SOUL.md`
- `AGENTS.md`
- `DESIGN.md`
- `.hermes.md` / `HERMES.md`
- `MEMORY.md` / `USER.md`

At startup the search runs from the verified Git root to the working directory, or just in the
working directory without a verified root. A matching Hermes project file takes priority over
`AGENTS.md`. Discovery **below** the working directory is roadmap item 3.6.

### Perplexity web search

Set `HERMES_WEB_SEARCH_BACKEND=perplexity` (or `web.search_backend: perplexity` in
your profile configuration) and set `PERPLEXITY_API_KEY` in the profile's `.env`.
A key alone does not select Perplexity. `PERPLEXITY_BASE_URL` is an optional
HTTPS API base override (HTTP is allowed for loopback IPs for development).
This uses the direct Search API only; `web_extract`, `web_crawl`, and managed
Nous routing are unchanged.

### Skills and Registry Surface

Skills commands support multi-registry search/install and local tap flows.

- Default GitHub skill taps include OpenAI, Anthropic, VoltAgent, Matt Pocock,
  Addy Osmani, Google, Obsidian, design-skill, Loopy, GitHub Copilot, gstack,
  and MiniMax roots where those repos expose a clear skill directory.
- Registry-aware installs include:
  - `official/...`
  - `github/...`
  - `lobehub/...`
  - `claude-marketplace/...`
- `skills.sh` and ClawHub are not skill sources, because nobody reviews the skills they list. Install
  the skill from its GitHub repository instead.
- Each release ships with a list of skill repositories revoked as malicious. Install, update and load
  refuse skills from them.
- Mandatory skill security scanning runs before install and before use.

Use `/harness` in the TUI or the `harness_cockpit` tool for the curated
one-true-harness index, including Matt Pocock `teach`, `domain-modeling`,
`grill-with-docs`, `codebase-design`, and architecture-deepening workflows.
Use `/harness autonomy` or the `ultra_autonomy` tool for board execution,
loop detection, resource admission, ContextLattice-first memory lifecycle, and
objective-to-board planning. Dashboard clients can call `harness.autonomy` via
`/v1/rpc`; see the operator reference.

### Dashboard OIDC

`hermes-http` supports a Rust-native dashboard OIDC mode while preserving
`HERMES_HTTP_API_KEY` bearer access for machine clients.

Minimum OIDC env:

```bash
HERMES_DASHBOARD_AUTH_PROVIDER=oidc
HERMES_DASHBOARD_OIDC_ISSUER=https://issuer.example
HERMES_DASHBOARD_OIDC_CLIENT_ID=hermes-dashboard
HERMES_DASHBOARD_SESSION_SECRET='replace-with-strong-random-secret'
```

Optional env includes `HERMES_DASHBOARD_OIDC_CLIENT_SECRET`,
`HERMES_DASHBOARD_OIDC_REDIRECT_URI`, `HERMES_DASHBOARD_OIDC_SCOPES`,
`HERMES_DASHBOARD_OIDC_ALLOWED_EMAILS`, `HERMES_DASHBOARD_OIDC_ALLOWED_DOMAINS`,
`HERMES_DASHBOARD_COOKIE_SECURE`, and explicit authorization/token/JWKS endpoint
overrides.

The operator reference lists the operator slash commands and tools.

### Security Posture

- Skill content security scanning blocks dangerous patterns and restricted URL targets
- Skill guard modes: `strict` (default), `relaxed` (only blocks destructive `rm` ops), `off`
- Policy-controlled tool execution modes: `off`, `audit` (records what it would block and lets the call run), `simulate`, `enforce`
- Tool policy presets: `strict`, `balanced`, `dev`, `relaxed`
- Safe defaults apply across every entry point, including the `reformed` CLI: with `HERMES_SKILL_GUARD_MODE` and `HERMES_GUARD_MODE` unset or empty, the skill guard defaults to `strict`; with `HERMES_TOOL_POLICY_PRESET` and `HERMES_TOOL_POLICY_MODE` unset or empty, tool policy defaults to the `relaxed` preset in `enforce` mode. Set those variables explicitly to opt into `off`, `dev`, or `audit` mode; the CLI preserves any value you configure.
- Sensitive field redaction in traces/log surfaces
- Loaded secret values are matched exactly, whatever their shape. A loaded secret is the value of an environment variable whose name names a credential (`*_API_KEY`, `*_TOKEN`, `*_SECRET`, `*PASSWORD`, `*_PASS`, `*_AUTH`, `Authorization` and similar; not `*_PATH`, `*_FILE`, `*_URL` or `*_ID`), whether it came from the profile's `.env`, a vault or the shell, or a credential-named value in `config.yaml`. Values under 8 characters, short words, paths, `${VAR}` references and documented placeholders such as `not-needed` or `lm-studio` do not count. Tool output and redacted text show `***` in place of the value, so a file read through a tool shows `***` and writing it back whole would store `***`. A tool call whose arguments contain the value is refused, naming the variable or config key but not the value. There is no allow-list: to use such a value in a tool call on purpose, rename or unset the variable, or move the value out of the credential-named key. Encoded or split copies are not matched, and tokens held only in the auth stores are covered by shape redaction alone.
- Guardrails for path traversal, unsafe file ops, and runtime boundary violations

Operator runtime overrides (env):

- `HERMES_SKILL_GUARD_MODE=relaxed`
- `HERMES_SKILL_LOAD_GUARD_MODE=relaxed` (scan mode for skills already on disk when loaded for use; `strict`, `relaxed` or `off`, unknown values mean `strict`; when unset, loading follows `HERMES_SKILL_GUARD_MODE`, which still governs install and creation)
- `HERMES_TOOL_POLICY_PRESET=relaxed`
- `HERMES_MAX_TURNS_UNLIMITED=1` (or set `max_turns: 0` in config/profile)
- `HERMES_FORCE_RUNTIME_AUTH_REFRESH=1`
- `HERMES_AUTH_REFRESH_MAX_RETRIES=6`

### Upstream Sync and Parity Upkeep

Reformed Agent synchronises upstream changes through a review queue.

- Upstream source of truth: `NousResearch/hermes-agent`
- Fetch/sync tooling:
  - `scripts/sync-upstream.sh`
  - `scripts/upstream_webhook_sync.py`
- Parity artifacts:
  - `docs/parity/`
  - `.sync-reports/`

### Architecture Map

Primary Rust workspace crates:

- `crates/hermes-agent`: agent loop, memory orchestration, provider control
- `crates/hermes-tools`: tool registry and execution backends
- `crates/hermes-cli`: CLI/TUI, setup, model/personality switching, operator commands
- `crates/hermes-gateway`: gateway adapters and live runtime paths
- `crates/hermes-skills`: skill storage, guardrails, hub and registry pathways
- `crates/hermes-mcp`: MCP transport/client/server support
- `crates/hermes-config`: config model and runtime loading
- `crates/hermes-telemetry`: tracing and metrics surfaces

## Licence

Distributed under the MIT License. See LICENSE.

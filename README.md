[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://github.com/phuryn/mini-harness/blob/main/LICENSE.md)
[![Tests](https://github.com/phuryn/mini-harness/actions/workflows/tests.yml/badge.svg)](https://github.com/phuryn/mini-harness/actions/workflows/tests.yml)

# mini

An agent harness built for teaching: a core of about 1,400 lines of Python and two dependencies, small enough to read in one sitting.

Other minimal harnesses exist, but none has goal mode, permissions, skills and MCP servers. I wanted a fully working one to explain how a harness is built, down to Anthropic's server-side compaction. That's why it's built around Claude's API. It also runs other models: those that speak Anthropic's message format, such as DeepSeek, and those behind OpenAI's Responses format, such as GPT and Grok.

It has a tool loop, five local tools plus web search, sessions you can resume, compaction, Agent Skills, MCP servers, subagents, a `/goal` mode with an independent reviewer, permission prompts with an optional AI judge, and memory kept in markdown files.

## What's different

- **Built to be read.** One small folder, with no framework and no plugin system. Every part exists because something specific broke without it.
- **The worker never grades itself.** In `/goal` mode, a claimed "done" counts only after the verify command passes and a reviewer with a fresh context checks the work.
- **Permissions with an AI judge.** Risky actions ask you, or go to a small decision model that answers in about 0.3 seconds for a fraction of a cent.
- **Never edits what it already sent.** The conversation is append-only, which keeps Claude's thinking valid and the cache warm across long sessions, resumes and compaction.
- **Uses existing formats.** Skills and MCP servers set up for Claude Code work as they are, and hosted OAuth servers like Linear connect through `mcp-remote`.

## How it compares

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/compare-dark.png">
  <img src="docs/img/compare-light.png" alt="Mini Harness (this repo) compared with mini-swe-agent, nanocode, Pi, Codex CLI and Claude Code on code size, dependencies, tools, sessions, compaction, Claude's server-side compaction, permissions, subagents, goal mode, MCP and skills. The same table is below as text.">
</picture>

As of November 2026. Pi is built to be extended; mini is built to be read.

<details>
<summary>The same table as text</summary>

| | **Mini Harness** | mini-swe-agent | nanocode | Pi | Codex CLI | Claude Code |
|---|---|---|---|---|---|---|
| Code | ~1,400 lines (Python, core) | ~4,000 lines (Python) | ~220 lines (one Python file) | ~115K lines (TypeScript; loop alone ~1,800) | ~1.4M lines (Rust) |  |
| Dependencies | 2 (anthropic, mcp) | 14 (litellm, pydantic, textual...) | 0 (standard library) | 22 (5 are its own packages) | 77 (52 are its own crates) |  |
| Tools | 5 + web search (+ subagent, ask user, goal done) | bash only | 6 | 4 (+6 optional) | many | many |
| Sessions | yes | no | no | yes, branching | yes, branching | yes, branching |
| Compaction | yes | no | no | yes | yes | yes |
| Claude's server compaction | yes | no | no | no, own summary, drops thinking | no, no Claude models | no, own summary, drops thinking |
| Permissions | yes, plus judge | yes, confirm mode; container optional | no | no, docs advise a container | yes | yes |
| Subagents | yes | no | no | no, by design | yes | yes |
| Goal mode | yes, verify command + reviewer | no | no | no | yes, the worker marks it done | yes, a judge model, no tools |
| MCP | yes | no | no | yes | yes | yes |
| Skills | yes | no | no | yes | yes | yes |

</details>

### On Terminal-Bench 2.1

[Terminal-Bench 2.1](https://www.tbench.ai/) gives an agent a job in a Docker container, such as building a Cython extension, setting up a git web server or booting an Alpine VM in QEMU, and checks the result with hidden tests. On all 89 tasks, run through Harbor with Claude Haiku 5.5 at high effort for every harness, three runs each, [mini 1.0.3](https://github.com/phuryn/mini-harness/tree/v1.0.3) passed 72.0 on average: third of nine harnesses, behind Kilo Code (74.0) and Claude Code (72.7), with the fewest agent minutes (571 a run) and for $3.28 a run.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/terminal-bench-2.1-dark.png">
  <img src="docs/img/terminal-bench-2.1-light.png" alt="Terminal-Bench 2.1, Claude Haiku 5.5 at high effort, mean tasks passed of 89 over three runs, with agent minutes and cost per run: Kilo Code 74.0 (624 min, $2.39), Claude Code 72.7 (633 min, $5.15), Mini Harness 72.0 (571 min, $3.28), Hermes Agent 71.0 (798 min, ~$1.69), Pi 70.3 (636 min, $4.75), mini-swe-agent 69.7 (674 min, $5.75), OpenCode 2 69.0 (610 min, $5.17), Terminus 2 67.7 (745 min, $11.61), OpenCode 60.0 (577 min, $1.88).">
</picture>

Most gaps are within run-to-run noise: each harness's score moved by 2 to 9 tasks between its own runs. Kilo Code, Claude Code, Hermes Agent and Pi ran together; Mini Harness and then the other four ran right after, with the same tasks, settings and machine size.

The same benchmark on DeepSeek V4.1 Flash 1017 at high effort, with all nine harnesses running side by side: [mini 1.0.4](https://github.com/phuryn/mini-harness/tree/v1.0.4) passed 75.0 on average, fourth of nine, behind Claude Code (77.7), mini-swe-agent (77.3) and OpenCode (75.7), for $2.25 a run.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/terminal-bench-2.1-deepseek-dark.png">
  <img src="docs/img/terminal-bench-2.1-deepseek-light.png" alt="Terminal-Bench 2.1, DeepSeek V4.1 Flash 1017 at high effort, mean tasks passed of 89 over three runs, with agent minutes and cost per run: Claude Code 77.7 (773 min, $2.84), mini-swe-agent 77.3 (724 min, $2.44), OpenCode 75.7 (709 min, $1.56), Mini Harness 75.0 (851 min, $2.25), OpenCode 2 73.3 (692 min, $1.87), Kilo Code 73.3 (694 min, $1.89), Pi 71.3 (670 min, $1.74), Hermes Agent 71.3 (1029 min, ~$2.42), Terminus 2 70.0 (874 min, $3.72).">
</picture>

Here too most gaps are noise: a harness's score moved by 1 to 9 tasks between its own runs. Cost is each harness's tokens at DeepSeek's off-peak price, thinking included.

Every run behind these charts, plus Terminal-Bench 2.0 (Claude and DeepSeek) and Bug Hunt Bench, is in [`benchmarks/`](benchmarks/).

## Install

mini is a Python program, installed with [uv](https://docs.astral.sh/uv/), which also fetches Python 3.12+ if you don't have it.

**macOS / Linux** (Terminal)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
# open a new terminal window, so uv is on PATH
uv tool install git+https://github.com/phuryn/mini-harness
```

**Windows** (PowerShell)

```powershell
winget install Git.Git                   # uv needs git to fetch mini; mini's bash tool runs Git Bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
# open a new PowerShell window, so git and uv are on PATH
uv tool install git+https://github.com/phuryn/mini-harness
```

Either way, the last command ends with `Installed 1 executable: mini`. Update later with `uv tool upgrade mini`; remove with `uv tool uninstall mini`.

**In a container that also runs tests** (a benchmark task, a CI job): if the machine has no Python 3.12 or newer, uv downloads one for mini, and later `uv run` calls on that machine pick it over the system Python the tests expect. Install mini with its own Python folder, which `uv run` doesn't search, and set the same variable for `uv tool upgrade`:

```bash
UV_PYTHON_INSTALL_DIR=/opt/mini-python uv tool install git+https://github.com/phuryn/mini-harness
```

## Keys

mini reads its keys from environment variables. Only the first is required.

| Variable | What it's for | Where to get it |
|---|---|---|
| `ANTHROPIC_API_KEY` | Claude models (required for the default setup) | [console.anthropic.com](https://console.anthropic.com/settings/keys) |
| `OPENROUTER_API_KEY` | The permission judge, Jev. With this key set, Jev approves risky actions it's sure about and asks you only when it isn't | [openrouter.ai/keys](https://openrouter.ai/keys) |
| `DEEPSEEK_API_KEY` | DeepSeek models (`--model deepseek-flash`) | [platform.deepseek.com](https://platform.deepseek.com/api_keys) |
| `OPENAI_API_KEY` | OpenAI's GPT models (`--model gpt-6.2-sol`) | [platform.openai.com](https://platform.openai.com/api-keys) |
| `XAI_API_KEY` | xAI's Grok models (`--model grok-4.7`) | [console.x.ai](https://console.x.ai) |

Set them once, so every new terminal has them:

```bash
# macOS (zsh); on Linux use ~/.bashrc
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.zshrc
echo 'export OPENROUTER_API_KEY="sk-or-..."' >> ~/.zshrc
source ~/.zshrc
```

```powershell
# Windows: saved for new windows, so open a new PowerShell afterwards
setx ANTHROPIC_API_KEY "sk-ant-..."
setx OPENROUTER_API_KEY "sk-or-..."
```

A model whose key is missing refuses to start and says which variable to set. Keys never go on the command line or in a config file.

## First run

**Interactive.** Start it in a project and talk to it. `/help` lists commands, `/exit` quits. The first line shows the model and who approves risky actions: `permissions judge` when the OpenRouter key is set, `permissions ask` otherwise.

```bash
cd ~/some/project
mini                                  # or start on another model: mini --model claude-sonnet-5-5
```

**Unattended.** `-p` runs one prompt, prints the answer and exits. Nobody is there to approve risky actions, so they're denied unless `--allow` covers them. It exits with code 1 when the run didn't finish (an error, an interrupt, the output limit) or, with `--goal`, when the goal isn't done, so a script can tell.

```bash
cd ~/some/project
mini -p "explain this repo in five bullets"
```

The flags work the same in both modes: `--model`, `--effort`, `--permissions` and `--allow` all apply to an interactive session too. `mini --models` lists the models your keys can use. Every flag is under [Using it](#using-it).

The `bash` tool runs bash: from `PATH` on macOS and Linux (falling back to `/bin/sh` without it), Git Bash on Windows. On Windows without Git for Windows it falls back to `cmd.exe`; `MINI_BASH` points it to another `bash.exe`. `MINI_NO_WEB=1` leaves web search out of the tools, for runs that must not look anything up. `MINI_NO_TASK=1` leaves out subagents (the `/goal` reviewer still runs).

To work on mini itself: `git clone https://github.com/phuryn/mini-harness && cd mini-harness && uv sync && uv run pytest -q`, then `uv run --project <clone> mini` from any folder.

## Using it

| Command | What it does |
|---|---|
| `/new [model]` | Start a fresh session, on another model if given |
| `/effort [level]` | Show or change the effort for the next requests |
| `/permissions [mode]` | `ask`, `judge` or `yes`: who approves risky calls |
| `/sessions`, `/resume [id]` | List this directory's sessions, newest first, with last update, prompts and the first prompt as a title (`*` marks the one you're in); resume the latest or one by id prefix |
| `/context` | How full the context is (the size the API reported for the last request) and what fills it: system prompt, mini's tools, MCP tools, web search, conversation |
| `/compact` | Replace the history with a summary now |
| `/dream` | Tidy `memory/`: merge duplicates, drop what's stale |
| `/goal <objective>` | Keep working until the objective is done; also `resume`, `clear`, `status` |
| `/exit` | Quit. Every message is already saved |

Ctrl-C stops the current turn and keeps the session valid.

| Flag | What it does |
|---|---|
| `-p "..."` | Run one prompt headless and print the answer (`--json` for one JSON line with status and cost) |
| `-c` / `-r <id>` | Continue the latest session, or resume one |
| `--model`, `--effort` | Model (default: `main` in `models.json`) and effort (default `high`); `--models` lists what your keys can use |
| `--allow "python3 -m pytest"` | Pre-approve bash commands starting with these words, or MCP tools starting with this prefix (repeatable). Headless mode denies everything else |
| `--permissions ask\|judge\|yes` | Who approves risky calls: you, the Jev judge, or nobody (`yes`: only in a sandbox). Default: `judge` when `OPENROUTER_API_KEY` is set, else `ask`; headless runs default to `ask` |
| `--goal "..." --verify "pytest -q"` | Headless goal mode; done only when the verify command passes and a fresh reviewer agrees |
| `--max-turns N`, `--budget 2.50` | Limits for goal mode |

**Project files it reads.** `AGENTS.md` (instructions), `memory/INDEX.md` (memory, which the model keeps up to date), skills in `skills/`, `.claude/skills/` or `.agents/skills/` (plus `~/.mini/skills/`), and MCP servers in `mcp.json` or `.mcp.json` (plus `~/.mini/mcp.json`). Skills and MCP use the same formats as Claude Code, so existing ones work as they are. Only each skill's name and description go into the prompt; the model reads the full `SKILL.md` when a task matches.

**MCP.** Servers run over stdio, as any command:

```json
{"mcpServers": {
  "github": {"command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"]},
  "linear": {"command": "npx", "args": ["-y", "mcp-remote", "https://mcp.linear.app/mcp"]}
}}
```

Hosted servers with OAuth go through `mcp-remote`, which runs the login in your browser once and keeps the token. Tested with Linear. Every MCP call asks first unless `--allow` covers it (e.g. `--allow mcp__linear__list_` for Linear's read-only list tools). Tool names are `mcp__server__tool`, cut to 64 characters, the most OpenAI accepts.

## Models and prices

Every model setting lives in one file, [`src/mini/models.json`](src/mini/models.json): which model is the default, which ones subagents use, and each model's prices, context window and compaction threshold. No model name is written in the code. To change or add something without touching the repo, put the same shape in `~/.mini/models.json`; its entries override or extend the shipped ones, field by field.

```json
{
  "main": "claude-opus-5-5",
  "subagent": "claude-sonnet-5-5",
  "subagent_cheap": "claude-haiku-5-5",
  "models": {
    "claude-*": {"window": 1000000, "compact_at": 150000, "search": 0.01, "fallbacks": true,
                 "efforts": ["low", "medium", "high", "xhigh", "max"],
                 "prices": {"input": 4, "output": 20, "cache_read": 0.20, "cache_write": 5}},
    "claude-sonnet-5-5": {"prices": {"input": 2, "output": 10, "cache_read": 0.20, "cache_write": 2.5}},
    "my-model": {"base_url": "https://example.com/anthropic", "key": "MY_API_KEY",
                 "window": 262144, "compact_at": 150000, "search": 0, "efforts": ["low", "high"],
                 "prices": {"input": 0.5, "output": 2, "cache_read": 0.05, "cache_write": 0.5}}
  }
}
```

| Field | Meaning |
|---|---|
| `main`, `subagent`, `subagent_cheap` | Default model; the model for subagents and the goal reviewer; the cheaper one the main model may pick for plain reading or search |
| `prices` | Dollars per million tokens: `input`, `output`, `cache_read` (repeated context, about a tenth of input) and `cache_write` (first time context is cached). mini multiplies each request's token counts by these and adds them up, for `--json` and the `--budget` limit. It isn't shown while you work |
| `prices_over_100k` | Optional higher rates for prompts over 100K tokens (Haiku 5.5 has them) |
| `peak_utc`, `off_peak` | Optional off-peak discount: the weekday UTC hours charged in full, and the share of the price outside them. DeepSeek: 01:00–04:00 and 06:00–10:00 UTC, half price the rest of the time and at weekends. Public holidays are priced as weekdays |
| `window` | Context window in tokens (shown by `/context`) |
| `max_output` | Most tokens one response may have, thinking included; mini asks for that much. Without it, 64,000 |
| `compact_at` | Input tokens at which the conversation is summarized; keep it well below `window`. `MINI_COMPACT_AT` overrides it |
| `search` | Dollars per web search the provider bills |
| `efforts` | Effort levels the model accepts |
| `fallbacks` | Claude only: if the model declines partway, the API continues on another model |
| `base_url`, `key` | Only for non-Claude models: the provider's endpoint, and the name of the environment variable that holds its key (never the key itself) |
| `api` | `"responses"` when the endpoint speaks OpenAI's Responses format; without it, Anthropic's Messages format |

**A new Claude model** needs one entry with its `prices`; everything else comes from `"claude-*"`. An unlisted Claude model still runs (`--model claude-<name>`) at the default prices. When names change, edit `main`, `subagent` and `subagent_cheap`.

**Any other model** must serve Anthropic's Messages format (DeepSeek, Kimi, GLM and others offer such an endpoint) or OpenAI's Responses format (OpenAI and xAI do), and needs every field, including `base_url` and `key`. It runs the same loop, tools and sessions, with three differences: no thinking-block binding, betas or fallbacks are sent; mini summarizes the conversation itself instead of the server; and subagents run on the same model. DeepSeek V4.1 Flash ships as `deepseek-flash`, GPT-6.2 Sol as `gpt-6.2-sol` and Grok 4.7 as `grok-4.7`. Their `compact_at` sits below the prompt size at which OpenAI (272K) and xAI (200K) switch to long-context rates, which mini doesn't price. Endpoints that speak only Chat Completions, Google's Gemini endpoint among them, aren't supported.

**The Responses format** goes through [`src/mini/responses.py`](src/mini/responses.py), which translates each request and reply and isn't counted in the core. The transcript stays in Anthropic's format, and each block also keeps the item the API returned. That item goes back unchanged on the next request, encrypted reasoning included, so nothing is stored at OpenAI or xAI (`store: false`) and the history stays append-only. Web search is the provider's own tool; mini counts the searches the provider reports billing (OpenAI doesn't charge for opening a page, xAI does). A refusal is shown as it streams, and the turn stops. GPT and Grok don't hold the model to the tool schemas, so `edit` refuses a `replace_all` that isn't true or false.

## How it works

- **The loop.** Send the conversation, stream the reply, run the tools the model asked for, send the results back, repeat until it stops asking. A reply that fails partway (overloaded, rate-limited, a server or network error) is tried again up to three times. The rest is bookkeeping around that loop.
- **Append-only transcript.** The system prompt and tool list are frozen at session start; nothing already sent is ever edited. Current Claude models bind thinking blocks to everything before them, so an edit would break the conversation. Later instructions are appended as system messages.
- **Sessions.** One JSONL file per conversation under `~/.mini/sessions/<project>/`. Resuming means reading it back; a crash mid-tool is repaired on resume, by appending.
- **Every tool call gets an answer**, including failures, denials and interrupts, so the transcript stays valid.
- **Tools.** `read` (text, or a PNG, JPEG, GIF or WebP image the model sees, up to 3000 px a side and 20 MB of images per conversation), `write`, `edit`, `bash` (with `background` for servers and long builds: detached, output in a log under `~/.mini/jobs/`; on macOS and Linux, a command still running at its timeout goes on the same way until it ends or mini exits; each result lists what earlier calls left running and says when one ends), `find`, plus `web_search` (direct searches only, without Anthropic's code sandbox), `task` (a subagent with a fresh context that returns only its answer), `ask_user` (a question, optionally with numbered options; left out of headless runs) and `goal_done`. Errors tell the model what to do next. If a reply hits the output limit, mini tells the model and lets it continue, twice in a row; a goal pauses after that.
- **Permissions.** Reads, searches and edits inside the project run freely. Reading outside the project, or any file that may hold secrets (`.env`, keys, `~/.ssh`, `~/.aws`, credentials files), needs approval, because whatever the model reads goes to the API and into the session file. In judge mode Jev can approve reads outside the project, but secrets and writes to files that run later always ask you. Searches never look inside those files, or inside a link that points outside the project, and `cat`/`head` lose their free pass on such paths. Read-only git (`status`, `diff`, `log`, `show`) runs without asking. Other bash commands, MCP calls, writes outside the project and writes to files that run later (`.git/`, `Makefile`, `package.json`...) ask first, or go to [Jev](https://www.productcompass.pm/p/jev-decision-model), a small decision model, in `judge` mode. Background job logs read freely. The system prompt tells the model who approves in this session, and a note tells it when `/permissions` changes that. This is a gate, not a sandbox.
- **`/goal`.** The model keeps working until it calls `goal_done`. The harness then runs `--verify`, and a reviewer subagent with an empty context checks the work. The worker never grades itself.
- **Cost.** Every request is priced from its token usage with the rates in `models.json` and summed. It isn't shown while you work: `--json` reports it, and `--budget` uses it to stop a long goal run.

## Left out on purpose

A full-screen UI, hooks, plugins, a sandbox, checkpoints (use git), forked or parallel subagents, providers that speak only Chat Completions, switching models mid-session, and editor integration.

## Tests

```bash
uv run pytest -q
```

224 offline tests (220 run on macOS and Linux) against a scripted fake client, scripted Responses streams and a real MCP stdio server. They check the invariants above: append-only requests, an answer for every tool call, resume, compaction, interrupts, goal mode, subagent isolation. `AGENTS.md` has the rules for changing the code.

# Memory Cell

**Reinvent Cognition.**  
*To give autonomous agents mind, alignment, and continuity.*

Your agents solve real problems every day — then start from zero the next session, in the next tool, or for the next teammate. **Memory Cell** is a local-first, governed memory engine and structural grounding layer that turns everyday execution trails into permanent, compounding team intelligence. Proven first in high-stakes software engineering, architected for all autonomous agent domains — packaged as a single Rust binary with embedded SQLite, `< 50ms` queries, and zero API keys required.

<p align="left">
  <a href="https://www.npmjs.com/package/@muxtsou/memory-cell"><img src="https://img.shields.io/npm/v/@muxtsou/memory-cell?color=blue&style=flat-square" alt="npm version" /></a>
  <a href="https://www.npmjs.com/package/@muxtsou/memory-cell"><img src="https://img.shields.io/npm/dm/@muxtsou/memory-cell?style=flat-square" alt="npm downloads" /></a>
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux%20%7C%20Windows-brightgreen?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Interface-CLI%20%2B%20MCP-orange?style=flat-square" alt="Interface: CLI + MCP" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square" alt="License" />
</p>

- **Mind — Governed memory that compounds instead of rotting**: Distills execution trails, pitfalls, workflows, and decisions into durable, Git-tracked Markdown in `.memory/`, automatically reinforcing, superseding, or flagging conflicts so every lesson makes the next task smarter.
- **Alignment — Grounded in real structure, shared across tools and teammates**: Anchors agent actions to physical documents and 22-language tree-sitter AST call graphs (`find_symbol`, `trace_callers`, `analyze_impact`), while uniting Claude Code, Cursor, Antigravity, Codex, and your whole team on one vendor-neutral MCP + Git source of truth.
- **Continuity — Unbroken momentum across time**: Records a chronological episodic timeline via lifecycle hooks so work carries forward seamlessly across days, `/compact` resets, and tool switches — resuming active goals with `/memorycell:takeover` and recalling past history with `/memorycell:recall`.

---

## How It Works

Memory Cell runs 100% locally as a single Rust binary — no Docker containers, external vector/graph databases, or cloud accounts.

<p align="center">
  <img src="docs/assets/how-it-works.gif" alt="How Memory Cell Works: Capture, Govern, Ground, and Deliver loop" width="100%" />
</p>

- **Local-First Storage**: Episodic timelines and 22-language AST call graphs live in `~/.memory_cell/global.sqlite3` + `.memorycell/symbols.idx`; distilled team knowledge lives as Git-tracked Markdown in `.memory/`.
- **Governed Consolidation**: `/memorycell:dream` reinforces, supersedes, or flags conflicting lessons instead of letting memory rot.
- **Zero-Overhead Delivery**: Hooks and MCP tools (`reason`, `find_symbol`, `trace_callers`, `analyze_impact`) return only minimal sufficient context in `< 50ms`.

---

## Quick Install

### macOS & Linux (One-Line Installer)
No Node.js or Rust toolchain required:

```bash
curl -fsSL https://raw.githubusercontent.com/muxtsou/memory-cell-distribution/main/install.sh | bash
```

### npm (macOS, Linux, Windows)
Install globally so IDE hooks can invoke `memory-cell` on your `PATH`, then initialize inside your repository root:

```bash
npm install -g @muxtsou/memory-cell
memory-cell init
```

`memory-cell init` runs zero-prompt by default (pass `--interactive` for the guided wizard). It downloads and warms the local embedding model (`multilingual-e5-small`) once on first run, syncs your project docs and AST index with live progress bars, configures detected IDEs, and auto-selects a working distillation backend without creating or modifying `.env`.

<details>
<summary><strong>See what setup looks like (<code>memory-cell init</code> &amp; <code>memory-cell doctor</code>)</strong></summary>

```text
$ memory-cell init
✅ Embedding model ready (384d, 3820ms)
Syncing docs  [████████████████████] 4/4 (100%) README.md
Indexing code [████████████████████] 28/28 (100%) main.rs
✅ Initialized my-app (antigravity, cursor, claude · cli/claude (no API key) · 4 docs, 312 AST nodes)
Next: Reload your IDE window to connect MCP

$ memory-cell doctor
memory-cell doctor  ~/code/my-app

✅ Binary        ~/.local/bin/memory-cell
✅ Workspace     antigravity, cursor, claude
✅ Database      ~/.memory_cell/global.sqlite3
✅ Model cache   warm (multilingual-e5-small)
✅ Index         synced (312 AST nodes, 540 synapses)
✅ Distillation  cli/claude (~/.local/bin/claude, no API key required)

✅ Healthy (0 issues).
```

</details>

---

## Who It's Built For

Memory Cell is designed for **AI-native companies** where autonomous agents are no longer an occasional autocomplete, but part of daily execution:

| Target Audience | Real-World Scenario | What Memory Cell Solves |
| :--- | :--- | :--- |
| **AI-Native Engineering Teams (5–25+ engineers)** | Teammates ship daily across Cursor, Claude Code, Antigravity, and Codex — lessons stay trapped in personal chats, agents silently break each other's callers, and the same bugs keep returning in PRs. | Unites every tool and teammate on one Git-tracked `.memory/` source of truth and 22-language AST call graphs (`analyze_impact`, `trace_callers`) so one fix protects the whole team. |
| **Autonomous Agent & AI Product Builders** | Your multi-agent workflows either forget between runs, drown in stale or conflicting RAG chunks, or force you to maintain a heavy Neo4j/vector stack just to keep context coherent. | Drops in a single local Rust/SQLite MCP engine with governed memory (reinforce, supersede, flag conflicts) that delivers minimal sufficient context in `< 50ms`. |
| **Multi-Tool Power Users** | You jump between IDEs and terminal agents across multi-day tasks — every `/compact`, overnight break, or tool switch forces you to re-explain where you left off. | Continuously records a chronological timeline via hooks so `/memorycell:takeover` resumes active goals and `/memorycell:recall` surfaces past trails — with zero API keys. |

---

## What Changes in Daily Work

| Everyday Friction | Without Memory Cell | With Memory Cell |
| :--- | :--- | :--- |
| **Repeated bug / pitfall** | You correct the same mistake in the next chat — and teammates hit it again in another IDE. | Distilled into `.memory/anti_patterns/` and surfaced automatically before related edits across the team. |
| **Cross-file refactoring** | Agent greps loosely, misses downstream callers, and silently breaks another module. | `find_symbol`, `trace_callers`, and `analyze_impact` map exact AST definitions and call sites before editing. |
| **Resuming after `/compact` or days away** | Context resets; you re-brief the agent or dig through old chats to remember what happened. | Hooks preserve a chronological timeline — `/memorycell:takeover` resumes active goals and `/memorycell:recall` queries past history. |
| **Outdated or conflicting rules** | Static rule files accumulate contradictions; the agent silently guesses which one to follow. | `/memorycell:dream` reinforces verified patterns, supersedes stale ones, and flags conflicts as governance tickets. |
| **Looking up docs & code** | Agent dumps entire files into context just to find one rule or function, burning tokens and latency. | `reason` and `search` deliver minimal sufficient context (grounded rules, doc sections, and exact symbols) in `< 50ms`. |

---

## Why Not Just `.cursorrules`, Bigger Context, or Vector RAG?

| Approach | Where It Falls Short | How Memory Cell Handles It |
| :--- | :--- | :--- |
| **Bigger context windows** | Dumping raw files dilutes attention, slows every turn, and still resets when a session ends. | Retrieves only the relevant AST symbols, call sites, and `.memory/` entries needed for the current question. |
| **Vector RAG alone** | Code is a syntax tree, not prose. Embedding similarity misses exact callers and goes stale after edits. | Combines local embeddings for docs/memories with exact tree-sitter AST symbol and call-graph lookups. |
| **Static `.cursorrules` / `CLAUDE.md`** | Hand-written rule files go stale quickly and cannot track session history, call graphs, or cross-IDE handover. | Auto-captures session trails via hooks, consolidates them into structured `.memory/` Markdown via `/memorycell:dream`, and syncs incrementally on file changes. |

---

## Supported IDEs & Agents

`memory-cell init` automatically detects installed tools and wires up MCP servers, lifecycle hooks, rules, and skills without overwriting your existing settings:

| Platform | What `init` Configures |
| :--- | :--- |
| **Claude Code** | MCP server (`.mcp.json`), hooks (`.claude/settings.json`), rules, slash commands |
| **Google Antigravity** | MCP server (`.agents/mcp_config.json`), hooks, rules, skills |
| **Cursor** | MCP server (`.cursor/mcp.json`), hooks, always-applied rules (`.cursor/rules/memory-cell.mdc`) |
| **GitHub Copilot (VS Code)** | MCP server (`.vscode/mcp.json`), hooks (`.github/hooks/memory-cell.json`), instructions |
| **OpenAI Codex** | MCP server (`.codex/config.toml`), hooks (approve once via `/hooks`, or Settings > Hooks) |
| **Devin** | MCP server (`.devin/mcp_config.json`), hooks (`.devin/hooks.v1.json`), rules |
| **OpenCode** | MCP server (`opencode.json`), plugin (`.opencode/plugins/memory-cell.js`; restart OpenCode to load), instructions |
| **Hermes Agent** | Global MCP server & hooks (`~/.hermes/config.yaml`; run `hermes` once or pass `--accept-hooks`; Hermes One is not supported) |
| **Windsurf** | MCP server (`.codeium/windsurf/mcp_config.json`) |

---

## Slash Commands & Distillation

### Slash Commands
Provisioned automatically by `memory-cell init`, namespaced so they do not collide with other skill packs. Claude Code lists them as `/memorycell:<name>`; Antigravity and other agents that read `.agents/skills/` see them as `memorycell-<name>`.

| Command | Purpose |
| :--- | :--- |
| `/memorycell:takeover` | Resume active goals, recent steps, and blockers after `/compact` or when switching IDEs. |
| `/memorycell:dream` | Consolidate recent session logs into structured `.memory/` entries and flag contradictions. |
| `/memorycell:memorize` | Explicitly save a workflow, anti-pattern, decision, preference, concept, or heuristic to `.memory/`. |
| `/memorycell:impact <symbol>` | Trace callers and estimate blast radius before refactoring a symbol. |
| `/memorycell:recall <query>` | Search chronological episodic session history and past debugging trails. |
| `/memorycell:stats` | Inspect indexed symbols, managed memories, and cache health. |

### Zero-API-Key Distillation
Memory Cell distills session trails into structured memories without requiring a separate paid API key. `memory-cell init` auto-selects the best available backend on your machine, and you can switch anytime:

```bash
# Reuse your logged-in local CLI agent (no API key required)
memory-cell config distill cli/claude   # Claude Pro / Max via Claude Code CLI
memory-cell config distill cli          # Auto-detect claude, codex, gemini, or agy

# Fully local LLM or offline rule-based fallback
memory-cell config distill ollama       # Local Ollama (auto-detects installed models)
memory-cell config distill heuristic    # 100% offline, zero-LLM fast track

# Optional cloud APIs (uses existing environment variable)
memory-cell config distill anthropic    # ANTHROPIC_API_KEY
memory-cell config distill openai       # OPENAI_API_KEY
memory-cell config distill gemini       # GEMINI_API_KEY
memory-cell config distill groq         # GROQ_API_KEY
```

Need per-project `.env` or CI overrides? See [Environment Variables](#reference-details) below.

---

## CLI Quick Reference

| Command | Description |
| :--- | :--- |
| `memory-cell init` | Zero-prompt setup: download/warm embedding model once (`--skip-warmup`), sync docs & AST index (`--skip-sync`), configure IDEs, and select distillation (`--interactive` for wizard, `-v` for verbose output). |
| `memory-cell doctor` | Verify `PATH` binary, workspace & IDE MCP configs, SQLite health, model cache, index state, and distillation backend. |
| `memory-cell sync` | Incrementally sync changed docs and AST files with live progress bars. When your distillation model costs tokens, it first shows how many files and model calls the extraction needs and asks `Extract now? [Y/n]`; with no terminal to ask, it stores text only. `--yes` (`-y`) extracts without asking. Ctrl+C stops and keeps what is done, and the next `sync` continues. `--text-only` skips LLM extraction; `--force` re-reads all files. |
| `memory-cell search <query>` | Unified search across AST symbols, project docs, and long-term memories. |
| `memory-cell takeover` | Print a handover briefing for the current workspace from recent session trails. |
| `memory-cell dream` | Run memory consolidation and hygiene checks from the terminal (`--dry-run` to preview). |
| `memory-cell stats` | View indexed symbols, engram counts, and workspace health metrics. |
| `memory-cell dashboard` | Open a local web dashboard on `127.0.0.1` (`--port`, default `3777`, falls back to a free port if busy; `--no-open` skips the browser; `--all` shows all projects; `--days` sets the reporting window, default `30`, `0` for all time; `--rate` sets USD per 1M input tokens, default `3`; `--static [path]` exports an offline HTML snapshot, default `.memorycell/dashboard.html`). |
| `memory-cell audit` | Offline, read-only scan of local Claude Code, Codex, Antigravity, and OpenCode logs for repeated mistakes, risky writes, and retry cost (`--output json`, `--since 30d`). |
| `memory-cell config distill <engine>` | Switch the distillation backend (`cli/claude`, `cli`, `ollama`, `heuristic`, `openai`, `anthropic`, `gemini`, `groq`). |
| `memory-cell uninstall` | Remove installed binary, workspace `.memorycell/` cache, IDE configs, and rules (`--all` also removes `~/.memory_cell` and `.memory/`). |

---

## Reference Details

<details>
<summary><strong>MCP Tools Reference</strong></summary>

### Retrieval & Memory
- `reason(query, workspace_path)` — Grounded retrieval across `.memory/` rules, project docs, and AST architecture context.
- `search(query)` — Unified lookup across code symbols and long-term memory.
- `ingest(file_path)` — Ingest Markdown, source files, or PDFs into workspace memory.
- `forget(id)` — Remove an obsolete memory and its linked `.memory/` file.

### Code Intelligence (22 Languages)
- `find_symbol(name)` — Pinpoint function, struct, class, interface, or trait definitions and exact line numbers.
- `trace_callers(symbol, direction)` — Trace callers or callees across files without manual grep.
- `find_references(identifier)` — Locate declarations, reads, and writes for variables and fields.
- `analyze_impact(symbol)` — Evaluate refactoring blast radius and affected call sites before editing.

### Session Handover, Consolidation & Governance
- `takeover()` — Reconstruct active working memory and next steps across sessions or IDEs.
- `recall(query)` — Query chronological episodic history and past debugging trails.
- `dream(dry_run)` — Consolidate episodic events into structured memories and detect contradictions.
- `list_governance_tickets()` / `resolve_governance_ticket(ticket_id, action)` — Inspect and resolve flagged knowledge conflicts.
- `stats()` — Return managed memory counts and workspace index statistics.

</details>

<details>
<summary><strong>Supported Languages (22 Languages) & Binary Platforms</strong></summary>

### Programming Languages
| Language | File Extensions | Primary AST Capabilities |
| :--- | :--- | :--- |
| **Rust** | `.rs` | Functions, structs, enums, traits, `impl` blocks, call hierarchies |
| **TypeScript** | `.ts`, `.tsx`, `.ets` | Functions, classes, interfaces, type aliases, methods, call sites |
| **JavaScript** | `.js`, `.jsx`, `.mjs`, `.cjs` | Functions, classes, methods, object calls, property access |
| **Python** | `.py`, `.pyw` | Functions, classes, methods, module-level invocations |
| **Go** | `.go` | Functions, methods, structs, interfaces, package calls |
| **C** | `.c`, `.h` | Function definitions, struct specifiers, type definitions, calls |
| **C++** | `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hh`, `.hxx`, `.cu`, `.metal` | Classes, structs, methods, alias declarations, function calls |
| **Java** | `.java` | Classes, interfaces, methods, constructors, invocations |
| **C#** | `.cs` | Classes, interfaces, structs, methods, invocations |
| **PHP** | `.php` | Functions, classes, interfaces, traits, methods, function calls |
| **Ruby** | `.rb` | Methods, singleton methods, classes, modules, call sites |
| **Swift** | `.swift` | Functions, classes, structs, protocols, typealiases, calls |
| **Kotlin** | `.kt`, `.kts` | Functions, classes, object declarations, calls |
| **Dart** | `.dart` | Classes, enums, extensions, functions, type aliases, calls |
| **Scala** | `.scala`, `.sc` | Functions, classes, objects, traits, type definitions, calls |
| **Lua** | `.lua`, `.luau` | Function declarations, function calls |
| **Solidity** | `.sol` | Contracts, interfaces, structs, functions, modifiers, events |
| **HCL / Terraform** | `.tf`, `.hcl` | Blocks, resource declarations, module references |
| **Svelte** | `.svelte` | Component script logic, functions, declarations |
| **Nix** | `.nix` | Attribute bindings, let expressions, variable expressions |
| **R** | `.r`, `.R` | Function definitions, variable assignments, calls |
| **Erlang** | `.erl`, `.hrl` | Function clauses, exported functions, atoms, calls |

### Pre-Compiled Platforms
- **macOS**: Apple Silicon (`darwin-arm64`) & Intel (`darwin-x64`)
- **Linux**: x86_64 (`linux-x64`) & ARM64 (`linux-arm64`)
- **Windows**: x86_64 (`win32-x64`)

</details>

<details>
<summary><strong>Environment Variables (.env &amp; Shell Overrides)</strong></summary>

Shell environment variables and a project `.env` file override the global defaults stored in `~/.memory_cell/config.json`.

```bash
# Example: pin Claude Code CLI for a single project (no API key required)
DISTILL_PROVIDER=cli
DISTILL_MODEL=claude
```

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `DISTILL_PROVIDER` | auto (`~/.memory_cell/config.json`) | Override distillation backend (`cli`, `ollama`, `heuristic`, `openai`, `anthropic`, `gemini`, `groq`, `mcp`) |
| `DISTILL_MODEL` | provider default | Pin CLI agent (`claude`, `codex`, `gemini`, `agy`) or model name |
| `DISTILL_ENDPOINT` | provider default | Custom endpoint (e.g. Ollama `http://localhost:11434` or OpenAI-compatible base URL) |
| `MEMORY_CELL_DB` | `~/.memory_cell/global.sqlite3` | Custom SQLite database path |
| `MEMORY_CELL_PROVIDER` / `MEMORY_CELL_MODEL` | `local` / `multilingual-e5-small` | Override embedding provider (`local`, `openai`) and model |
| `MEMORY_CELL_USER` / `MEMORY_CELL_WORKSPACE` | auto-detected | Pin user scope or workspace root |
| `MEMORY_CELL_HOOK_CONTEXT` | `on` | Set to `off` to disable per-message hook context injection while still recording episodes |
| `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` / `GROQ_API_KEY` | unset | Only required when using a cloud API distillation or embedding provider |

</details>

---

## Team Adoption & Git-Native Sharing

Every rule, workflow, anti-pattern, and architectural decision in `.memory/` is plain Markdown. Commit `.memory/` to your repository so new hires and teammates automatically inherit the same agent guardrails on `git pull` and `memory-cell init` — regardless of which IDE or agent they use. For AI-native teams exploring multi-repo topology or real-time team sync, open a discussion or issue on GitHub.

---

## License

Apache-2.0 © Memory Cell Team & Mux Tsou

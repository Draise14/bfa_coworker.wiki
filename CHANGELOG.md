# Wiki Documentation Changelog

All notable changes to the bfa_coworker wiki documentation will be recorded here.

## [1.1.40] — 2026-10-21

### Added
- **External Agent** page — set up Claude Code, OpenCode, Codex, Gemini or Copilot as the agent behind Coworker's chat: agents, setup, approvals, Mode / Model / Effort, resume, troubleshooting.
- **Explain & Translate** page — the right-click *Explain This*, *Explain This Editor* and *Translate…* entries.
- **Permissions & Safety** page — Strict / Permissive / Auto, approval cards, risky steps, Revert, Auto mode limits, the session token, per-window sessions.
- Screenshots for 1.1.40 in `images/v1.1.40/` (the *Coworker Cafe Sequence* scene): the Coworker editor, the sidebar chat in the 3D View and node editor, an approval card, Translate, the right-click menu, Preferences and the mode switcher.
- Glossary: Coworker editor, sidebar chat, External Agent, ACP, engine, Plan mode, Auto mode, permissions, approval card, Revert turn, Queue, History, session token, Explain This, Translate, Use Editor Context Only, tools on demand, scene digest.

### Changed
- **Chat Interface** rewritten for the Coworker editor and the Coworker tab in every editor's sidebar.
- **Home**, **Quick Start**, **Installation** (Coworker Installer, updates through Get Extensions), **Configuration** (the four-mode switcher and today's Preferences layout), **External Harness** (activity view, images, session token), **Troubleshooting** and **Architecture** (the engine layer, ACP) brought up to 1.1.40.
- Links point to `github.com/Draise14/bfa_coworker`.

## [Unreleased] — 2026-10-01

### Added
- **Session Memory & Checkpoints** page (`User-Documentation/Session-Memory.md`) — context window usage, automatic compaction, the memory block, **Compact Now**, checkpoints (reasons + non-destructive **Restore**), the archive, and **New Thread** reset.
- Glossary terms: **Checkpoint**, **Compaction**, **Memory Block**, **Scene Lock (Co-work)**, **Session Memory**, **Workshop**.
- New preference coverage in the auto-generated Preferences Reference: `local_ctx_preset`, `local_kv_cache_quant`, `reasoning_effort`, `thinking_budget_tokens`, `lock_scene_while_working`, `reset_scene_on_failure`.

### Changed
- **Chat Interface** page rewritten for the new panel layout — the sidebar is now **Coworker / Session / Queue / Status & Diagnostics**; documented the turn-based history (turn header, `You:`, collapsible **Workshop**, `* Coworker:` reply), the live readout, the status line phases, and the **Co-work Scene Lock**.
- **Configuration** page: added the Context Window Preset, KV-cache quantization, and the scene-safety toggles.
- **Addon Structure** page: added `llm_transport.py`, `session_memory.py`, `co_work_guard.py`, `autofix.py`, `asset_selftests.py`, `blender_templates.py`.
- **Architecture** page: added session memory and the co-work scene lock to the key design decisions.
- **Home** page: added the Session Memory feature highlight and linked the new page.

## [Unreleased] — 2026-08-14

### Added
- Initial wiki documentation system (`_misc/generate_wiki.py`)
- 22+ wiki pages across 5 sections:
  - **Introduction** — Home page with architecture overview
  - **Quick Start** — 3-step install → configure → chat flow
  - **User Documentation** — 7 pages (Installation, Configuration, Chat Interface, Local LLM, Remote API, Generative AI, Troubleshooting)
  - **Developer Documentation** — 8 pages (Architecture, Addon Structure, MCP Server, MCP Tools, Plugin System, Skills System, Building & Testing, Contributing)
  - **API / Glossary** — 4 pages (Operators Reference, Preferences Reference, MCP Tools Reference, Glossary)
- `_Sidebar.md` with full navigation tree
- `_Footer.md` with license and repo links
- Screenshot placeholders throughout with clear capture instructions
- `make wiki` target in Makefile
- Auto-generated operator table (29 operators from AST parsing)
- Auto-generated preferences table (50+ properties grouped by tab)
- Auto-generated MCP tools table (24 tools from AST parsing)
- Mermaid architecture diagram on Home page
- `<!-- GENERATED -->` markers on all auto-generated pages
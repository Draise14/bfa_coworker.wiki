# Wiki Documentation Changelog

All notable changes to the bfa_coworker wiki documentation will be recorded here.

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
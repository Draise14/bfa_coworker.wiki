# Wiki Documentation Plan

**Date**: 2026-08-14
**Status**: In Progress

---

## Overview

Create a Python script (`_misc/generate_wiki.py`) that scans the bfa_coworker addon source code, extracts structured information, and generates a complete set of GitHub Wiki markdown pages with screenshot placeholders.

## Goals

1. **Easy** — Single command: `python _misc/generate_wiki.py` or `make wiki`
2. **Thorough** — Covers all operators, preferences, MCP tools, architecture, and workflows
3. **Quick to digest** — Clear hierarchy, tables, diagrams, consistent formatting
4. **Useful** — Screenshot placeholders tell exactly what to capture and where
5. **Well-hierarchied** — 5 top-level sections with nested pages, sidebar navigation
6. **Easy to navigate** — `_Sidebar.md` with full TOC, cross-links between pages

## Wiki Structure

```
Home.md                          — Landing page, feature grid, architecture diagram
_Sidebar.md                      — Full navigation tree
_Footer.md                       — License, repo link
Quick-Start.md                   — 3-step flow: Install → Configure → Chat

User-Documentation/
├── Installation.md              — Download, install, enable, first launch
├── Configuration.md             — All 4 preference tabs explained
├── Chat-Interface.md            — Panel layout, modes, @mentions, rules
├── Local-LLM-Setup.md           — Presets, download, llama-server, scanning
├── Remote-API-Setup.md          — OpenRouter, BYOK, profiles, model browser
├── Generative-AI.md             — Backends, Poly Haven, plugin types
└── Troubleshooting.md           — Ports, downloads, errors, logs

Developer-Documentation/
├── Architecture.md              — 3-component diagram, data flow, TCP protocol
├── Addon-Structure.md           — File tree, module responsibilities, registration
├── MCP-Server.md                — FastMCP, transports, tool discovery, prompts
├── MCP-Tools.md                 — All 24 tools with descriptions and use cases
├── Plugin-System.md             — GenPlugin base, types, auto-discovery
├── Skills-System.md             — Version-aware .md loading, custom skills
├── Building-and-Testing.md      — build_addon.py, Makefile, test suites
└── Contributing.md              — Code style, PR process, upstream sync

API-Glossary/
├── Operators-Reference.md       — Auto-generated table of 29 operators
├── Preferences-Reference.md     — Auto-generated table of 50+ properties
├── MCP-Tools-Reference.md       — Auto-generated table of 24 MCP tools
└── Glossary.md                  — MCP, Bridge, LLM, GGUF, llama-server, etc.
```

## Implementation Phases

### Phase 1: Foundation Files ✅
- [x] Session memory (`/memories/session/wiki-docs-plan.md`)
- [x] Repo memory (`/memories/repo/conventions.md`)
- [x] Wiki CHANGELOG.md
- [x] This plan document

### Phase 2: Generator Script
- [ ] Create `_misc/generate_wiki.py` with:
  - AST-based operator scanner (bl_idname, bl_label, bl_description, module)
  - AST-based MCP tool scanner (name, docstring first paragraph)
  - Property scanner for preferences (name, type, description, tab)
  - Module indexer (file tree with docstrings)
  - Manifest parser (version, blender_min, permissions)
  - Markdown generators for all 22+ pages
  - Screenshot placeholder injection

### Phase 3: Generate Pages
- [ ] Run generator → produce all .md files
- [ ] Verify internal links resolve
- [ ] Verify sidebar matches actual files

### Phase 4: Integration
- [ ] Add `make wiki` target to Makefile
- [ ] Test end-to-end: `make wiki` → all files created

### Phase 5: Verification
- [ ] Push wiki to GitHub
- [ ] Verify rendering (sidebar, Mermaid, tables)
- [ ] Spot-check auto-generated tables vs source

## Screenshot Placeholder Format

```
> 📸 **SCREENSHOT NEEDED:** [What to capture]
> 
> - **Where:** [Location in Blender]
> - **State:** [What Blender should look like]
> - **Callouts:** [What to annotate]
```

## Decisions

| Decision | Rationale |
|---|---|
| AST parsing (not regex) | Reliable extraction of class names, docstrings, decorators |
| GitHub Wiki (not Pages) | Already set up, no build step, native markdown |
| Screenshots manual (not scripted) | Setting up UI state is complex; clear instructions more practical |
| Script in `_misc/` | Follows existing `readme_update_from_tools.py` pattern |
| One script, not many | Simpler maintenance; single source of truth |
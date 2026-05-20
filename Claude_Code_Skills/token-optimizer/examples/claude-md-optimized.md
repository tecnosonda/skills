# Optimized CLAUDE.md Example

This is an example of a CLAUDE.md file optimized for token efficiency. Key principles:

1. **Consolidate Related Rules** – Group rules by domain to reduce overhead
2. **Use Concise Language** – Avoid repetition and verbose explanations
3. **Reference External Files** – Keep large content (like token optimizer details) in separate files loaded conditionally
4. **Lazy Load Skills** – Only import skills used in the current context
5. **Deferred Tool Activation** – Mark expensive tools as "defer until needed"

## Core Instructions

### File Governance (Critical)
- Folder structure: `01-Analyses/`, `02-Planilhas/`, `03-Relatorios/`, `04-Apresentacoes/`, `05-Dados/`, `06-Entregas/`
- Versioning: Increment `_v01`, `_v02` at end of filenames
- Pattern: `[Subject]_[Type]_[Detail]_v01.ext`
- Never leave files in scratchpad — save to Cloud project folder
- Always confirm with user: folder path, version, and computer:// link

### UI/UX Standards
- **HTML/JSX**: Always include dark/light mode toggle (default light)
- **PDF**: Always light mode (white background, dark text)
- **PowerPoint**: Always light mode
- Touch targets >= 44pt, contrast >= 4.5:1, prefers-reduced-motion respected

### Code Quality
- Use Design Token Architecture: Primitive → Semantic → Component
- Prefer tokens over hardcoded hex values: `var(--button-bg)`
- Follow BM25 search engine recommendations from UI/UX Pro Max
- Test dark mode independently
- No emojis as icons (use SVG/vector icons)

## Skills (Conditional Loading)

```
@skills
  - ui-ux-pro-max              # Always available
  - file-governance            # Auto-load on file output
  - design-system              # Load for UI projects
  - process-optimization       # Load for workflow tasks
```

## Tools and MCPs

```
@tools
  - browser (preload)          # Always available
  - code-analysis              # Deferred: load on code review request
  - database-tools             # Deferred: load only for SQL queries
```

## Optimization Rules

- Default to Haiku for subagents and verification tasks
- Use Opus only for synthesis/complex analysis (estimate ~3x cost)
- Batch similar requests to reduce context refresh overhead
- Call /compact at 50-70% fill, not 90%+ (preserves quality)
- Archive large tool results (>4KB) for post-compaction retrieval

## Context Management

- Review MEMORY.md annually and consolidate stale entries
- Remove duplicate information across CLAUDE.md and MEMORY.md
- Keep tool definitions <2KB each
- Limit skills to active projects only
- Archive unused MCPs in separate config file

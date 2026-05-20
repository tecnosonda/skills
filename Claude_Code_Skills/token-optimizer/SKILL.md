# Token Optimizer

**Token Optimizer** is a comprehensive Claude Code skill that audits and optimizes token usage across AI sessions. It identifies "ghost tokens" (invisible overhead consumed by system prompts, tool definitions, MCP servers, skills, and configurations) and implements targeted fixes to recover 5-15% of context window capacity.

## Core Problem

Every Claude Code message resends invisible overhead that consumes context window space and counts toward usage limits—despite being cached. As sessions grow, model accuracy degrades measurably. Token Optimizer addresses this through systematic auditing, smart compaction checkpointing, and configuration optimization.

## Key Features

### Quality Monitoring
- 7-signal quality score tracking context fill, stale reads, bloated results, compaction depth, duplicates, decision density, and agent efficiency
- Per-turn token breakdowns with cost estimates across multiple pricing tiers
- Session duration warnings and live agent tracking

### Setup Audit
- Six parallel agents analyze CLAUDE.md, MEMORY.md, skills inventory, MCP servers, commands, and configurations
- Identifies waste, overlap, and optimization opportunities
- Prioritized findings with impact estimates

### Smart Compaction
- Checkpoints session state before auto-compaction fires
- Preserves critical decisions and working context that would otherwise be lost (60-70% per compaction event)
- Allows context recovery post-compaction without re-running tools

### Analytics Dashboard
- Interactive HTML dashboard with per-turn token distribution
- Cost analysis across different pricing models
- Category browsing and trend analysis
- Color-coded visualizations for quick assessment

### Tool Archiving
- Automatically archives large tool results (>4KB) to disk
- Allows retrieval after compaction without re-execution
- Reduces ghost token overhead from repeated tool calls

## Five-Phase Workflow

### Phase 0: Initialize
- Resolve measure.py path (works for skill and plugin installs)
- Detect context window size (checks for 1M token API access)
- Run pre-check for minimal setups
- Create backups of CLAUDE.md, settings.json, commands, and MEMORY.md
- Set up coordination folders
- Optional hooks installation (SessionEnd tracking, daemon, Smart Compaction)

### Phase 1: Quick Audit
Dispatches six parallel agents analyzing:
- CLAUDE.md structure and overhead
- MEMORY.md sizing and overlap
- Skills count and frontmatter costs
- MCP servers (deferred tools, broken servers)
- Commands menu overhead
- Settings, hooks, rules, and @imports

### Phase 2: Analysis
A synthesis agent (Opus preferred) reads all audit outputs and produces a prioritized optimization plan with impact estimates for each recommendation.

### Phase 3: Present Findings
Generates an interactive HTML dashboard showing:
- Per-message overhead breakdown
- Quick wins (low-effort, high-impact optimizations)
- Model routing patterns
- Full optimization potential
- Color-coded donut charts and category browsing

### Phase 4: Implementation
Available optimization actions:
- **CLAUDE.md Consolidation** – Remove duplicate rules, consolidate imports
- **MEMORY.md Cleanup** – Trim stale entries, deduplicate information
- **Skills Archiving** – Move infrequently-used skills to separate files
- **File Exclusion Rules** – Prevent reloading of large configuration files
- **MCP Optimization** – Remove broken servers, configure deferred tools
- **Hook Setup** – Install SessionEnd tracking and Smart Compaction
- **Cache Restructuring** – Organize context for better cache hits
- **Smart Compaction (4M)** – Capture and restore session state around compaction events
- **Context Quality Check (4N)** – Score sessions 0-100 based on content metrics

### Phase 5: Verification
- Re-measure setup after optimizations
- Calculate actual token savings
- Recommend behavioral optimizations:
  - Default to Haiku for subagents
  - Use /compact at 50-70% fill
  - Batch requests to reduce overhead
  - Review trends and patterns

## Key Commands

```bash
measure.py report              # Current overhead estimate
measure.py snapshot [label]    # Create before/after baseline
measure.py compare             # Calculate token savings
measure.py dashboard           # Generate interactive findings UI
measure.py quality current     # Session content quality scoring
measure.py setup-smart-compact # Install compaction hooks
measure.py trends              # Analyze skill usage over time
measure.py health              # Check running sessions and process health
```

## Model Selection Strategy

- **Auditors** (CLAUDE.md, MEMORY.md, Skills, MCP, Settings): **Sonnet** (fallback Haiku)
- **Commands Auditor**: **Haiku**
- **Synthesis Agent**: **Opus** (fallback Sonnet)
- **Verification**: **Haiku**

This strategy balances quality (complex audits need Sonnet/Opus) with cost efficiency (verification uses Haiku).

## Smart Compaction Details

Smart Compaction protects working context by:
1. Detecting when compaction is about to fire (context fill >90%)
2. Capturing current session state (decisions, in-progress work, tool outputs)
3. Allowing compaction to occur (60-70% context loss)
4. Restoring captured state post-compaction (without re-running tools)
5. Preserving decision continuity across compaction boundary

## Context Quality Scoring

Sessions are scored 0-100 based on:
- **Stale Reads** – Reading old information repeatedly
- **Bloated Results** – Tool results containing unnecessary data
- **Duplicates** – Repeated information across turns
- **Compaction Depth** – Sessions with multiple recent compactions
- **Decision Density** – Useful decisions vs. filler conversation
- **Agent Efficiency** – Subagent context-to-value ratio

## Error Handling

- Gracefully handles agent timeouts and missing files
- Falls back to lower-cost models if preferred tier unavailable
- Handles corrupt snapshots and corrupted backups
- Always creates backups before modifications
- Provides manual estimation fallback if measurement tools fail

## Backup & Recovery

- Backups stored in `~/.claude/_backups/token-optimizer-[TIMESTAMP]/`
- Multiple backups retained for safety
- Simple cp commands for restoration
- Timestamps for version tracking

## Files and Structure

### Scripts (`scripts/`)
- `measure.py` – Core measurement and dashboard generation
- `archive_result.py` – Archives large tool results to disk
- `read_cache.py` – Reads Claude Code cache files
- `structure_map.py` – Maps session structure for analysis
- `structure_replay.py` – Replays structure after compaction
- `statusline.js` – Status line functionality

### Assets (`assets/`)
- `dashboard.html` – Main analytics dashboard
- `fleet-demo.html` – Multi-session fleet monitoring demo
- Visual assets (SVGs, PNGs) for documentation and UI

### Examples (`examples/`)
- `claude-md-optimized.md` – Optimized CLAUDE.md example
- `hooks-starter.json` – Template hooks configuration
- `permissions-deny-template.json` – Permission denial template

### References (`references/`)
- `agent-prompts.md` – Agent instruction templates
- `implementation-playbook.md` – Step-by-step deployment guide
- `optimization-checklist.md` – Verification checklist
- `token-flow-architecture.md` – Technical architecture documentation

## Installation

### Via Claude Code Marketplace
```bash
/plugin marketplace add alexgreensh/token-optimizer
```

### Via Script Install
The repository includes `install.sh` for manual setup with optional daily auto-updates.

## Expected Outcomes

- **Quick Wins**: 5-10% context recovery through CLAUDE.md and MEMORY.md cleanup
- **Medium Optimization**: 10-15% recovery through skills archiving and MCP optimization
- **Advanced Setup**: 25%+ recovery with full Smart Compaction and behavioral changes
- **Cost Reduction**: 20-30% lower per-turn costs through optimized model selection

## Target Users

- AI engineers managing large Claude Code setups
- Teams running long-context sessions with multiple skills/MCPs
- Users hitting context window limits and experiencing compaction
- Organizations optimizing token consumption and costs

## License

Apache 2.0 (see LICENSE in repository)

## Source Repository

https://github.com/alexgreensh/token-optimizer

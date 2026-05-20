# Token Optimizer - Claude Code Skill

A comprehensive skill for auditing and optimizing token usage in Claude Code sessions.

**Find the ghost tokens. Fix them. Recover 5-25% of your context window.**

## What It Does

Token Optimizer identifies "ghost tokens"—invisible overhead (system prompts, tool definitions, MCP servers, skills) that consume context window space without adding value. It analyzes your setup, provides a prioritized optimization plan, and helps you recover 5-25% of your context through targeted fixes.

### Key Benefits
- **5-10% recovery** in 30 minutes (quick wins)
- **10-15% recovery** in 2 hours (medium optimizations)
- **20-25% recovery** in 4-6 hours (advanced setup)

## Quick Start

1. **Install** (choose one):
   ```bash
   /plugin marketplace add alexgreensh/token-optimizer
   # OR copy to ~/.claude/skills/token-optimizer/
   ```

2. **Run quick audit** (2-5 minutes):
   ```bash
   measure.py report
   measure.py dashboard
   ```

3. **Review findings** in interactive HTML dashboard

4. **Implement quick wins** (30 min = 5-10% recovery):
   - Consolidate CLAUDE.md rules
   - Clean stale MEMORY.md entries
   - Archive dormant skills

5. **Measure results**:
   ```bash
   measure.py compare baseline final
   ```

## Documentation Files

Start here based on your goal:

| Goal | Read This |
|------|-----------|
| Get started in 5 min | [QUICKSTART.md](QUICKSTART.md) |
| Understand what it is | [SKILL.md](SKILL.md) |
| See complete contents | [INDEX.md](INDEX.md) |
| Step-by-step deployment | [references/implementation-playbook.md](references/implementation-playbook.md) |
| Track your progress | [references/optimization-checklist.md](references/optimization-checklist.md) |
| Understand the tech | [references/token-flow-architecture.md](references/token-flow-architecture.md) |

## File Structure

```
token-optimizer/
├── SKILL.md                          Complete skill documentation
├── QUICKSTART.md                     5-minute quick start
├── INDEX.md                          File index and navigation
│
├── scripts/                          Implementation (Python/JS)
│   ├── measure.py                   Core measurement engine
│   ├── archive_result.py            Tool result archiving
│   ├── read_cache.py                Cache utilities
│   ├── structure_map.py             Session analysis
│   ├── structure_replay.py          Compaction recovery
│   ├── statusline.js                CLI status
│   └── README.md
│
├── assets/                           Visual & interactive
│   ├── dashboard.html               Analytics dashboard
│   ├── fleet-demo.html              Fleet monitoring demo
│   ├── *.svg                        Logos & diagrams
│   └── README.md
│
├── examples/                         Templates
│   ├── claude-md-optimized.md      Reference implementation
│   ├── hooks-starter.json           Hook config template
│   └── permissions-deny-template.json
│
└── references/                       Detailed documentation
    ├── agent-prompts.md            Auditor prompts
    ├── implementation-playbook.md  Step-by-step guide
    ├── optimization-checklist.md   Progress tracker
    └── token-flow-architecture.md  Technical deep dive
```

## Key Features

### Quality Monitoring
7-signal scoring system (0-100) tracking:
- Context fill percentage
- Stale information reuse
- Tool result bloat
- Compaction depth
- Decision density
- Information duplication
- Agent efficiency

### Setup Audit
Six parallel agents analyze:
- CLAUDE.md structure and overhead
- MEMORY.md sizing and overlap
- Skills count and frontmatter costs
- MCP server configurations
- Commands menu overhead
- Settings and configuration waste

### Smart Compaction (4M/4N)
Checkpoints session state before compaction fires, restores after. Enables 10-15x more efficient post-compaction recovery.

### Interactive Dashboard
HTML-based visualization showing:
- Per-turn token breakdown
- Cost estimates (multiple pricing tiers)
- Quick wins and medium priorities
- Category browsing
- Trends and metrics

### Tool Result Archiving
Automatically archives large results (>4KB) to disk, allowing post-compaction retrieval without re-execution.

## Five-Phase Workflow

### Phase 0: Initialize
- Detect context window size
- Create backups
- Set up measurement tools

### Phase 1: Quick Audit (2-5 min)
Six agents analyze setup in parallel

### Phase 2: Analysis (1-2 min)
Synthesis agent prioritizes findings

### Phase 3: Present Findings
Generate interactive HTML dashboard

### Phase 4: Implement & Verify
Execute optimizations (30 min - 4+ hours depending on scope)

### Phase 5: Measure Results
Compare snapshots, calculate savings

## Expected Outcomes

| Level | Recovery | Effort | Time |
|-------|----------|--------|------|
| Quick wins | 5-10% | Low | 30 min |
| Medium | 10-15% | Medium | 2 hours |
| Advanced | 20-25% | High | 4-6 hours |

## Common Optimizations

### Quick Wins (30 minutes)
- CLAUDE.md consolidation (group rules, shorten descriptions)
- MEMORY.md cleanup (remove stale, consolidate duplicates)
- Skill archiving (move dormant skills to separate folder)

### Medium Priority (1-2 hours)
- MCP server cleanup (remove broken, defer expensive)
- Smart Compaction setup (install checkpointing)
- Configuration streamlining (remove deprecated settings)

### Advanced (2-4 hours)
- Context quality scoring (enable metrics tracking)
- Tool result archiving (auto-archive >4KB)
- Fleet monitoring (optional daemon)

## Core Commands

```bash
# Measurement & Analysis
measure.py report              # Current overhead estimate
measure.py snapshot [label]    # Create measurement baseline
measure.py compare             # Calculate savings
measure.py dashboard           # Interactive findings UI
measure.py quality current     # Session quality score (0-100)
measure.py trends              # 30-day usage analysis
measure.py health              # System health check

# Implementation
measure.py setup-smart-compact # Install compaction checkpointing
measure.py daemon start        # Fleet monitoring daemon

# Utilities
measure.py help                # All available commands
measure.py version             # Version info
```

## Troubleshooting

**Commands not found?**
- Verify: `/skill load token-optimizer`

**Dashboard won't open?**
- Check file path in browser

**Quality drops after compaction?**
- Run: `measure.py quality current`
- Enable Smart Compaction: `measure.py setup-smart-compact`

**No savings shown?**
- Create new snapshots and compare them

See [QUICKSTART.md](QUICKSTART.md) "Troubleshooting" for more.

## Requirements

- Claude Code v3.5+
- Python 3.8+
- Dependencies: requests, beautifulsoup4, tqdm

## Installation Methods

### Method 1: Marketplace
```bash
/plugin marketplace add alexgreensh/token-optimizer
```

### Method 2: Manual
1. Copy entire `token-optimizer/` folder to `~/.claude/skills/`
2. Load: `/skill load token-optimizer`
3. Run: `measure.py report`

## Source Repository

Full code and latest updates:
https://github.com/alexgreensh/token-optimizer

## License

Apache 2.0 - See LICENSE in main repository

## Support

- Issues: https://github.com/alexgreensh/token-optimizer/issues
- Docs: Complete guides in `references/` folder

---

**Get started now:** Open [QUICKSTART.md](QUICKSTART.md) and run `measure.py report`

Your context window recovery begins in 5 minutes.

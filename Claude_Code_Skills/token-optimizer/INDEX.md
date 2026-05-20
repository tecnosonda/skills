# Token Optimizer Skill - Complete Contents

This is a comprehensive Claude Code skill for auditing and optimizing token usage. Start with QUICKSTART.md for a 5-minute overview.

## Files in This Distribution

### Core Documentation

1. **SKILL.md** (10 min read)
   - Complete skill overview
   - Key features and benefits
   - Five-phase workflow explained
   - Model selection strategy
   - Error handling and backup/recovery

2. **QUICKSTART.md** (5 min read)
   - Quick-start setup guide
   - First-time user walkthrough
   - Key commands reference
   - Common patterns and solutions
   - Troubleshooting FAQ

### Reference Materials

3. **references/implementation-playbook.md** (15 min read)
   - Step-by-step deployment guide
   - Pre-implementation checklist
   - Detailed Phase 0-5 instructions
   - Quick wins implementation (15-30 min)
   - Medium optimizations (1-4 hours)
   - Advanced optimizations (4+ hours)
   - Troubleshooting guide
   - Success criteria

4. **references/optimization-checklist.md** (Checklist)
   - Pre-implementation verification
   - Phase 1-5 checkpoints
   - Per-optimization tracking
   - Final verification items
   - Post-implementation behavior checklist
   - Sign-off form for completion

5. **references/agent-prompts.md** (Reference)
   - CLAUDE.md Auditor prompt
   - MEMORY.md Auditor prompt
   - Skills Inventory Auditor prompt
   - MCP Servers Auditor prompt
   - Commands Auditor prompt
   - Synthesis Agent prompt
   - Used during Phase 1 Quick Audit

6. **references/token-flow-architecture.md** (Technical reference)
   - System overview diagram
   - Token flow explanation
   - Overhead components breakdown
   - Measurement engine details
   - Quality scoring system (7 signals)
   - Smart Compaction architecture
   - Context Quality Check (4N) details
   - Fleet monitoring architecture
   - File storage layout
   - Error recovery procedures
   - Performance characteristics
   - Integration points

### Examples and Templates

7. **examples/claude-md-optimized.md**
   - Example of optimized CLAUDE.md
   - Best practices demonstration
   - Consolidation patterns
   - Concise writing style
   - Conditional skill loading
   - Optimization rules
   - Context management principles

8. **examples/hooks-starter.json**
   - Hook configuration template
   - SessionStart, PreToolUse, PostToolUse hooks
   - SessionEnd hook configuration
   - Pre/Post compaction hooks
   - Smart Compaction setup
   - Daemon configuration
   - Notification thresholds

9. **examples/permissions-deny-template.json**
   - Permission model template
   - Tool access restrictions
   - Data access controls
   - Network access policies
   - Modification permissions
   - Audit trail configuration

### Scripts and Assets

10. **scripts/** (Implementation)
    - measure.py – Main measurement engine
    - archive_result.py – Tool result archiving
    - read_cache.py – Cache reading utilities
    - structure_map.py – Session structure analysis
    - structure_replay.py – Post-compaction restoration
    - statusline.js – CLI status updates
    - README.md – Script documentation

11. **assets/** (Visual content)
    - dashboard.html – Interactive analytics dashboard
    - fleet-demo.html – Fleet monitoring demo
    - logo.svg, logo.txt – Branding
    - hero-terminal.svg – Visual flowchart
    - how-it-works.svg – 5-phase workflow diagram
    - before-after.svg – Optimization comparison
    - quality-example.svg – Quality scoring visualization
    - status-bar.svg – CLI status bar
    - user-profiles.svg – User icons
    - dashboard-overview.png – Dashboard screenshot
    - README.md – Asset documentation

## Quick Navigation Guide

### I'm new to Token Optimizer
1. Start: **QUICKSTART.md** (5 min)
2. Overview: **SKILL.md** (10 min)
3. Do it: **references/implementation-playbook.md** (follow along)
4. Track: **references/optimization-checklist.md** (check off as you go)

### I want to understand how it works
1. Read: **references/token-flow-architecture.md** (technical deep dive)
2. Review: **references/agent-prompts.md** (see what auditors analyze)
3. Inspect: **examples/** (see real-world examples)

### I want to implement optimizations
1. Plan: **references/implementation-playbook.md** (detailed steps)
2. Track: **references/optimization-checklist.md** (checkpoints)
3. Configure: **examples/claude-md-optimized.md** (reference)
4. Test: **examples/hooks-starter.json** (smart compaction setup)

### I need to troubleshoot
1. Check: **QUICKSTART.md** "Troubleshooting" section
2. Review: **references/token-flow-architecture.md** "Error Recovery"
3. Reference: **references/implementation-playbook.md** "Troubleshooting"

## Key Concepts

### Ghost Tokens
Invisible overhead resent every message:
- System prompt (~1-2K tokens)
- Tool definitions (~500-2000 tokens)
- MCP server configs (~100-500 tokens each)
- Skills frontmatter (~200-2000 tokens each)
- CLAUDE.md (~500-3000 tokens)
- MEMORY.md (~500-5000 tokens)

**Total per message: 3000-15000 tokens** (varies by setup)

### Quality Scoring (7 signals)
0-100 score based on:
1. Context Fill (15 pts) - Lower is better
2. Stale Reads (15 pts) - Penalizes repeated old information
3. Bloated Results (15 pts) - Penalizes noisy tool outputs
4. Compaction Depth (15 pts) - Penalizes multiple recent compactions
5. Decision Density (15 pts) - Bonus for useful work
6. Duplicates (15 pts) - Penalizes repeated information
7. Agent Efficiency (10 pts) - Bonus for efficient agent use

**Target: ≥70 (optimal ≥80)**

### Smart Compaction (4M/4N)
Two-phase process around auto-compaction:
1. **PreCompaction (4M)**: Checkpoint decisions and context before 60-70% loss
2. **PostCompaction (4N)**: Restore state after compaction without re-running tools

**Benefit**: 10-15x more efficient post-compaction (1-2K vs 15-30K tokens)

### Five Phases
1. **Initialize**: Detect context, create backups, set up measurement
2. **Quick Audit**: Six parallel agents analyze setup (2-5 min)
3. **Analysis**: Synthesis agent prioritizes findings (1-2 min)
4. **Present**: Interactive HTML dashboard with recommendations
5. **Implement & Verify**: Execute optimizations, measure results

## Common Optimizations

### Quick Wins (5-10% recovery, 30 min)
- **CLAUDE.md consolidation**: Group rules, shorten descriptions
- **MEMORY.md cleanup**: Remove stale entries, consolidate duplicates
- **Skill archiving**: Move dormant skills to separate folder

### Medium Optimizations (5-10% additional, 1-2 hours)
- **MCP cleanup**: Remove broken servers, defer expensive tools
- **Smart Compaction**: Install checkpointing hooks
- **Configuration streamlining**: Remove deprecated settings

### Advanced Optimizations (5-15% additional, 2-4 hours)
- **Quality scoring**: Enable metrics tracking
- **Tool archiving**: Auto-archive large results >4KB
- **Fleet monitoring**: Optional daemon for multi-session tracking

## Expected Results

| Level | Recovery | Effort | Time |
|---|---|---|---|
| Quick wins | 5-10% | Low | 30 min |
| + Medium | 10-15% | Medium | 2 hours |
| + Advanced | 20-25% | High | 4-6 hours |

## How to Use This Distribution

### Folder Structure
```
token-optimizer/
├── SKILL.md                          Main documentation
├── QUICKSTART.md                     Quick start guide
├── INDEX.md                          This file
├── scripts/                          Python/JS implementation
│   ├── measure.py
│   ├── archive_result.py
│   ├── read_cache.py
│   ├── structure_map.py
│   ├── structure_replay.py
│   ├── statusline.js
│   └── README.md
├── assets/                           Visual and interactive
│   ├── dashboard.html
│   ├── fleet-demo.html
│   ├── *.svg                        (logos, diagrams)
│   ├── *.png                        (screenshots)
│   └── README.md
├── examples/                         Templates and samples
│   ├── claude-md-optimized.md
│   ├── hooks-starter.json
│   └── permissions-deny-template.json
└── references/                       Detailed documentation
    ├── agent-prompts.md
    ├── implementation-playbook.md
    ├── optimization-checklist.md
    └── token-flow-architecture.md
```

### Installation
1. Copy entire `token-optimizer/` to `~/.claude/skills/`
2. Load in Claude Code: `/skill load token-optimizer`
3. Start quick audit: `measure.py report`

### First Run
```bash
measure.py report              # Run quick audit
measure.py dashboard           # View findings
measure.py snapshot before     # Create baseline
# ... make optimizations ...
measure.py snapshot after      # Create after snapshot
measure.py compare             # See results
```

## Support & Resources

- **GitHub Repository**: https://github.com/alexgreensh/token-optimizer
- **Issues/Bugs**: https://github.com/alexgreensh/token-optimizer/issues
- **License**: Apache 2.0

## Version Info

- **Skill Version**: From https://github.com/alexgreensh/token-optimizer
- **Last Updated**: 2025 (from repository snapshot)
- **Python Requirement**: 3.8+
- **Claude Code Minimum**: v3.5+

---

**Ready to start?** Open **QUICKSTART.md** and run `measure.py report` to begin the 5-minute quick audit!

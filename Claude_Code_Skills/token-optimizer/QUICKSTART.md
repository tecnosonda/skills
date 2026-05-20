# Token Optimizer: Quick Start Guide

Get started optimizing your Claude Code token usage in 5 minutes.

## What is Token Optimizer?

Token Optimizer audits your Claude Code setup and identifies "ghost tokens"—invisible overhead (system prompts, tool definitions, MCP servers, skills) that consume context window space without doing useful work. It recovers 5-15% of your context through automated auditing and targeted optimization.

## Installation

### Option 1: Via Claude Code Marketplace
```bash
/plugin marketplace add alexgreensh/token-optimizer
```

### Option 2: Manual Install
1. Download this skill
2. Copy to `~/.claude/skills/token-optimizer/`
3. Load in Claude Code: `/skill load token-optimizer`

## The Five-Phase Workflow

### Phase 0: Initialize (automatic)
- Detect your context window size
- Create backups of CLAUDE.md, MEMORY.md, settings
- Set up measurement tools

### Phase 1: Quick Audit (2-5 minutes)
Six parallel agents analyze your setup:
```bash
measure.py report
```
- CLAUDE.md structure and overhead
- MEMORY.md sizing and overlap
- Skills inventory and frontmatter costs
- MCP server configurations
- Commands menu overhead
- Settings and configuration waste

### Phase 2: Analysis (1-2 minutes)
Synthesis agent prioritizes findings:
```bash
measure.py dashboard
```
Interactive HTML dashboard shows:
- Quick wins (5-10% recovery, <30 min effort)
- Medium priorities (5-10% additional recovery)
- Advanced optimizations (5-15% additional recovery)
- Cost estimates across pricing tiers

### Phase 3: Present Findings (automatic)
Interactive HTML dashboard generated showing:
- Per-turn token breakdown
- Potential savings by category
- Implementation difficulty
- Priority ranking

### Phase 4: Implementation (30 minutes - 2 hours)

**Quick Wins (5-10% recovery, 30 min):**
1. CLAUDE.md consolidation: Group related rules, shorten descriptions
2. MEMORY.md cleanup: Remove stale entries, consolidate duplicates
3. Skill archiving: Move dormant skills to separate folder

**Medium Optimizations (5-10% additional, 1-2 hours):**
1. MCP server cleanup: Remove broken servers, defer expensive tools
2. Smart Compaction: Install checkpointing hooks
3. Configuration streamlining: Remove deprecated settings

**Advanced Optimizations (5-15% additional, 2-4 hours):**
1. Context quality scoring: Enable metrics tracking
2. Tool result archiving: Auto-archive large results >4KB
3. Fleet monitoring: Optional daemon for multi-session tracking

### Phase 5: Verification (automatic)
```bash
measure.py snapshot final-state
measure.py compare baseline-before final-state
measure.py savings
```

Measures actual token savings and confirms quality maintained.

## First-Time Setup

1. **Create baseline:**
   ```bash
   measure.py snapshot baseline-before
   ```

2. **Run quick audit:**
   ```bash
   measure.py report
   ```

3. **Review dashboard:**
   ```bash
   measure.py dashboard
   ```
   Opens HTML dashboard in browser

4. **Start with quick wins:**
   - Consolidate CLAUDE.md (save, verify)
   - Clean MEMORY.md (remove stale entries)
   - Archive dormant skills

5. **Measure results:**
   ```bash
   measure.py snapshot after-quick-wins
   measure.py compare baseline-before after-quick-wins
   ```

6. **Move to medium optimizations** (if desired)

## Key Commands

```bash
# Measurement
measure.py report              # Current overhead estimate
measure.py snapshot [label]    # Create before/after baseline
measure.py compare             # Show token savings

# Analysis
measure.py dashboard           # Generate interactive HTML findings
measure.py quality current     # Score current session quality (0-100)
measure.py trends              # Analyze 30-day usage patterns
measure.py health              # Check system health

# Implementation
measure.py setup-smart-compact # Install compaction checkpointing
measure.py daemon start        # Start fleet monitoring daemon
measure.py daemon status       # Check daemon running status

# Utilities
measure.py help                # Show all available commands
measure.py version             # Show version info
```

## Expected Results

| Optimization Level | Context Recovery | Effort | Time |
|---|---|---|---|
| Quick wins only | 5-10% | Low | 30 min |
| + Medium | 10-15% | Medium | 2 hours |
| + Advanced | 20-25% | High | 4-6 hours |

## Common Patterns

### My context fills quickly (hitting 80%+ in <50 turns)
- Too many skills active → archive dormant ones
- CLAUDE.md too verbose → consolidate rules
- MCP servers bloated → remove unused, defer expensive tools

### My quality drops after compaction
- Enable Smart Compaction: `measure.py setup-smart-compact`
- Call `/compact` at 60-70% fill (not 90%+)
- Archive old MEMORY.md entries (stale context)

### I want maximum recovery (20%+)
1. Do all quick wins
2. Do all medium optimizations
3. Enable Smart Compaction
4. Configure tool result archiving
5. Use Haiku for subagents (70% cost reduction)

### I run multiple sessions (fleet)
- Enable daemon: `measure.py daemon start`
- View fleet dashboard for cross-session patterns
- Identify high-cost sessions and optimize them

## Troubleshooting

**Q: measure.py commands not found**
A: Verify skill installed: `/skill load token-optimizer`

**Q: Dashboard won't open**
A: Check file path, ensure browser can access local HTML file

**Q: Compaction restores but something feels wrong**
A: Run `/quality current` to check quality score (target ≥70)

**Q: I made changes but savings show 0%**
A: Snapshots may be from same state. Create new snapshots and compare.

**Q: Smart Compaction enabled but not working**
A: Fill session to 85%+ to trigger, or use `/compact` manually

## Next Steps

1. **Read full documentation:** See `SKILL.md` for comprehensive guide
2. **Review implementation playbook:** See `references/implementation-playbook.md`
3. **Understand architecture:** See `references/token-flow-architecture.md`
4. **Use optimization checklist:** See `references/optimization-checklist.md`
5. **Learn agent prompts:** See `references/agent-prompts.md`

## Support

- **Repository:** https://github.com/alexgreensh/token-optimizer
- **Issues:** https://github.com/alexgreensh/token-optimizer/issues
- **Documentation:** See README.md and references/ folder

## License

Apache 2.0 - See LICENSE file in main repository

---

**Ready to recover context?** Start with:
```bash
measure.py report
measure.py dashboard
```

Then pick your optimization level (quick wins = 5-10% recovery in 30 min).

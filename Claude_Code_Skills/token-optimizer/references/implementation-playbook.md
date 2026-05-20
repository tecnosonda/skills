# Token Optimizer Implementation Playbook

Step-by-step guide for deploying Token Optimizer and achieving 5-15% context recovery.

## Pre-Implementation (5 minutes)

1. **Verify Prerequisites**
   - Confirm Claude Code v3.5+ installed
   - Check for 1M token API access (for full-strength measurement)
   - Ensure backup of CLAUDE.md, MEMORY.md, settings.json, and commands

2. **Baseline Capture**
   ```bash
   measure.py snapshot baseline-before
   ```

3. **Review Current Setup**
   - Note current context fill patterns
   - Identify pain points (frequent compaction, quality drops)
   - List unused skills or MCPs

## Phase 1: Quick Audit (10-15 minutes)

1. **Run Automated Audit**
   ```bash
   measure.py report
   ```
   Six agents will analyze your setup in parallel.

2. **Wait for Completion**
   Agents will create individual audit files in the coordination folder:
   - `audit-claudemd-*.json`
   - `audit-memorymd-*.json`
   - `audit-skills-*.json`
   - `audit-mcp-*.json`
   - `audit-commands-*.json`
   - `audit-settings-*.json`

3. **Basic Health Check**
   ```bash
   measure.py health
   ```
   Verify all agents completed without timeout.

## Phase 2: Analysis (5 minutes)

1. **Synthesis Agent Runs Automatically**
   The synthesis agent (Opus) reads all audit reports and produces a prioritized plan.

2. **Output Locations**
   - `optimization-plan.md` – Prioritized recommendations
   - `findings.json` – Structured data for dashboard
   - `impact-estimates.json` – Token savings by recommendation

## Phase 3: View Findings (5 minutes)

1. **Generate Interactive Dashboard**
   ```bash
   measure.py dashboard
   ```

2. **Dashboard Shows**
   - Per-message overhead breakdown
   - Cost estimates across pricing tiers
   - Quick wins (highest ROI optimizations)
   - Full optimization potential
   - Implementation timeline

3. **Review Recommendations**
   - Quick wins: low effort, high impact
   - Medium priority: moderate effort, solid impact
   - Long-term: structural changes, highest potential

## Phase 4a: Quick Wins Implementation (15-30 minutes)

**Target: 5-10% recovery, <30 minutes work**

### Quick Win 1: CLAUDE.md Consolidation

1. **Identify Consolidation Targets** (from audit report)
   ```bash
   # Look for patterns like:
   # - Rules split by tool vs. skill vs. behavior
   # - Related rules in non-adjacent sections
   # - Verbose descriptions that can be condensed
   ```

2. **Consolidate Rules**
   - Group by domain (UI, Engineering, Data, etc.)
   - Combine related rules under single headers
   - Shorten verbose explanations (keep meaning, reduce tokens)

3. **Clean Up**
   - Remove commented-out rules
   - Delete obsolete skill references
   - Consolidate @import statements

4. **Verification**
   ```bash
   measure.py snapshot after-claude-consolidation
   measure.py compare baseline-before after-claude-consolidation
   ```

### Quick Win 2: MEMORY.md Cleanup

1. **Identify Stale Entries** (from audit report)
   - Entries more than 6 months old
   - Entries referencing completed projects
   - Duplicate information (also appears in CLAUDE.md)

2. **Archive Stale Entries**
   - Move to `MEMORY-archived-[DATE].md`
   - Keep searchable backup, not in active memory

3. **Consolidate Duplicates**
   - Entries that appear both in MEMORY.md and CLAUDE.md
   - Solution: delete from MEMORY.md, reference CLAUDE.md

4. **Verification**
   ```bash
   measure.py snapshot after-memory-cleanup
   measure.py compare baseline-before after-memory-cleanup
   ```

### Quick Win 3: Skill Archiving

1. **Identify Dormant Skills** (from audit report)
   - Skills with no usage in >2 months
   - Skills that duplicate other functionality
   - High-overhead skills with rare use

2. **Archive Process**
   ```bash
   # Move skill to separate config file
   mv ~/.claude/skills/dormant-skill/ ~/.claude/skills/archived/

   # Update CLAUDE.md to comment out
   # @skills
   #   - dormant-skill  # [ARCHIVED] - load manually if needed
   ```

3. **Re-enable When Needed**
   - Keep archived skills accessible
   - Load manually with `/skill load dormant-skill`
   - No baseline context overhead

4. **Verification**
   ```bash
   measure.py snapshot after-skill-archiving
   measure.py compare baseline-before after-skill-archiving
   ```

## Phase 4b: Medium-Priority Optimizations (1-4 hours)

**Target: 10-15% additional recovery**

### Optimization 1: MCP Server Cleanup

1. **Remove Broken Servers**
   - Identify from audit report
   - Remove from settings.json
   - Test that remaining MCPs work

2. **Configure Deferred Tools**
   ```json
   {
     "server": "example-server",
     "defer_until_used": true,
     "tools": ["expensive-tool-1", "expensive-tool-2"]
   }
   ```

3. **Consolidate Overlapping MCPs**
   - If two MCPs provide similar functionality
   - Keep the one with better performance
   - Archive the other

4. **Verification**
   ```bash
   measure.py snapshot after-mcp-optimization
   measure.py compare baseline-before after-mcp-optimization
   ```

### Optimization 2: Smart Compaction Setup

1. **Install Hooks**
   ```bash
   measure.py setup-smart-compact
   ```

2. **Configure Checkpointing**
   - PreCompaction hook captures session state
   - PostCompaction hook restores state
   - Decision continuity maintained across compaction

3. **Test Compaction Flow**
   - Fill session to 85% context
   - Trigger compaction manually: `/compact`
   - Verify decisions preserved
   - Check quality score after restore

4. **Behavioral Optimization**
   - Call `/compact` at 50-70% fill (not 90%+)
   - Preserves quality during compaction
   - Allows more work per session

### Optimization 3: Configuration Streamlining

1. **Review Settings**
   - Check for deprecated settings
   - Remove experimental flags no longer needed
   - Consolidate overlapping configurations

2. **Update Hooks Configuration**
   - Reference `examples/hooks-starter.json`
   - Enable only hooks you actively use
   - Disable unused monitoring

3. **Verify Changes**
   ```bash
   measure.py snapshot after-streamlining
   measure.py compare baseline-before after-streamlining
   ```

## Phase 4c: Advanced Optimizations (4+ hours)

**Target: 20-25% additional recovery**

### Advanced 1: Context Quality Scoring

1. **Enable Quality Tracking**
   - Install SessionEnd hook
   - Begin capturing per-session metrics

2. **Analyze Quality Trends**
   ```bash
   measure.py trends
   ```
   Review patterns over last 30 days

3. **Adjust Based on Patterns**
   - If quality drops > 15% from baseline: reduce skills or MCP count
   - If duplicates detected: consolidate information sources
   - If stale reads: update MEMORY.md more frequently

### Advanced 2: Tool Result Archiving

1. **Configure Auto-Archive** (in hooks)
   ```json
   {
     "PostToolUse": {
       "archive_threshold_bytes": 4096,
       "compression": "gzip"
   }
   ```

2. **Verify Archive Works**
   - Run tool that produces >4KB result
   - Check `~/.claude/_archives/` for stored result
   - Test retrieval post-compaction

3. **Calculate Savings**
   - Large tools archived: 30-50% reduction in ghost tokens
   - Post-compaction recovery: 2-3x more efficient

### Advanced 3: Fleet Monitoring

1. **Enable Daemon** (optional, for multiple sessions)
   ```json
   {
     "daemon": {
       "enabled": true,
       "port": 3477,
       "update_interval_seconds": 30
     }
   }
   ```

2. **Monitor Across Sessions**
   - View fleet dashboard
   - Identify high-cost patterns
   - Apply learnings to all sessions

## Phase 5: Verification and Reporting

### Final Measurement

```bash
measure.py snapshot final-state
measure.py compare baseline-before final-state
measure.py savings
```

### Generate Reports

```bash
measure.py report         # Current state after optimizations
measure.py quality current # Current session quality score
measure.py trends         # Usage patterns over last 30 days
measure.py health         # System health check
```

### Expected Outcomes

| Optimization Level | Recovery | Effort | Timeline |
|---|---|---|---|
| Quick Wins Only | 5-10% | 30 min | 1 session |
| Quick + Medium | 10-15% | 2-4 hrs | 1-2 days |
| Quick + Medium + Advanced | 20-25% | 6+ hrs | 1 week |

### Behavioral Recommendations

1. **Model Selection**
   - Use Haiku for subagents: 70% cost reduction
   - Use Opus only for synthesis (estimate true cost before using)
   - Use Sonnet for balanced quality/cost

2. **Compaction Strategy**
   - Monitor context fill, call `/compact` at 60%
   - Avoid emergency compaction at 90%+
   - Review quality score pre/post compaction

3. **Session Hygiene**
   - Archive old sessions after 30 days
   - Consolidate MEMORY.md quarterly
   - Review skill usage monthly

## Troubleshooting

### Measurements Won't Run
- Verify Claude Code v3.5+ installed
- Check API access and rate limits
- Try manual estimation: `measure.py report --estimate-only`

### Syntax Errors After Changes
- Restore from backup: `~/.claude/_backups/token-optimizer-[TIMESTAMP]/`
- Use original CLAUDE.md, MEMORY.md as reference
- Make incremental changes (one section at a time)

### Quality Score Drops After Optimization
- You may have consolidated too aggressively
- Restore from backup and retry with smaller consolidations
- Monitor quality_example.svg trends

## Success Criteria

- Context recovery: 5-15% minimum (target 20-25%)
- Quality score: stays ≥70 (optimal ≥80)
- Compaction frequency: reduced by >50%
- Cost per turn: reduced by 15-30%

# Token Optimizer Implementation Checklist

Use this checklist to verify each optimization step and track progress.

## Pre-Implementation Checklist

- [ ] Claude Code v3.5+ installed and verified
- [ ] 1M token API access confirmed (or fallback to estimation mode)
- [ ] Backed up CLAUDE.md (manual or system backup)
- [ ] Backed up MEMORY.md (manual or system backup)
- [ ] Backed up settings.json (manual or system backup)
- [ ] Backed up commands configuration (manual or system backup)
- [ ] Identified current pain points (compaction frequency, quality drops)
- [ ] Noted list of active vs. dormant skills
- [ ] Noted active vs. unused MCPs
- [ ] Created baseline snapshot: `measure.py snapshot baseline-before`

## Phase 1: Quick Audit Checklist

- [ ] Run: `measure.py report` (all six agents launching in parallel)
- [ ] Wait for agent completion without timeout
- [ ] Verify audit output files created in coordination folder
- [ ] Run health check: `measure.py health`
- [ ] All agents report "SUCCESS" (no timeouts or errors)
- [ ] Log file size <1MB (indicates normal operation)

## Phase 2: Analysis Checklist

- [ ] Synthesis agent completed
- [ ] optimization-plan.md generated
- [ ] findings.json created with structured data
- [ ] impact-estimates.json populated with savings estimates
- [ ] No synthesis agent errors in logs

## Phase 3: Review Findings Checklist

- [ ] Generated dashboard: `measure.py dashboard`
- [ ] Dashboard HTML opens without errors
- [ ] Reviewed quick wins section (high ROI items)
- [ ] Reviewed medium-priority section
- [ ] Reviewed advanced/structural recommendations
- [ ] Identified which recommendations apply to your setup
- [ ] Estimated total recovery potential (5%, 10%, 15%, 20%+?)

## Phase 4a: Quick Wins Checklist

### Quick Win 1: CLAUDE.md Consolidation

- [ ] Identified consolidation targets from audit report
- [ ] Grouped related rules by domain
- [ ] Condensed verbose descriptions (kept meaning, reduced tokens)
- [ ] Removed commented-out rules and obsolete skill references
- [ ] Consolidated @import statements
- [ ] Syntax check passed (CLAUDE.md loads without error)
- [ ] Created snapshot: `measure.py snapshot after-claude-consolidation`
- [ ] Compared snapshots: `measure.py compare baseline-before after-claude-consolidation`
- [ ] Measured savings: ___% tokens recovered

### Quick Win 2: MEMORY.md Cleanup

- [ ] Identified stale entries (>6 months old or completed projects)
- [ ] Identified duplicate entries (also appear in CLAUDE.md)
- [ ] Identified entries with outdated context
- [ ] Archived stale entries to MEMORY-archived-[DATE].md
- [ ] Deleted duplicate entries (kept CLAUDE.md reference instead)
- [ ] Syntax check passed (MEMORY.md loads without error)
- [ ] Created snapshot: `measure.py snapshot after-memory-cleanup`
- [ ] Compared snapshots: `measure.py compare baseline-before after-memory-cleanup`
- [ ] Measured savings: ___% tokens recovered

### Quick Win 3: Skill Archiving

- [ ] Identified dormant skills (no usage >2 months, from audit report)
- [ ] Identified skills with overlapping functionality
- [ ] Identified high-overhead/low-usage skills
- [ ] Moved skills to archive directory: `mv ~/.claude/skills/skill-name/ ~/.claude/skills/archived/`
- [ ] Updated CLAUDE.md to comment out archived skills
- [ ] Tested that remaining skills load correctly
- [ ] Created snapshot: `measure.py snapshot after-skill-archiving`
- [ ] Compared snapshots: `measure.py compare baseline-before after-skill-archiving`
- [ ] Measured savings: ___% tokens recovered

### Quick Wins Summary

- [ ] Total quick wins savings: ___% (target: 5-10%)
- [ ] Quality score after quick wins: ___/100 (target: ≥70)
- [ ] All quick win changes committed and verified

## Phase 4b: Medium-Priority Optimizations Checklist

### Optimization 1: MCP Server Cleanup

- [ ] Reviewed audit report for broken MCP servers
- [ ] Identified MCP servers to remove
- [ ] Removed non-functional servers from settings.json
- [ ] Tested remaining MCPs work correctly
- [ ] Identified tools suitable for deferred loading (expensive, infrequent)
- [ ] Configured deferred tool loading in MCP settings
- [ ] Identified overlapping MCP servers
- [ ] Consolidated overlaps (kept better-performing server)
- [ ] Created snapshot: `measure.py snapshot after-mcp-optimization`
- [ ] Compared snapshots: `measure.py compare baseline-before after-mcp-optimization`
- [ ] Measured savings: ___% tokens recovered

### Optimization 2: Smart Compaction Setup

- [ ] Ran: `measure.py setup-smart-compact`
- [ ] PreCompaction hook installed (hooks state verified)
- [ ] PostCompaction hook installed (hooks state verified)
- [ ] Filled session to ~85% context
- [ ] Triggered manual compaction: `/compact`
- [ ] Verified decisions/context preserved after compaction
- [ ] Ran quality check: `measure.py quality current`
- [ ] Quality score maintained (no significant drop)
- [ ] Set behavior: call `/compact` at 50-70% fill (not 90%+)
- [ ] Created snapshot: `measure.py snapshot after-smart-compact`
- [ ] Compared snapshots
- [ ] Measured savings: ___% tokens recovered

### Optimization 3: Configuration Streamlining

- [ ] Reviewed settings.json for deprecated settings
- [ ] Removed experimental flags no longer needed
- [ ] Consolidated overlapping configurations
- [ ] Updated hooks configuration (kept only active hooks)
- [ ] Verified syntax and loading
- [ ] Created snapshot: `measure.py snapshot after-streamlining`
- [ ] Compared snapshots: `measure.py compare baseline-before after-streamlining`
- [ ] Measured savings: ___% tokens recovered

### Medium-Priority Summary

- [ ] Total medium-priority savings: ___% (target: additional 5-10%)
- [ ] Quality score after medium optimizations: ___/100 (target: ≥70)
- [ ] All changes verified and committed

## Phase 4c: Advanced Optimizations Checklist

### Advanced 1: Context Quality Scoring

- [ ] Enabled SessionEnd hook for metrics capture
- [ ] Ran: `measure.py trends` to analyze 30-day patterns
- [ ] Reviewed quality trends and identified patterns
- [ ] Checked for stale reads pattern (if detected, updated MEMORY.md)
- [ ] Checked for bloat pattern (if detected, optimized tool configurations)
- [ ] Adjusted compaction timing based on quality patterns
- [ ] Set monitoring interval for ongoing tracking

### Advanced 2: Tool Result Archiving

- [ ] Configured AutoArchive in PostToolUse hook (4KB threshold)
- [ ] Enabled gzip compression for archived results
- [ ] Ran tool producing >4KB output
- [ ] Verified result archived to `~/.claude/_archives/`
- [ ] Tested manual retrieval of archived result
- [ ] Triggered compaction while archived results exist
- [ ] Verified archived results accessible post-compaction
- [ ] Verified no re-execution of archived tools required
- [ ] Measured post-compaction efficiency gain: ___% improvement

### Advanced 3: Fleet Monitoring (Optional)

- [ ] Enabled daemon in hooks configuration
- [ ] Started daemon: `measure.py daemon start`
- [ ] Verified daemon listening on port 3477
- [ ] Ran second session and verified it reports to daemon
- [ ] Opened fleet dashboard to monitor multiple sessions
- [ ] Identified high-cost patterns across sessions
- [ ] Applied learnings to optimize all active sessions

### Advanced Summary

- [ ] Total advanced optimization savings: ___% (target: additional 5-15%)
- [ ] Quality score after advanced optimizations: ___/100 (target: ≥80)
- [ ] All advanced features tested and working

## Phase 5: Final Verification Checklist

- [ ] Created final snapshot: `measure.py snapshot final-state`
- [ ] Ran comparison: `measure.py compare baseline-before final-state`
- [ ] **Total context recovery achieved: ___%** (target: 5-25%)
- [ ] **Current session quality score: ___/100** (target: ≥70)
- [ ] Generated final report: `measure.py report`
- [ ] Generated quality report: `measure.py quality current`
- [ ] Generated trends analysis: `measure.py trends`
- [ ] Generated health check: `measure.py health`

## Post-Implementation Behavior Checklist

- [ ] Set model selection defaults:
  - [ ] Haiku for subagents
  - [ ] Sonnet for standard tasks
  - [ ] Opus for synthesis only
- [ ] Scheduled context compaction behavior:
  - [ ] Monitor context fill (weekly review)
  - [ ] Call `/compact` at 50-70% fill
  - [ ] Avoid emergency compaction at 90%+
- [ ] Session hygiene established:
  - [ ] Archive sessions older than 30 days
  - [ ] Consolidate MEMORY.md quarterly
  - [ ] Review skill usage monthly
  - [ ] Check quality trends biweekly

## Troubleshooting Checklist

If any step failed:

- [ ] Check Claude Code version: `claude --version`
- [ ] Verify API access: `measure.py health`
- [ ] Check for syntax errors in modified files
- [ ] Review error logs in coordination folder
- [ ] If major issue: restore from backup in `~/.claude/_backups/`

## Sign-Off

- [ ] All phases completed
- [ ] All checklists checked
- [ ] Baseline snapshot saved: baseline-before
- [ ] Final snapshot saved: final-state
- [ ] Total recovery achieved: ___%
- [ ] Quality maintained: YES / NO
- [ ] Next review date: ___________

**Date Completed:** ___________

**Optimized by:** ___________

**Estimated Annual Token Savings:** _____ (based on ___% recovery at _____ turns/month)

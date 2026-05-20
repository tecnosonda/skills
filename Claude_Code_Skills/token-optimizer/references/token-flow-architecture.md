# Token Optimizer: Architecture and Token Flow

Technical documentation of Token Optimizer's internal architecture and how tokens flow through the system.

## System Overview

Token Optimizer consists of five primary components operating across the Claude Code session lifecycle:

```
┌─────────────────────────────────────────────────────────────────┐
│ Claude Code Session (Context Window: 8K, 200K, or 1M tokens)    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐  │
│  │  SessionStart│      │ PreToolUse   │      │  PostToolUse │  │
│  │    Hooks     │      │   Hooks      │      │    Hooks     │  │
│  └──────────────┘      └──────────────┘      └──────────────┘  │
│       │                       │                      │          │
│       ▼                       ▼                      ▼          │
│   Initialize             Log Tool Calls         Archive Large  │
│   Measurement             (input_size)          Results >4KB   │
│   Detect Context          (estimated_cost)      (gzip + disk)  │
│   Load Snapshots          Run Measurement                      │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │          MEASUREMENT ENGINE (measure.py)                 │ │
│  │  - Per-turn token tracking                              │ │
│  │  - Overhead estimation (ghosts tokens)                  │ │
│  │  - Context fill monitoring                              │ │
│  │  - Quality scoring (7 signals)                          │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐ │
│  │PreCompaction │      │  Compaction  │      │PostCompaction│ │
│  │ Checkpoint   │  →   │   Fires      │  →   │   Restore    │ │
│  │ (Smart 4M)   │      │  (60-70% ▼)  │      │  (Smart 4M)  │ │
│  └──────────────┘      └──────────────┘      └──────────────┘ │
│       │                                             │          │
│       ▼                                             ▼          │
│   Capture decision        Operating context     Restore        │
│   state to disk           shrinks by 60-70%     decision state │
│   Archive tool results    Ghost tokens          Verify quality │
│   Preserve MEMORY.md      increase              Check continuity
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │           SessionEnd Hooks                              │ │
│  │  - Capture final metrics                               │ │
│  │  - Upload to daemon (fleet monitoring)                 │ │
│  │  - Store quality score and trends                      │ │
│  │  - Archive session transcript (optional)               │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
└─────────────────────────────────────────────────────────────────┘
        │
        │ Optional: Report to Daemon
        ▼
┌─────────────────────────────────────────────────────────────────┐
│ Token Optimizer Daemon (Port 3477 - Fleet Monitoring)           │
│  - Aggregates metrics from multiple sessions                    │
│  - Detects patterns across fleet                               │
│  - Tracks trends over time (7, 30, 90-day windows)            │
│  - Alerts on quality degradation or cost spikes               │
└─────────────────────────────────────────────────────────────────┘
```

## Token Flow During Normal Session

### Overhead Components (Ghost Tokens)

Every Claude Code message resends invisible overhead:

```
┌─ System Prompt                    (~1000-2000 tokens)
├─ Tool Definitions                 (~500-2000 tokens, cumulative)
│  ├─ Tool schemas
│  ├─ Tool descriptions
│  └─ Parameter specifications
├─ MCP Server Configs              (~100-500 tokens per server)
├─ Skills Frontmatter              (~200-2000 tokens per skill)
│  ├─ SKILL.md descriptions
│  ├─ Command definitions
│  └─ Usage examples
├─ @import Statements              (~100-500 tokens per import)
├─ CLAUDE.md Instructions          (~500-3000 tokens)
├─ MEMORY.md Context               (~500-5000 tokens)
└─ Session Metadata                (~50-100 tokens)
    ├─ File paths
    ├─ Timestamps
    └─ State markers

TOTAL BASELINE OVERHEAD: 3000-15000 tokens per message
(Varies by setup complexity)
```

### Per-Turn Token Budget (Haiku 4.5)

For a 100K context window:

```
Incoming Message:        5K tokens
System Overhead:         5-10K tokens (ghost tokens)
Available for Work:      ~85K tokens
Output Capacity:         ~5K tokens (response)
Safety Buffer:           ~5K tokens (compaction headroom)
```

As sessions grow and compaction occurs, quality degrades:
- Fresh sessions: 93% accuracy baseline
- Large sessions (500K+ context): 76% accuracy (17% degradation)

## Measurement Engine Details

### measure.py Operations

1. **Phase 1: Quick Audit** (parallel agents)
   ```
   ┌──────────────┐
   │ CLAUDE.md    │ → Auditor (Sonnet) → audit-claudemd-*.json
   │ Auditor      │   {lines, overhead, findings, recommendations}
   └──────────────┘

   ┌──────────────┐
   │ MEMORY.md    │ → Auditor (Sonnet) → audit-memorymd-*.json
   │ Auditor      │   {lines, overhead, findings, recommendations}
   └──────────────┘

   ┌──────────────┐
   │ Skills       │ → Auditor (Sonnet) → audit-skills-*.json
   │ Auditor      │   {count, overhead_per_skill, dormant_list}
   └──────────────┘

   ┌──────────────┐
   │ MCP Servers  │ → Auditor (Sonnet) → audit-mcp-*.json
   │ Auditor      │   {count, tool_overhead, broken_servers}
   └──────────────┘

   ┌──────────────┐
   │ Commands     │ → Auditor (Haiku)   → audit-commands-*.json
   │ Auditor      │   {count, overhead, unused_commands}
   └──────────────┘

   ┌──────────────┐
   │ Settings     │ → Auditor (Sonnet) → audit-settings-*.json
   │ Auditor      │   {overhead, deprecated, optimization_targets}
   └──────────────┘
   ```

2. **Phase 2: Synthesis** (Opus)
   ```
   audit-*.json files → Synthesis Agent (Opus) → optimization-plan.md
                                              → findings.json
                                              → impact-estimates.json
   ```

3. **Phase 3: Dashboard Generation**
   ```
   findings.json → HTML Generator → dashboard.html (interactive visualization)
                               ├─ Per-message overhead chart
                               ├─ Cost estimates (multiple tiers)
                               ├─ Quick wins section
                               ├─ Medium priority section
                               └─ Advanced recommendations
   ```

## Quality Scoring System

### 7-Signal Quality Score (0-100)

1. **Context Fill** (0-15 points)
   - Score based on current context %
   - Lower fill = higher quality (less pressure)
   - Formula: `15 * (1 - context_fill_percent)`

2. **Stale Reads** (0-15 points)
   - Penalizes repeated reads of old information
   - Tracked via read timestamps
   - Formula: `15 * (1 - stale_read_frequency)`

3. **Bloated Results** (0-15 points)
   - Tool results with high noise-to-signal ratio
   - Based on average result size
   - Formula: `15 * (1 - average_bloat_ratio)`

4. **Compaction Depth** (0-15 points)
   - Penalizes multiple recent compactions
   - Each compaction costs accuracy
   - Formula: `15 * (1 - compaction_count / max_threshold)`

5. **Decision Density** (0-15 points)
   - Useful decisions vs. filler conversation
   - Calculated from turn content analysis
   - Formula: `15 * decision_density_ratio`

6. **Duplicates** (0-15 points)
   - Penalizes repeated information
   - Scans transcript for duplicate concepts
   - Formula: `15 * (1 - duplicate_density)`

7. **Agent Efficiency** (0-10 points)
   - Subagent context-to-value ratio
   - Bonus for efficient agent usage
   - Formula: `10 * (value_delivered / context_consumed)`

### Quality Thresholds

- **90-100**: Optimal (fresh session, minimal overhead)
- **70-89**: Good (manageable overhead, full quality)
- **50-69**: Acceptable (increasing overhead, some quality loss)
- **<50**: Poor (critical overhead buildup, recommend compaction)

## Smart Compaction Architecture (4M/4N)

### Pre-Compaction Checkpoint (4M)

When context fill reaches 85-90% (before auto-compact fires):

```
┌─ Capture Phase
├─ Decision State: Save all key decisions to ~/.claude/_checkpoints/decisions-[session-id].json
├─ Working Context: Archive active analysis/code to ~/.claude/_checkpoints/context-[session-id].json
├─ Tool Results: Cache large results >4KB to ~/.claude/_archives/[hash].json.gz
├─ MEMORY.md: Snapshot relevant entries to checkpoint
└─ Continuity Log: Record where conversation was, what's in progress

Checkpoint Size: 500KB-2MB (compressed)
Storage: ~/.claude/_checkpoints/ (survives compaction)
```

### Compaction Event

Claude Code internally compacts (60-70% context loss):
- System prompt reloaded (full reset)
- Tool definitions reloaded
- Skills reloaded
- Most conversation history discarded
- Ghost tokens reset to baseline

### Post-Compaction Restore (4N)

After compaction completes:

```
┌─ Restoration Phase
├─ Load Decision State: Restore decisions-[session-id].json
├─ Restore Working Context: Load context-[session-id].json
├─ Verify Tool Archives: Confirm large results still accessible
├─ Verify MEMORY.md: Reload relevant entries
├─ Check Continuity: Verify decision flow unbroken
├─ Quality Check: Score quality to ensure no degradation
└─ Resume Work: Continue as if compaction didn't happen

Total Restoration Time: 10-30 seconds
Context Cost: ~1-2K tokens (vs. 15-30K if re-running tools)
Quality Impact: Minimal (decisions preserved, logic continues)
```

### Benefits of Smart Compaction

| Metric | Without Smart 4M/4N | With Smart 4M/4N | Benefit |
|--------|-------------------|------------------|---------|
| Context loss | 60-70% of conversation | 60-70% (same) | Same |
| Decision preservation | Lost (must restart) | 100% preserved | Critical |
| Tool re-execution | Yes (costs 10-30K tokens) | No (costs 1-2K) | 10-15x efficiency |
| Quality drop | 15-25% | 0-5% | Quality maintained |
| Continuity | Lost (context gap) | Perfect | No context jump |

## Context Quality Check (4N Details)

Quality score calculation happens post-compaction:

```python
def calculate_quality_score(session_state):
    score = 100

    # Stale Reads (penalize reading old info)
    stale_ratio = count_stale_reads() / total_reads()
    score -= 15 * stale_ratio

    # Bloat (penalize noisy tool results)
    avg_bloat = average_result_bloat_ratio()
    score -= 15 * avg_bloat

    # Compactions (penalize multiple recent ones)
    compaction_penalty = min(compaction_count, max_threshold)
    score -= 15 * (compaction_penalty / max_threshold)

    # Duplicates (penalize repeated information)
    dup_density = calculate_duplicate_density()
    score -= 15 * dup_density

    # Decision Density (bonus for useful work)
    decisions = count_useful_decisions()
    total_turns = total_conversation_turns()
    score += 15 * (decisions / total_turns)

    # Agent Efficiency (bonus for good subagent use)
    agent_value = total_value_from_agents()
    agent_context = total_context_for_agents()
    score += 10 * (agent_value / agent_context)

    return max(0, min(100, score))
```

## Fleet Monitoring Architecture (Daemon)

When multiple sessions report to a central daemon:

```
Session 1  ──┐
Session 2  ──┤
Session 3  ──├─→ Daemon (Port 3477) ──→ Aggregation ──→ Fleet Dashboard
Session 4  ──┤                         Trend Analysis
Session 5  ──┘                         Alerting
                                       Pattern Detection

Daemon tracks:
- Per-session token costs
- Quality trends (7/30/90-day windows)
- Skill usage across fleet
- Cost anomalies (>2x normal)
- Quality drops (>15% degradation)
```

## File Storage Architecture

```
~/.claude/
├── CLAUDE.md                          (User instructions)
├── MEMORY.md                          (Long-term memory)
├── settings.json                      (Configuration)
├── skills/
│   ├── active-skill-1/
│   ├── active-skill-2/
│   └── archived/                      (Archived skills)
│       └── dormant-skill/
├── _backups/
│   └── token-optimizer-[TIMESTAMP]/   (Backup before changes)
│       ├── CLAUDE.md.bak
│       ├── MEMORY.md.bak
│       └── settings.json.bak
├── _checkpoints/                      (Smart Compaction checkpoints)
│   ├── decisions-[session-id].json
│   └── context-[session-id].json
├── _archives/                         (Large tool results)
│   ├── [hash].json.gz
│   ├── [hash].json.gz
│   └── [hash].json.gz
└── _snapshots/                        (Measurement snapshots)
    ├── baseline-before.json
    ├── after-claude-consolidation.json
    └── final-state.json
```

## Error Recovery

### If Agent Timeout Occurs

```
Agent starts → (no response after timeout) → Auditor marked "TIMEOUT"
                                          ↓
                         Try with fallback model (lower cost)
                                          ↓
                         If still fails: Estimate manually
                                          ↓
                         Continue with synthesis using available data
```

### If Compaction Restoration Fails

```
Checkpoint exists but not accessible
    ↓
1. Verify checkpoint file integrity
2. Try manual restore: cp ~/.claude/_checkpoints/decisions-*.json current-session
3. If failed: Resume from last known good state
4. Log failure for review
```

### If Measurement Incomplete

```
Partial data from agents
    ↓
1. Use agent results that completed
2. Synthesize plan from available data
3. Mark recommendations as "estimated" (lower confidence)
4. Retry full audit in next session
```

## Performance Characteristics

| Operation | Duration | Context Cost | Notes |
|-----------|----------|--------------|-------|
| Quick Audit (Phase 1) | 2-5 min | 20-40K tokens | Parallel agents |
| Synthesis (Phase 2) | 1-2 min | 10-20K tokens | Opus synthesis |
| Dashboard Gen (Phase 3) | 30 sec | <1K tokens | Pure HTML/JS |
| Implementation | Variable | 2-10K tokens | Per action |
| Pre-Compaction Checkpoint | 5 sec | <1K tokens | Disk I/O only |
| Post-Compaction Restore | 5-10 sec | 1-2K tokens | Fast restoration |
| Trends Analysis | 1-2 min | 5-10K tokens | Month-long data |

## Integration Points

Token Optimizer integrates with Claude Code via:

1. **Hooks** (SessionStart, PreToolUse, PostToolUse, SessionEnd, PreCompaction, PostCompaction)
2. **CLI Commands** (measure.py scripts)
3. **Filesystem** (CLAUDE.md, MEMORY.md, skills, settings)
4. **Network** (Optional daemon on port 3477)
5. **Backups** (~/.claude/_backups/)
6. **Caching** (Result archiving and retrieval)

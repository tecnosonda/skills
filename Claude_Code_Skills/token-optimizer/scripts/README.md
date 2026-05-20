# Token Optimizer Scripts

This directory contains the Python and JavaScript scripts that power Token Optimizer.

## Core Scripts

### measure.py
Main measurement and analysis engine. Handles:
- Context window detection
- Per-message token tracking
- Ghost token estimation
- Quality scoring (7-signal system)
- Dashboard generation
- Snapshot management
- Trend analysis
- Health checks

**Key Commands:**
```bash
measure.py report              # Current overhead estimate
measure.py snapshot [label]    # Create measurement baseline
measure.py compare             # Calculate savings between snapshots
measure.py dashboard           # Generate interactive HTML dashboard
measure.py quality current     # Score session quality 0-100
measure.py setup-smart-compact # Install compaction hooks
measure.py trends              # Analyze usage patterns (30 days)
measure.py health              # Check system health and running sessions
```

### archive_result.py
Handles automatic archiving of large tool results:
- Monitors tool result sizes
- Archives results >4KB to disk (gzipped)
- Tracks archive metadata
- Enables post-compaction retrieval without re-running

### read_cache.py
Reads Claude Code cache files:
- Accesses cached system prompts
- Reads cached tool definitions
- Retrieves cached skill frontmatter
- Estimates ghost token consumption

### structure_map.py
Maps session structure for analysis:
- Identifies decision points
- Tracks context flow
- Maps tool usage patterns
- Analyzes agent efficiency

### structure_replay.py
Replays session structure after compaction:
- Restores decision state
- Reconstitutes working context
- Validates decision continuity
- Ensures post-compaction consistency

## Support Scripts

### statusline.js
Status line functionality (JavaScript):
- Real-time progress updates
- Agent status tracking
- Token consumption visualization
- Queue management

## Installation Notes

All scripts require Python 3.8+ with these dependencies:
- requests (HTTP calls)
- beautifulsoup4 (parsing)
- tqdm (progress bars)

Install with:
```bash
pip install requests beautifulsoup4 tqdm
```

## Usage Context

These scripts are called by:
1. Token Optimizer skill (CLI interface)
2. Hook system (SessionStart, SessionEnd, etc.)
3. Dashboard generation (interactive HTML)
4. Trend analysis (historical data)

They persist state in:
- `~/.claude/_snapshots/` (measurements)
- `~/.claude/_checkpoints/` (compaction state)
- `~/.claude/_archives/` (tool results)

## Source Repository

Full implementations available at:
https://github.com/alexgreensh/token-optimizer/tree/main/skills/token-optimizer/scripts

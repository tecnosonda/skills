# GodMode References and Resources

## Official Repository

**GitHub:** https://github.com/NoobyGains/godmode
**License:** MIT

## Framework Documentation

The GodMode framework consists of:

### Core Components
- **README.md** — Main documentation and framework overview
- **RELEASE-NOTES.md** — Version history and updates
- **LICENSE** — MIT License terms

### Directory Structure
- `/skills/` — 36 composable skills (organized by category)
- `/agents/` — Agent orchestration and team coordination
- `/commands/` — CLI command definitions
- `/hooks/` — Event hooks (including SessionStart)
- `/lib/` — Utility libraries and helpers
- `/tests/` — Test suite and validation
- `/docs/` — Additional documentation files
- `/scripts/` — Automation and validation scripts

### IDE/Platform Integrations
- `/.claude-plugin` — Claude Code integration manifest
- `/.cursor-plugin` — Cursor IDE plugin configuration
- `/.opencode` — OpenCode platform plugin
- `/.codex` — Codex platform plugin

## Framework Phases (DEFINE → SHIP)

### 1. DEFINE Phase
**Objectives:** Understand requirements, conduct research, create specification

Key concepts:
- Requirements interrogation
- Trade-off analysis
- Reference research from GitHub/design systems
- Specification creation
- User approval requirement

### 2. PLAN Phase
**Objectives:** Decompose work into atomic tasks

Key concepts:
- Atomic task decomposition (2-5 minute execution)
- Exact file paths for changes
- Code snippets (before/after)
- Pass/fail criteria definition
- Executable checklist creation

### 3. EXECUTE Phase
**Objectives:** Implement with quality and verification

Key concepts:
- Fresh subagent delegation (one task per agent)
- Test-driven development (tests first)
- Two-stage reviews (internal QA + peer review)
- Pass/fail criteria verification
- Task isolation and independence

### 4. REVIEW Phase
**Objectives:** Ensure quality and specification compliance

Key concepts:
- Specification compliance verification
- Code quality evaluation
- Severity ranking (CRITICAL/HIGH/MEDIUM/LOW)
- Quality gates enforcement
- Issue documentation

### 5. SHIP Phase
**Objectives:** Deploy verified solution

Key concepts:
- End-to-end testing
- Merge strategy verification
- Workspace cleanup
- Final verification
- Documentation updates

## Execution Patterns

### Direct Execution
When: Single-file changes, config updates, simple refactors
How: Immediate implementation with inline verification

### Delegated Execution
When: Sequential multi-step work with dependencies
How: Sequential subagent execution with per-task reviews

### Parallel Execution
When: Independent work streams (can be done concurrently)
How: Multiple parallel execution contexts with sync points

### Agent Teams
When: Large features, complex architectures, specialized domains
How: Multiple Claude instances collaborating via worktrees

## Quality Gates (Mandatory)

All work must pass these gates before shipping:

- **Lint** — Zero warnings
- **Type Safety** — 100% coverage
- **Test Coverage** — Minimum 80%
- **Security** — Zero critical vulnerabilities
- **Complexity** — Cyclomatic complexity <= 10

## 36 Composable Skills

Skills are organized into 8 categories:

### 1. Workflow Skills
- Phase coordination
- Task management
- Planning and decomposition

### 2. Execution Patterns
- Direct execution strategy
- Delegated execution orchestration
- Parallel execution coordination
- Agent team collaboration

### 3. Quality Review Skills
- Code review automation
- Compliance verification
- Testing strategies
- Security scanning

### 4. Research Skills
- Architecture pattern exploration
- Reference repository searching
- Design system research
- Codebase analysis

### 5. Development Practices
- Test-driven development
- Documentation generation
- Debugging techniques
- Error handling patterns

### 6. Architecture Skills
- System design
- Refactoring strategies
- Design patterns
- Performance optimization

### 7. Infrastructure Skills
- Deployment automation
- Monitoring setup
- CI/CD integration
- Infrastructure as code

### 8. Meta Skills
- Framework evolution
- Custom skill creation
- Configuration management
- Tool integration

## Prime Directives (Immutable Rules)

1. Follow DEFINE → PLAN → EXECUTE → REVIEW → SHIP pipeline
2. Require explicit user approval at DEFINE and REVIEW phases
3. Decompose all work into 2-5 minute atomic tasks
4. Create fresh subagents for isolated task execution
5. Verify all quality gates before shipping

## Cognitive Traps (Anti-Patterns to Avoid)

### Generation Trap
Problem: Immediately generating code without planning
Solution: Always complete PLAN phase before EXECUTE
Cost: Rework, integration failures

### Specification Trap
Problem: Proceeding without explicit written specification
Solution: Complete DEFINE phase with user approval
Cost: Misaligned results, scope creep

### Monolith Trap
Problem: Creating large tasks instead of atomic work
Solution: Decompose into 2-5 minute tasks
Cost: Inability to parallelize, review bottlenecks

### Review Skip Trap
Problem: Assuming code is correct without review
Solution: Enforce two-stage reviews (internal + peer)
Cost: Silent bugs, technical debt accumulation

### Quality Shortcut Trap
Problem: Skipping quality gates for speed
Solution: Enforce all quality gates at EXECUTE phase
Cost: Production incidents, security vulnerabilities

## Installation Methods

### Claude Code (Recommended)
```bash
claude plugin marketplace add NoobyGains/godmode
claude plugin install godmode
```

### Cursor IDE
Via Cursor's plugin marketplace
(See `.cursor-plugin` in repository)

### OpenCode Platform
Via OpenCode extensions
(See `/.opencode` in repository)

### Codex Platform
Via Codex plugin system
(See `/.codex` in repository)

## Getting Started

1. **Install the skill** using your platform's plugin system
2. **Read SKILL.md** in this directory for complete framework details
3. **Start with DEFINE phase** for your next project
4. **Follow the pipeline** through PLAN → EXECUTE → REVIEW → SHIP
5. **Iterate and refine** based on results

## Community and Support

- **Issues** — https://github.com/NoobyGains/godmode/issues
- **Discussions** — https://github.com/NoobyGains/godmode/discussions
- **Pull Requests** — Contributions welcome

## Additional Resources

### Learning Paths
- Framework fundamentals (DEFINE → SHIP phases)
- Execution pattern selection
- Quality gate implementation
- Custom skill development

### Integration Guides
- Git workflow integration
- CI/CD pipeline integration
- Code review process integration
- Monitoring system integration

### Best Practices
- Task decomposition techniques
- Reference research strategies
- Quality gate enforcement
- Team collaboration patterns

---

**Downloaded:** April 5, 2026
**Source:** https://github.com/NoobyGains/godmode
**License:** MIT
**Status:** Ready to use

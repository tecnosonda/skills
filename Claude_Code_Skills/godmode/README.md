# GodMode Skill Installation

This directory contains the **GodMode** AI development framework skill, downloaded from the official repository at https://github.com/NoobyGains/godmode.

## What is GodMode?

GodMode is an engineering framework that structures how AI coding agents approach development work. Instead of immediately generating code, it enforces a disciplined five-phase pipeline:

1. **DEFINE** — Requirements analysis and specification
2. **PLAN** — Decomposition into atomic 2-5 minute tasks
3. **EXECUTE** — Implementation with test-driven development
4. **REVIEW** — Quality gates and specification compliance
5. **SHIP** — End-to-end verification and deployment

## Key Features

- **Gated Pipeline** — Each phase has explicit approval gates
- **Quality Enforcement** — Mandatory lint, type safety, 80% test coverage
- **Reference-First** — Searches existing solutions before coding
- **Atomic Tasks** — Work decomposed into 2-5 minute chunks
- **Two-Stage Reviews** — Internal QA + peer verification
- **Dynamic Routing** — Direct, delegated, parallel, or team execution

## Using GodMode

### Activate the Skill

To enable GodMode for a task, invoke it using the Claude Code skill system:

```bash
/godmode-define "Your project description here"
```

### Basic Workflow

1. **Start Definition Phase**
   ```
   /godmode-define "Build a REST API for user management"
   ```
   GodMode will interrogate requirements and create a specification.

2. **Review and Approve Specification**
   Review the spec provided by GodMode and approve to proceed to planning.

3. **Planning Phase**
   GodMode decomposes work into atomic 2-5 minute tasks with:
   - Exact file paths
   - Code snippets (before/after)
   - Pass/fail criteria

4. **Approve Task Plan**
   Review the plan and approve to start execution.

5. **Execution Phase**
   Tasks execute via fresh subagents with:
   - Test-driven development (tests first)
   - Two-stage reviews (internal + peer)
   - Pass/fail verification per task

6. **Review Phase**
   Quality gates verified:
   - Lint passes
   - Type safety checks
   - Test coverage >= 80%
   - Zero critical vulnerabilities
   - Cyclomatic complexity limits

7. **Shipping Phase**
   End-to-end verification and deployment.

## Framework Components

### Execution Patterns

GodMode automatically selects based on task complexity:

- **Direct** — Single-file changes, config updates
- **Delegated** — Sequential multi-step work
- **Parallel** — Independent work streams
- **Team** — Multiple agents collaborating

### Quality Gates (Non-Negotiable)

- Lint: zero warnings
- Type safety: 100% coverage
- Tests: >= 80% coverage
- Security: zero critical vulnerabilities
- Complexity: cyclomatic <= 10

### Prime Directives

1. Follow DEFINE → PLAN → EXECUTE → REVIEW → SHIP pipeline
2. Require explicit user approval at DEFINE and REVIEW
3. Decompose all work into 2-5 minute atomic tasks
4. Create fresh subagents for isolated task execution
5. Verify all quality gates before shipping

## Cognitive Traps to Avoid

- **Generation Trap** — Don't write code before planning
- **Spec Trap** — Don't proceed without explicit specifications
- **Monolith Trap** — Don't create large tasks (aim for 2-5 min)
- **Review Skip** — Don't skip two-stage reviews
- **Quality Shortcut** — Don't skip quality gates

## Integration with Your Workflow

GodMode works with:
- Git-based version control
- CI/CD pipelines
- Existing code review processes
- TDD practices
- Monitoring and observability systems

## Files in This Directory

- **SKILL.md** — Complete framework specification
- **README.md** — This file
- **REFERENCES.md** — Links to GitHub repository and documentation

## Learning Resources

1. **Repository** — https://github.com/NoobyGains/godmode
2. **Main README** — Framework overview and architecture
3. **Skills Directory** — 36 composable skills organized by category
4. **Documentation** — `/docs` folder in repository

## Next Steps

1. Review the **SKILL.md** file for complete framework details
2. Start with `/godmode-define` for your next project
3. Follow the approved plan through to shipping
4. Iterate and refine based on results

## Support

For issues, feature requests, or contributions:
- **GitHub** — https://github.com/NoobyGains/godmode
- **Issues** — Report bugs and request features
- **Discussions** — Community discussions and Q&A

---

**Installed:** April 5, 2026
**Version:** Latest from main branch
**License:** MIT

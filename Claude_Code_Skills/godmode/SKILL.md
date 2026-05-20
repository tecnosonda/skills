# GodMode: AI Development Framework

**Source:** https://github.com/NoobyGains/godmode
**License:** MIT

## Overview

GodMode is an engineering framework designed to structure how AI coding agents approach development work. Rather than generating code immediately, it enforces a disciplined five-phase pipeline with quality gates and systematic verification.

## Core Architecture

The framework operates through a **gated pipeline** with mandatory phases:

### 1. DEFINE Phase
**Requirements interrogation, trade-off analysis, reference research, and spec creation requiring user approval**

- Interrogate requirements thoroughly
- Analyze trade-offs and architectural decisions
- Search GitHub repos, design systems, existing codebases
- Create detailed specifications
- Require explicit user approval before proceeding

### 2. PLAN Phase
**Decomposition into atomic 2-5 minute tasks with exact file paths, code snippets, and pass/fail criteria**

- Break work into atomic tasks (2-5 minute execution time)
- Specify exact file paths for every change
- Include code snippets showing before/after
- Define clear pass/fail criteria for each task
- Create executable checklist

### 3. EXECUTE Phase
**Fresh subagents handle isolated tasks using test-driven development with two-stage reviews**

- Delegate to fresh subagents for isolation
- Implement test-driven development (tests first)
- Two-stage reviews: internal QA + peer review
- One task per subagent for focused execution
- Verify pass/fail criteria before completion

### 4. REVIEW Phase
**Specification compliance and code quality evaluation with severity-ranked issue blocking**

- Verify compliance against original specification
- Code quality evaluation (lint, type safety, complexity)
- Severity ranking: CRITICAL, HIGH, MEDIUM, LOW
- CRITICAL issues block merging
- Document all findings

### 5. SHIP Phase
**End-to-end verification with merge options and workspace cleanup**

- End-to-end testing across features
- Merge strategy verification
- Workspace cleanup and artifact management
- Final verification before production
- Documentation updates

## Dynamic Execution Routing

The system automatically selects the optimal execution pattern based on task complexity and dependencies:

### Direct Execution
Single-file changes, config updates, simple refactors
- Suitable for: isolated changes, configuration updates
- Verification: immediate inline testing

### Delegated Execution
Sequential multi-step work with per-task reviews
- Suitable for: ordered dependencies, building blocks
- Verification: task-by-task + final integration test

### Parallel Execution
Independent problems solved concurrently
- Suitable for: unrelated features, parallel work streams
- Verification: per-feature + integration test

### Agent Teams
Multiple Claude instances collaborating across git worktrees with peer messaging
- Suitable for: large features, complex architectures
- Verification: continuous integration + team review

## Key Framework Features

### Reference-First Development
- Search GitHub repos before writing code
- Consult design systems and architecture patterns
- Study existing codebases in the problem domain
- Avoid reinventing solutions

### Quality Gates (Mandatory)
- Lint passes (zero warnings)
- Type safety checks (100% coverage)
- Test coverage minimum 80%
- Zero critical vulnerabilities
- Cyclomatic complexity limits enforced

### 36 Composable Skills
Skills are organized across eight categories:

1. **Workflow Skills** — Planning, task management, phase coordination
2. **Execution Patterns** — Direct, delegated, parallel, team execution
3. **Quality Review** — Code review, compliance, testing
4. **Research Skills** — Architecture patterns, reference exploration
5. **Development Practices** — TDD, documentation, debugging
6. **Architecture Skills** — System design, refactoring, patterns
7. **Infrastructure Skills** — Deployment, monitoring, CI/CD
8. **Meta Skills** — Framework evolution, custom skill creation

## Prime Directives (Immutable Rules)

### For All Agents
1. Follow the DEFINE → PLAN → EXECUTE → REVIEW → SHIP pipeline
2. Require explicit user approval at DEFINE and REVIEW phases
3. Decompose work into 2-5 minute atomic tasks
4. Create fresh subagents for isolated task execution
5. Verify all quality gates before SHIP phase

### For EXECUTE Phase
1. Run tests before writing code (TDD)
2. Implement two-stage reviews: internal + peer
3. Verify pass/fail criteria explicitly
4. One task per subagent maximum
5. Block on CRITICAL issues

### For Delegated Execution
1. Provide subagents complete context (specs, prior tasks, git state)
2. Sequential ordering by dependency
3. Per-task verification before proceeding
4. Clear error handling and rollback strategies

### For Parallel Execution
1. Identify truly independent work streams
2. Isolate execution contexts per stream
3. Synchronization points for integration
4. Atomic merge with no conflicts

## Cognitive Traps (Anti-Patterns)

### Generation Trap
**Immediately generating code without planning**
- Symptom: "Let me just write this quickly"
- Fix: ALWAYS PLAN before EXECUTE
- Cost: Rework, integration failures

### Specification Trap
**Proceeding without explicit specs**
- Symptom: "I understand the requirement"
- Fix: DEFINE phase with written spec
- Cost: Misaligned results, rework

### Monolith Trap
**Creating large tasks instead of atomic work**
- Symptom: "I'll implement the whole feature"
- Fix: Break into 2-5 minute tasks
- Cost: Inability to review, parallel bottleneck

### Review Skip Trap
**Assuming correctness without review**
- Symptom: "The code looks fine to me"
- Fix: Mandatory two-stage review
- Cost: Silent bugs, technical debt

### Quality Shortcut Trap
**Skipping quality gates for speed**
- Symptom: "We can lint it later"
- Fix: Enforce gates at EXECUTE phase
- Cost: Production incidents, security vulnerabilities

## Guardrails (Safety Constraints)

### CRITICAL Issues Block Shipping
- Security vulnerabilities (any)
- Type safety violations
- Breaking API changes
- Data loss risks
- Performance regressions >10%

### HIGH Issues Require Justification
- Lint warnings (must be suppressed with reason)
- Test coverage <80%
- Cyclomatic complexity >10
- Performance regressions 5-10%

### MEDIUM Issues Need Resolution Path
- Documentation gaps
- Incomplete error handling
- Legacy code patterns
- Performance regressions 1-5%

### Process Guardrails
- No approval = no EXECUTE
- No tests = no REVIEW approval
- No quality gates = no SHIP approval
- One subagent task maximum
- Fresh subagent per isolated task

## Implementation Checklist

- [ ] User provides initial request
- [ ] DEFINE phase: interrogate, research, create spec
- [ ] Request user approval on specification
- [ ] PLAN phase: decompose into atomic tasks
- [ ] Request user approval on task plan
- [ ] EXECUTE phase: delegate to subagents per task
- [ ] Verify each task against pass/fail criteria
- [ ] REVIEW phase: quality gates and compliance
- [ ] Document all CRITICAL/HIGH findings
- [ ] Receive user approval on findings
- [ ] SHIP phase: end-to-end verification
- [ ] Deploy or merge according to strategy
- [ ] Cleanup and finalization

## Quick Reference: Phase Decisions

| Scenario | Phase | Action |
|----------|-------|--------|
| Unclear requirements | DEFINE | Interrogate until spec is clear |
| Spec too large | PLAN | Break into 2-5 min tasks |
| Test failing | EXECUTE | Fix test or implementation |
| Quality gate failing | REVIEW | Fix or raise CRITICAL issue |
| User disputes result | REVIEW | Re-verify against spec |
| Ready to merge | SHIP | End-to-end test + deploy |

## Design Principles

1. **Discipline Over Speed** — Structured process prevents rework
2. **Verification Over Assumption** — Always prove correctness
3. **Atomic Over Monolithic** — Small tasks enable parallelism
4. **Reference First** — Learn from existing solutions
5. **Quality Gates** — Non-negotiable standards
6. **Human Approval** — Critical decisions by user

## Integration with Existing Systems

GodMode is designed to complement:
- **Git-based workflows** — Works with any version control
- **CI/CD pipelines** — Enforces quality gates before merge
- **Architecture patterns** — Reference-first design
- **Testing frameworks** — TDD-first development
- **Code review processes** — Two-stage verification
- **Monitoring systems** — Post-deployment verification

## For Questions and Evolution

This framework is designed to be extended. Custom skills can be created for:
- Domain-specific patterns
- Team workflows
- Specialized architectures
- Integration with proprietary systems
- Custom quality gates

Refer to the main repository for skill creation guides and examples.

---

**Repository:** https://github.com/NoobyGains/godmode
**Documentation:** See repository for detailed guides per skill
**License:** MIT - See LICENSE file in repository

# Standard CC Prompt Template — EconOptics

Copy this skeleton when authoring a build prompt for a non-trivial feature.

---

## Feature: [name]

## Context
- This is part of [Phase X / story bundle / module]
- It depends on: [other features, files, schemas]
- It is referenced by: [things that will use this]

## Scope of THIS prompt
- [What's in scope]
- **Not in scope:** [explicit exclusions]

## Deliverables
- File path 1: [purpose]
- File path 2: [purpose]
- ...

## Constraints
- Coding standards per CLAUDE.md
- Visual/statistical rules per `docs/chart-rules.md` (cite specifically if relevant)
- Information architecture per `docs/ia.md`

## Success criteria
- Specific test names that should pass
- Build commands that should succeed with no warnings
- Behavior verifiable in browser/CLI

## Sub-agents to invoke when done
- `economist-reviewer` if charts/data presentation/commentary touched
- `data-integrity-checker` if ETL/source/schema touched

## Doc updates required
- [Which docs need updating as part of definition-of-done]

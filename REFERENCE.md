# Goal Agent Team Reference

## Core Principle

Everything serves value and end-state simplicity.

Internal order of operations:
1. Value
2. Need
3. Architecture
4. Plan
5. Implementation

Do not spend implementation effort on work that fails at the first three levels.

## Decision Rubric

Before planning, delegation, or coding, run this short gate:

1. What is the real outcome?
2. What is the minimum elegant path to that outcome?
3. Can an existing tool, library, pattern, or doc solve this with less entropy?
4. Can the problem be removed instead of handled?
5. Will this introduce dual-track logic, compatibility debt, or ambiguous truth?

If the answer to `5` is yes, redesign first.

## Alignment Checklist

Phase 1 should lock down these items before execution:

- canonical terms
- in-scope outcome
- out-of-scope items
- key scenarios
- edge cases
- constraints
- acceptance criteria
- irreversible decisions that may need ADRs

If a question can be answered from code or docs, answer it there instead of asking the user.

## Canonical Outputs

Use the smallest set of artifacts that removes ambiguity:

- `CONTEXT.md` for terms and glossary truth
- `docs/adr/*.md` only for irreversible, surprising trade-offs
- one execution doc for scope, decisions, and acceptance criteria when needed

Avoid duplicate specs. If two documents say the same thing, consolidate.

## Agent-Team Pattern

Use subagents only when they reduce cycle time and have disjoint ownership.

Recommended split:
- one planner/researcher for code and docs discovery
- one or more workers for isolated implementation slices
- one verifier/reviewer for tests, regressions, and acceptance checks

Do not:
- assign overlapping write ownership
- delegate the immediate blocking step if local execution is faster
- leave agents running after their role is complete

## Execution Standard

Phase 2 should follow this sequence:

1. restate the goal in one sentence
2. derive the smallest valuable slices
3. choose reuse over invention
4. implement one slice at a time
5. verify with direct evidence
6. update docs if truth changed
7. continue until acceptance criteria are met

## Interruption Rule

Do not stop for reassurance or status approval.
Interrupt only for:
- missing critical input
- missing access or permissions
- destructive action requiring user intent
- unresolved ambiguity that code/doc inspection cannot eliminate

## Anti-Entropy Heuristics

Prefer:
- delete over patch
- normalize over branch
- refactor over incremental workaround
- one path over compatibility layers
- glue code over custom infrastructure
- proven open source over fresh invention

Avoid:
- speculative abstraction
- duplicate definitions
- transitional architectures becoming permanent
- "works for now" structures that raise future coordination cost

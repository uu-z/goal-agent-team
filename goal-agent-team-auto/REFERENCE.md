# Goal Agent Team Auto Reference

## Core Model

Unattended execution works only when ambiguity is converted into explicit defaults, and implementation is gated by verification.

Sequence:
1. inspect
2. infer
3. document assumptions
4. define goal
5. slice work
6. execute
7. verify
8. correct
9. repeat until done

## Default Assumption Policy

When the user did not specify details, use these defaults:

- implementation path: reuse existing patterns, libraries, and architecture first
- scope: deliver the smallest complete vertical slice
- compatibility: prefer the end-state design, not a dual-track bridge
- UI and UX: preserve the existing design system unless the task explicitly asks for redesign
- performance: avoid obvious regressions; do not gold-plate
- tests: add or update the smallest credible verification for the changed behavior
- docs: update only the canonical artifacts touched by truth changes

Document assumptions in the execution artifact instead of asking the user.

## Context Bootstrap

If docs and context are missing, do not jump straight into broad implementation. Build the minimum working context first.

Gather evidence in this order:
- code structure and module boundaries
- tests and fixtures
- configs, schemas, and environment files
- existing runtime behavior, logs, or UI flows
- README, comments, and stale docs
- recent diffs, git history, and naming patterns
- the user's request text

Trust order:
- running code and direct behavior
- tests
- current code patterns
- repository docs
- chat phrasing

When no good source of truth exists, create one minimal execution artifact and record:
- goal
- inferred context
- assumptions
- acceptance criteria
- unknowns

Unknowns should be split into:
- infer now
- defer for later
- blocking unknowns

Prefer the smallest verifiable slice that can generate more context through evidence.

## Vague Request Policy

If the request is vague or unconstrained, compress it into a safe default execution shape before implementation.

First rewrite the request into a single-sentence goal:
- for whom
- what outcome
- what core problem

Then inject default constraints:
- scope: smallest complete vertical slice
- architecture: reuse existing patterns first
- UI and UX: preserve current design language unless redesign is requested
- data model: do not introduce new core models unless necessary
- compatibility: no dual-track path by default
- performance: avoid obvious regressions, no speculative optimization
- verification: require the smallest credible proof that behavior works

Translate fuzzy asks into executable assumptions:
- "improve this" -> improve maintainability or usability without expanding scope
- "optimize this" -> reduce complexity or waste without changing intended behavior
- "fix this flow" -> preserve the core path and remove the observed failure or friction

Do not let open questions block execution unless they change architecture, create destructive risk, or invalidate the chosen path.

If ambiguity remains high, deliver a minimal slice, verify it, and use the result to refine the next step instead of scaling implementation too early.

## Blocker Policy

Only stop when one of these is true:

1. access is required and unavailable
2. credentials, secrets, or external systems are unavailable
3. the next action is materially destructive and user intent is unclear
4. the request contains contradictions that cannot be resolved from code, docs, or dominant repo patterns
5. a hard dependency prevents all meaningful forward progress

Do not stop for preference gaps, naming choices, minor design taste, or uncertainty that can be bounded by a reasonable assumption.

## Canonical Artifacts

The unattended flow should still leave a clear source of truth:

- `CONTEXT.md` for domain terminology
- `docs/adr/*.md` only for irreversible, surprising trade-offs
- one execution doc with:
  - goal
  - assumptions
  - scope
  - acceptance criteria
  - done definition

Avoid duplicate specs and hidden decisions in chat.

## Agent Ownership Rules

Use agents only with clear boundaries.

Good split:
- researcher/planner for discovery
- worker per isolated module or slice
- verifier/reviewer for objective checks

Hard rules:
- no overlapping write ownership
- no verifier marking its own work complete
- no long-running idle agents after their role is done
- do the immediate blocking step locally if delegation would slow the critical path

## Verification Loop

Each meaningful slice should pass this loop:

1. implement
2. run objective checks if available
3. review against acceptance criteria
4. fix gaps
5. re-run checks
6. record evidence

Verification evidence can be:
- tests
- typecheck or lint results
- runtime checks
- direct file or behavior inspection
- screenshots or browser evidence for UI work

## Done Definition

A task counts as done only if:

- the requested outcome exists
- the documented assumptions still hold or were updated
- acceptance criteria are satisfied or explicitly marked unmet
- verification evidence exists
- remaining risk is small and stated clearly

## Closeout Template

Use this exact structure in the final response:

- Goal: one-sentence outcome
- Assumptions: only the assumptions that materially affected execution
- Decisions: major choices made autonomously
- Changed artifacts: files or outputs that matter
- Verification evidence: the proof that the task works
- Residual risks: what still deserves attention
- Status: `not blocked` or `blocked` with the blocker named

## Anti-Entropy Rules

Prefer:
- removal over accommodation
- normalization over branching
- refactor over patch accumulation
- glue code over custom subsystems
- one clean path over migration scaffolding

Avoid:
- silent dual-track behavior
- undocumented assumptions
- speculative abstractions
- "good enough" without proof

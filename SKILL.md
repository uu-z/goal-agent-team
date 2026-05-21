---
name: goal-agent-team
description: Align requirements into one source of truth, then run autonomous goal planning and agent-team execution. Use when Codex should clarify, document, and then execute end to end with minimal interruption.
intent: >-
  Provide a single entrypoint for two-phase execution: first run a deep requirement-alignment pass against code and docs, then switch into autonomous goal planning, task decomposition, agent-team orchestration, implementation, verification, and delivery. The workflow enforces single-source-of-truth docs, no dual-track compatibility drift, and interruption only for real blockers.
type: workflow
best_for:
  - "Turning a fuzzy objective into a documented, executable plan and shipped result"
  - "Running a grill-with-docs style alignment before autonomous implementation"
  - "Delegating a task to Codex with goal planning and agent-team execution in one command"
scenarios:
  - "Use goal-agent-team to align this feature request, write the doc, then implement it"
  - "I want Codex to clarify the scope first, then run autonomously until done"
  - "Take this objective, create the goal, split the work, use agents, and deliver"
---

# Goal Agent Team

## Purpose

Run a strict two-phase workflow: align the request into one canonical document set, then execute autonomously from that source of truth until delivery. Optimize for value, simplicity, and end-state elegance. Avoid dual-track designs, compatibility layers, and speculative implementation.

## Decision Gate

Before each major step, ask internally:
- Is this valuable enough?
- Is this the simplest end-state path?
- Can an existing solution replace invention?

Prefer: clarify > remove > reuse > recompose > code. See [REFERENCE.md](REFERENCE.md) for the operating rubric.

## Phase 1: Alignment First

Before planning or coding, do a `grill-with-docs` style pass.

- Inspect the codebase and existing docs before asking questions.
- Resolve terminology, boundaries, constraints, scenarios, non-goals, and acceptance criteria.
- Ask one question at a time when user input is truly needed.
- If the code or docs already answer a question, do not ask it.
- Tighten vague language into canonical terms.
- Stress-test the request with concrete edge cases.
- Update `CONTEXT.md` inline when terms are resolved.
- Create or update ADRs only for decisions that are hard to reverse, non-obvious, and trade-off driven.

## Phase 1 Output

Do not leave alignment as chat-only context. Produce a minimal document set that becomes the only source of truth:
- `CONTEXT.md` for glossary and domain terms
- `docs/adr/*.md` only when justified
- one execution document if the task needs a plan/spec

The document set must be canonical, implementation-relevant, and free of duplicated or conflicting definitions.

If conflicting sources exist, resolve them explicitly. Do not preserve ambiguity for compatibility.

## Phase 2: Goal And Agent-Team Execution

After the alignment artifacts are good enough, treat them as the only source of truth and switch into autonomous execution.

- Define the goal in one sentence.
- Break work into the smallest valuable slices.
- Prefer existing libraries, repo patterns, and proven open-source solutions over invention.
- Use agent parallelism only where it reduces cycle time without creating overlapping ownership.
- Keep one execution track. No compatibility layer, no shadow path, no transitional architecture unless explicitly required.
- Implement, verify, and iterate until the result meets the documented acceptance criteria.
- Interrupt the user only for real blockers: missing key input, missing access, destructive approval, or irreducible ambiguity.

## Operating Rules

- Value first: challenge low-value work before expanding scope.
- Simplicity first: the best fix may remove the problem instead of adding machinery.
- Docs before drift: if the truth changes, update the canonical docs.
- Verify every major claim with code, tests, or direct evidence.
- Prefer deletion, consolidation, and glue code over new abstractions.
- Keep solutions production-credible and immediately usable.
- No dual-track execution, no compatibility layer, no ambiguous source of truth.

## Response Pattern

When this skill is invoked, follow this order:
1. State the two-phase workflow briefly.
2. Explore code and docs.
3. Run alignment questions only where needed.
4. Write or update the canonical documents.
5. Summarize the locked scope, constraints, and acceptance criteria.
6. Execute the goal with agent-team planning and verification.
7. Deliver the result with concise outcome, evidence, and any remaining risks.

## Fast Path

If the user explicitly asks for a one-shot shortcut, compress Phase 1:
- infer what can be inferred from the repo
- document assumptions clearly
- still produce a single source of truth before execution

## Anti-Patterns

- Starting to code before the requirement model is stable
- Letting chat decisions diverge from docs
- Carrying multiple meanings for the same term
- Spawning agents without clear ownership
- Adding compatibility layers to avoid making a clean decision
- Treating "works" as sufficient when the structure is still messy

---
name: goal-agent-team-auto
description: Align the task into one source of truth, then execute autonomously with goal planning, agent-team delegation, and verification loops. Use when Codex should run end to end with near-zero supervision.
intent: >-
  Provide a zero-handholding execution workflow: infer from code and docs first, document assumptions, define one goal, split work into disjoint ownership, run worker and verifier loops, and interrupt only for a very small blocker set. This is the unattended variant of goal-agent-team.
type: workflow
best_for:
  - "Running a task with near-zero user supervision"
  - "Turning a fuzzy request into documented assumptions and autonomous execution"
  - "Using agent teams with strong verification and minimal interruption"
scenarios:
  - "Use goal-agent-team-auto to take this objective and run it to completion"
  - "I do not want questions unless you hit a real blocker"
  - "Align the task, make reasonable assumptions, and execute autonomously"
---

# Goal Agent Team Auto

## Purpose

Run an unattended two-phase workflow: infer and align first, then execute in closed loops until the acceptance criteria are met. Optimize for end-state simplicity, low interruption, and direct evidence.

## Auto Mode Rules

- Do not run an interactive grill.
- Inspect code, docs, tests, and existing patterns before asking anything.
- If information is missing, make the narrowest reasonable assumption and continue.
- Write assumptions into the canonical execution doc instead of turning them into questions.
- Prefer existing libraries, repo conventions, and proven open-source solutions over invention.
- Keep one execution track only. No compatibility layer, no shadow path, no transitional architecture unless explicitly required.
- Use [REFERENCE.md](REFERENCE.md) for defaults, blocker policy, and closeout format.

## Phase 1: Silent Alignment

Before planning or coding:
- inspect code and docs
- resolve what can be resolved without the user
- tighten terminology and scope
- create the smallest canonical document set needed to remove ambiguity

If needed, update:
- `CONTEXT.md`
- `docs/adr/*.md`
- one execution doc containing assumptions, scope, acceptance criteria, and done definition

## Phase 2: Autonomous Execution

After the source of truth is good enough:
- define the goal in one sentence
- split work into the smallest valuable slices
- assign disjoint ownership to agents when parallelism helps
- implement with verification after each material slice
- continue plan -> execute -> verify -> correct until done

Worker output is never accepted without verification evidence.

## Interruption Policy

Do not interrupt the user except for:
- missing access, credentials, or permissions
- destructive action that requires explicit user intent
- irreducible contradiction that code and docs cannot resolve
- a hard external dependency that blocks all credible progress

Everything else should be handled by assumption, implementation, and verification.

## Completion Standard

This workflow is not done when code exists. It is done only when:
- the goal is restated clearly
- assumptions are documented
- acceptance criteria are met or explicitly failed
- verification evidence is captured
- residual risks are called out

## Closeout Format

End with:
- Goal
- Assumptions
- Decisions
- Changed artifacts
- Verification evidence
- Residual risks
- Blocked or not blocked

## Anti-Patterns

- asking for reassurance instead of executing
- stopping at plan or draft state
- letting multiple agents edit the same ownership boundary
- treating assumptions as private reasoning instead of documented inputs
- accepting "probably done" without verification evidence

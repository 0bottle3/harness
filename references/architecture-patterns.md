# Architecture Patterns

Use this file when choosing how a Codex harness should split work.

## Table of Contents

1. Pipeline
2. Fan-Out/Fan-In
3. Specialist Pool
4. Draft-Review
5. Supervisor
6. Layered Delegation
7. Selection Heuristics

## Pipeline

Use for sequential work where each step depends on the previous output.

Best for:
- docs generation from code inspection
- feature delivery from design to build to QA
- migration plans with ordered phases

Core roles:
- planner
- implementer
- verifier

Avoid when independent work can happen in parallel.

## Fan-Out/Fan-In

Use for parallel tracks that can be explored independently and then merged.

Best for:
- code review across architecture, security, and performance
- research from multiple sources
- large audits across separate folders

Core roles:
- coordinator
- multiple specialists
- synthesizer

Avoid when outputs are tightly coupled at every step.

## Specialist Pool

Use when the harness should choose one or two experts depending on the request.

Best for:
- mixed repo support across frontend, backend, infra, data
- operational help desks
- issue triage flows

Core roles:
- router
- specialists with narrow scopes

Avoid when every specialist is always needed.

## Draft-Review

Use when output quality improves from an explicit second pass.

Best for:
- content generation
- code changes with policy checks
- PR summaries and release notes

Core roles:
- drafter
- reviewer
- optional reviser

Avoid when turnaround matters more than polish.

## Supervisor

Use when the work requires dynamic task assignment and ongoing coordination.

Best for:
- long-running product work
- mixed implementation and analysis
- cases where the next task is unknown until earlier results appear

Core roles:
- supervisor
- workers
- final integrator

In Codex, prefer this as a documented runbook unless the user explicitly requests live delegated agents.

## Layered Delegation

Use when the work naturally decomposes into strategy, subsystem, and task levels.

Best for:
- platform migrations
- multi-service refactors
- broad transformation programs

Core roles:
- architect
- area leads
- task-level operators

Avoid for small repositories or short requests.

## Selection Heuristics

Choose by answering these questions:

1. Is the work ordered from step to step
Use `Pipeline`.

2. Can multiple tracks run independently
Use `Fan-Out/Fan-In`.

3. Will requests vary and need different experts each time
Use `Specialist Pool`.

4. Is quality control the main risk
Use `Draft-Review`.

5. Will coordination decisions change during execution
Use `Supervisor`.

6. Is the scope large enough for nested ownership
Use `Layered Delegation`.

Default to the simplest pattern that preserves clarity.

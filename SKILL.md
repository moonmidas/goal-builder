---
name: goal-builder
description: Use when a user wants to turn a broad objective into a Codex /goal prompt, long-running agent loop, measurable success target, experiment plan, evaluation harness, or persistent progress-tracking files.
---

# Goal Builder

## Purpose

Goal Builder converts an ambition into an agent-operable loop: a measurable target, a fast feedback mechanism, explicit constraints, and persistent state files the agent can update across long runs.

Use it before starting `/goal`, autonomous coding loops, optimization passes, research experiments, model/eval work, large refactors, or any task where "done" is ambiguous.

## Core Workflow

1. Clarify the outcome.
   - If the goal, scope, success metric, or constraints are unclear, ask concise questions before drafting.
   - Prefer a measurable target over a vibe: percentage, count, checklist completion, test pass condition, benchmark threshold, acceptance criteria, or explicit deliverable.

2. Convert the outcome into a stop condition.
   - Good: "Reduce `renderReport()` p95 runtime by at least 20% on `bench/report.ts`, while `npm test` and `npm run typecheck` pass."
   - Weak: "Make the report code better."
   - If success is qualitative, create a checklist and define completion as all applicable items checked.

3. Define the feedback loop.
   - Identify the fastest reliable scoring command or inspection method.
   - Prefer focused tests, reduced datasets, small fixtures, synthetic benchmarks, snapshot checks, screenshots, or eval subsets before full expensive runs.
   - Include when to run the full validation suite.

4. Create tracking files when the user wants a prepared workspace.
   - `GOAL.md`: final goal prompt, stop condition, constraints, validation commands.
   - `PLAN.md`: current strategy and next milestones.
   - `EXPERIMENTS.md`: curated log of attempts and results.
   - `EXPERIMENT_NOTES.md`: chronological working notes.
   - `CHECKLIST.md`: measurable acceptance checklist when needed.

5. Draft the `/goal` prompt.
   - Include target, constraints, feedback loop, tracking files, logging expectations, and stopping rules.
   - Tell the agent to keep attempts focused on the goal and update state files after meaningful actions.

6. Review for loop safety.
   - The loop should know what to optimize, how to measure progress, what it must not break, where to persist state, and when to stop.
   - If any of those are missing, revise before launching.

## Tracking File Rules

- `PLAN.md` is for stable strategy, not every thought.
- `EXPERIMENTS.md` is the source of truth for what was tried, why, result, evidence, and decision.
- `EXPERIMENT_NOTES.md` is scratchpad-style chronology for auditability.
- `CHECKLIST.md` turns fuzzy quality bars into countable progress.
- Keep files clean and current. Remove stale tasks or mark them superseded instead of letting contradictory instructions accumulate.

## Output Format

When preparing a goal, return:

1. **Goal**: one precise sentence.
2. **Stop Condition**: measurable completion rule.
3. **Constraints**: what must remain true.
4. **Feedback Loop**: fast command or inspection method plus full validation.
5. **State Files**: which files to create or update.
6. **Goal Prompt**: ready-to-run `/goal ...` text.

If asked to create the files, use the templates in `references/tracking-templates.md`.

## Common Mistakes

- Optimizing for "better" without defining better.
- Using slow production-scale validation as the only feedback loop.
- Letting the agent rely on conversation memory during long runs.
- Logging every raw observation in `EXPERIMENTS.md` instead of keeping it curated.
- Forgetting constraints such as "do not change public APIs," "preserve technical content," or "no test regressions."

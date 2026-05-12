# Goal Builder Tracking Templates

Use these templates when creating persistent state files for a long-running Codex goal.

## GOAL.md

````markdown
# Goal

## Target

[One measurable sentence describing the desired outcome.]

## Stop Condition

The goal is complete when:

- [ ] [Measurable criterion 1]
- [ ] [Measurable criterion 2]
- [ ] [Required validation passes]

## Constraints

- [Constraint that must remain true]
- [Regression boundary]
- [Scope boundary]

## Feedback Loop

Fast check:

```bash
[fast command]
```

Full validation:

```bash
[full validation command]
```

## State Files

- `PLAN.md`: strategy and next milestones.
- `EXPERIMENTS.md`: curated attempts and evidence.
- `EXPERIMENT_NOTES.md`: chronological notes.
- `CHECKLIST.md`: acceptance checklist, if applicable.
````

## PLAN.md

```markdown
# Plan

## Current Strategy

[High-level strategy the agent is following.]

## Milestones

- [ ] [Milestone 1]
- [ ] [Milestone 2]
- [ ] [Milestone 3]

## Current Next Step

[Single next action.]

## Open Questions

- [Question or assumption that may affect the plan]
```

## EXPERIMENTS.md

```markdown
# Experiments

| ID | Hypothesis | Change | Evidence | Result | Decision |
| --- | --- | --- | --- | --- | --- |
| E001 | [What might improve the score] | [What changed] | [Command/output/metric] | [Pass/fail/metric] | [Keep/revert/iterate] |
```

## EXPERIMENT_NOTES.md

```markdown
# Experiment Notes

## [YYYY-MM-DD HH:MM] [Short heading]

- Observation: [What was noticed]
- Action: [What was done]
- Result: [What happened]
- Next: [Immediate next step]
```

## CHECKLIST.md

```markdown
# Checklist

Progress: 0 / [N]

- [ ] [Concrete acceptance rule]
- [ ] [Concrete acceptance rule]
- [ ] [Concrete acceptance rule]
```

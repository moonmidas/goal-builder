# Goal Builder

Goal Builder is a Codex skill for turning broad objectives into measurable, long-running agent goals.

It helps Codex prepare:

- a precise goal and stop condition
- constraints and regression boundaries
- a fast feedback loop
- persistent tracking files such as `GOAL.md`, `PLAN.md`, `EXPERIMENTS.md`, `EXPERIMENT_NOTES.md`, and `CHECKLIST.md`
- a ready-to-run `/goal` prompt

## Install

Point Codex at this repository URL as a skill source, or copy the `goal-builder` skill folder into your Codex skills directory.

## Use

Ask Codex something like:

```text
Use Goal Builder to turn this into a /goal prompt: reduce dashboard load time without breaking existing tests.
```

## Files

- `SKILL.md`: core skill instructions
- `agents/openai.yaml`: Codex UI metadata
- `references/tracking-templates.md`: templates for goal-tracking files


---
name: task-observer
description: "Observe repeated work in coding-agent sessions, log the evidence, and propose new or improved skills, only with user approval. Use at session start and during a weekly review, or when the user repeats a task, corrects the agent, restates a preference, or asks what could become a skill. Semi-automatic by design: it observes and proposes, it never silently rewrites a skill."
---

# task-observer

The more you use it, the better its proposals get — because it collects evidence of repetition, not because it silently changes your setup.

## Honest limits (read first)

- This is **not** a background daemon and **not** fully automatic. There is no published Cursor-native observer that watches silently and writes new skills on its own.
- It works only when it is loaded in the session. That is why activation (below) matters: installing the skill alone does nothing.
- **Nothing touches a skill until the user approves it.** Every change is staged as a draft first.
- The mature upstream version of this idea is `task-observer` in `rebelytics/one-skill-to-rule-them-all` (its README reports 2,600+ observations across 88 skills, author-reported and not verified here; licensed CC BY 4.0, and no text from it is copied into this skill). Install it with `npx skills add rebelytics/one-skill-to-rule-them-all --skill task-observer` if you prefer the upstream skill to this local adaptation. Its activation docs are Claude-Code-centric (`CLAUDE.md`); the Cursor adaptation below is the equivalent for this repo.

## When to use

- At the start of a session: check the observation log for anything ready to review.
- When the user repeats a task, a workflow, or the same kind of fix for the second time.
- When the user corrects an answer, restates a preference, or points out that an existing skill is missing or wrong.
- When the user asks "what could become a skill?" or "review my observations".

## 1. Activation (required — installing alone is not enough)

Add this block to the project's `AGENTS.md` (Cursor's equivalent of `CLAUDE.md`), or to a path-scoped `.cursor/rules/` file if the observation should apply to one area only:

```markdown
## Task observer

At the start of each session, load the `task-observer` skill and check
`skill-observations/observation-log/` for unreviewed observations.
During the session, note repeated tasks, corrections, and preferences
as observations (see that skill). Never modify a skill without
explicit user approval. Never log code or data from a project the
user has excluded from AI assistance.
```

If Cursor offers a session-start hook (`/create-hook`, `hooks.json`), wire the same reminder there. If no hook is available, the `AGENTS.md` block above is the activation mechanism — keep it short so it costs few tokens every session.

## 2. What counts as an observation

Log an observation when you see **2 or more instances** of the same thing. One instance is not a pattern — logging it would over-fit to a one-off.

Log:
- A task or workflow repeated with the same steps.
- The same kind of error fixed the same way twice.
- A correction to an answer, or a preference restated.
- A gap in an existing skill (it was loaded but did not cover the case).

Do NOT log:
- One-off tasks.
- Secrets, credentials, connection strings, or personal data.
- **Any code or data from a project the user has excluded from AI assistance** — for example a client project where AI tools were restricted by contract or policy. Do not observe, log, or summarise that project's work at all. If a session touches such a project, skip observation for that session entirely.

## 3. How to log

Append one entry per observation to `skill-observations/observation-log/YYYY-MM-DD.md` (create the folder if it does not exist):

```markdown
## 2026-11-23 — <short pattern name>

- Pattern: <what repeats, in one sentence>
- Evidence: <quote or file:line from the session, with date — no secrets, no sensitive data>
- Count: 2 (first seen <date>, repeated <date>)
- Candidate: <new skill, or update to existing skill <name>>
- Proposed change: <one paragraph, concrete>
- Status: unreviewed
```

Keep each entry short. Evidence is what makes a proposal trustworthy later — a proposal without a quote from the session is a guess.

## 4. Weekly review (the part that creates value)

When the user runs a review (or at the start of a session if unreviewed entries have piled up):

1. Read all `Status: unreviewed` entries.
2. Group entries by candidate skill. Drop one-offs and anything that no longer repeats.
3. For each surviving candidate, draft the skill (or the small change to an existing skill) using the `skill-creator` pattern: correct frontmatter (`name` matching the folder, `description` as the trigger), body under 500 lines, progressive disclosure, 2–3 test prompts.
4. **Present the draft and wait for approval.** Mark the entry `Status: approved` or `Status: rejected — <reason>` only after the user decides.
5. On approval, write the skill to `.agents/skills/<name>/SKILL.md` (project) or `~/.agents/skills/<name>/SKILL.md` (global), and verify the frontmatter and folder name match.

## 5. Updating an existing skill

Propose small, evidenced updates only: a missing trigger in `description`, a step that is wrong, a preference the user restated. Quote the session evidence in the proposal. Never rewrite a whole skill to fix one gap, and never change a skill the user has marked as frozen.

## Rules

- Observe and propose. Never silently create, modify, or delete a skill.
- Threshold is 2+ instances. No proposal without evidence.
- Activation block first; without it, this skill will rarely load on its own.
- Excluded/sensitive projects are out of scope entirely — no observation, no logging, no skill derived from them.

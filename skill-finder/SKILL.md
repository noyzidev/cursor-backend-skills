---
name: skill-finder
description: Find, evaluate and install Cursor skills from a plain-language description. Use when the user asks for a skill for a task, says "find a skill for X", "is there a skill that can do X", or wants a new capability in Cursor. Searches skill registries, reads the candidate SKILL.md before installing, presents the best options, and installs only the one the user chooses.
---

# skill-finder

Find the right skill for the job — or say honestly that none exists yet.

## When to use

- User describes a need in plain language ("I need a skill for API testing", "find me a skill that reviews PRs").
- User asks whether a skill exists for something, or how to do something with a skill.
- Do NOT use for a task the user just wants done directly; use it only when the goal is to add a reusable skill.

## Workflow

### 1. Clarify the need (one round, max)

Extract from the user's description:
- The task (what it must do, in one sentence).
- The trigger (when it should run).
- The scope: this project only (`.agents/skills/`) or every project (`~/.agents/skills/`).
- The tools it must work with (Cursor only, or also Claude Code / Codex).

If any of these is missing and changes the answer, ask. Otherwise proceed.

### 2. Search, in this order

1. `npx skills find <keywords>` — Vercel `find-skills` / skills.sh registry. Ranked by real install counts; shows Gen/Socket/Snyk security audits before install.
2. `https://claude-plugins.dev/api/skills?q=<keywords>&limit=20` — community registry (smaller, but good for niche skills).
3. SkillsMP (`https://skillsmp.com/api/skills?search=<keywords>`) — largest index, search-only, no security checks. Treat its results as unverified until step 3.
4. If the need is very specific, also check the Awesome lists (ComposioHQ `awesome-claude-skills`) as a discovery fallback only.

Record for each candidate: repo URL, skill name, install count / stars, last update, and which registry found it.

### 3. Evaluate before recommending anything

For the top 3–5 candidates, read the actual `SKILL.md` from the repo (raw GitHub file) and, if it has one, skim `scripts/`. Score each 1–5 on:

| Criterion | What to check |
|---|---|
| Relevance | Does the description match the user's task and trigger? |
| Cursor compatibility | `SKILL.md` format (`name` + `description` frontmatter), no reliance on Claude-Code-only paths or `allowed-tools` (Cursor does not honour that field) |
| Trust | Security audit on skills.sh if present; otherwise repo age, stars, maintainer activity. Skills/scripts can run arbitrary code — never recommend one you have not read |
| Maintenance | Updated recently; not abandoned |
| Fit | No duplicate of a skill the user already has installed |

Drop any candidate that fails trust or Cursor compatibility. Say so plainly, with the reason.

### 4. Present, do not silently install

Show a short table: name, what it does, score, install command, and one risk/limit each. Then ask the user to pick one — or to say "create one instead".

**Never install a skill without the user choosing it.** No numeric score is perfect: ranking by installs is not a relevance score, and LLM judgement is not a substitute for the user's choice.

### 5. Install the chosen skill

Project scope (default):
```bash
npx skills add <owner>/<repo> --skill <skill-name> -a cursor
```
Global scope (all projects on this machine):
```bash
npx skills add <owner>/<repo> --skill <skill-name> -a cursor -g
```

Then verify, and report the result:
- The folder exists at `.agents/skills/<skill-name>/SKILL.md` (project) or `~/.agents/skills/<skill-name>/SKILL.md` (global). Older setups may use `.cursor/skills/`; Cursor reads both.
- Frontmatter `name` matches the folder name, and `description` is present.
- If the skill is Claude-Code-centric (installs to `.claude/skills/`), copy or move its `SKILL.md` to `.cursor/skills/<skill-name>/SKILL.md` — Cursor also reads `.claude/skills/` directly, but the `.cursor/skills/` copy is the explicit, predictable location.
- Tell the user how to invoke it: `/<skill-name>` for one message, or pin it as a Custom Mode for the session.

### 6. Fallback: create instead of install

If no credible candidate exists, say so and offer to create a new skill with the `skill-creator` pattern (Anthropic's `skill-creator`: interview the user, draft `SKILL.md`, write 2–3 test prompts, run them with and without the skill, tune the `description` for triggering). Do not invent a fake existing skill to fill the gap.

## Rules

- Read before installing. Never install from a name or a summary alone.
- Present options; install only after approval.
- Prefer the project folder (`.agents/skills/`, or `.cursor/skills/`) for project-specific skills so the skill travels with the repo; use a global folder (`~/.agents/skills/`) only for personal, cross-project skills.
- Keep this skill's own description short and trigger-focused: it is the relevance signal Cursor uses to load it.
- Do not use this skill to search for, install, or apply anything to a sensitive project the user has excluded from AI assistance (for example a client project where AI tools were restricted by contract or policy). If the user's request touches such a project, stop and ask first.

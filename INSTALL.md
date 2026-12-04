# Install — cursor-backend-skills

## Option A: one command (recommended)

```bash
npx skills add noyzidev/cursor-backend-skills
```

Install a single skill:

```bash
npx skills add noyzidev/cursor-backend-skills --skill skill-finder -a cursor
npx skills add noyzidev/cursor-backend-skills --skill token-optimizer -a cursor
npx skills add noyzidev/cursor-backend-skills --skill task-observer -a cursor
```

For Claude Code instead of Cursor, replace `-a cursor` with `-a claude-code`.

## Option B: copy the folders by hand

```bash
# One project — the skills travel with the repo
cp -r skill-finder token-optimizer task-observer /path/to/project/.cursor/skills/

# Global — all projects on this machine
cp -r skill-finder token-optimizer task-observer ~/.cursor/skills/
```

## Verify

1. Open Cursor → **Customize → Skills**. The three skills should appear.
2. Check the folders exist: `.cursor/skills/skill-finder/SKILL.md`, `.cursor/skills/token-optimizer/SKILL.md`, `.cursor/skills/task-observer/SKILL.md`.
3. Check each `SKILL.md` frontmatter: `name` matches the folder name, `description` is present.
4. Invoke once: `/skill-finder`, `/token-optimizer`, `/task-observer`.

## Activate task-observer (required, otherwise it rarely loads)

Add this block to the project's `AGENTS.md`:

```markdown
## Task observer

At the start of each session, load the `task-observer` skill and check
`skill-observations/observation-log/` for unreviewed observations.
During the session, note repeated tasks, corrections, and preferences
as observations (see that skill). Never modify a skill without
explicit user approval. Never log code or data from a project the
user has excluded from AI assistance.
```

## Uninstall

```bash
rm -rf .cursor/skills/skill-finder .cursor/skills/token-optimizer .cursor/skills/task-observer
```

Or remove the global copies from `~/.cursor/skills/`.

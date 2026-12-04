# Install — cursor-backend-skills

These are agent skills (SKILL.md, open Agent Skills standard). The same three skills work in Cursor, Claude Code, Codex and Google Antigravity — only the folder they land in differs.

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

Pick your agent with `-a`: `-a cursor` (default in the examples above), `-a claude-code` for Claude Code, `-a codex` for Codex, `-a antigravity` for Google Antigravity. Or use GitHub CLI: `gh skill install noyzidev/cursor-backend-skills --agent cursor` (replace `cursor` with `claude-code`, `codex` or `antigravity`).

| Agent | Project folder | Global folder |
|---|---|---|
| Cursor | `.agents/skills/` (also reads `.cursor/skills/`) | `~/.agents/skills/` (also reads `~/.cursor/skills/`) |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` (up to the repo root) | `~/.agents/skills/` |
| Google Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |

## Option B: copy the folders by hand

```bash
# One project — the skills travel with the repo.
# .agents/skills/ is the shared cross-agent folder (Cursor, Codex, Antigravity);
# use .claude/skills/ for Claude Code, .cursor/skills/ for Cursor-only setups.
cp -r skill-finder token-optimizer task-observer /path/to/project/.agents/skills/

# Global — all projects on this machine
cp -r skill-finder token-optimizer task-observer ~/.agents/skills/
```

## Verify

1. Open your agent's skills list (Cursor: **Customize → Skills**). The three skills should appear.
2. Check the folders exist, e.g. `.agents/skills/skill-finder/SKILL.md`, `.agents/skills/token-optimizer/SKILL.md`, `.agents/skills/task-observer/SKILL.md` (or the agent-specific folder from the table above).
3. Check each `SKILL.md` frontmatter: `name` matches the folder name, `description` is present.
4. Invoke once: `/skill-finder`, `/token-optimizer`, `/task-observer` (Codex: `/skills` or `$skill-finder`).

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

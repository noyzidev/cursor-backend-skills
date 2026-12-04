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

Pick your agent with `-a`: `-a cursor` (default in the examples above), `-a claude-code` for Claude Code, `-a codex` for Codex, `-a antigravity` for Google Antigravity. Or use GitHub CLI: `gh skill install noyzidev/cursor-backend-skills --agent cursor` (GitHub CLI skills support is in preview) (replace `cursor` with `claude-code`, `codex` or `antigravity`).

| Agent | Project folder | Global folder | Official docs |
|---|---|---|---|
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` or `~/.cursor/skills/` | https://cursor.com/docs/skills |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | https://code.claude.com/docs/en/skills |
| Codex | `.agents/skills/` (scanned from the working directory up to the repo root) | `~/.agents/skills/` (`~/.codex/skills` is the legacy location) | https://developers.openai.com/codex/skills |
| Google Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` | https://antigravity.google/docs/skills/ |

Tested with skills CLI 1.10.0 on 4 Dec 2026: `npx skills add <source> -a cursor -a claude-code -a codex -a antigravity` copies the three skills once to `.agents/skills/` and symlinks them to `.claude/skills/` (Claude Code) and, with `-g`, `~/.gemini/config/skills/` (Antigravity).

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
4. Invoke once: `/skill-finder`, `/token-optimizer`, `/task-observer` (Codex: `/skills`, or type `$` and pick the skill).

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
rm -rf .agents/skills/skill-finder .agents/skills/token-optimizer .agents/skills/task-observer
```

Or remove the global copies from `~/.agents/skills/` (and any symlinks in `~/.claude/skills/` or `~/.gemini/config/skills/`).

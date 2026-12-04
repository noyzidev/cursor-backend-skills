# Cursor Backend Skills — 3 agent skills that stop your coding agent from wasting tokens and time

> 3 agent skills (SKILL.md, open Agent Skills standard) for backend devs: find the right skill, cut token waste, turn repeats into skills. Works in Cursor, Claude Code, Codex and Google Antigravity — same skills, only the install path differs.

```bash
npx skills add noyzidev/cursor-backend-skills
```

## Install for your agent

| Agent | Install command | Where the skills land |
|---|---|---|
| Cursor | `npx skills add noyzidev/cursor-backend-skills -a cursor` | `.agents/skills/` (project) or `~/.agents/skills/` (global); also reads `.cursor/skills/` |
| Claude Code | `npx skills add noyzidev/cursor-backend-skills -a claude-code` | `.claude/skills/` (project) or `~/.claude/skills/` (global) |
| Codex | `npx skills add noyzidev/cursor-backend-skills -a codex` | `.agents/skills/` (project, up to the repo root) or `~/.agents/skills/` (global) |
| Google Antigravity | `npx skills add noyzidev/cursor-backend-skills -a antigravity` | `.agents/skills/` (project) or `~/.gemini/config/skills/` (global) |

Or install with GitHub CLI, which picks the right folder for your agent: `gh skill install noyzidev/cursor-backend-skills --agent cursor` (replace `cursor` with `claude-code`, `codex` or `antigravity`).

## The problem: Cursor re-reads files, installs the wrong skill, and forgets your workflow

If you work in Cursor on a real backend repo — Laravel, big API, legacy code — you have seen all three:

1. **You ask for a skill, Cursor installs the first one it finds.** No one read the actual `SKILL.md`. No one checked whether it even works in Cursor. Skills can run arbitrary code, so installing blind is a real risk.
2. **Your context fills up and the session gets dumber.** The agent re-reads files it already read, pastes huge tool output back into the conversation, and keeps the same instruction in three places at once. You pay for every token of that.
3. **You do the same fix twice, and nothing learns from it.** The second time you correct the same kind of error, there is still no skill for it — because no one wrote down the pattern.

These three skills fix one problem each. They are small, they say what they do in plain language, and they never change anything without you approving it.

## The 3 skills

| Skill | One line | When it loads |
|---|---|---|
| `skill-finder` | Find, evaluate and install Cursor skills from a plain-language description. | You ask for a skill for a task. |
| `token-optimizer` | Reduce context and token use in Cursor without losing quality. | Context feels bloated, or a session runs long. |
| `task-observer` | Observe repeated work, log the evidence, and propose new skills — only with your approval. | You repeat a task, or at the weekly review. |

### skill-finder — find the right skill, read it first, install only what you choose

**Before:** you describe a need ("I need a skill for API testing") and Cursor installs whatever ranks first. You find out later it was written for Claude Code only, or it was abandoned, or it does something you never asked for.

**After:** `skill-finder` searches the registries in order — `npx skills find` (skills.sh, ranked by real install counts, with security audits), claude-plugins.dev, then SkillsMP — reads the actual `SKILL.md` of the top 3–5 candidates, and scores each 1–5 on relevance, Cursor compatibility, trust, maintenance, and fit with what you already have. It shows you a short table with one risk per candidate, then asks you to pick one. **It never installs a skill without you choosing it.**

```bash
npx skills add noyzidev/cursor-backend-skills --skill skill-finder -a cursor
```

Try it: `/skill-finder` then type `find me a skill that reviews pull requests`.

### token-optimizer — measure first, then stop re-reading files

**Before:** a long session re-reads the same large files, pastes full tool output back into the chat, and keeps the same rule in `AGENTS.md`, a `.cursor/rules/` file, and a skill at the same time. Tool results alone are usually 80%+ of tokens. One independent test found a memory plugin adding ~1,720 extra input tokens per call — a plugin meant to save tokens cost tokens.

**After:** `token-optimizer` measures first (five buckets: system instructions, conversation history, tool results, loops/retries, output) and fixes the biggest bucket. It reads files by structure — AST-first, progressive disclosure, never a whole file to find one symbol — never re-reads a file it already read in the session, masks long tool output into a one-line reference, delegates exploration to a subagent that returns only a summary, and compacts when context passes ~70%. It caps always-loaded files at ~200 lines and forbids the same instruction living in three places.

No savings number is promised here, because none was measured on your repo. The skill's job is to measure on your repo first, then optimise what it finds.

```bash
npx skills add noyzidev/cursor-backend-skills --skill token-optimizer -a cursor
```

Try it: `/token-optimizer` in a long session, or when context passes ~70%.

### task-observer — turn repeated work into your next skill (only with your approval)

**Before:** you fix the same kind of error twice, restate the same preference twice, and nothing changes. The knowledge stays in the chat and dies there.

**After:** `task-observer` logs an observation only when it sees **2 or more instances** of the same pattern — one instance is not a pattern. Each entry records the pattern, a quote from the session as evidence, first-seen and repeat dates, and a candidate skill. At the weekly review it groups the entries, drafts the skill, and **presents the draft and waits for your approval**. Nothing is created, modified, or deleted until you say yes.

Honest limits, stated in the skill itself: this is **not** a background daemon and **not** fully automatic. It only works when loaded in the session, which is why you add the short activation block to `AGENTS.md` (included in the skill). It never logs secrets, and it never observes or logs work on a project you have excluded from AI assistance.

```bash
npx skills add noyzidev/cursor-backend-skills --skill task-observer -a cursor
```

Try it: `/task-observer` at the start of a session, or ask `what could become a skill?`

## Before / after at a glance

| | Before | After |
|---|---|---|
| Finding a skill | Install the first result, hope it works in Cursor | Read the real `SKILL.md`, score 3–5 candidates, you pick one |
| Long session | Same files re-read, full output pasted back, context over 70% | Measure first, AST-first reads, mask output, compact over 70% |
| Repeated work | Same fix twice, nothing learned | Pattern logged with evidence at 2+ instances, draft skill proposed at weekly review |
| Changing a skill | Silent rewrite you never approved | Draft staged first, change only after your approval |

## Install in 30 seconds

Install all three:

```bash
npx skills add noyzidev/cursor-backend-skills
```

Install one skill only:

```bash
npx skills add noyzidev/cursor-backend-skills --skill skill-finder -a cursor
npx skills add noyzidev/cursor-backend-skills --skill token-optimizer -a cursor
npx skills add noyzidev/cursor-backend-skills --skill task-observer -a cursor
```

Or copy the folders by hand into a project (skills travel with the repo) or globally (all projects on the machine):

```bash
# One project
cp -r skill-finder token-optimizer task-observer /path/to/project/.cursor/skills/

# Global, all projects
cp -r skill-finder token-optimizer task-observer ~/.cursor/skills/
```

Then open Cursor → **Customize → Skills** and check the three skills appear. Invoke with `/skill-finder`, `/token-optimizer`, `/task-observer`.

Full install notes: [INSTALL.md](INSTALL.md).

## Works in Cursor, Claude Code, Codex and Antigravity

These are agent skills in the open Agent Skills format: one folder per skill with a `SKILL.md` file (YAML frontmatter with `name` and `description`, then Markdown instructions). The same folder works in every agent that reads the standard — only the install path differs. Cursor, Codex and Antigravity share the `.agents/skills/` project folder; Claude Code uses `.claude/skills/`. No `allowed-tools` field is used anywhere, because Cursor does not honour it, and no Claude-only or Cursor-only feature is required by any of the three skills.

Full install notes, including copy-by-hand paths for each agent: [INSTALL.md](INSTALL.md).

## Who made this

Built by [Quoc Cuong Nguyen](https://github.com/noyzidev) (noyzidev), Backend Engineer in Da Nang, 8+ years building APIs and integrations, mainly PHP 8+ / Laravel. These are the three skills from his daily Cursor workflow: finding skills without installing blind, keeping long backend sessions affordable, and turning repeated fixes into reusable skills.

## FAQ

**What is an agent skill?**
An agent skill is a folder with a `SKILL.md` file that teaches a coding agent one task. The agent reads the skill's name and description at startup, then loads the full instructions only when a task matches. Because the format is an open standard, the same skill works in Cursor, Claude Code, Codex, Google Antigravity and other agents that read it — you install the same repo, just to a different folder per agent (see the table at the top).

**Is this free?**
Yes. MIT licensed. The repo is free on GitHub; a paid pack with updates and support may come later, but nothing in this repo is paywalled.

**Do the skills send my code anywhere?**
No. They are Markdown instructions read by your local agent. `skill-finder` searches public registries and reads public `SKILL.md` files; it does not upload your code.

**Will token-optimizer save me X% on tokens?**
No number is promised. It measures your session first, then optimises the biggest bucket. Savings depend on your repo and your habits — anyone promising a fixed percentage has not measured your repo.

**Why does task-observer need an AGENTS.md block?**
Installing a skill alone does not make Cursor load it at session start. The short activation block in the skill tells Cursor to check the observation log each session. Without it, the skill will rarely load on its own.

**Can I use these on a sensitive project?**
The skills themselves contain a rule for that: `skill-finder` and `task-observer` must not be used to search for, install, or log anything for a project you have excluded from AI assistance (for example a government/court project under a client AI ban). If a request touches such a project, stop and ask first.

## License

MIT — see [LICENSE](LICENSE).

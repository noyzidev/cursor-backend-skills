# Cursor Backend Skills: 3 agent skills that cut token waste in Cursor, Claude Code, Codex and Antigravity

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills%20(SKILL.md)-6f42c1.svg)](https://agentskills.io/specification)
[![Works with](https://img.shields.io/badge/works%20with-Cursor%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20Antigravity-informational.svg)](#install)

> Stop your coding agent from installing blind, re-reading the same files and forgetting your fixes. Three small skills for backend developers: **find the right skill, cut token waste, turn repeated work into new skills.** Nothing changes without your approval.

```bash
npx skills add noyzidev/cursor-backend-skills
```

By [Quoc Cuong Nguyen](https://noyzidev.com) (backend engineer). More on the [project page](https://noyzidev.com/open-source/cursor-backend-skills/) and at [noyzidev.com](https://noyzidev.com).

## The problem

If you use a coding agent on a real backend repo (big API, legacy code, many services) you have probably seen all three:

1. **The agent installs the first skill it finds.** Nobody read the `SKILL.md`, nobody checked it works in your agent, and skills can run code.
2. **Context fills up and the session gets worse.** The agent re-reads files, pastes long tool output back, and keeps the same instruction in three places.
3. **You fix the same thing twice and nothing learns from it.** There is no skill for the pattern because nobody wrote it down.

Each skill below fixes one of these. They are plain Markdown, say what they do, and never change anything until you approve.

## The 3 skills

| Skill | One line | Loads when |
|---|---|---|
| [`skill-finder`](skill-finder/SKILL.md) | Find, evaluate and install skills from a plain-language description. | You ask for a skill for a task. |
| [`token-optimizer`](token-optimizer/SKILL.md) | Measure where tokens go, then cut the biggest bucket without losing quality. | Context feels bloated or a session runs long. |
| [`task-observer`](task-observer/SKILL.md) | Log repeated work with evidence and propose new skills, only with your approval. | You repeat a task, or at a weekly review. |

### skill-finder: find the right skill, read it first

**Before:** you ask for "a skill for API testing" and the agent installs whatever ranks first. You learn later it targets another agent, is abandoned, or does something you never asked for.

**After:** it searches registries in order (`npx skills find`, then community indexes), reads the real `SKILL.md` of the top 3–5 candidates, scores each 1–5 on relevance, compatibility, trust, maintenance and fit, shows a short table with one risk each, and **installs only the one you pick**.

```text
You:   /skill-finder find me a skill that reviews pull requests
Agent: (asks one clarifying question about scope, then shows a table)
       | Skill | What it does | Score | Install command | Risk |
       ... you choose one, or say "create one instead"
```

### token-optimizer: measure first, then stop re-reading files

**Before:** a long session re-reads large files, pastes full tool output back, and repeats the same rule in `AGENTS.md`, a rule file and a skill.

**After:** it measures first (five buckets: always-loaded instructions, history, tool results, loops and retries, output), then fixes the biggest one. It reads files by structure instead of whole, never re-reads a file it already read, masks long tool output into a one-line reference, delegates exploration to a subagent that returns a summary, and compacts when context passes about 70%.

```text
You:   /token-optimizer   (context is at ~75% and the session is slowing down)
Agent: Buckets estimated: tool results is the largest. Plan: stop re-reading
       two files, summarise the build log, compact with a focus on the current task.
```

No savings figure is promised. The skill measures on your repo first.

### task-observer: turn repeated work into your next skill

**Before:** you fix the same kind of error twice, restate the same preference twice, and the knowledge stays in the chat.

**After:** it logs an observation only at **2 or more instances** of the same pattern, with a quote from the session as evidence. At the weekly review it groups the entries, drafts a skill, and **waits for your approval**. It is not a background daemon: it works only when loaded, so add the short activation block from [INSTALL.md](INSTALL.md) to `AGENTS.md`.

```text
You:   /task-observer   (start of session)  /  "what could become a skill?"
Agent: 3 unreviewed observations. Candidate: "migration-review" (seen 2x, evidence quoted).
       Draft below. Approve, edit or reject?
```

The examples above show the shape of an interaction. They are illustrative, not recorded output.

## Install

One command installs all three into the current project (the skills CLI needs Node.js):

```bash
npx skills add noyzidev/cursor-backend-skills
```

One skill, or one agent, or all projects (`-g`):

```bash
npx skills add noyzidev/cursor-backend-skills --skill skill-finder
npx skills add noyzidev/cursor-backend-skills -a claude-code
npx skills add noyzidev/cursor-backend-skills -g
```

Where the agents read skills (from each agent's official docs):

| Agent | Project folder | Global folder | Docs |
|---|---|---|---|
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` or `~/.cursor/skills/` | [cursor.com/docs/skills](https://cursor.com/docs/skills) |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) |
| Codex | `.agents/skills/` (scanned from the working directory up to the repo root) | `~/.agents/skills/` | [developers.openai.com/codex/skills](https://developers.openai.com/codex/skills) |
| Google Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` | [antigravity.google/docs/skills](https://antigravity.google/docs/skills/) |

With skills CLI 1.10.0 (tested on 4 Dec 2026), the files are copied once to `.agents/skills/` (or `~/.agents/skills/` with `-g`) and symlinked to `.claude/skills/` and `~/.gemini/config/skills/` for the agents that read those folders. You can also copy the three folders by hand; see [INSTALL.md](INSTALL.md).

To invoke: `/skill-finder`, `/token-optimizer`, `/task-observer` (Codex: `/skills` or `$skill-finder`).

## Evidence and limits

- `token-optimizer` quotes two public measurements, each with its scope: one memory plugin added about 1,720 input tokens per call in a single small test ([Desoul Lab, 5 Nov 2026](https://lab.desoul.dev/en/guides/memory-across-sessions/)), and in one team's Claude Code logs tool output was about 29% of all re-read tokens and about 51% of the context that grew during a session ([Priberry, Nov 2026](https://priberry.com/research/coding-agent-context/)). Both are single setups, not benchmarks.
- `task-observer` points to a more mature upstream project, [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) (CC BY 4.0), whose README reports 2,600+ observations across 88 skills. That figure is the author's and was not verified here. No text from it is copied into this repo.
- No skill here promises a percentage of savings.

## FAQ

**What is an agent skill?**
A folder with a `SKILL.md` file that teaches a coding agent one task. The agent reads each skill's name and description at startup and loads the full instructions only when a task matches. It is an [open standard](https://agentskills.io/specification), so the same folder works in every agent that supports it.

**Is this free?**
Yes, MIT licensed. Nothing in this repo is paywalled.

**Do the skills send my code anywhere?**
No. They are Markdown instructions read by your local agent. `skill-finder` sends search keywords to public skill registries and reads public `SKILL.md` files; it does not upload your code.

**Will token-optimizer save me X% on tokens?**
No number is promised. It measures your session first, then optimises the biggest bucket. Savings depend on your repo and habits.

**Why does task-observer need an `AGENTS.md` block?**
Installing a skill does not make the agent load it at session start. The short activation block makes it check the observation log each session. Without it the skill rarely loads on its own.

**Can I use these on a project where AI tools are restricted?**
Not on that project. `skill-finder` and `task-observer` carry a rule not to search for, install or log anything for a project where AI tools are restricted by contract or policy. If a request touches such a project, they stop and ask first.

## Contributing and security

Issues and pull requests are welcome. Please keep skills short, say what they do in plain language, and never add instructions that change files without user approval. Report security concerns by opening a private security advisory on GitHub.

## License

MIT, see [LICENSE](LICENSE). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

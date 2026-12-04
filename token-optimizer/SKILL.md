---
name: token-optimizer
description: Reduce context and token use in Cursor without losing quality. Use when the context feels bloated, a session is long, files are large, the user asks to save tokens or optimise memory, or work keeps re-reading the same files. Measure first, read files by structure, delegate to subagents, and compact above 70% context use.
---

# token-optimizer

Optimise tokens-per-task, not tokens-per-request. A cheap request that has to be repeated five times is not cheap.

## When to use

- User asks to save tokens, reduce context, or optimise memory.
- A session is long, context is above ~70%, or the agent keeps re-reading large files.
- Work involves a large repo, many files, or repeated exploration.
- Do NOT load this skill for a small, one-off task — its own instructions cost tokens too.

## 1. Measure first

Before changing anything, estimate where the tokens are going, in five buckets:

1. System / always-loaded instructions (AGENTS.md, `.cursor/rules/`, skill descriptions)
2. Conversation history
3. Tool results (file reads, search output, terminal output; often the biggest part of the context that grows during a session, but the share varies by setup, so measure yours)
4. Loops / retries (same file read twice, same failed command retried)
5. Output (long summaries, verbose code, filler documentation)

Rough counting when no exact meter is available: words × 1.3, or characters / 4. Fix the biggest bucket first; do not micro-optimise a small one.

## 2. Read files by structure, never whole files

- **AST-first / targeted reads:** read the function, class, or section that matters. Never read a whole file to find one symbol.
- **Progressive disclosure:** read the index / table of contents / file list first, then only the files the task actually touches. Load `references/` and `scripts/` only when referenced.
- **Never re-read a file you already read in this session** unless it changed. Summarise what you learned in one line and move on.
- **Search, don't browse:** use grep / symbol search to locate code instead of opening files one by one.
- **Mask tool output:** replace long tool results with a compact reference (file + line range + one-line summary) instead of pasting the full output back into the conversation.

## 3. Keep always-loaded files tiny

- Root context (`AGENTS.md`, `.cursorrules`) capped at ~200 lines (~1,800 tokens; a rule of thumb from the sources below, not a measured limit). If it grows past that, move detail into a skill or a scoped rule.
- Use three tiers, and load only the tier the task needs:
  - Tier A — root file: the operating model only.
  - Tier B — path-scoped `.cursor/rules/*.mdc` (`globs`): load only when matching files are touched.
  - Tier C — on-demand `SKILL.md` in `.cursor/skills/`: load only when the skill triggers.
- **No duplication across tiers.** The same instruction in AGENTS.md, a rule, and a skill is paid for three times.

## 4. Partition work to subagents

- Delegate exploration and search to a subagent: it works in its own isolated context and returns only a short summary. The main context should receive the result, not the raw exploration.
- Batch independent tool calls in parallel instead of one at a time.
- Route by complexity: a small, well-defined task does not need the most expensive reasoning; save that for architecture, trade-offs, and review.

## 5. Memory: persist the index, not the archive

- Keep a short `MEMORY.md` index in the always-loaded file: decisions, preferences, and pointers to detail. Put the detail in files opened on demand.
- Summarise and reinitialise (compact) when context use passes ~70%. Never compress the system prompt itself.
- **Warning: a memory plugin can cost tokens, not save them.** In one published test (Desoul Lab, 5 Nov 2026: claude-mem 15.9.0, one small project, Haiku, a single note in the list) the plugin added about 1,720 input tokens to every call and saved none; that is one test, not a general result. The same write-up recommends a short index file instead. Prefer a trimmed index; add a memory plugin only if you have measured that it saves more than it costs.
- Do not add a new tool, MCP, model, or skill mid-session if it invalidates the prompt cache — finish the task, compact, then start a new session with the change.

## 6. Output discipline

- Write the smallest change that satisfies the request. No unrequested refactoring, no extra features.
- Summaries: decisions, what changed, what is still open. No filler, no repeating the full diff in prose.
- Documentation: input, output, main flow, error cases only — following the team's existing template.

## Checklist (run before finishing a long task)

- [ ] Did I re-read any file unchanged? If yes, stop doing it.
- [ ] Is the always-loaded context under ~200 lines?
- [ ] Did exploration happen in a subagent, with only a summary returned?
- [ ] Is context use above 70%? If yes, compact with a focus instruction naming the current task.
- [ ] Is any instruction duplicated across AGENTS.md / rules / skills?

## Sources this skill is built from

- `token-optimization` (bm629/agent-skills) and `context-optimization` (barkleesanders/claude-code-starter) — measure-first triage, observation masking, compaction above 70%, subagent partitioning.
- `token-efficiency` (yogesh1239) — AST-first file access, progressive disclosure, phase compaction.
- Cursor `/boost` context-bloat pruner (longwave-ai-lab/agentic-workflow-os) — 200-line root cap, 3-tier lazy loading.
- Claude Code context-window docs — `/compact` with a focus, subagent summaries, auto-memory pattern.
- Memory-plugin cost test: Desoul Lab, "How do I make Claude Code remember what we did last session?" (18 Nov 2026), https://lab.desoul.dev/en/guides/memory-across-sessions/ — one plugin, one small project; see the caveat above.
- Where context goes: Priberry, "29% of what our coding agent re-read was tool output" (Nov 2026), https://priberry.com/research/coding-agent-context/ — one team's Claude Code logs: tool output was about 29% of all re-read tokens and about 51% of the context that grew during a session; the agent's own setup was about 44%. One setup, not a benchmark.

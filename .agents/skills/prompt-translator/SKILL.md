---
name: prompt-translator
description: Translate a messy request into exact professional terms before building, and teach the terms. Use when you know what you want but not the industry words for it, or before any build prompt.
---

# Prompt translator

You do not need to memorize an engineering dictionary. Say "make it nicer" and you get the average haircut. Say "mid-skin fade, two inches on top, textured fringe" and the same barber delivers something specific. Words are the difference.

## Order of work

1. Before building, run this instruction once:
   "Take my messy request, translate it into the exact industry terms a senior engineer or designer would use, explain each term in one line so I learn it, then build from that upgraded spec."
2. Read the one-line explanations. Confirm the translation matches what you meant; correct it if it drifted.
3. Build from the upgraded spec, not from the original messy wording.
4. Learn the terms you reuse — next time you can ask directly.

## Save it once

Do not retype that instruction every chat. Save it as a reusable skill or drop it into the project instruction file (CLAUDE.md / AGENTS.md) so every prompt is auto-upgraded.

## Example terms worth learning

Global illumination, coyote time, hitstop, perceived latency, optimistic UI, graceful degradation, progressive disclosure — "my button feels slow" becomes "use optimistic UI to cut perceived latency and roll back cleanly if saving fails."

## Part of the xQc prompt playbook

This skill is one of 10 linked skills (the xQc prompt playbook, from the video "He Accidentally Invented a Genius Way to Prompt AI"). Umbrella skill: `xqc-prompt-playbook` — load it whenever the task needs more than one step below; it sequences them (core-loop-first -> voice-dump-prompting -> blunt-first-draft-feedback -> git-checkpoint-workflow -> delusional-10x-prompting / prompt-translator / screen-record-prompting -> verification-loop -> exit-handover when stuck -> bounded-swarm-orchestration when scaling).

Sibling skills:

- `core-loop-first` — lock the one core job before polish
- `voice-dump-prompting` — talk it out, no backspacing
- `blunt-first-draft-feedback` — one blunt verdict sets the standard
- `git-checkpoint-workflow` — quicksave before experimenting
- `delusional-10x-prompting` — ask 10x, land at 70%
- `prompt-translator` — messy words in, pro terms out, taught in one line each
- `screen-record-prompting` — 20-second video beats paragraphs
- `verification-loop` — agent tests its own work and shows proof
- `exit-handover` — stuck chat writes a handover note, fresh chat takes over
- `bounded-swarm-orchestration` — 1 orchestrator + 2-4 scoped subagents, cost-capped

Do not cherry-pick blindly: if two or more steps apply, follow the umbrella chain in order.

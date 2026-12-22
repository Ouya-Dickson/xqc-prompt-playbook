---
name: core-loop-first
description: Lock the one core job of a project before any polish. Use when starting an app, game, website, or tool and before prompting for visuals, animation, colors, or styling.
---

# Core loop first

The trap: spending prompts on pretty output (graphics, menus, lighting) while the thing underneath doesn't work. A burger shop that argues about signs for three weeks and serves dry cardboard.

## Order of work

1. Name the one core job in one sentence: the loop, logic, or outcome the project exists for.
2. Define what "working" looks like for that job alone — the smallest testable version.
3. Build and verify only that core job. No styling, animation, or polish prompts yet.
4. Only after the core works, move to look and feel. Say explicitly: "Fix the graphics later."

## Guardrails

- If a request mixes core work with polish, do core work first and park the polish in a list.
- One core job per step. If everything is the core job, nothing is — pick one.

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

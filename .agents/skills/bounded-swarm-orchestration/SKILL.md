---
name: bounded-swarm-orchestration
description: Scale work with one orchestrator and a few scoped subagents without burning tokens. Use when a task splits into parallel pieces, and before unleashing multiple agents on one project.
---

# Bounded swarm orchestration

Four friends move an apartment before lunch. One hundred twenty-eight friends in the same hallway drop the TV and eat the pizza budget. Parallel agents help only inside strict boundaries.

## Order of work

1. Appoint one orchestrator: the boss agent that holds the big picture and assigns work. Everyone else is a subagent (worker) doing one scoped piece.
2. Run 2–4 subagents max. Give each its own files/area (one builds the page, one writes tests, one checks copy) so nobody overwrites anybody.
3. Save a Git checkpoint before starting the swarm (see git-checkpoint-workflow).
4. Use persistent mode where available: workers keep grinding until their piece passes, without pausing for permission on every step.
5. Cap cost before you start: learn and build on a flat-rate subscription first; reserve pay-per-use API billing for production. Unbounded swarms re-read the same project endlessly and spin the meter — that is how an $8,500 bill happens.

## Guardrails

- If an agent proposes dozens of workers with no file boundaries, stop and shrink it.
- "Swarm everything" is a smell, not a strategy. Boundaries first, speed second.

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

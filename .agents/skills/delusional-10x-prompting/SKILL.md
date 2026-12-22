---
name: delusional-10x-prompting
description: Ask AI for a slightly impossible 10x improvement instead of a small polish. Use when output is fine but generic, or when you are tempted to write "make it better / prettier / faster".
---

# Delusional 10x prompting

Asking a pit crew to shave half a second gets faster arms. Asking them to change all four tires 10x faster gets redesigned tools and choreography. The big ask forces a system redesign; the small ask gets a shrug.

## Order of work

1. Never ask for "better", "more stunning", or "a bit faster" — that returns the average.
2. Phrase the ask as ~10x the improvement you actually want ("change all four in a tenth of the time" instead of "a bit quicker").
3. Expect to land around 70% of the delusional ask — that still crushes a polite prompt.
4. Tell the AI to hallucinate to impress you: lean on its creativity, keep your judgment for choosing.

## Guardrails

- The ask must be hard, not impossible-by-physics. "Feels slightly impossible" is the target.
- Judge the result against your real need, not against the 10x claim.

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

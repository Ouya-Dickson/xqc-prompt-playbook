---
name: voice-dump-prompting
description: Prompt by talking out loud without editing, instead of typing one perfect prompt. Use when starting a task, when stuck on a blank text box, or when a typed prompt feels too thin.
---

# Voice dump prompting

Modern reasoning models want high-bandwidth context, not templates. Rambling out loud — including mid-sentence changes of mind — tells the AI both what you want and what to avoid, in one shot.

## Order of work

1. Turn on voice dictation.
2. Walk the AI through the job like a contractor walkthrough: talk through what you want, in order, without backspacing or rewriting.
3. Keep the pivots in ("forget the marble, maybe quartz"). A change of mind is signal, not a mistake.
4. Do not strip out detail to make it sound tidy — the raw detail is what the model uses.

## Guardrails

- If you catch yourself deleting sentences to make it perfect, stop and keep the messy version.
- One dump per topic; do not restart the prompt from scratch because it meandered.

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

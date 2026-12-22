---
name: screen-record-prompting
description: Show instead of tell by recording a short screen video with narration. Use when something feels off and words are not landing, when demonstrating motion or timing, or when a paragraph-length prompt keeps failing.
---

# Screen record prompting

Teaching a basketball shot over text takes four paragraphs about elbows. A five-second video saying "do this" solves it instantly. Some things — motion, timing, feel — cannot be typed.

## Order of work

1. Record a ~20-second screen capture of the problem or the desired behavior.
2. Point with the cursor at what is broken or what you like; talk over it ("this is what I like, this is what I don't").
3. For motion, perform it (even on camera) instead of describing it.
4. Drop the clip straight into the chat with one line: "Make it do this."

## Guardrails

- Short beats long: 20 seconds, one issue per clip.
- Narrate the intent, not just the pixels — say whether each moment is "keep" or "fix".
- Pair with the delusional-10x ask and the prompt translator when you can.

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

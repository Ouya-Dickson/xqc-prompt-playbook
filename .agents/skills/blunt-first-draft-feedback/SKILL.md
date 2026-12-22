---
name: blunt-first-draft-feedback
description: Give direct, blunt feedback on a first AI draft instead of vague tweaks. Use right after the first working version appears, to pull output off the generic default fast.
---

# Blunt first-draft feedback

Models adapt to the standard you set in the first session. Direct pushback sets that standard faster than polite, vague adjustments.

## Order of work

1. Look at the first draft once.
2. Give one blunt sentence of feedback naming what is bad ("garbage — redo the sounds", "this feels generic").
3. Add your own shorthand if you have one (your own words for "great" or "bad") and use it consistently — the model will learn it.
4. Only then get specific about what to change.

## Guardrails

- Blunt about the work, not abusive. One clear verdict beats ten hedged comments.
- Do not soften a clear "this is bad" into "maybe slightly improve this" — that is the vague-tweak trap.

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

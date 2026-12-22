---
name: exit-handover
description: End a stuck chat with a clean handover note and restart fresh. Use when a long thread repeats the same failed fix, starts going in circles, or you switch models mid-task.
---

# Exit handover

Context rot: the longer one thread fills with failed attempts, the worse its decisions get — like a coworker staring at a cluttered whiteboard for 14 hours. A fresh chat starts at 100% context, like a good night's sleep.

## Order of work

1. Watch for the warning sign: the same mistake twice, looping fixes, circling.
2. Give the outgoing AI one final job: "Write a short handover note — what changed, what failed (so it is not repeated), and the exact test that proves the fix works."
3. Fire it. Open a fresh chat (or a different model) and paste only the clean note.
4. Let the new session work from the note, not from the old thread's dead ends.

## Guardrails

- Do not keep nursing a rotted thread with more prompts.
- The note is short by design: changes, failures, proof test. Nothing else.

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

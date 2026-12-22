---
name: verification-loop
description: Make the agent test its own work like a real user before handing it back. Use at the end of any build prompt, instead of manually clicking, screenshotting, and pasting errors back and forth.
---

# Verification loop

A chef who never tastes the soup sends it to the table anyway. Do not be the tester: modern agents can launch your app, click through the flow, catch their own bugs, and fix them before reporting done.

## Order of work

1. End every build prompt with one line: "Open it up, test the flow yourself, and show me proof it works."
2. Require proof, not a claim: the agent runs the flow (or plays the game, loads the page, submits the form) and reports what it saw.
3. If its own test fails, it fixes and re-tests before handing back — no screenshot ping-pong through you.

## Guardrails

- "Done" without demonstrated proof is not done. Ask for the evidence.
- Test the main flow at minimum; edge cases follow the risk of the change.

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

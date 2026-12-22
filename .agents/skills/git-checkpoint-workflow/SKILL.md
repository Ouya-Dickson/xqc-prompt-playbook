---
name: git-checkpoint-workflow
description: Protect working code with Git save points before experimenting. Use before any risky AI change, redesign, or feature on work that currently works.
---

# Git checkpoint workflow

Git is a quicksave for code. A commit is a save point; a branch is a separate save slot for experiments. GitHub is the cloud vault holding those saves online. If AI wrecks something, roll back in one second instead of begging the chat to undo it.

## Order of work

1. Before touching anything, tell the AI in plain English: "Initialize Git and save a working checkpoint."
2. Every time the project works cleanly, save a checkpoint (commit).
3. Before any big redesign or risky feature, put the change on a separate branch (save slot).
4. If the experiment breaks working behavior, roll back to the last clean checkpoint. Do not patch forward blindly.
5. Push saves to GitHub so they survive a dead laptop or a machine switch.

## Guardrails

- No checkpoint, no experiment. Never let AI start a risky change on unprotected work.
- You do not need to memorize terminal commands — ask the AI to run them and explain what it did.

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

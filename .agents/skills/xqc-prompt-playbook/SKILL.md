---
name: xqc-prompt-playbook
description: Umbrella router for the 10 linked xQc prompt-playbook skills. Use when building something with AI from scratch or when a task needs several steps at once (scoping, prompting, safety, verification, scaling) rather than a single trick. Any model: load this first, then follow only the playbook skills the task actually needs, in order.
---

# xQc prompt playbook (umbrella)

Source: the video "He Accidentally Invented a Genius Way to Prompt AI" (Samin Yasar), summarizing streamer xQc building software with AI from zero, coached by Lauren Tan and Thariq.

This is the entry point. The 10 skills below are fire-and-forget on their own, but they are designed as a chain: each step makes the next one safe and sharper. If a task needs more than one, run the chain in order and skip only what plainly does not apply.

## The chain

1. `core-loop-first` — Lock the one core job before any polish. Build only that; graphics later.
2. `voice-dump-prompting` — Prompt by talking out loud, no backspacing; keep mid-sentence pivots.
3. `blunt-first-draft-feedback` — One blunt verdict on the first draft sets the quality standard.
4. `git-checkpoint-workflow` — Quicksave (commit) what works; branch (separate slot) for risky experiments.
5. `delusional-10x-prompting` — Ask for 10x; land at ~70% and still beat a polite prompt.
6. `prompt-translator` — Translate messy words into exact pro terms, one-line explanations, then build. Save once in CLAUDE.md/AGENTS.md or as a skill.
7. `screen-record-prompting` — When words fail, record ~20 seconds pointing and narrating; drop the clip in.
8. `verification-loop` — Agent launches and tests its own work like a user; require proof, not claims.
9. `exit-handover` — When a chat loops twice on the same bug: outgoing AI writes a short handover note (changed / failed / proof test), fresh chat takes over.
10. `bounded-swarm-orchestration` — To scale: 1 orchestrator + 2-4 subagents on separate files, Git checkpoint first, flat-rate subscription while learning (unbounded swarms burn real API money).

## Routing rules

- **Starting something new:** steps 1-2 first. Never prompt polish before the core loop works.
- **First draft looks generic:** steps 3, 5, 6.
- **Words are not landing:** step 7 (show, don't tell), combined with 5 and 6.
- **Before any risky change:** step 4. No checkpoint, no experiment.
- **Handing back work:** step 8 always. "Done" without proof is not done.
- **Chat going in circles:** step 9 immediately — do not nurse a rotted thread.
- **Anyone says "swarm everything":** step 10. Bound it or refuse the unbounded version.

## Fields it covers

Any build with a testable surface: games, websites/apps, tools, automations, agents, data pipelines, media, and (with field-specific translator terms and verification methods swapped in) hardware, ML, finance, research, and more.

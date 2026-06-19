---
type: level
level: 8
title: Autonomous Agents
created: 2026-06-10
updated: 2026-06-10
tags: [learn, level]
---

# Level 8: Autonomous Agents

**Goal:** agents that run when you are not watching. This level is equal parts capability and judgment: autonomy is a budget you spend carefully, not a switch you flip.
**Sessions:** 5-8, plus letting things run between sessions.

## Steps

1. **Pick your autonomous platform.** OpenClaw (see materials) is the current reference for a personal autonomous assistant; alternatives are fine. Install it somewhere safe: a spare machine, a VM, or clearly sandboxed. Done when: it runs and responds.
2. **Give it a small real job.** Something observable and low-stakes: morning digest, repo watcher, scheduled summary of your daily logs. Let it run for several days. Done when: it has produced output unattended for 3+ days.
3. **Watch it like an auditor.** Where could it overreach? What does it cost per day? What would it do with a malicious input? Keep notes; do not wave this off. The reflection is the graduation, not the toy.
4. **Write the reflection.** Wiki page `autonomy-safety-and-cost.md`: what you ran, what it cost, what you would and would not let it touch, what guardrails you added. Done when: written with real numbers and at least one genuine concern.
5. **Keep one automation.** Promote the experiment (or a recurring Claude Code task, or a cron-style scheduled agent) into your permanent workflow. Done when: a recurring automation has survived 2 weeks and you still want it.

## Materials

- (author material: OpenClaw setup and experiments, see ../materials/)
- (author material: my recurring automations, see ../materials/)
- Claude Code docs (headless and scheduled use): https://docs.anthropic.com/en/docs/claude-code

## Graduation checklist (the coach verifies)

- [ ] an autonomous agent experiment run end to end, 3+ unattended days
- [ ] wiki page `autonomy-safety-and-cost.md` with real numbers
- [ ] 1 recurring automation alive in your real workflow for 2+ weeks

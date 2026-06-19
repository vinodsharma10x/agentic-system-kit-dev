---
type: level
level: 7
title: Building Agents
created: 2026-06-10
updated: 2026-06-10
tags: [learn, level]
---

# Level 7: Building Agents

**Goal:** an agent is a model in a loop with tools and a goal. After this level you have built one, made two cooperate, and know why multi-agent is sometimes brilliant and often unnecessary.
**Sessions:** 6-10. This is the deepest technical level.

## Steps

1. **Use subagents inside Claude Code first.** Ask Claude to fan a research or review task out to subagents. Watch what parallelism buys and what it costs. TIL the surprises. Done when: one real task used subagents.
2. **Learn the SDK.** The Claude Agent SDK (Anthropic Academy has material; see also the API docs). Understand the loop: model, tools, results, repeat. Done when: the official quickstart runs on your machine.
3. **Build YOUR agent.** One agent, 2-3 tools, a goal from your real life: "check my ship log and nag me", "scan my wiki for orphan pages weekly", "triage my inbox folder". Done when: it completes its goal unattended at least once.
4. **Make two agents cooperate.** A producer and a critic is the classic shape: one drafts, one reviews against a checklist, the first revises. Hermes-agents style orchestration patterns go here (see materials). Done when: the handoff works and the output beats the single-agent version.
5. **Write it up.** Wiki page `my-first-agents.md`: architecture, what broke, when multi-agent is worth it and when it is theater. Done when: the page would save your past self a day.

## Materials

- Anthropic Academy (API and agents material): https://anthropic.skilljar.com/
- Claude API docs: https://docs.anthropic.com/
- (author material: Hermes agents experiments and orchestration patterns, see ../materials/)

## Graduation checklist (the coach verifies)

- [ ] a working agent built by you with the SDK or subagents, run unattended once
- [ ] a 2+ agent cooperation experiment that worked
- [ ] wiki page `my-first-agents.md`

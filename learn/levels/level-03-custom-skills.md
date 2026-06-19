---
type: level
level: 3
title: Custom Skills
created: 2026-06-10
updated: 2026-06-14
tags: [learn, level]
---

# Level 3: Custom Skills

**Goal:** cross the line from user to toolmaker, so you build FASTER. A skill is a markdown file that teaches Claude a repeatable workflow; after this level you never wait for someone else to build your tooling, and the repetitive parts of shipping get automated away.
**Sessions:** 4-8, drawn from real annoyances you hit while building.

## Steps

1. **Read the skills you already use.** Open `.claude/skills/` and read til/SKILL.md and daily-log/SKILL.md. Notice the anatomy: frontmatter with name and trigger-rich description, then instructions written TO Claude. Done when: you can say what each section does.
2. **Find your repeatable annoyance.** What do you do weekly that takes the same 10 prompts every time? Formatting something, summarizing something, checking something. That is skill #1.
3. **Build skill #1.** Write `.claude/skills/(name)/SKILL.md` yourself (ask Claude to critique it, not write it). Test it by triggering it in a fresh session. Iterate until it works on the third stranger-like phrasing, not just your exact words. Done when: it triggers and works.
4. **Use it for real.** Use skill #1 at least 3 times across different days (your daily logs will show it). Notice what annoys you about your own skill; fix it. This loop IS the craft.
5. **Build skill #2 for your system.** Something that makes THIS system better for you: a "weekly wins extractor", a "stand-up summary from my dailies", a "reading list manager". Done when: it works and you have used it.

## Materials

- The skills in this system (read them all, they are the textbook)
- Claude Code docs on skills: https://docs.anthropic.com/en/docs/claude-code
- (author video: building your first skill, see ../materials/)

## Graduation checklist (the coach verifies)

- [ ] 2 skills in `.claude/skills/` written by you
- [ ] one of them used 3+ times (visible in daily logs)

Badge in reach: Toolmaker.

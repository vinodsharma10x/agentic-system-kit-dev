# Agentic Brain Kit

Turn Claude Code and Codex into your build partner, your AI teacher, and your career coach.

A folder of markdown, 13 skills, and real agents. It builds with you, teaches you AI step by step, and helps you grow your career. Ten minutes to set up. Everything stays on your disk. Free and open source (MIT), zero API keys, zero accounts.

This is a system, not an app. Nothing to install, nothing to deploy. You open this folder in Claude Code or Codex and start talking. It also opens in Obsidian if you want the notes view.

> The developer edition. Got it from the sales page? That is [careerleap.app/agentic-brain-kit](https://careerleap.app/agentic-brain-kit).

## One folder. Five jobs. All yours.

1. **Your build partner.** Claude Code that ships projects with you, not one that just answers questions.
2. **Your AI teacher.** A path from level 0 to level 10, so you always know the next thing to learn and build.
3. **Your career coach.** The work you ship turns itself into a resume, a portfolio, and a presence people can find.
4. **Your planner.** Your day, your quarter, and your inbox, handled by talking instead of fussing.
5. **Your second brain.** Every source, note, and person you meet, captured once and linked forever.

## Quick start

1. Clone or download this folder. Keep it **private**, it will hold your real goals, projects, and people.
2. Open it in Claude Code or Codex.
3. Say: **"set up my brain system"**.
4. It runs a short interview and fills in `_context/` (who you are, your stack, what you are building, where you want to go).
5. Done. Say **"where am I"** to meet the coach, or **"start my day"**, **"new project: cli-tool"**, **"build my resume"**.

```
git clone https://github.com/vinodsharma10x/agentic-brain-kit-dev
cd agentic-brain-kit-dev
claude

# then, in the session, say:
> set up my brain system
```

Optional: pair it with a portfolio site from [build-kit](https://github.com/vinodsharma10x/build-kit) (dev-portfolio edition). Put both folders in one workspace, and the system knows how to write blog posts for its sibling site.

## Say this, get that

All 13 skills work with zero API keys, zero MCP servers, zero setup:

| Say this | Skill | What happens |
|---|---|---|
| "set up my brain system" | system-setup | First-session interview, fills `_context/` |
| "where am I" / "what's next" | coach | Your level, streak, and the exact gap to the next level |
| "TIL: closures capture variables, not values" | til | Logs the lesson, grows your wiki |
| "process my inbox" | inbox-triage | Routes everything in `inbox/` to the right home |
| "ingest this" / "query the wiki" | wiki | Turns raw sources into linked knowledge pages |
| "start my day" / "end my day" | daily-log | Today's log, your wins, your next steps |
| "plan my quarter" | quarter-plan | 1 or 2 goals, a 12-week plan, a scorecard |
| "weekly review" | weekly-review | Evidence from your logs and commits, next week's top 5 |
| "draft a post about what I shipped" | content-draft | Build-in-public content, in your voice |
| "I met with Jane" | person-update | Creates or updates the person's profile and notes |
| "new project: cli-tool" | new-project | Stamps a project folder with outcome and next action |
| "build my resume" | resume | ATS-ready resume, pre-filled from your system, PDF or DOCX* |
| "online presence" | online-presence | 5-day program: LinkedIn, personal brand, portfolio, GitHub |

*The resume skill's PDF/DOCX export is the one thing needing setup: a single `npm install`. Everything else stays zero-dependency.

## Level up from 0 to 10

This system ships with a built-in path: [learn/](learn/) takes you from "never used AI coding tools" to "builds with agents and ships in public" in 11 levels. Build first: you get something live on day one, then go deeper. Levels graduate by real artifacts (projects shipped, skills you wrote, the logs and TILs that pile up while you build), the coach verifies them, and your streak renders like a GitHub contribution graph. Works whether you are in college or have 10 years of pre-AI experience. Say **"where am I"** to begin.

## How it is organized

```
agentic-brain-kit-dev/
├── CLAUDE.md             how Claude behaves here + first-session interview
├── AGENTS.md             the same, for Codex
├── docs/                 getting-started + skills reference
├── .claude/skills/       the 13 skills (zero API keys required)
│
│   system folders (the machinery reads and writes these)
├── _context/             who you are: me, stack, now-building, voice, goals, vision
├── _ops/                 this-week.md, priorities.md, decisions.md, quarters/
├── _templates/           templates for daily notes, people, projects, TILs
│
│   the learning ladder
├── learn/                level 0 to 10: roadmap, level guides, project catalog, your progress
│
│   working folders (where you live day to day)
├── inbox/                drop anything here, the system routes it
├── projects/             one folder per build or side project
├── areas/                ongoing areas: career, learning, health
├── people/               one folder per person: profile, meetings, briefings
├── raw/                  source material you drop in, never edited
├── wiki/                 knowledge pages built from raw/ and TILs
├── daily/                daily logs, YYYY/YYYY-MM/YYYY-MM-DD.md
├── content/              build-in-public drafts and published posts
└── archive/              nothing gets deleted, it moves here
```

## The two rules that make it work

1. **`raw/` is yours, `wiki/` is the system's.** You drop source material (course notes, articles, transcripts) into `raw/` and it never gets edited. The system distills it into `wiki/` pages you never need to hand-edit. Two layers, no conflicts.
2. **Nothing gets deleted.** Outdated things move to `archive/`. Your system only grows.

## The First-Session Promise

Clone it. Say "set up my brain system." If Claude Code is not building with you by the end of that first session, delete the folder and walk away. You are out ten minutes, nothing else. No card, no account, nothing to cancel.

Built by [Vinod Sharma](https://vinodsharma.ai). Free because the developers who use this and get ahead are the people I want to build with.

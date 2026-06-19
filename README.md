# Agentic Systems Kit (Dev Edition)

Your private command center, built for a developer who builds things. A folder structure, a set of conventions, and starter skills that turn Claude Code into your career copilot: it remembers your stack and your goals, tracks what you are building and learning, drafts build-in-public content in your voice, and keeps your week pointed at shipping.

This is a system, not an app. There is nothing to install and nothing to deploy. You open this folder in Claude Code (or as part of a VS Code workspace) and start talking.

## Quick start

1. Get your own copy of this folder (Use this template on GitHub, or copy the folder).
2. Keep it **private**. Your system will hold your real goals, projects, and people.
3. Open it in Claude Code and say: **"set up my system"**.
4. Claude interviews you for a few minutes and fills in `_context/` (who you are, your stack, what you are building, where you want to go).
5. Done. Drop things in `inbox/`, log a TIL, start your day, draft a post about what you shipped.

Optional: pair it with a portfolio site from [build-kit](https://github.com/vinodsharma10x/build-kit) (dev-portfolio edition). Put both folders in one VS Code workspace. The system knows how to write blog posts for its sibling site.

## How it is organized

```
agentic-system-kit-dev/
├── CLAUDE.md             how Claude behaves here + first-session interview
├── .claude/skills/       starter skills (zero API keys required)
│
│   system folders (the system machinery reads and writes these)
├── _context/             who you are: me, stack, now-building, voice, goals
├── _ops/                 this-week.md, priorities.md, decisions.md, quarters/
├── _templates/           templates for daily notes, people, projects, TILs
│
│   the learning ladder
├── learn/                level 0 to 10: roadmap, level guides, project catalog, your progress
│
│   working folders (where you live day to day)
├── inbox/                drop anything here, Claude routes it
├── projects/             one folder per build or side project
├── areas/                ongoing areas: career, learning, health
├── people/               one folder per person: profile, meetings, briefings
├── raw/                  source material you drop in, Claude never edits it
├── wiki/                 knowledge pages Claude maintains from raw/ and TILs
├── daily/                daily logs, YYYY/YYYY-MM/YYYY-MM-DD.md
├── content/              build-in-public drafts and published posts
└── archive/              nothing gets deleted, it moves here
```

## Starter skills

All of these work with zero API keys, zero MCP servers, zero setup:

| Say this | Skill | What happens |
|---|---|---|
| "set up my system" | system-setup | First-session interview, fills `_context/` |
| "where am I" / "what's next" | coach | Your level, streak graph, and the exact gap to the next level |
| "TIL: closures capture variables, not values" | til | Logs the learning, grows your wiki |
| "process my inbox" | inbox-triage | Routes everything in `inbox/` to the right home |
| "ingest this" / "query the wiki" | wiki | Turns raw/ sources into linked knowledge pages |
| "start my day" / "end my day" | daily-log | Creates today's log, captures wins and next steps |
| "plan my quarter" | quarter-plan | Guided quarterly goal setting: pick 1-2 goals, 12-week plan, scorecard |
| "weekly review" | weekly-review | Weekly snapshot: evidence from your logs and commits, scorecard, next week's top 5 |
| "draft a post about what I shipped" | content-draft | Writes build-in-public content in YOUR voice |
| "I met with Jane" | person-update | Creates or updates the person's profile and notes |
| "new project: cli-tool" | new-project | Stamps a project folder with outcome and next action |
| "build my resume" | resume | ATS-optimized resume, pre-filled from your system, exports PDF/DOCX* |
| "online presence" | online-presence | 5-day program: LinkedIn, personal brand, portfolio plan, GitHub showcase |

*The resume skill's PDF/DOCX export is the one thing needing setup: a single `npm install`. Everything else stays zero-dependency.

## Level up from 0 to 10

This system ships with a built-in path: [learn/](learn/) takes you from "never used AI coding tools" to "builds with agents and ships in public" in 11 levels. Build first: you get something live on day one, then go deeper. Levels graduate by real artifacts (projects shipped, skills you wrote, the logs and TILs that pile up while you build), the coach verifies them, and your streak renders like a GitHub contribution graph. Works whether you are in college or have 10 years of pre-AI experience. Say **"where am I"** to begin.

## The two rules that make it work

1. **`raw/` is yours, `wiki/` is Claude's.** You drop source material (course notes, articles, transcripts) into `raw/` and Claude never edits it. Claude distills it into `wiki/` pages and you never need to edit those. Two layers, no conflicts.
2. **Nothing gets deleted.** Outdated things move to `archive/`. Your system only grows.

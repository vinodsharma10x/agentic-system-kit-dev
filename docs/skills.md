# Skills reference

The 13 skills live in `.claude/skills/`. Each is a folder with a `SKILL.md` that lists its trigger phrases and steps. Say the phrase in plain language and the skill runs. All of them work with zero API keys, zero MCP servers, zero setup.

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

*The resume skill's PDF/DOCX export needs a single `npm install`. Everything else is zero-dependency.

## The five jobs, mapped to skills

- **Build partner** - new-project, content-draft
- **AI teacher** - coach, til (the `learn/` ladder, levels 0 to 10)
- **Career coach** - resume, online-presence
- **Planner** - daily-log, quarter-plan, weekly-review, inbox-triage
- **Second brain** - wiki, person-update

Underneath all of it, **system-setup** fills `_context/`, the soul that makes every skill sound like you and know your stack.

## Adding your own

Skills are plain markdown. Copy an existing folder in `.claude/skills/`, edit the `name`, the `description` (its trigger phrases), and the steps. Your assistant picks it up automatically.

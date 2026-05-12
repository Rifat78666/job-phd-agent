# Job & PhD Discovery Agent

A personal AI agent that runs every weekday morning, finds relevant PhD positions, AI/ML industry roles, and research fellowships matching my profile, then drafts tailored outreach emails in Gmail for me to review and send.

Built on Claude's Cowork mode with the Indeed and Gmail MCP connectors, plus web search for academic and fellowship sources.

> Human-in-the-loop by design. The agent only *drafts* — it never sends mail on its own. I review every draft before it goes out.

## What it does

Each weekday at ~8 AM (Milan time), the agent:

1. **Searches Indeed** across seven query/region combos (ML engineer, AI engineer, data scientist, CV engineer, plus remote roles).
2. **Web-searches** FindAPhD, EURAXESS, jobs.ac.uk, MSCA, and DAAD for funded PhD positions and fellowships in AI/ML/CV/AI-for-science.
3. **Ranks** every find 1–10 on topical match, eligibility, career-stage fit, and deadline proximity.
4. **Drafts** up to 5 tailored emails per run — formal academic tone for professors, warmer professional tone for industry roles, brief reminders for fellowship deadlines.
5. **Logs** every opportunity to a local JSONL file so it never drafts the same posting twice.
6. **Generates LinkedIn search URLs** filtered to the last 24 hours — for manual skim, since LinkedIn forbids scraping.
7. **Notifies me** with a one-line summary and the LinkedIn links.

## Architecture

```
┌─────────────────────┐    ┌────────────────────┐    ┌──────────────┐
│  Cron: 0 8 * * 1-5  │ ─▶ │  Discovery agent   │ ─▶ │  Gmail       │
│  (Mon–Fri, 8 AM)    │    │  (Claude + MCPs)   │    │  (drafts)    │
└─────────────────────┘    └────────────────────┘    └──────────────┘
                                    │  ▲
                            ┌───────▼──┴──────┐
                            │  Indeed MCP     │
                            │  Web search     │
                            │  Web fetch      │
                            └─────────────────┘
                                    │
                                    ▼
                          ┌──────────────────────┐
                          │  rifat-agent-log     │
                          │  .jsonl (dedup)      │
                          └──────────────────────┘

                          ┌──────────────────────┐
                          │  Live dashboard      │   ◀── pulls from Gmail
                          │  (HTML artifact)     │       on every open
                          └──────────────────────┘
```

Three files do the work:

| File | Role |
|------|------|
| `agent-prompt.md` | The full prompt the scheduled task executes each morning. |
| `dashboard.html` | Live dashboard — categorizes drafts as PhD / Job / Fellowship, links to Gmail. |
| `docs/architecture.md` | Design notes — ranking criteria, why-not-LinkedIn, ToS considerations. |

## Why human-in-the-loop

I considered fully automated outreach. The honest verdict: bulk-auto-sending cold emails to professors is a known signal of inauthenticity in academic circles, and most decent jobs filter bot-submitted applications. One thoughtful, personalized email beats fifty auto-sent ones. So the agent does the heavy lifting (find + research + draft) and I do the final review + send.

## Stack

- **Claude** (Cowork mode) — orchestration, ranking, drafting
- **Indeed MCP** — industry job listings
- **Gmail MCP** — draft creation
- **Web search + fetch** — PhD / fellowship discovery
- **Scheduled tasks** — daily cron trigger
- **Cowork artifacts** — persistent dashboard

## License

MIT. Fork the prompt, swap in your own profile, point it at your own Gmail.

— [Md Rifatul Haque](https://rifat78666.github.io/)

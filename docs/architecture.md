# Architecture notes

## Why these specific sources

| Source | Why |
|--------|-----|
| **Indeed** (MCP) | Broad industry coverage with a structured API. Returns title, company, location, apply URL — enough to rank and link. |
| **FindAPhD, EURAXESS, jobs.ac.uk** | Three biggest aggregators for funded European PhD positions. EURAXESS in particular covers MSCA-funded posts directly. |
| **MSCA / DAAD / national portals** | Fellowships and structured doctoral programs. Surfaced via targeted web search; not scraped. |
| **LinkedIn** | *Not* automated. LinkedIn's ToS prohibits scraping and they actively block bots. The agent emits pre-filled search URLs for manual 60-second skim each morning. |

## Ranking rubric

Each opportunity is scored 1–10 across four dimensions, then averaged:

1. **Topical match** — does this overlap with my AI / ML / CV / data interests, or my SQA-adjacent specializations?
2. **Eligibility** — am I a viable candidate? (non-EU citizen with EU residence, MSc-in-progress, 1 yr industry XP)
3. **Career stage** — entry/mid vs. senior. Senior 7+ year roles get auto-skipped.
4. **Deadline** — closer deadlines bump priority for fellowships and PhD calls.

Only items scoring ≥ 7 get drafted. Quality over volume.

## Why human-in-the-loop

Three reasons I rejected full automation:

1. **Professors notice.** Mass-AI-generated outreach is now flagged conversationally in academic circles. One thoughtful email > fifty auto-sent ones.
2. **Application portals.** Most real jobs require submission via custom portal, often with screening questions that benefit from human judgment.
3. **Reputation is one-shot.** A bad draft sent to the wrong professor can close a door permanently. Cheap to review, expensive to recover.

So the agent maximizes *time saved on discovery and drafting* and leaves the 30-second review-and-send to me.

## Dedup logic

Every drafted opportunity gets logged to `~/Documents/Claude/rifat-agent-log.jsonl` keyed on `applyUrl`. On subsequent runs the agent reads the log and skips any URL it's already seen. Without this, the daily run would redraft the same evergreen postings indefinitely.

## What this *doesn't* do (and why)

- **Auto-apply.** See "human-in-the-loop" above. Even with portal-fill automation, the cost of one bad submission outweighs the time savings.
- **Cold-email professors directly.** Drafts always land in *my* inbox, addressed to *me*, with a `[REVIEW BEFORE SENDING]` banner. I change the recipient.
- **LinkedIn scraping.** ToS violation and trivially detected.
- **Resume editing.** A separate pass, when I want it. Auto-tailoring a CV per job is high-risk for factual drift.

## Stack details

- **Orchestration:** Claude (Cowork mode) via a single scheduled task
- **Schedule:** cron `0 8 * * 1-5` in local time
- **Connectors:** Gmail (draft creation only — never send), Indeed (job search), built-in web search/fetch
- **Persistence:** local JSONL log for dedup, Gmail itself as the drafts queue
- **UI:** persistent HTML artifact that calls `list_drafts` on open

No external server. No database. No background worker. The whole system is one prompt + one HTML page + the connectors.

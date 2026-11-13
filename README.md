<div align="center">

<img src="public/favicon.svg" width="72" alt="Narravyn logo" />

# Narravyn: AI Social Listening and Media Intelligence (MVP)

**Understand the conversation, not just the mention count.**

A runnable MVP of [Narravyn by SDLC Corp](https://sdlccorp.com/products/narravyn/): monitoring, narrative intelligence, sentiment, competitive and influencer intelligence, an evidence-linked Intelligence Copilot, response management and reporting in one workspace.

![Node.js ≥20](https://img.shields.io/badge/node-%3E%3D20-339933?logo=node.js&logoColor=white)
![Runtime dependencies: 0](https://img.shields.io/badge/runtime%20dependencies-0-6d4aff)
![Tests: 33 passing](https://img.shields.io/badge/tests-33%20passing-12b76a)

</div>

---

## Quick start

```bash
npm start            # → http://localhost:3000
npm test             # 33 tests, ~1s
```

No install step is needed: the server, NLP and UI have zero runtime dependencies. The first start generates a 30-day demo workspace in `data/db.json` (about 1,400 mentions). Timestamps are relative to "now", so the story always looks live. Delete that file, or use **Settings → Reset demo data**, to regenerate it.

**Optional: Claude for the Copilot.** Run `npm install` (installs the optional `@anthropic-ai/sdk`) and set `ANTHROPIC_API_KEY`. Claude (`claude-opus-5-5`, override with `NARRAVYN_MODEL`) then writes Copilot answers and response drafts *from the locally computed evidence only*. Any answer citing a source that is not in the evidence is rejected, and the local answer is used instead.

| Env var | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `NARRAVYN_DATA` | `data/db.json` | Data file |
| `NARRAVYN_API_KEY` | (unset) | If set, all non-GET API calls need `X-API-Key` |
| `ANTHROPIC_API_KEY` | (unset) | Enables Claude for Copilot prose and drafts |
| `NARRAVYN_LLM=off` | (unset) | Force the local engine even with a key |

## The demo story

The workspace monitors **Halvia Mobile**, a fictional carrier, against three fictional competitors: Telluma, Corvane Wireless and Brisa Connect. All people, handles and outlets are invented.

| When | What happens | What Narravyn detects |
|---|---|---|
| ~20 days ago | 5G Ultra launch | Positive narrative, creator and press reviews |
| ~11 days ago | $5 legacy-plan price increase | Negative backlash narrative |
| ~60h ago | **Network outage** in the Mountain region | Critical volume spike, sentiment drop, journalist and influencer alerts, legal ("class action", "regulators") and public-safety ("911") keyword alerts |
| last 72h | Telluma "Switch & Save" campaign | Competitive share-of-voice movement |
| last 5 days | Location-data privacy clause | **Emerging** negative narrative, small but accelerating |

### 5-minute guided demo

1. **Overview**: the KPI cards and volume chart show the outage spike. "Needs attention" lists the critical alerts.
2. **Copilot**: ask *"Why did negative sentiment rise in the last 72 hours?"*. The answer names the driver, when and where it started, who amplified it and the secondary drivers, with `M-xxxxx` chips that open the source posts.
3. **Alerts**: open the *Conversation spike* alert → **Open case** (P1, routed to Network Ops).
4. **Case**: click **✧ Suggest response** (channel `media-statement` or `x`). The draft uses only the narrative's approved playbook facts. **Submit for approval**.
5. Switch user (top right) to **Daniel Ortiz · manager** → Approve. Then **Rebecca Lin · executive** → Approve. Back as **Aisha** → **Publish response**. The timeline and **Settings → Audit trail** record every step.
6. **Narratives → Location data sharing concerns** shows the next issue forming. **Competitors** shows Telluma's share-of-voice jump.
7. **Reports**: executive briefing → *Save as PDF*.

Also try: **⟳ Pull live mentions** (simulated always-on ingestion that re-runs detection), adding a monitoring query or an alert rule in Settings, and approving `CASE-1003` as its submitter (blocked by segregation of duties).

## Features → product page mapping

| Narravyn capability | In this MVP |
|---|---|
| Social listening & media monitoring | Unified mention stream across X, Reddit, news, YouTube, Instagram, TikTok, Facebook, forums, blogs and podcasts. Saved monitoring queries (terms + exclusions), filters, search, CSV export, ingestion API |
| Narrative intelligence | Signal-based narrative classifier (98.7% agreement with the storyline), momentum (72h vs prior 72h), rising/fading, sparklines, per-narrative drill-down |
| Sentiment analysis | Explainable lexicon scorer: clause-scoped negation, boosters, contrast ("but"/"still"), damped questions, domain phrases ("no signal", "SOS only"). Every mention shows *why* it was scored that way |
| Competitive intelligence | Share of voice and change, net sentiment and change, news coverage, reach, volume trends, top narratives per brand |
| Influencer intelligence | Impact ranking (reach × engagement × volume), stance, journalist/creator/analyst filters, author profiles |
| Detection | Conversation spikes (z-score vs 14-day baseline), sentiment shifts, emerging narratives, influencer activity, competitive movement and priority keyword rules. Alerts carry their metrics and evidence mentions |
| Intelligence Copilot | Intent-routed analysis (why / emerging / compare / who / recommend / summary / narrative / search) that returns the answer, citations, time window and structured evidence. Optional Claude prose, grounded and citation-checked |
| Response management | Cases from alerts, mentions or narratives; owners, teams, priorities and SLAs; AI-suggested, playbook-grounded drafts with channel limits; configurable approval chains per priority; escalation; publish; resolve; full timeline |
| Reporting | Live dashboards, executive briefing, PR intelligence, branded newsletter, daily digest preview, print-to-PDF HTML |
| Governance | Role-based access (analyst, manager, executive, admin), segregation of duties, audit trail, optional API key, rate limiting |

## REST API (`/api/v1`)

Identify the acting user with the `X-Narravyn-User` header (e.g. `u-aisha`, `u-daniel`, `u-rebecca`, `u-admin`). The default is the analyst.

| Method & path | Purpose |
|---|---|
| `GET /health`, `GET /meta` | Status, workspace metadata, users, permissions |
| `GET /overview?days=7&entity=halvia` | Dashboard KPIs, series, share of voice, narratives, influencers |
| `GET /mentions?q=&entity=&source=&sentiment=&narrative=&query=&days=&sort=&limit=&offset=` | Mention search |
| `POST /mentions` | Ingest one mention, an array, or `{mentions: [...]}`. They are enriched, then detection re-runs |
| `POST /mentions/simulate` | Simulate a burst of live mentions |
| `GET /mentions/:id` | Mention with AI explanation |
| `GET /narratives`, `GET /narratives/:id` | Narrative intelligence |
| `GET /competitors`, `GET /influencers`, `GET /authors/:id` | Competitive and influencer intelligence |
| `GET /alerts`, `GET /alerts/:id`, `POST /alerts/:id/triage`, `POST /alerts/:id/case` | Detection and triage |
| `POST /copilot` `{question}` | Intelligence Copilot |
| `GET/POST /cases`, `GET/PATCH /cases/:id` | Cases |
| `POST /cases/:id/draft/suggest`, `PUT /cases/:id/draft` | AI draft / manual edit |
| `POST /cases/:id/submit`, `/decision` `{decision, note}`, `/publish`, `/escalate`, `/resolve` | Workflow |
| `GET /reports/:type` and `/reports/:type.html` (`brief`, `pr`, `newsletter`, `digest`) | Reports (JSON / printable HTML) |
| `GET /export/mentions.csv` | Export |
| `GET/POST /queries`, `DELETE /queries/:id`, `GET/POST /rules`, `PATCH /settings`, `GET /audit`, `POST /admin/reset` | Configuration and governance |

```bash
curl -X POST localhost:3000/api/v1/mentions -H 'content-type: application/json' \
  -d '{"text":"Was Halvia hacked? My data got leaked","source":"reddit","author":"u/someone","followers":120}'
# → enriched mention + a new "Security and data incident" alert
```

## Project structure

```
server.js          HTTP server: API + static SPA, minute-by-minute detection refresh
src/seed.js        Fictional brands, narratives (signals, playbooks), authors, 30-day storyline
src/nlp.js         Sentiment, entity detection, narrative classification, queries, keywords
src/metrics.js     Volume series, share of voice, narrative stats, influence ranking, breakdowns
src/detect.js      Spike / sentiment / emerging / influencer / competitive / keyword detection
src/copilot.js     Intelligence Copilot (local evidence engine + optional Claude prose)
src/respond.js     Playbook-grounded response suggestions
src/reports.js     Executive briefing, PR intelligence, newsletter, digest, printable HTML
src/llm.js         Optional Claude client (dynamic import of @anthropic-ai/sdk)
src/service.js     Store, enrichment pipeline, case workflow, RBAC, audit, persistence
src/api.js         REST routes, auth header, API key, rate limiting
public/            Vanilla-JS SPA + dependency-free SVG charts
tests/             node:test suites (NLP, detection, Copilot, service, API)
```

## MVP vs. the full platform

| Area | MVP | Full Narravyn |
|---|---|---|
| Data sources | Seeded storyline + ingestion API + simulated live feed | Licensed social firehoses, news and print feeds, broadcast, video and podcast transcription |
| NLP | Explainable lexicon and signal models, English | Multilingual transformer models, entity linking, visual and speech search |
| Narratives | Curated narrative signals + momentum | Unsupervised clustering and automatic narrative discovery |
| Identity | User switcher + RBAC | Enterprise SSO (SAML/OIDC), SCIM provisioning |
| Storage | JSON file | Scalable search index and data warehouse, retention policies |
| Publishing | "Publish" records the response | Native publishing to social and newsroom channels |

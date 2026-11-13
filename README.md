<div align="center">

<img src="public/favicon.svg" width="80" alt="Narravyn AI social listening logo" />

# Narravyn: Open-Source AI Social Listening & Media Intelligence Platform

**Understand the conversation, not just the mention count.**

Narravyn is an open-source **AI social listening**, **media monitoring** and **brand reputation management** platform built in Node.js. It brings real-time mention tracking, **narrative intelligence**, explainable **sentiment analysis**, **competitive intelligence**, **influencer analytics**, crisis detection, an evidence-linked **AI Copilot (powered by Claude)**, PR response workflows and executive reporting into one workspace.

[![Node.js ≥20](https://img.shields.io/badge/node-%3E%3D20-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![Runtime dependencies: 0](https://img.shields.io/badge/runtime%20dependencies-0-6d4aff)](package.json)
[![Tests: 33 passing](https://img.shields.io/badge/tests-33%20passing-12b76a)](tests)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-ff69b4)](#contributing)
[![Claude AI](https://img.shields.io/badge/AI-Claude-d97757)](#ai-copilot-with-claude-optional)

[Quick start](#quick-start) · [Features](#features) · [Screenshots](#screenshots) · [Demo walkthrough](#5-minute-guided-demo) · [REST API](#rest-api) · [Architecture](#architecture) · [FAQ](#faq) · [Product page](https://sdlccorp.com/products/narravyn/)

<br/>

<img src="docs/images/overview.png" width="900" alt="Narravyn social listening dashboard showing mention volume, net sentiment, share of voice, top narratives and critical crisis alerts" />

</div>

---

## Table of contents

- [Why Narravyn?](#why-narravyn)
- [Features](#features)
- [Screenshots](#screenshots)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [AI Copilot with Claude (optional)](#ai-copilot-with-claude-optional)
- [The demo story](#the-demo-story)
- [5-minute guided demo](#5-minute-guided-demo)
- [Use cases](#use-cases)
- [REST API](#rest-api)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Testing](#testing)
- [MVP vs. the full platform](#mvp-vs-the-full-platform)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Why Narravyn?

Most **social media monitoring tools** count mentions and graph sentiment. Comms, PR and brand teams need answers to harder questions: *why* sentiment dropped, *which narrative* drives it, *who* amplifies it, and *what to say next*.

Narravyn answers those questions. It is also easy to run and inspect:

- **Zero runtime dependencies.** Clone it and run `npm start`. No database, no build step, no `npm install` needed.
- **Explainable AI.** Every sentiment score, narrative label and alert shows the evidence behind it, with no black-box output.
- **Grounded generative AI.** The optional Claude-powered Copilot can only cite mentions it was given. If an answer cites anything else, the local answer replaces it.
- **End to end.** One app covers listening, detection, analysis, response approval and reporting.

## Features

| Capability | What you get |
|---|---|
| 📡 **Social listening & media monitoring** | One mention stream across X (Twitter), Reddit, news, YouTube, Instagram, TikTok, Facebook, forums, blogs and podcasts. Saved Boolean-style monitoring queries (terms + exclusions), filters, full-text search, CSV export and an ingestion API |
| 🧭 **Narrative intelligence** | Signal-based narrative classification (98.7% agreement with the reference storyline), momentum (last 72h vs the previous 72h), rising and fading narratives, sparklines and per-narrative drill-down |
| 💬 **Sentiment analysis** | Explainable lexicon-based NLP with clause-scoped negation, intensity boosters, contrast handling ("but"/"still"), damped questions and domain phrases ("no signal", "SOS only"). Every mention shows *why* it got its score |
| 🏁 **Competitive intelligence** | Share of voice (SOV) and its change, net sentiment, news coverage, reach, volume trends and top narratives for each competitor |
| ⭐ **Influencer analytics** | Impact ranking (reach × engagement × volume), stance detection, journalist, creator and analyst filters, and author profiles |
| 🚨 **Crisis detection & real-time alerts** | Conversation spikes (z-score against a 14-day baseline), sentiment shifts, emerging narratives, influencer activity, competitor moves and priority keyword rules (legal, safety, security). Each alert carries its metrics and evidence |
| 🤖 **AI Intelligence Copilot** | Ask questions in plain English ("why did negative sentiment rise?", "who is driving this?", "compare us to Telluma"). Answers come with citations, a time window and structured evidence. Claude can optionally write the answer text |
| ✍️ **Response management & approvals** | Cases from alerts, mentions or narratives. Owners, teams, priorities and SLAs. AI-suggested, playbook-grounded reply drafts with per-channel limits. Approval chains set per priority, escalation, publishing and a full timeline |
| 📊 **Reporting** | Live dashboards, an executive briefing, PR intelligence reports, a branded newsletter and a daily digest, all printable to PDF |
| 🔐 **Governance & security** | Role-based access control (analyst, manager, executive, admin), segregation of duties, a full audit trail, an optional API key and rate limiting |

## Screenshots

### AI Intelligence Copilot: answers with evidence

Ask in plain English. Every claim links to the source mentions (`M-xxxxx`), the time window and the people who amplified it.

<img src="docs/images/copilot.png" alt="Narravyn AI Copilot explaining why negative sentiment rose, with the main driver, locations, amplifying journalists and cited source mentions" />

### Narrative intelligence: see the stories behind the mentions

<table>
<tr>
<td width="50%"><img src="docs/images/narratives.png" alt="Narrative intelligence view showing rising and steady narratives with 30-day sparklines, 72-hour momentum and net sentiment" /></td>
<td width="50%"><img src="docs/images/narrative-outage.png" alt="Narrative drill-down for a network outage with timeline, approved response playbook, linked alerts and top amplifiers" /></td>
</tr>
<tr>
<td align="center"><sub>Narratives ranked by 72-hour momentum</sub></td>
<td align="center"><sub>Drill-down: timeline, playbook, alerts and amplifiers</sub></td>
</tr>
</table>

### Competitive and influencer intelligence

<table>
<tr>
<td width="50%"><img src="docs/images/competitors.png" alt="Competitive intelligence benchmark with share of voice, net sentiment, news coverage, reach and conversation volume by brand" /></td>
<td width="50%"><img src="docs/images/influencers.png" alt="Influencer analytics table ranking journalists, creators and analysts by audience, engagement, stance and impact score" /></td>
</tr>
<tr>
<td align="center"><sub>Share of voice and brand benchmark</sub></td>
<td align="center"><sub>Influencers ranked by impact and stance</sub></td>
</tr>
</table>

### Crisis alerts and response approval workflow

<table>
<tr>
<td width="50%"><img src="docs/images/alerts.png" alt="Real-time crisis detection alerts for conversation spikes, influencer activity and competitive movement, each with open case and investigate actions" /></td>
<td width="50%"><img src="docs/images/case-approval.png" alt="Response case with AI-drafted, playbook-grounded media statement, approval chain, linked conversations and activity timeline" /></td>
</tr>
<tr>
<td align="center"><sub>Spike, sentiment, influencer and keyword alerts</sub></td>
<td align="center"><sub>AI-drafted response going through approval</sub></td>
</tr>
</table>

## Quick start

**Requirements:** [Node.js](https://nodejs.org) 20 or newer.

```bash
git clone https://github.com/SDLC-corp/Narravyn-AI-MVP.git
cd Narravyn-AI-MVP
npm start            # → http://localhost:3000
```

```bash
npm run dev          # auto-restart on file changes
npm test             # 33 tests, ~1s
npm run reset        # regenerate the demo workspace
```

The first start generates a 30-day demo workspace in `data/db.json`, with about 1,400 mentions. Timestamps are relative to "now", so the dashboards always look live. To start over, delete that file or use **Settings → Reset demo data**.

## Configuration

| Env var | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `NARRAVYN_DATA` | `data/db.json` | Path to the data file |
| `NARRAVYN_API_KEY` | (unset) | If set, every non-GET API call needs an `X-API-Key` header |
| `ANTHROPIC_API_KEY` | (unset) | Turns on Claude for Copilot answers and response drafts |
| `NARRAVYN_MODEL` | `claude-opus-5-5` | The Claude model to use |
| `NARRAVYN_LLM=off` | (unset) | Use the local engine even when an API key is set |

## AI Copilot with Claude (optional)

Narravyn works fully offline with its local, explainable engine. To have Claude write Copilot answers and response drafts, install the optional SDK and set your key:

```bash
npm install                       # installs the optional @anthropic-ai/sdk
export ANTHROPIC_API_KEY=sk-ant-...
npm start
```

**How grounding works:** Narravyn first finds and ranks the evidence locally: mentions, metrics, narratives and authors. Claude sees *only* that evidence. Narravyn rejects any answer that cites a mention ID missing from the evidence, and serves the local answer instead. If Claude fails or refuses, the local engine also takes over.

## The demo story

The demo workspace monitors **Halvia Mobile**, a fictional mobile carrier, against three fictional competitors: Telluma, Corvane Wireless and Brisa Connect. All people, handles and outlets are invented.

| When | What happens | What Narravyn detects |
|---|---|---|
| ~20 days ago | 5G Ultra launch | Positive narrative, creator and press reviews |
| ~11 days ago | $5 legacy-plan price increase | Negative backlash narrative |
| ~60h ago | **Network outage** in the Mountain region | Critical volume spike, sentiment drop, journalist and influencer alerts, legal ("class action", "regulators") and public-safety ("911") keyword alerts |
| last 72h | Telluma "Switch & Save" campaign | Competitive share-of-voice movement |
| last 5 days | Location-data privacy clause | **Emerging** negative narrative, small but accelerating |

## 5-minute guided demo

1. **Overview**: the KPI cards and volume chart show the outage spike. "Needs attention" lists the critical alerts.
2. **Copilot**: ask *"Why did negative sentiment rise in the last 72 hours?"*. The answer names the driver, when and where it started, who amplified it and the secondary drivers, with `M-xxxxx` chips that open the source posts.
3. **Alerts**: open the *Conversation spike* alert → **Open case** (P1, routed to Network Ops).
4. **Case**: click **✧ Suggest response** (channel `media-statement` or `x`). The draft uses only the narrative's approved playbook facts. Then click **Submit for approval**.
5. Switch user (top right) to **Daniel Ortiz · manager** → Approve. Then **Rebecca Lin · executive** → Approve. Back as **Aisha** → **Publish response**. The timeline and **Settings → Audit trail** record every step.
6. **Narratives → Location data sharing concerns** shows the next issue forming. **Competitors** shows Telluma's share-of-voice jump.
7. **Reports**: executive briefing → *Save as PDF*.

You can also try **⟳ Pull live mentions** (simulated always-on ingestion that re-runs detection), add a monitoring query or alert rule in Settings, or try to approve `CASE-1003` as its submitter. Segregation of duties blocks that approval.

## Use cases

- **PR & corporate communications**: spot a crisis early, understand what drives it, and publish an approved statement quickly.
- **Brand & marketing teams**: track brand health, campaign reception and share of voice against competitors.
- **Customer experience**: find product and service issues (outages, pricing backlash) as customers start talking about them.
- **Risk, legal & compliance**: get alerts on legal, regulatory, security and public-safety keywords, with a full audit trail.
- **Developers & data teams**: use the REST API as a reference design for social listening, NLP enrichment, anomaly detection and grounded LLM features.

## REST API

All routes live under `/api/v1`. Set the acting user with the `X-Narravyn-User` header (`u-aisha`, `u-daniel`, `u-rebecca` or `u-admin`). The default user is the analyst.

| Method & path | Purpose |
|---|---|
| `GET /health`, `GET /meta` | Status, workspace metadata, users and permissions |
| `GET /overview?days=7&entity=halvia` | Dashboard KPIs, series, share of voice, narratives and influencers |
| `GET /mentions?q=&entity=&source=&sentiment=&narrative=&query=&days=&sort=&limit=&offset=` | Mention search |
| `POST /mentions` | Ingest one mention, an array, or `{mentions: [...]}`. Mentions are enriched, then detection re-runs |
| `POST /mentions/simulate` | Simulate a burst of live mentions |
| `GET /mentions/:id` | One mention with its AI explanation |
| `GET /narratives`, `GET /narratives/:id` | Narrative intelligence |
| `GET /competitors`, `GET /influencers`, `GET /authors/:id` | Competitive and influencer intelligence |
| `GET /alerts`, `GET /alerts/:id`, `POST /alerts/:id/triage`, `POST /alerts/:id/case` | Detection and triage |
| `POST /copilot` `{question}` | Intelligence Copilot |
| `GET/POST /cases`, `GET/PATCH /cases/:id` | Cases |
| `POST /cases/:id/draft/suggest`, `PUT /cases/:id/draft` | AI-suggested or manually edited draft |
| `POST /cases/:id/submit`, `/decision` `{decision, note}`, `/publish`, `/escalate`, `/resolve` | Approval workflow |
| `GET /reports/:type` and `/reports/:type.html` (`brief`, `pr`, `newsletter`, `digest`) | Reports as JSON or printable HTML |
| `GET /export/mentions.csv` | CSV export |
| `GET/POST /queries`, `DELETE /queries/:id`, `GET/POST /rules`, `PATCH /settings`, `GET /audit`, `POST /admin/reset` | Configuration and governance |

**Example: ingest a mention and trigger an alert**

```bash
curl -X POST localhost:3000/api/v1/mentions -H 'content-type: application/json' \
  -d '{"text":"Was Halvia hacked? My data got leaked","source":"reddit","author":"u/someone","followers":120}'
# → enriched mention + a new "Security and data incident" alert
```

**Example: ask the Copilot**

```bash
curl -X POST localhost:3000/api/v1/copilot -H 'content-type: application/json' \
  -d '{"question":"Why did negative sentiment rise in the last 72 hours?"}'
```

## Architecture

```mermaid
flowchart LR
    A[Sources<br/>X · Reddit · News · YouTube<br/>TikTok · Instagram · Podcasts] -->|Ingestion API| B[Enrichment<br/>sentiment · entities<br/>narratives · keywords]
    B --> C[(Mention store)]
    C --> D[Detection<br/>spikes · sentiment shifts<br/>emerging narratives · keywords]
    C --> E[Metrics<br/>share of voice · influence<br/>momentum]
    D --> F[Alerts]
    E --> G[AI Copilot<br/>local evidence engine<br/>+ optional Claude]
    F --> H[Cases & approvals<br/>playbook-grounded drafts]
    G --> H
    H --> I[Publish & audit trail]
    E --> J[Reports & dashboards]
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
public/            Vanilla-JS single-page app + dependency-free SVG charts
tests/             node:test suites (NLP, detection, Copilot, service, API)
```

**Tech stack:** Node.js (ES modules, built-in `http` and `node:test`), vanilla JavaScript, hand-built SVG charts, JSON file storage and the optional Anthropic Claude SDK.

## Testing

```bash
npm test
```

33 tests cover sentiment and NLP edge cases, the detection algorithms, Copilot grounding and citation checks, the case workflow and RBAC, persistence and the REST API. They run in about one second with no network access.

## MVP vs. the full platform

This repository is a runnable MVP of [Narravyn by SDLC Corp](https://sdlccorp.com/products/narravyn/).

| Area | MVP (this repo) | Full Narravyn |
|---|---|---|
| Data sources | Seeded storyline, ingestion API and a simulated live feed | Licensed social firehoses, news and print feeds, broadcast, video and podcast transcription |
| NLP | Explainable lexicon and signal models, English only | Multilingual transformer models, entity linking, visual and speech search |
| Narratives | Curated narrative signals and momentum | Unsupervised clustering and automatic narrative discovery |
| Identity | User switcher and RBAC | Enterprise SSO (SAML/OIDC) and SCIM provisioning |
| Storage | JSON file | Scalable search index, data warehouse and retention policies |
| Publishing | "Publish" records the response | Native publishing to social and newsroom channels |

## FAQ

**What is social listening?**
Social listening means monitoring online conversations about a brand, its competitors and its industry, then analyzing them for sentiment, themes and trends. Media monitoring applies the same idea to news and broadcast coverage. Narravyn does both and adds narrative-level analysis.

**How is narrative intelligence different from sentiment analysis?**
Sentiment analysis tells you whether people are positive or negative. Narrative intelligence groups mentions into the *stories* people tell, such as "network outage" or "price hike backlash". It then tracks each story's momentum, sources and amplifiers, so you know what to respond to.

**Do I need an AI API key?**
No. Every feature works offline with the local, explainable engine. Setting `ANTHROPIC_API_KEY` only improves the wording of Copilot answers and response drafts.

**Can I connect real data?**
Yes. Send mentions from any source (social APIs, RSS, news feeds, webhooks) to `POST /api/v1/mentions`. Each one is enriched and run through detection right away.

**Is it free to use?**
Yes. The MVP is MIT-licensed. For the enterprise platform, see the [Narravyn product page](https://sdlccorp.com/products/narravyn/).

## Contributing

Contributions are welcome: bug reports, feature ideas, new data connectors, NLP improvements and documentation fixes.

1. Fork the repository and create a branch: `git checkout -b feature/my-change`
2. Make your change and add tests where they make sense
3. Run `npm test` and make sure every test passes
4. Open a pull request that describes what you changed and why

If Narravyn is useful to you, please **⭐ star the repo**. It helps other people find it.

## License

[MIT](LICENSE) © [SDLC Corp](https://sdlccorp.com)

---

<div align="center">

Built by <a href="https://sdlccorp.com">SDLC Corp</a> · <a href="https://sdlccorp.com/products/narravyn/">Narravyn product page</a>

<sub>Keywords: social listening, media monitoring, brand monitoring, sentiment analysis, narrative intelligence, competitive intelligence, share of voice, influencer marketing analytics, crisis management, reputation management, PR software, AI copilot, Claude, LLM, NLP, Node.js</sub>

</div>

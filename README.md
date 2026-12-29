## Hey, I'm Aaron 🌊

`Software Engineer` prev @ **GDS Group**

### Sooo... Job Hunting

* Early in my job search, I sent ~300 cold applications and received 42 automated rejection emails, sometimes in less than a minute of applying, with zero interview invites - even for junior and internship roles.

* Behold! The dreaded ATS (Application Tracking System). Beloved by rocket-powered recruiters and loathed by candidates, especially in this job market.

* Clearly my applications were running through automated screening criteria that ranked them poorly.

* So I built and deployed **Regekt**, an autonomous UK and EMEA-Remote job-sourcing pipeline, fail-safe Gmail triage agent, Meta WhatsApp Cloud API Flash notifier, and React telemetry dashboard that screens **4,870 verified sources across 24 ATS, enterprise, self-hosted FAANG+, startup sitemap, and search connectors** daily at 07:30 UK plus bi-hourly intraday `<24h` Flash sweeps (~7.5m full crawl on GCP Cloud Run, ~£0.016 per 100 jobs screened, ~£1.38/mo net GCP + OpenAI compute) with Stage 3 zero-Chrome Google Doc prep + Best-Fit CV recommendations and spaced overflow email batching (max 10/email, >= 2h spacing) - cutting sourcing noise down to only the roles genuinely aligned with my CV and converting into active engineering interviews.

  * I have landed **4 interviews** with Regekt since launching.

---

  > ***Regekt*** = *( Regex + Reject + Get Rekt )*

👇🏾 **Take a look**

[![RegektAI](https://img.shields.io/badge/RegektAI-repository-0070c9?logo=probot&logoColor=white)](https://github.com/aaronhowellai/RegektAI)
[![Live Telemetry Dashboard](https://img.shields.io/badge/Live_Telemetry_Dashboard-regekt.mazago.io-111111?logo=googlecloud&logoColor=white)](https://regekt.mazago.io)

### Telemetry Dashboard

I built a read-only **React 19 + TypeScript (strict) + Vite** telemetry dashboard backed by **FastAPI** (`GET /api/metrics`, `GET /api/health`) so I can inspect live pipeline economics, board coverage, rubric weights, knock-out rules, and model evaluation results in one place with zero hardcoded UI metrics.

* **Overview & Sources:** Live KPI cards (cost per 100 jobs with real-time ECB `USD -> GBP` FX conversion and a GBP/USD currency switcher, 4,870 monitored sources, average score, and screening pass rate), breakdown across three target verticals (`Previous-Job-Parity`, `Early-Career UK`, `AI-Native Startups`), and per-ATS source distribution with an expandable `View companies` drawer.

<p align="left">
  <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/screenshots/dashboard_overview_sources.png" alt="RegektAI Telemetry Dashboard Overview and Sources" width="100%" />
</p>

* **Scoring Pipeline & Rubric Weights:** Breaks down the 3-stage assessment flow (`Crawl & Location Gate`, `Deterministic Rubric`, `LLM Audit & Failover`) alongside interactive `Rubric Weights`, `KO Rules`, and `Model Evals` tabs dynamically hydrated from Python config and benchmark artifacts.

<p align="left">
  <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/screenshots/dashboard_evaluation_rubric.png" alt="RegektAI Telemetry Dashboard Evaluation Pipeline and Rubric Weights" width="100%" />
</p>

* **KO Rules & False-Positive Rescues:** Surfaces how Stage 2 LLM verification rescues regex false positives (OR-list languages, optional nice-to-have gates, CS fundamentals without a CS degree, sponsored clearance) while hard-capping real dealbreakers (seniority/YoE ceiling, mandatory STEM/PhD degree, active SC/DV clearance, non-target location, paid training/fee bonds) at `<= 40`.

<p align="left">
  <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/screenshots/dashboard_ko_rules.png" alt="RegektAI Telemetry Dashboard KO Rules and False-Positive Rescues" width="100%" />
</p>

* **Dashboard stack & verification:** React 19, TypeScript (strict), Vite, FastAPI, live ECB FX (`frankfurter.app` with 6h cache), pure `Inter` typography with `tabular-nums`, OpenAI Platform-inspired monochrome hairline styling, Vitest + React Testing Library, and Playwright visual checks.

### Architecture, Live Email Digest & Meta WhatsApp Cloud API Alerts

<p align="left">
  <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/diagrams/system_design_02_target_gcp.png" alt="Dockerised RegektAI Pipeline on GCP" width="100%" />
</p>

* **Meta WhatsApp Cloud API Alert Design:** Built as a **link-free, compact bold inbox ping** (`*x new role(s)* just landed in your Gmail inbox. Check it to review and apply.`) via a Meta-approved Utility template (`regektai_inbox_alert`) with automatic text fallback inside the 24h service window. Keeping links out of WhatsApp prevents Meta marketing reclassification while Gmail delivers the full HTML digest and Stage 3 prep doc; replying `STOP`, `START`, or `SLEEP <hours>` hits the scale-to-zero `regektai-whatsapp-webhook` Cloud Run service and updates Firestore preferences live.

| Live Production Digest (Gmail Dark Mode) | Matched Roles & Dark Footer | Live WhatsApp Cloud API Flash Ping |
|---|---|---|
| <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/screenshots/email_digest_mobile_top.jpg" alt="RegektAI live production email digest top" width="250" /> | <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/screenshots/email_digest_mobile_bottom.jpg" alt="RegektAI live production email digest bottom" width="250" /> | <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/screenshots/whatsapp_flash_mobile.jpg" alt="RegektAI live Meta WhatsApp Cloud API Flash alert paired with Gmail notification" width="250" /> |

### Nitty Gritty Details

* **How the assessment gate works:** It pulls hundreds of live UK and EMEA-Remote roles directly from 4,870 verified sources across 24 connectors (`Ashby`, `Greenhouse`, `Lever` US/EU, `Workable`, `Pinpoint`, `SmartRecruiters`, `Teamtailor`, `Recruitee`, `Personio`, `Rippling`, `BambooHR`, `Workday`, `Breezy HR`, `Gem`, `Polymer`, `Google & DeepMind`, `Amazon`, `Apple`, `Netflix`, `Sitemap Careers`, `HN Who is Hiring`, `Remotive`, `Brave/Serper Direct`, and `SerpApi Google Jobs` 2-hop), excluding already-applied companies and cross-board duplicates. Every job is scored with a deterministic 0-100 weighted rubric (`55` core stack + `20` role-title fit + `15` secondary stack + `10` UK/regional remote fit, minus regex knock-out penalties), then routed through a two-stage LLM verification gate (`>= 70.0` threshold, 4-tier freshness streaming, max 10/email with Firestore overflow queue and >= 2h spacing, plus link-free Meta WhatsApp Cloud API `<24h` Flash inbox pings and automatic Best-Fit CV + local `PATH` recommendations in Stage 3 prep docs).

* **Pareto-benchmarked verification & failover:** I ran a stratified 50-job benchmark (70 calls/model with 3x repeat runs on 10 borderline jobs) across 6 OpenRouter/OpenAI model and reasoning configurations (`gpt-6-luna`, `meta/muse-ember`, and `reflection/beam-1.0` at `low` and `medium` effort). Only `gpt-6-luna:low` (`0.966` composite, 0% KO leak, 0% flip rate, `$0.0202`/100 jobs) and `meta/muse-ember:low` (`0.972` composite, `$0.0343`/100 jobs) sat on the Pareto frontier, so production runs `gpt-6-luna:low` as lead with an automatic OpenRouter circuit-breaker failover to `meta/muse-ember:low`.

* **Source-quality & 2-hop URL gates:** Stage 1c enforces a hard Tier 1/2 gate across ~25+ official ATS domains and verified direct company pages, following redirects to check the final destination host (blocking nested job-board aggregators) and running live HTTP + HTML soft-404 verification (`verify_live_job_url`) before roles ever reach LLM scoring.

* **CI golden-set evals, prompt registry & telemetry:** SHA-pinned GitHub Actions CI runs `pytest` (171 stubbed unit, SSRF/XSS security, overflow, streaming, WhatsApp command, and config-drift tests), `regekt eval` against a 22-case golden dataset (`22/22`, `accuracy=1.0`, `ko_leak_rate=0.0`, including 2 adversarial prompt-injection cases), and the React/TypeScript build on every commit. LLM prompts live in a versioned YAML registry, and runs emit structured JSON telemetry. On its first run, `regekt eval` caught a silent regression where `"staff "` in title exclusions was falsely dropping frontier-lab `"Member of Technical Staff"` roles.

* **Concurrency & serverless GCP compute:** Runs on **GCP Cloud Run Jobs** (`2 vCPU / 2Gi RAM`, scaling straight to zero between runs at ~£1.38/month net GCP + OpenAI compute) plus a scale-to-zero **Cloud Run webhook service** (`regektai-whatsapp-webhook`, `min-instances=0`, `256Mi RAM`, handling Meta WhatsApp `STOP`/`START`/`SLEEP [hours]` replies persisted in Firestore). Triggered by **Cloud Scheduler** managed cron jobs (`regektai-daily-uk` daily at `07:30` UK, `regektai-intraday-flash` every 2h skipping `02:00-04:00` UK quiet hours, and `regektai-overflow-drain` hourly at `:45` from `09:45-23:45` UK with 5m clock-slip grace, pooled Keep-Alive `HttpTransport`, exponential freshness-weighted `surface_score` ranking, and Firestore `db.get_all()` + `WriteBatch`). Inside the pipeline, 6 bounded Python `ThreadPoolExecutor` pools (`64` crawl workers, `8` web/Google Jobs verification workers, parallel Stage 2b LLM verification, and `6` Stage 3 prep workers) parallelise 99% network-I/O calls over synchronous Google/GCP SDKs while keeping rate-limited pagination and final Firestore/Gmail/Drive writes sequential and race-free.

* **Full production stack:** Python 3.14, FastAPI, Pydantic v2, React 19, TypeScript, Vite, OpenAI Responses API + OpenRouter failover, Official Meta WhatsApp Cloud API + interactive webhook, Gmail API (with inline CID avatar & read-only Stage 0 sync), Google Docs/Drive API, Jinja2 responsive HTML digests (Light & Dark Mode), SQLite and GCP Firestore deduplication, and Dockerised deployment across GCP Cloud Run Jobs/Services, Cloud Scheduler, Secret Manager, Cloud Build, and Artifact Registry.

### Next Steps?

* Next up for the dashboard: adding a filterable table of returned jobs with direct apply links, a 14-run historical trend chart for score and volume over time, and a live circuit-breaker/triage health indicator.

* After that, making ATS form filling a bit more painless, because who wants to retype the same answers to the same questions again and again until the end of time...

----

👇🏾 **For Good Old Fashioned Computer Science, Software Engineering, and ML/DL**

[![Software Engineering](https://img.shields.io/badge/software--engineering-repository-154a9b?logo=https%3A%2F%2Fstatic-00.iconduck.com%2Fassets.00%2Frobot-emoji-2048x2044-kay057lt.png&logoColor=white)](https://github.com/aaronhowellai/software-engineering)

[![Machine Learning](https://img.shields.io/badge/machine--learning--projects-repository-2ea44f?logo=https%3A%2F%2Fstatic-00.iconduck.com%2Fassets.00%2Frobot-emoji-2048x2044-kay057lt.png&logoColor=2ea44f)](https://github.com/aaronhowellai/machine-learning-projects)



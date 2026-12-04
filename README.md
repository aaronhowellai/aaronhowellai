## Hey, I'm Aaron 🌊

`Software Engineer` prev @ **GDS Group**

### Sooo... Job Hunting

* In the past few weeks, I have sent ~300 job applications and have received 42 automated rejection emails so far, sometimes in less than a minute of applying, with no interview invites - even for the most junior roles (incl. internships).

* Behold! The dreaded ATS (Application Tracking System). Beloved by rocket-powered recruiters and loathed by candidates, especially in this job market.
 
* Clearly my applications were running through automated screening criteria that ranked them poorly.

* So I built and deployed **Regekt**, an autonomous UK job-sourcing pipeline and fail-safe Gmail triage agent in 6 hours that cuts job sourcing noise by 97% across 62 live ATS boards at ~£0.25/month (1m 53s per cloud run), sending me several email job alerts per week featuring only the most aligned jobs with my CV.

  > ***Regekt*** = *( Regex + Reject + Get Rekt )*

👇🏾 **Take a look** 

[![RegektAI](https://img.shields.io/badge/RegektAI-repository-0070c9?logo=probot&logoColor=white)](https://github.com/aaronhowellai/RegektAI) 

### Nitty Gritty Details

* **How the assessment gate works:** It pulls hundreds of live UK roles directly from 62 official Ashby, Greenhouse, and Lever ATS JSON APIs (excluding already-applied companies and cross-board duplicates), scores every JD with a deterministic 0–100 weighted rubric (`55` core stack + `15` secondary stack + `20` role-title fit + `10` UK location fit, minus regex knock-out penalties), and routes candidates through a two-stage OpenAI verification gate (`≥ 63.0` threshold).

* Stage 2a runs structured Pydantic auditing to separate real dealbreakers from false-positive regex flags, and Stage 2b escalates every surviving role into a native multi-turn tool-calling agent (`read_candidate_cv`, `search_full_jd`, `check_company_history`) that cross-checks my actual CV against the full untruncated JD to catch hidden YoE, graduation-cohort, language, clearance, and STEM-degree gates (I have a BA in design... don't ask).

* Engineered with a Python and Pydantic v2 backend, a Pareto-benchmarked OpenAI Responses API (`gpt-6-luna` low vs. medium reasoning vs. Vertex AI `gemini-3.8-flash`) verifier, Gmail API and MCP integration, Jinja2 responsive HTML digests (with Dark Mode), SQLite and GCP Firestore deduplication, and containerised deployment (Docker) across GCP Cloud Run Jobs, Cloud Scheduler, Secret Manager, Cloud Build, and Artifact Registry.

### Next Steps?

* I will go ahead and take the opportunity to shoehorn Next.js or React in the project by building myself a microfrontend companion so that I can see cost/volume/performance analytics as well as surface an easy control panel for the settings of assessment criteria, gating thresholds and email frequency.

* After that, I start looking out how to make the filling of ATS forms a bit more painless, because who wants to retype the same answers to the same questions again and again until the end of time...

----

👇🏾 **For Good Old Fashioned ML/DL**

<p align="left">
  <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/diagrams/system_design_02_target_gcp.jpg" alt="Dockerised Job Intelligence Pipeline on GCP" width="100%" />
</p>

| Live Production Digest (Mobile Gmail Dark Mode) | Matched Roles & Responsive Dark Footer |
|---|---|
| <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/screenshots/email_digest_mobile_top.jpg" alt="RegektAI live production email digest top" width="280" /> | <img src="https://raw.githubusercontent.com/aaronhowellai/RegektAI/main/docs/screenshots/email_digest_mobile_bottom.jpg" alt="RegektAI live production email digest bottom" width="280" /> |

----

[![Machine Learning](https://img.shields.io/badge/machine--learning--projects-repository-2ea44f?logo=https%3A%2F%2Fstatic-00.iconduck.com%2Fassets.00%2Frobot-emoji-2048x2044-kay057lt.png&logoColor=2ea44f)](https://github.com/aaronhowellai/machine-learning-projects)




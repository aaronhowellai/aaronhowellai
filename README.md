## Hey, I'm Aaron. 🌊

`Software Engineer` prev @ **GDS Group**



* In the past few weeks, I have sent ~300 job applications and have received 42 automated rejection emails so far, sometimes in less than a minute of applying, with no interview invites - even for the most junior roles (incl. internships).

* Behold! The dreaded ATS (Application Tracking System). Beloved by rocket-powered recruiters and loathed by candidates, especially in this job market.
 
* Clearly my application running through assessment criteria that rank it poorly.

* So I just built and deployed RegektAI, an autonomous job-sourcing pipeline and fail-safe Gmail triage agent in 6 hours that cuts sourcing noise by 97% across 62 live ATS boards at ~£0.25/month (1m 53s per cloud run).

* It has my CV parsed and has learned it inside out, sources hundreds of jobs through the Google Search API, and screens out job descriptions that score below a set threshold and grading brief against YoE, techstack, and technicalities like graduation dates or whether a job requires a STEM degree.

* This was done by engineering a Python and Pydantic v2 backend with a Pareto-benchmarked OpenAI Responses API (gpt-6-luna in low vs medium reasoning vs gemini 3.8 flash) multi-turn tool-calling verifier, Gmail API and MCP integration, Jinja2 responsive HTML digests, SQLite and GCP Firestore deduplication, and containerised deployment (Docker) across GCP Cloud Run Jobs, Cloud Scheduler, Secret Manager, Cloud Build, and Artifact Registry.

----

[![RegektAI](https://img.shields.io/badge/RegektAI-repository-0070c9?logo=probot&logoColor=white)](https://github.com/aaronhowellai/RegektAI)

[![Machine Learning](https://img.shields.io/badge/machine--learning--projects-repository-2ea44f?logo=https%3A%2F%2Fstatic-00.iconduck.com%2Fassets.00%2Frobot-emoji-2048x2044-kay057lt.png&logoColor=2ea44f)](https://github.com/aaronhowellai/machine-learning-projects)




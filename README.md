<h1 align="center">Christopher Ramessar</h1>

<p align="center">
  <strong>I lead application support teams and build the tools I wish I’d had at 3 a.m.</strong>
</p>

<p align="center">
  <img src="./assets/stack/backend.svg" width="328" alt="Back end — Python, FastAPI, Node.js, PostgreSQL">
  <img src="./assets/stack/frontend.svg" width="328" alt="Front end — JavaScript, TypeScript, React, Next.js">
</p>

<p align="center">
  Sayreville, NJ ·
  <a href="https://cramessar.github.io/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/christopher-ramessar/">LinkedIn</a> ·
  <a href="mailto:ramessar40@gmail.com">ramessar40@gmail.com</a>
</p>

I’m Chris. I’ve spent about 15 years in tech, over seven of them in management. During an incident, I’ll dig into an API trace with an engineer, then explain the customer impact and next steps to a VP in two sentences.

At **Access Softek**, my team of seven engineers supports digital banking for **300+ banks and credit unions**. On weekends, I lead eight engineers and two analysts at **Symbotic**, where we support warehouse automation and robotics.

## The API returned `200 OK`. Where’s the joint owner?

I built [**Linkline Support Console**](https://github.com/Cramessar/linkline-support-console) around a fictional support ticket. A credit union member links a joint account, but only one name appears.

When I coach engineers through integration issues, I often ask, **“Can you show me one that works?”**

Put the requests side by side in Linkline. Only the working one sends `include_joint_members`. The API did exactly what the web app asked. Trace the missing flag to [a configuration change](https://github.com/Cramessar/linkline-support-console/blob/main/backend/database/seed.sql), restore it, and both names appear on the next check.

[Read the runbook](https://github.com/Cramessar/linkline-support-console/blob/main/docs/runbooks/joint-member-missing.md) · [See the comparison code](https://github.com/Cramessar/linkline-support-console/blob/main/backend/analytics/compare_analytics.py)

## More tools I’ve built

- **[Relay](https://github.com/Cramessar/cramessar.github.io/tree/main/relay)** · [Try the demo](https://cramessar.github.io/relay/) to check shift coverage, approve time off, and retry a simulated email failure without repeating the successful steps.
- **[Repomap Atlas](https://github.com/Cramessar/Repomap)** · Trace a function’s callers and dependencies. I used Repomap to see how a change in Relay’s scheduling logic could affect its UI and tests.
- **[Automation Station](https://github.com/Cramessar/local-gpt)** · Schedule an agent to extract orders from PDFs and spreadsheets. Review the line items before publishing the daily report.

For **Support Year Wrapped**, I turned a year of Jira tickets into a team retrospective. I left out individual rankings because the engineer who helped everyone else solve a tough incident might close zero tickets that day.

## What I work with

<p align="center">
  <img src="./assets/stack/support.svg" width="264" alt="Support — Jira, Zendesk, PagerDuty">
  <img src="./assets/stack/observability.svg" width="264" alt="Observability — Grafana, Prometheus, Loki">
  <img src="./assets/stack/cloud.svg" width="264" alt="Cloud &amp; systems — AWS, Linux, Cloudflare">
  <img src="./assets/stack/delivery.svg" width="264" alt="Delivery — Docker, Terraform, GitHub Actions">
  <img src="./assets/stack/data.svg" width="264" alt="Databases — MySQL, Redis, SQLite">
  <img src="./assets/stack/ai.svg" width="264" alt="AI &amp; retrieval — OpenAI, Ollama, ChromaDB">
</p>

<details>
<summary>Languages, platforms, and tools</summary>

- **Application support** · REST APIs, SQL, Jira, Zendesk, PagerDuty
- **Development** · Python, JavaScript, TypeScript, FastAPI, Node.js, React, Next.js
- **Data** · PostgreSQL, MySQL, Redis, SQLite
- **Infrastructure and delivery** · AWS, Linux, Cloudflare, Docker, Terraform, GitHub Actions
- **Observability** · Grafana, Prometheus, Loki
- **AI and retrieval** · OpenAI, Ollama, ChromaDB

</details>

*AWS Certified Cloud Practitioner · Coding Temple, Software Engineering*

Off the clock, I design laser-cut organizers and shadow boxes. One sheet of “3 mm” plywood measured 2.68 mm. Turns out input validation belongs in the workshop, too.

---

I’m open to **leadership roles in application support and technical operations**, as well as work in platform reliability and AI applications. [Get in touch](mailto:ramessar40@gmail.com)

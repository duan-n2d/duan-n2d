<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=220&section=header&text=Duan%20Nguyen%20Duy&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Data%20Engineering%20%C2%B7%20Analytics%20Engineering%20%C2%B7%20Data%20Quality&descAlignY=58&descSize=18" alt="banner" />
</p>

<h1 align="center">Hello, I'm Duan Nguyen Duy 👋</h1>

<p align="center">
	Ho Chi Minh City
</p>

<p align="center">
	<a href="https://readme-typing-svg.demolab.com">
		<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2F81F7&center=true&vCenter=true&width=760&lines=Data+Engineering+%40+Merkle+CXM;Analytics+Engineering+%7C+Data+Quality;Airflow+%7C+PostgreSQL+%7C+Salesforce+Marketing+Cloud;Turning+customer+data+into+actionable+insights" alt="Typing SVG" />
	</a>
</p>

<p align="center">
	<a href="https://www.linkedin.com/in/duannguyen2606/"><img src="https://img.shields.io/badge/LinkedIn-duannguyen2606-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
	<a href="mailto:duannguyen2606@gmail.com"><img src="https://img.shields.io/badge/Email-duannguyen2606@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
	<a href="https://github.com/duan-n2d"><img src="https://img.shields.io/badge/GitHub-duan--n2d-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
	<img src="https://komarev.com/ghpvc/?username=duan-n2d&label=Profile+views&color=2f81f7&style=for-the-badge" alt="Profile views" />
</p>

---

<p align="center"><strong>I build reliable data platforms and practical AI tools, from streaming pipelines to learning systems.</strong></p>

## 🧑‍💻 About Me
Data engineer at Dentsu – Merkle CXM with 2+ years in analytics engineering and data quality. I turn marketing, sales, and call-center data into reconciled datasets and semantic layers. My work includes Lead → Call → Order reporting, SQL models for 15+ enterprise clients, and a Claude MCP semantic layer used daily by 10+ people.

## 🚀 Featured Projects

Selected work, with methods and limitations documented in the linked repositories.

| Project | What it shows | Stack |
|---|---|---|
| [**Learning OS**](https://github.com/duan-n2d/learning-os) | Personal study desk with learning paths, spaced review, tests, AI chat and a searchable knowledge inbox. Ten tracks; content is released in reviewed batches. [UI preview](https://github.com/duan-n2d/learning-os#demo-preview-2026-12-05) | React, TypeScript, Hono, Cloudflare Workers, D1 |
| [**OpenLake Commerce Platform**](https://github.com/duan-n2d/openlake-commerce-platform) | Locally verified PostgreSQL CDC → Kafka → Flink → Iceberg pipeline, with Trino/dbt marts, quality checks and an API. Deployment hardening is ongoing. | Docker Compose, Debezium, Kafka, Flink, Iceberg, Trino, dbt |
| [**Customer Identity Platform**](https://github.com/duan-n2d/customer-identity-platform) | Customer 360 across four synthetic retail sources, with stable IDs, data contracts and a dbt gold layer. Measured 98.8% pair precision and 99.9–100% day-over-day ID stability on 6,000 synthetic people. | Python, DuckDB, Splink, dbt, Delta Lake, FastAPI |
| [**Uplift Targeting Engine**](https://github.com/duan-n2d/uplift-targeting-engine) | Budget-aware targeting on Criteo's 14M-row experiment. At a 20% budget, the selected uplift model finds 4× random targeting's incremental conversions; on conversion, it ties a response model. | LightGBM, MLflow, FastAPI, Streamlit |
| [**OSS Pulse**](https://github.com/duan-n2d/oss-pulse) | Daily dbt/DuckDB pipeline over 40,488 open-source PRs (2026-12-07), with SCD2, contracts and data health checks. Newcomers waited 19.2 h for a first response versus 5.8 h for maintainers. [Live dashboard](https://duan-n2d.github.io/oss-pulse/) | dbt, DuckDB, GitHub API, GH Archive, GitHub Actions |
| [**WorldCup Pulse**](https://github.com/duan-n2d/worldcup-pulse) | Serverless lakehouse on real API data: 104 matches, quality checks and a Bronze replay after the source went offline. [Overview app](https://huggingface.co/spaces/n2d/worldcup-pulse-overview) | GitHub Actions, DuckDB, Hugging Face, Streamlit |
| [**Dylxn Assistant**](https://github.com/duan-n2d/dylxn-assistant) | Local-first RAG over data-engineering notes. Hybrid retrieval reached 90% hit@5 versus 78% semantic-only on a 60-question project evaluation set. | Python, Qdrant, E5, SQLite FTS5, Ollama, FastAPI |
| [**Analytics Case Studies**](https://github.com/duan-n2d/analytics-case-studies) | BI dashboards, RFM segmentation, SQL marketing engine, and Data Got Talent 2024 submissions | Power BI, SQL, Python |

**Other explorations:** [Elite Football DecisionOps](https://github.com/duan-n2d/elite-football-club-decisionops-lakehouse) (governed data products; the runnable core is plain Python) · [Azure End-to-End DE](https://github.com/duan-n2d/Azure-End-to-End-Data-Engineering-Solution) (tutorial-based ADF pipelines; notebooks not included)

**Learning & research:** [AI-Augmented DE Roadmap](https://github.com/duan-n2d/learning-data-platform) · [Modern Data Stack deck](https://duan-n2d.github.io/modern-data-stack/) · [Churn prediction with time-series classification](https://github.com/duan-n2d/Predicting-customers-churn-using-time-series-classification) (paper summary: MINIROCKET, LSTM)

## 🔧 Open-source contributions

Selected pull requests (status checked 2026-12-07):

| Project | Pull request | Status |
|---|---|---|
| Apache Spark | [Fix `min_periods` for `Rolling.count` to match pandas (SPARK-43432)](https://github.com/apache/spark/pull/60614) | open |
| Apache Airflow | [Reject serde uuid and datetime payloads from a newer version](https://github.com/apache/airflow/pull/77012) | open |
| dlt | [Support delete-insert with `destination_scope` on Delta (filesystem)](https://github.com/dlt-hub/dlt/pull/4687) | open |
| Apache Ossie (incubating) | [dbt converter: keep the time spine and aggregation time dimension](https://github.com/apache/ossie-converters/pull/309) | merged |
| easystats/bayestestR | [`bayesian_as_frequentist()`: pass brms `shape` and `phi` formulas as `dispformula`](https://github.com/easystats/bayestestR/pull/806) | merged |

<details>
<summary>More pull requests</summary>

| Project | Pull request | Status on 2026-12-07 |
|---|---|---|
| Apache Airflow | [Render templated API base URLs before computing the execution API URL](https://github.com/apache/airflow/pull/77672) | open |
| PySATL | [Add the Pareto distribution family](https://github.com/PySATL/pysatl-core/pull/163) | open |
| Apache Arrow JS | [Reject record batches with missing dictionaries](https://github.com/apache/arrow-js/pull/539) | open |
| Polars | [Preserve fractional scalar values in Series ops](https://github.com/pola-rs/polars/pull/30893) | closed |
| Fivetran dbt_recurly | [Order `is_most_recent_record` with nulls last so warehouses agree](https://github.com/fivetran/dbt_recurly/pull/57) | closed |
| wheelgap/tracker | [Optional python field so a note can retire per Python](https://github.com/wheelgap/tracker/pull/53) | merged |
| Satellite mosaicking pipeline | [State the actual land/sea mask requirements](https://github.com/buckai-observatory/Automated-Cloud-Removal-and-Seamless-Satellite-Image-Mosaicking-Pipeline/pull/57) | merged |
| Free LLM API Hub | [Add a Try it playground link for Jina AI Reader](https://github.com/pacocartones/free-llm-api-hub/pull/780) | merged |

</details>

## 🔄 Analytics Data Flow

```mermaid
flowchart LR
    A[(Marketing, Sales<br/>and Call Data)] --> B[Airflow<br/>Ingestion & Quality]
    B --> C[(PostgreSQL DWH)]
    C --> D[Layered Models<br/>Raw → Marts]
    D --> E[Metrics &<br/>Semantic Layer]
    D --> F[Power BI<br/>Lead → Call → Order]
    E --> G[Claude MCP<br/>Aggregate Questions]
    C <--> H[Salesforce<br/>Marketing Cloud]
```

## 💼 Experience

### 🚀 Junior Data Engineer | Dentsu – Merkle CXM
`September 2025 – Present`
- Defined and delivered the **Lead → Call (contacted) → Order (completed / cancelled) funnel** in Power BI with five-minute refreshes, joined on phone and uid, replacing Excel reporting for operations, agent management, and strategy teams.
- Built a **Claude MCP semantic layer** on the data warehouse after a Hugging Face LLM prototype. Documented tables, columns, types, metrics, and relationships; created one source-of-truth dataset per entity, aggregation tools, per-user session IDs and secret-based access, and a 12-month query limit. Used daily by 10+ people.
- Embedded SQL and Python data-quality checks in Airflow for source-to-target row counts, null and duplicate keys, freshness, and aggregate reconciliation.
- Built and operate **10–20 bidirectional Salesforce Marketing Cloud integrations** with databases, APIs, and SFTP using Airflow, Python, and Automation Studio. Implemented incremental loads by timestamp or ID, duplicate-safe insert/upsert/overwrite, retries, and alerts.
- Sole owner of a **lead-distribution platform** from design through monitoring, serving 8 teams / ~200 agents across ~100 campaigns and processing ~600k leads and ~1M call records monthly. A Next.js app and Python scheduler use agents' last-three-day call performance while balancing distribution, then send real-time ZNS notifications. Replaced manual Excel assignment, reducing hours-long delays, duplicate/missed leads, and staff standby; setup is done once at the start of each month.
- Designed the data flow from a day-partitioned call-center database to a **PostgreSQL DWH**, with Airflow DAGs running every 30 minutes to weekly.
- Enabled campaign users to ask ad-hoc aggregate questions in natural language against raw tables, reducing one-off dashboard requests.
- Run Airflow projects in Docker with GitHub/GitLab version control and GitHub Actions CI/CD.

### 📊 Data Analyst | Antsomi Co., Ltd
`October 2024 – September 2025`
- Built layered views (raw → intermediate → small data marts) for 15+ enterprise clients, including PNJ, AEON Mall, Mega Market, Highland Coffee, and ACFC, turning partitioned source data into analysis-ready datasets across fashion, retail, F&B, e-commerce, and education.
- Reconciled source-to-platform and raw-to-dashboard data; resolved primary-key mismatches by enforcing one profile per phone and labelling secondary numbers.
- Delivered ~10 Power BI report types across fashion, retail, F&B, e-commerce, and education, including sales, journey performance, demographics, RFM, association rules, and site tracking.
- Optimized SQL over 30M+ records per month with partition pruning, column selection, early filtering, pre-aggregation, and CTEs to temp tables, **cutting processing time 2–3×**.
- Integrated 3–5 POS, e-commerce, CRM, and loyalty sources per client through APIs, SFTP, and databases, mapping data to a reusable standard schema.
- Implemented Antsomi CDP 365 solutions and audience segments; clients used RFM clusters to target campaigns and association rules to design product bundles. Automated routine data tasks with Python, increasing team efficiency by 25%, and provided client training and technical support.

### 🧩 Developer Intern | ISONICX Solution Co., Ltd
`October 2022 – December 2023`
- Designed Salesforce data models with SOQL and developed and tested Lightning Web Components (LWC).

## 🛠️ Skills

- **Analytics engineering:** SQL tuning, window functions, CTEs, dimensional and layered modelling, metric definitions, documentation, semantic layers, reconciliation, data quality, Power BI
- **Engineering:** Python, Airflow, PostgreSQL, incremental/idempotent loading, API/SFTP/database integration, Salesforce Marketing Cloud, GitHub/GitLab, Docker, GitHub Actions CI/CD
- **Familiar:** dbt, PySpark, Azure Data Factory, Databricks, Synapse, Microsoft Fabric

## 🏅 Leadership

- **Software Team Leader, ITB Club (2021–2024):** led two Business Intelligence competitions (Seasons 6 and 7), delivered two data analysis and BI workshops for 5,000+ students, and built Power BI dashboards to track program metrics.
- **Subject Matter Advisor, BI Competition Season 9 (2025):** mentored student teams on methodology, dashboards, and data storytelling.

## 📜 Certifications

<table>
  <tr>
    <td><img src="https://drm.my.salesforce.com/servlet/servlet.ImageServer?id=015Rf00000ZxOq9&oid=00DF0000000gZsu&lastMod=1772523539000" alt="Salesforce Data Cloud Consultant" width="80" /></td>
    <td>Salesforce Data Cloud Consultant</td>
  </tr>
  <tr>
    <td><img src="https://datakuity.com/wp-content/uploads/2025/05/image.png" alt="Microsoft DP-700 Fabric Data Engineer" width="80" /></td>
    <td>Microsoft DP-700 Fabric Data Engineer</td>
  </tr>
  <tr>
    <td><img src="https://thedatacommunity.org/wp-content/uploads/2026/07/dp-800_certification_logo_badge.png" alt="DP-800 SQL AI Developer" width="80" /></td>
    <td>DP-800 SQL AI Developer</td>
  </tr>
  <tr>
    <td><img src="https://images.credly.com/size/340x340/images/44994cda-b5b0-44cb-9a6d-d29b57163073/image.png" alt="Google Cloud Digital Leader" width="80" /></td>
    <td>Google Cloud Digital Leader</td>
  </tr>
</table>

## 🎓 Education

**B.Sc. Management Information Systems** | University of Economics and Law, VNU-HCM `2021 – 2025`

Prospect Award, Data Got Talent 2023 · Full scholarship, VietSeeds Foundation (2021–2025)
<br>
[Google Business Intelligence Professional Certificate](https://coursera.org/share/b049321d82e58dbc2395ef1b6bdbd2a2) `April 2024 – May 2024`

## 📈 GitHub Stats

<p align="center">
	<img height="170" src="https://github-readme-stats.vercel.app/api?username=duan-n2d&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
	<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=duan-n2d&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages" />
</p>

## 🤝 Let's Connect
- LinkedIn: [duannguyen2606](https://www.linkedin.com/in/duannguyen2606/)
- Email: [duannguyen2606@gmail.com](mailto:duannguyen2606@gmail.com)
- GitHub: [duan-n2d](https://github.com/duan-n2d)

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" alt="footer" />
</p>


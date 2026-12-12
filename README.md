<p align="center">
  <img src="assets/banner.svg" alt="Awesome Self-Service Data Preparation & Analytics" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Self-Service-Data-Preparation-Analytics

## ✨ Top Self-Service Data Preparation & Analytics Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  

*Focused on Visual Data Wrangling, No-Code/Low-Code ETL Pipelines, Spreadsheet-Style Data Cleaning, Interactive Notebooks & Self-Service BI Analytics*  

**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Self-Service Data Preparation & Analytics**. These tools empower data analysts, business users, and engineers to profile, clean, deduplicate, join, reshape, and analyze messy CSV, JSON, Parquet, and database tables visually—without writing complex boilerplate ETL scripts.

**Examples** include Oracle Data Studio, Alteryx, Trifacta (Alteryx Designer Cloud), Dataiku, Tableau Prep, Microsoft Power Query, Paxata (DataRobot), KNIME, Parabola, and Sigma Computing (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for visual workflow-based data science platforms, OpenRefine-style interactive data wranglers, spreadsheet-to-SQL self-service workspaces, reactive Python/SQL notebooks, and self-service BI tools — ideal for data analysts, analytics engineers, citizen data scientists, and operations teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **Self-Service Data Preparation & Analytics** market is estimated at **$6B–$8B+ in 2026** (within the broader $30B+ BI and data integration market), growing at a **15%–20% CAGR** driven by AI-assisted data wrangling and cloud data warehouse adoption. The sector is **moderately fragmented**: hyperscalers and enterprise suites (Microsoft Power BI, Oracle, Salesforce/Tableau) dominate broad corporate deployments, while specialized cloud-native and open-source challengers (Alteryx, Dataiku, Sigma Computing, DuckDB, Polars, n8n) capture high-growth niches in visual ETL, spreadsheet-to-SQL, and developer-first analytics.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Power Query (Power BI & Fabric Dataflows)](https://microsoft.com)** | Ubiquitous self-service data connectivity and preparation engine embedded across Excel, Power BI, and Microsoft Fabric with 100+ connectors and M-language transformations. | **$14/user/month** (Power BI Pro, billed annually); $24/user/month for PPU | **Free forever (Power BI Desktop / Fabric Free):** Unlimited local authoring & personal "My Workspace"; cannot share/collaborate in shared workspaces without Pro or F64+ capacity | **~$245B+ annual revenue** (Microsoft; ~$3T+ market cap) |
| **[Oracle Cloud Infrastructure (OCI) Data Studio](https://oracle.com)** | Built-in self-service data loading, preparation, transformation, and business modeling suite integrated natively into Oracle Autonomous Database. | **$0 (Always Free)**; paid Autonomous Database compute starts at ~$0.336/OCPU/hr (BYOL) or ~$1.34/OCPU/hr | **Always Free:** Max 2 Autonomous DB instances, 20 GB storage each, 30 simultaneous sessions, 3–6 concurrent web UI users; plus **$300 credit for 30-day trial** | **~$53B+ annual revenue** (Oracle; ~$400B+ market cap) |
| **[Tableau Prep (Tableau Cloud)](https://tableau.com)** | Visual data preparation tool providing interactive data profiling, fuzzy clustering, joins, unions, and automated flow scheduling for Tableau analytics. | **$75/user/month** (Tableau Creator Standard, billed annually; includes Tableau Prep Builder); $115/user/month Enterprise | **14-day free trial:** Full access to Tableau Desktop, Tableau Prep Builder, and Tableau Cloud/Server hosting environments | **~$35B+ annual revenue** (Salesforce; ~$250B+ market cap) |
| **[Alteryx (Designer Cloud & Alteryx One)](https://alteryx.com)** | Leading enterprise self-service data preparation, blending, spatial analytics, and drag-and-drop workflow automation platform for analysts. | **$250/user/month** ($3,000/user/year billed annually for Starter edition; up to 10 users, cloud flat-files) | **30-day free trial:** Full evaluation access to Alteryx One / Designer Cloud (requires business email); 1-year free license for students/educators via SparkED | **~$1B+ ARR** ($4.4B acquisition by Clearlake & Insight Partners) |
| **[Trifacta (Alteryx Designer Cloud)](https://alteryx.com)** | Cloud-native intelligent data wrangling platform featuring AI-assisted schema profiling, pattern recognition, and visual transformation recipes. | **$250/user/month** ($3,000/user/year billed annually via Alteryx Designer Cloud Starter; up to 10 users) | **30-day free trial:** Full evaluation access to Designer Cloud wrangling and recipe capabilities (requires business email) | **~$1B+ ARR** (Alteryx; $4.4B acquisition) |
| **[Dataiku (Dataiku Cloud)](https://dataiku.com)** | Collaborative end-to-end data science and self-service analytics platform uniting visual data prep recipes, SQL/Python notebooks, and AutoML. | **~$2,500+/month** (estimated commercial entry; custom quote-based) | **14-day free trial** for managed Dataiku Cloud (30 days via select partner marketplaces); **Free Edition** available forever for self-hosted/local single-user use | **~$350M+ ARR** ($3.7B valuation) |
| **[Sigma Computing](https://sigmacomputing.com)** | Cloud analytics and self-service data preparation platform offering a familiar spreadsheet interface backed by live SQL pushdown to cloud data warehouses. | **~$2,000/user/year** (Creator/Explorer seats on AWS Marketplace, plus enterprise platform fee; Viewer seats $0) | **7-day to 14-day free trial:** Full access to core features, AI workflows, and sample or live cloud data warehouse connections | **~$200M+ ARR** ($3B valuation) |
| **[Paxata (by DataRobot)](https://datarobot.com)** | Self-service enterprise data preparation solution designed for interactive data exploration, smart lookup joins, deduplication, and ML feature engineering. | **~$360/month** (or ~$1,500/user/year legacy standalone; DataRobot platform starts ~$2,500/month) | **30-day free trial** (DataRobot SaaS): Full access to platform & data prep features, capped at 15 vector databases, 1,000 LLM calls, and shared modeling workers | **~$285M ARR** (DataRobot; ~$400M–$500M secondary valuation) |
| **[KNIME Business Hub](https://knime.com)** | Enterprise collaboration, governance, and scheduled execution platform for sharing visual KNIME data preparation and analytics workflows across teams. | **~$39,900/year** (€35,000/year estimated Basic self-hosted); Community Hub Pro starts at **$19/month** ($99/month Team) | **31-day free trial** on AWS Marketplace (Business Hub Basic; cloud infra costs apply); **Free Personal tier** on Community Hub & **Free forever** local KNIME Desktop | **~$35M–$53M revenue** ($51.5M total funding) |
| **[Parabola](https://parabola.io)** | No-code drag-and-drop data workflow builder enabling operations and business teams to automate recurring spreadsheet, API, and database transformations. | **$20/month** (Explorer tier, paid self-serve) | **Free forever (Basic plan):** Single user, capped at **1,000 credits/month** and limited AI access (no overages permitted) | **~$19M ARR** (~$96M valuation) |



## 🛠️ Open-Source GitHub Projects

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub Repo stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code/open-source visual workflow automation platform (Parabola alternative) with 400+ nodes for automating recurring API-to-spreadsheet and database data flows.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise-ready open-source self-service BI and data exploration platform featuring SQL Lab, visual chart builders, and interactive dashboards.

- **[NocoDB](https://github.com/nocodb/nocodb)** [![GitHub Repo stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source Airtable alternative turning relational SQL databases into collaborative self-service spreadsheets, grids, pivot views, and automated workflows.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub Repo stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  User-friendly open-source self-service analytics tool allowing non-technical users to filter, join, summarize, and visualize database tables without writing SQL.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process analytical SQL database powering modern self-service data prep workflows with direct querying, joining, and cleaning across local CSV, JSON, and Parquet files.

- **[Polars](https://github.com/pola-rs/polars)** [![GitHub Repo stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Blazingly fast, multi-threaded DataFrame library in Rust and Python for high-performance data cleaning, joins, aggregations, and lazy query optimization.

- **[Marimo](https://github.com/marimo-team/marimo)** [![GitHub Repo stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers)  
  Next-generation reactive open-source Python and SQL notebook with built-in interactive dataframe viewers, UI sliders, and zero-boilerplate data app deployment.

- **[Airbyte](https://github.com/airbytehq/airbyte)** [![GitHub Repo stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Open-source ELT data integration platform with 350+ pre-built connectors for syncing SaaS APIs, databases, and files into data warehouses and lakes.

- **[JupyterLab (with Mito / PandasGUI / Sweetviz)](https://github.com/jupyterlab/jupyterlab)** [![GitHub Repo stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers)  
  Foundational open-source interactive data science workspace extensible with visual spreadsheet-to-Python code generators and automated EDA profiling tools.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard SQL-first data transformation framework enabling analytics engineers to test, document, and modularize self-service data models.

- **[ydata-profiling (formerly pandas-profiling)](https://github.com/ydataai/ydata-profiling)** [![GitHub Repo stars](https://img.shields.io/github/stars/ydataai/ydata-profiling?style=social&color=white)](https://github.com/ydataai/ydata-profiling/stargazers)  
  One-line open-source exploratory data analysis (EDA) and data quality profiling library generating rich HTML reports on missing values, distributions, and correlations.

- **[Grist](https://github.com/gristlabs/grist-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Modern open-source relational spreadsheet combining visual tables, SQL-like relationships, and native Python formulas—ideal for Sigma-style self-service analysis.

- **[OpenRefine](https://github.com/OpenRefine/OpenRefine)** [![GitHub Repo stars](https://img.shields.io/github/stars/OpenRefine/OpenRefine?style=social&color=white)](https://github.com/OpenRefine/OpenRefine/stargazers)  
  Industry-standard open-source power tool for cleaning messy data, faceted profiling, GREL regex transformations, fuzzy clustering/deduplication, and entity reconciliation.

- **[Perspective (FINOS)](https://github.com/finos/perspective)** [![GitHub Repo stars](https://img.shields.io/github/stars/finos/perspective?style=social&color=white)](https://github.com/finos/perspective/stargazers)  
  High-performance, WebAssembly-powered interactive analytics and data grid engine built for self-service pivoting, grouping, and visualizing large datasets in the browser.

- **[Great Expectations](https://github.com/great-expectations/great_expectations)** [![GitHub Repo stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Declarative data validation rules ensuring cleaned datasets meet schema, null, and range expectations before analytics.

- **[VisiData](https://github.com/saulpw/visidata)** [![GitHub Repo stars](https://img.shields.io/github/stars/saulpw/visidata?style=social&color=white)](https://github.com/saulpw/visidata/stargazers)  
  Lightning-fast open-source interactive terminal multitool for exploring, cleaning, joining, pivoting, and summarizing multi-gigabyte CSV, JSON, Parquet, and SQL datasets.

- **[Pentaho Data Integration / Kettle](https://github.com/pentaho/pentaho-kettle)** [![GitHub Repo stars](https://img.shields.io/github/stars/pentaho/pentaho-kettle?style=social&color=white)](https://github.com/pentaho/pentaho-kettle/stargazers)  
  Established open-source visual ETL and data preparation engine supporting hundreds of input/output steps, data cleansing, and scheduled workflows.

- **[Evidence](https://github.com/evidence-dev/evidence)** [![GitHub Repo stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Code-driven BI tool turning prepared SQL queries and Markdown into polished, interactive self-service data apps and reports.

- **[Apache NiFi](https://github.com/apache/nifi)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Enterprise-grade visual dataflow automation hub offering 300+ drag-and-drop processors for real-time data routing, schema conversion, and transformation.

- **[Lightdash](https://github.com/lightdash/lightdash)** [![GitHub Repo stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Open-source Looker alternative that turns your dbt project into a full self-service BI platform with metrics, charts, and Slack/scheduled deliveries.

- **[dlt (data load tool)](https://github.com/dlt-hub/dlt)** [![GitHub Repo stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Lightweight open-source Python library that automatically normalizes nested JSON APIs, infers schemas, and loads clean tables into DuckDB or cloud warehouses.

- **[Orange Data Mining](https://github.com/biolab/orange3)** [![GitHub Repo stars](https://img.shields.io/github/stars/biolab/orange3?style=social&color=white)](https://github.com/biolab/orange3/stargazers)  
  Interactive open-source visual programming suite for exploratory data analysis, data preprocessing, statistical widgets, and machine learning workflows.

- **[Dedupe](https://github.com/dedupeio/dedupe)** [![GitHub Repo stars](https://img.shields.io/github/stars/dedupeio/dedupe?style=social&color=white)](https://github.com/dedupeio/dedupe/stargazers)  
  Open-source machine learning library performing fuzzy record linkage, entity resolution, and messy CSV deduplication.

- **[Tad](https://github.com/antonycourtney/tad)** [![GitHub Repo stars](https://img.shields.io/github/stars/antonycourtney/tad?style=social&color=white)](https://github.com/antonycourtney/tad/stargazers)  
  Fast, open-source desktop tabular data viewer powered by DuckDB for effortless pivoting, filtering, and slicing large CSV and Parquet files.

- **[Rill Data](https://github.com/rilldata/rill)** [![GitHub Repo stars](https://img.shields.io/github/stars/rilldata/rill?style=social&color=white)](https://github.com/rilldata/rill/stargazers)  
  Ultra-fast open-source operational BI tool powered by DuckDB and ClickHouse enabling instant slice-and-dice self-service exploration over Parquet and SQL tables.

- **[Mito](https://github.com/mito-ds/mito)** [![GitHub Repo stars](https://img.shields.io/github/stars/mito-ds/mito?style=social&color=white)](https://github.com/mito-ds/mito/stargazers)  
  Open-source interactive spreadsheet interface inside Jupyter that automatically generates clean Python/Pandas code for every edit.

- **[DataPrep](https://github.com/sfu-db/dataprep)** [![GitHub Repo stars](https://img.shields.io/github/stars/sfu-db/dataprep?style=social&color=white)](https://github.com/sfu-db/dataprep/stargazers)  
  Fast open-source Python library accelerating exploratory data analysis, column cleaning, and standardization.

- **[Apache Hop](https://github.com/apache/hop)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Modern, metadata-driven visual data engineering and ETL platform (forked from Pentaho Kettle) featuring drag-and-drop transformation pipelines and visual debugging.

- **[KNIME Analytics Platform](https://github.com/knime)** *(GitHub Org)*  
  Flagship open-source, node-based visual data preparation, blending, machine learning, and reporting platform (strongest open-source equivalent to Alteryx and Dataiku).

**🧩 Frameworks for building custom systems**: Combine **KNIME Analytics Platform** or **OpenRefine** (visual no-code data wrangling & deduplication), **DuckDB + Polars + ydata-profiling** (fast local SQL/DataFrame preparation & automated EDA profiling), **Grist** or **Metabase** (self-service spreadsheet & visual analytics), and **n8n** (automated Parabola-style recurring data pipelines) for a complete open-source Self-Service Data Preparation & Analytics stack.

## 🤝 How to Contribute

Contributions are welcome! Feel free to open a Pull Request to add new tools, update pricing/Stars_Counts, or improve descriptions.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Self-Service-Data-Preparation-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Self-Service-Data-Preparation-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Self-Service-Data-Preparation-Analytics**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** it to customize your own stack
- 📢 **Sharing** it with your data & analytics community
- ☕ **[Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

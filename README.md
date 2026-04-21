<div align="center">

```
██████╗  █████╗ ████████╗ █████╗     ███████╗███╗   ██╗ ██████╗
██╔══██╗██╔══██╗╚══██╔══╝██╔══██╗    ██╔════╝████╗  ██║██╔════╝
██║  ██║███████║   ██║   ███████║    █████╗  ██╔██╗ ██║██║  ███╗
██║  ██║██╔══██║   ██║   ██╔══██║    ██╔══╝  ██║╚██╗██║██║   ██║
██████╔╝██║  ██║   ██║   ██║  ██║    ███████╗██║ ╚████║╚██████╔╝
╚═════╝ ╚═╝  ╚═╝   ╚═╝   ╚═╝  ╚═╝    ╚══════╝╚═╝  ╚═══╝ ╚═════╝
```

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00D9FF&center=true&vCenter=true&width=600&lines=Data+Engineer+%7C+2%2B+Years+in+Production;1M%2B+Records+Processed+Monthly;Azure+%7C+Databricks+%7C+PySpark+%7C+dbt;Medallion+Architecture+%7C+Delta+Lake;Pipeline+Reliability+%3E+Everything+Else" alt="Typing SVG" />

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-heyneeraj.netlify.app-00D9FF?style=for-the-badge&logo=netlify&logoColor=white)](https://heyneeraj.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/neeraj600)
[![Email](https://img.shields.io/badge/Email-neerajguleria956@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:neerajguleria956@gmail.com)
[![Location](https://img.shields.io/badge/New_Delhi-India-FF6B35?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

---

## `$ whoami`

```python
neeraj = {
    "name"      : "Neeraj Singh Guleria",
    "role"      : "Data Engineer",
    "company"   : "Optiemus Electronics Ltd., Noida",
    "experience": "2+ years",
    "impact"    : {
        "pipeline_scale"    : "1,000,000+ manufacturing records / month",
        "time_saved"        : "100+ engineering hours recovered / month",
        "analysis_speedup"  : "90% reduction in production analysis time",
        "failure_detection" : "Hours → 2 minutes (Grafana + Azure Monitor)",
    },
    "philosophy": "Pipelines that are tested before they ship, monitored after they do,",
    "continued" : "and reproducible across environments — always.",
    "currently" : "Building IoT Lakehouse Pipeline · Exploring Databricks Unity Catalog",
    "open_to"   : "Roles where data quality and reliability are first-class concerns",
}
```

---

## `$ cat pipeline_architecture.txt`

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MEDALLION ARCHITECTURE  (Live @ Optiemus)            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  MES / ERP  ──►  Azure Data Factory  ──►  ADLS Gen2                    │
│   (PL/SQL)         (Incremental +           │                           │
│                   Watermarking)             │                           │
│                                             ▼                           │
│                               ┌─────────────────────────┐              │
│                               │     🥉 BRONZE LAYER      │              │
│                               │   Raw landing zone       │              │
│                               │   Parquet / Delta        │              │
│                               └────────────┬────────────┘              │
│                                            │  Great Expectations        │
│                                            │  (null checks, schema)     │
│                                            ▼                           │
│                               ┌─────────────────────────┐              │
│                               │     🥈 SILVER LAYER      │              │
│                               │  PySpark cleansing       │              │
│                               │  Enrichment & SCD Type 2 │              │
│                               └────────────┬────────────┘              │
│                                            │  dbt models                │
│                                            │  (schema tests, freshness) │
│                                            ▼                           │
│                               ┌─────────────────────────┐              │
│                               │     🥇 GOLD LAYER        │              │
│                               │  Star Schema Aggregations│              │
│                               │  Synapse Dedicated Pool  │              │
│                               └────────────┬────────────┘              │
│                                            │                           │
│                               ┌────────────▼────────────┐              │
│                               │  📊 Power BI Dashboards  │              │
│                               │  4 live dashboards       │              │
│                               │  Production heads + Mgmt │              │
│                               └─────────────────────────┘              │
│                                                                         │
│  Observability:  Grafana + Azure Monitor → 2-min failure alerts        │
│  IaC:           Terraform (ADF + Databricks + Synapse + Key Vault)     │
│  Governance:    Unity Catalog + Azure Purview + RBAC                   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## `$ ls -la tech_stack/`

### ☁️ Cloud & Data Platform
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD8?style=for-the-badge&logo=apachedeltabricks&logoColor=white)

### ⚙️ Orchestration & Processing
![ADF](https://img.shields.io/badge/Azure_Data_Factory-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)

### 🛠️ Transformation & Quality
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Great Expectations](https://img.shields.io/badge/Great_Expectations-FF6B6B?style=for-the-badge&logoColor=white)
![Synapse](https://img.shields.io/badge/Azure_Synapse-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

### 💻 Languages
![Python](https://img.shields.io/badge/Python-3572A5?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

### 🏗️ DevOps & IaC
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D4?style=for-the-badge&logo=azuredevops&logoColor=white)

### 📊 BI & Observability
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

---

## `$ cat impact_metrics.log`

<div align="center">

| Metric | Before | After | Impact |
|:---|:---:|:---:|:---:|
| Production analysis time | 3–4 hrs/shift | ~0 hrs | **↓ 90%** |
| Engineering hours (manual) | 100+ hrs/month | 0 | **Fully automated** |
| Pipeline failure detection | Hours | **2 minutes** | **↓ ~98%** |
| MES extraction query time | Baseline | Halved | **↓ 50%** |
| Manual query turnaround | Days | Self-serve | **↓ 80%** |
| Records processed | — | **1M+/month** | At scale |

</div>

---

## `$ ls projects/`

<div align="center">

| Repository | Description | Stack | Stars |
|:---|:---|:---|:---:|
| [🏭 iot-lakehouse-pipeline](https://github.com/Neeraj600/iot-lakehouse-pipeline) | IoT data ingestion → Bronze/Silver/Gold lakehouse | Python, Azure, Delta Lake | ⭐ |
| [🛡️ realtime-fraud-detection](https://github.com/Neeraj600/realtime-fraud-detection) | Real-time fraud detection pipeline with streaming | Python, Kafka, Spark | ⭐ |
| [❄️ dbt-snowflake-analytics](https://github.com/Neeraj600/dbt-snowflake-analytics) | dbt models and analytics on Snowflake | dbt, Snowflake, SQL | ⭐ |
| [🎬 Netflix-Azure-Data-Engineering](https://github.com/Neeraj600/Netflix_Azure_Data_Engineering_Project) | Netflix data engineering pipeline on Azure | Jupyter, Azure, ADF | — |
| [📊 Sales-insights-data-analysis](https://github.com/Neeraj600/Sales-insights-data-analysis-project) | Sales data analysis and BI reporting | Python, Power BI | — |
| [🚗 Car-sales-Data-Engineering](https://github.com/Neeraj600/Car_sales_Data_Engineering_Project) | End-to-end car sales data engineering project | Azure, Synapse | — |

</div>

---

## `$ cat certifications.txt`

```
✅  Azure Data Engineering Masters: Build Scalable Solutions      — Udemy (2025)
✅  Azure Data Engineering for Data Engineers: DP-203 and Beyond  — Udemy (2026)
✅  B.Sc (Hons.) Data Science — K.R. Mangalam University          — 2020–2023
```

---

## `$ top`  *(GitHub activity)*

<div align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Neeraj600&show_icons=true&theme=github_dark&hide=issues&hide_border=true&bg_color=0d1117&title_color=00D9FF&icon_color=00D9FF&text_color=c9d1d9&hide_rank=false" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Neeraj600&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=00D9FF&text_color=c9d1d9" />
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com?user=Neeraj600&theme=github-dark-blue&hide_border=true&background=0d1117&ring=00D9FF&fire=FF6B35&currStreakLabel=00D9FF" />
</div>

---

<div align="center">

```
╔══════════════════════════════════════════════════════════╗
║   Open to Data Engineering roles where pipeline          ║
║   quality and infrastructure reliability are treated     ║
║   as first-class concerns — not afterthoughts.           ║
╚══════════════════════════════════════════════════════════╝
```

[![Portfolio](https://img.shields.io/badge/View_Portfolio-00D9FF?style=for-the-badge&logo=netlify&logoColor=black)](https://heyneeraj.netlify.app)
[![Email](https://img.shields.io/badge/Get_In_Touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:neerajguleria956@gmail.com)

*"Data pipelines are only as good as the tests that guard them."*

</div>

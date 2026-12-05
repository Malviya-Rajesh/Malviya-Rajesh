# Rajesh Kumar Malviya

**Senior Data Engineer** focused on AWS, big data platforms, streaming and MLOps. Based in Mumbai, India.

I build the data systems that businesses depend on to bill customers correctly and make decisions quickly, and I make them fast, governed and affordable to run.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rajesh--kumar--malviya-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/rajesh-kumar-malviya)
[![Kaggle](https://img.shields.io/badge/Kaggle-malvirex-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://kaggle.com/malvirex)
[![Email](https://img.shields.io/badge/Email-01rajeshnmalviya%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:01rajeshnmalviya@gmail.com)

## Selected work

### Conversational analytics

*Turning a business question into a trusted, governed answer in seconds, with no SQL and no ticket to the data team.*

| | |
|---|---|
| **Problem** | Every new report waited on an analyst. Managers and ops leads were blocked on data they were entitled to see. |
| **Hard part** | A language model will confidently pick the wrong table, the wrong join or the wrong definition of a business term. In analytics, a wrong answer that looks right is worse than no answer. |
| **Approach** | Ground the model in the company's own metadata (catalog, lineage, business context through OpenMetadata) instead of letting it guess, then generate SQL, run it on the data lake and return the result as an auto-built chart. |
| **Built to run as a product** | Authentication, role-based access control, MCP tool integrations and agents, with a stateless design that scales horizontally behind a cloud load balancer. |
| **Used by** | Managers, team leads and operations leads. |

<details>
<summary><b>Design decisions I made, and why</b></summary>

- **Metadata over prompt-stuffing.** Business meaning lives in the catalog, so answers stay consistent when tables change and the model is not re-taught the schema on every request.
- **Access control in the platform, not in the prompt.** Users only see data their role allows, whatever they ask.
- **Stateless services.** Any instance can serve any request, so capacity grows by adding instances and not by redesigning.
- **One question per conversation turn.** Keeps context focused and the generated SQL easier to verify.

</details>

**Skills demonstrated:** applied GenAI on governed enterprise data, data governance, platform design, product thinking.

`text-to-SQL` `LLM agents` `MCP` `OpenMetadata` `AWS data lake` `RBAC`

---

### Billion-record usage metering for enterprise telecom

*Computing exactly how much data every SIM used, accurately enough to bill large enterprises from it.*

| | |
|---|---|
| **Problem** | Enterprise customers are billed and reported on per-SIM data usage. It has to be correct, and it has to land inside a fixed processing window. |
| **Hard part** | Roughly 1.5 billion records per run, with 500+ business-rule combinations applied to them. Volume and rule complexity multiply each other, and billing leaves no room for approximate answers. |
| **Constraint** | The run shares a 6-node Apache Doris cluster with other workloads, so brute force was not an option. |
| **Result** | A full run completes in about 6 hours. Reports are used by large enterprise customers against SLA-driven turnaround targets. |
| **My role** | Engineered the pipeline, and led the team of 5+ around it, including requirement sessions with customer senior leads and status updates to VP-level stakeholders. |

**Skills demonstrated:** large-scale data processing, performance engineering under shared-resource limits, correctness-critical systems, delivery under SLA.

`SQL` `Apache Doris` `Python` `Airflow` `AWS`

---

## How I work

- **Performance is a feature.** Query and job tuning across my pipelines cut average query time by about 40% and CPU use by about 30%.
- **Prove it before building it.** I validate cloud designs through POCs on AWS before they reach production.
- **Own the delivery.** I set technical direction and review standards, and I am the person the client talks to when it matters.
- **Cover the whole path.** Ingestion, lake and warehouse design, governance, dashboards, ML deployment and GenAI products.

## Also built

- Real-time ingestion on Kafka, Kafka Streams and Airflow, sustaining 1K to 10K messages per second for industrial condition monitoring, with alerting APIs and OpenSearch dashboards.
- ETL and ELT on AWS (Glue, S3, Redshift, Athena, Lambda) delivering analytics-ready data to dashboards and ML workflows.
- Forecasting and segmentation models taken to production with MLflow, Docker and CI/CD.

## Tech stack

| Area | Tools |
|---|---|
| Languages | Python, SQL, PySpark |
| Streaming and orchestration | Kafka, Kafka Streams, Airflow |
| Cloud and warehousing | AWS (S3, Glue, Redshift, Athena, Lambda, CloudWatch), Apache Doris, OpenSearch |
| Architecture | ETL/ELT, data lakes, batch and real-time pipelines, data modelling, query optimisation |
| MLOps and DevOps | MLflow, Docker, CI/CD, Git, Linux |
| Governance | OpenMetadata (catalog and lineage) |
| AI and ML | scikit-learn, PyTorch, Hugging Face, RAG, text-to-SQL |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat&logo=opensearch&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

## Credentials

- AWS Certified Data Engineer, Associate
- MS in Machine Learning and AI, Liverpool John Moores University
- PG Diploma in Machine Learning and AI, IIIT Bangalore
- B.E. in Computer Engineering, Savitribai Phule Pune University
- Neural Networks and Deep Learning, DeepLearning.AI

## Get in touch

I am open to Senior Data Engineer and data platform roles in Mumbai. The best way to reach me is by [email](mailto:01rajeshnmalviya@gmail.com) or on [LinkedIn](https://linkedin.com/in/rajesh-kumar-malviya).

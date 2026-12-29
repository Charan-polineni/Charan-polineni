<div align="center">

# Charan Polineni

### Senior AI/ML Engineer | Generative AI · Agentic AI · RAG · MLOps

**9+ years in technology · Grounded retrieval, Python engineering and production ML**


[![Python validation](https://github.com/Charan-polineni/energy-rag-assistant/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Charan-polineni/energy-rag-assistant/actions/workflows/tests.yml)

</div>



## 🌐 Connect

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Charan-polineni)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:charanv740@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/charan-venkat-8a3600362)
[![Portfolio repositories](https://img.shields.io/badge/Explore%20Projects-0A7B83?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Charan-polineni?tab=repositories)

---

## Featured portfolio — engineering evidence

I prioritize projects that can be cloned, run, tested and inspected. These are independent portfolio demonstrations—not employer code or claims about production deployment.

| Project | Engineering work you can inspect | Reproducible evidence |
| --- | --- | --- |
| **[Energy RAG Assistant](https://github.com/Charan-polineni/energy-rag-assistant)** <br> <sub>Flagship · evidence-first retrieval</sub> | BM25 by default, optional Titan embedding retrieval with a local SQLite vector index, bounded source-aware evidence, citation validation, abstention, optional Bedrock Claude extractive generation, bounded local text ingestion and a loopback HTTP API. | [Architecture & quick start](https://github.com/Charan-polineni/energy-rag-assistant#readme) · [Benchmark methodology](https://github.com/Charan-polineni/energy-rag-assistant#measure-retrieval-on-the-demo-data) · [CI history](https://github.com/Charan-polineni/energy-rag-assistant/actions) |
| **[Fraud Detection ML Pipeline](https://github.com/Charan-polineni/fraud-detection-nn)** | 50,000 synthetic transactions, leakage-aware train/validation/test split, training-only resampling, validation-based threshold selection and held-out evaluation. | [Metrics, confusion matrix & reproduction steps](https://github.com/Charan-polineni/fraud-detection-nn#readme) |
| **[Policy Compliance Checker](https://github.com/Charan-polineni/agentic-ai-compliance-assistant)** | Deterministic plan–evaluate–report workflow, structured findings, input validation and human review boundaries. | [Architecture, demo & tests](https://github.com/Charan-polineni/agentic-ai-compliance-assistant#readme) · [CI](https://github.com/Charan-polineni/agentic-ai-compliance-assistant/actions) |

### Inspect the implementation — code, tests & CI

These links take reviewers directly to the implementation and its validation—not just project summaries.

| Engineering area | Open the implementation | Open the validation |
| --- | --- | --- |
| **Grounded retrieval & ranking** | [BM25 source index](https://github.com/Charan-polineni/energy-rag-assistant/blob/main/source_index.py) · [evidence budgeting & citations](https://github.com/Charan-polineni/energy-rag-assistant/blob/main/context.py) | [retrieval tests](https://github.com/Charan-polineni/energy-rag-assistant/blob/main/test_source_index.py) · [benchmark code](https://github.com/Charan-polineni/energy-rag-assistant/blob/main/benchmark.py) |
| **API contracts & safe abstention** | [HTTP API implementation](https://github.com/Charan-polineni/energy-rag-assistant/blob/main/api.py) · [answer assembly](https://github.com/Charan-polineni/energy-rag-assistant/blob/main/answer.py) | [API tests](https://github.com/Charan-polineni/energy-rag-assistant/blob/main/test_api.py) · [Python CI workflow](https://github.com/Charan-polineni/energy-rag-assistant/blob/main/.github/workflows/tests.yml) |
| **Fraud ML evaluation discipline** | [training & validation-based model selection](https://github.com/Charan-polineni/fraud-detection-nn/blob/main/src/train.py) · [inference path](https://github.com/Charan-polineni/fraud-detection-nn/blob/main/src/predict.py) | [pipeline regression tests](https://github.com/Charan-polineni/fraud-detection-nn/blob/main/tests/test_pipeline.py) · [generated metrics](https://github.com/Charan-polineni/fraud-detection-nn/blob/main/results/metrics.json) · [CI workflow](https://github.com/Charan-polineni/fraud-detection-nn/blob/main/.github/workflows/tests.yml) |
| **Agent-style policy workflow & human review** | [deterministic plan/evaluate/report implementation](https://github.com/Charan-polineni/agentic-ai-compliance-assistant/blob/main/compliance_assistant.py) · [sample intake](https://github.com/Charan-polineni/agentic-ai-compliance-assistant/blob/main/sample_vendor.json) | [input, control and CLI tests](https://github.com/Charan-polineni/agentic-ai-compliance-assistant/blob/main/test_compliance_assistant.py) · [CI workflow](https://github.com/Charan-polineni/agentic-ai-compliance-assistant/blob/main/.github/workflows/tests.yml) |

### Selected, reproducible results

| Project | Evidence | Important boundary |
| --- | --- | --- |
| Energy RAG | **0.80 Hit Rate@3** and **0.80 MRR@3** on five labeled synthetic questions; two out-of-scope queries return no hits. The dependency-free suite and benchmark modes pass in GitHub Actions on Python 3.9 and 3.12. | Tiny synthetic retrieval fixture—not a production benchmark or LLM answer-quality claim. Optional Titan/Claude paths are not exercised by the zero-cost CI suite; fake-client tests validate adapter contracts without AWS calls. [Reproduce locally](https://github.com/Charan-polineni/energy-rag-assistant#quick-start). |
| Fraud detection | On one 10,000-row synthetic test split, the validation-selected neural network recorded **0.913 F1**, **0.870 recall** and **0.997 ROC-AUC**. | Deliberately separable synthetic data; not a real-world fraud-performance claim. |
| Compliance assistant | Tests exercise conditional controls, complete/missing evidence, malformed input and CLI behavior. | Rules-based prototype; no LLM, legal advice or automated final compliance decision. |

### Energy RAG — architecture at a glance

[![Energy RAG Assistant architecture](https://raw.githubusercontent.com/Charan-polineni/energy-rag-assistant/main/docs/architecture.svg)](https://github.com/Charan-polineni/energy-rag-assistant)

Additional project: [Resilient API Monitor](https://github.com/Charan-polineni/resilient-api-monitor) (local service monitoring).

**How to read this portfolio:** production experience is described separately in the About section; the repositories above demonstrate selected engineering patterns using synthetic or fictional data. Each project documents what is implemented, how to reproduce it, and what it does not claim.

## About me

I'm an AI/ML engineer with 9+ years in technology, from Python application development to machine learning and enterprise generative AI.

- **Enterprise AI:** My production experience includes Claude on Amazon Bedrock, RAG pipelines, semantic search and multi-turn conversation management.
- **Engineering:** I build Python APIs and cloud-based ML services with an emphasis on deployment, testing, monitoring and maintainability.
- **Applied machine learning:** Loan risk scoring, fraud detection and telecom anomaly detection are core experience areas; portfolio demonstrations use synthetic data.
- **Reliable AI:** I focus on grounded answers, retrieval evaluation, latency, cost, least-privilege access and human oversight.
- **Currently exploring:** Agent orchestration, Model Context Protocol (MCP), and practical LLM evaluation through personal projects and ongoing learning.


## Core technology stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-0F766E?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![SageMaker](https://img.shields.io/badge/SageMaker-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-2C6FBB?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Engineering focus

Grounded retrieval, agent orchestration, Python APIs, cloud ML and evaluation.

## 📊 GitHub activity

<div align="center">

[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Charan-polineni&show_icons=true&hide_border=true&rank_icon=github&theme=transparent)](https://github.com/Charan-polineni)
[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Charan-polineni&layout=compact&hide_border=true&theme=transparent)](https://github.com/Charan-polineni?tab=repositories)
[![Contribution Streak](https://streak-stats.demolab.com?user=Charan-polineni&hide_border=true&theme=transparent)](https://github.com/Charan-polineni)

</div>

<sub>These cards are dynamically generated from public GitHub activity and repository metadata. They are supplementary profile visuals; the featured projects and reproducible evidence above are the primary portfolio proof.</sub>

## Certifications & learning credentials

| Credential | Type |
| :--- | :--- |
| ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white) **[AWS Certified Machine Learning Engineer – Associate](https://www.credly.com/badges/3e0c7972-c210-4d42-933f-f0ea28167964/public_url)** | Certification |
| ![Oracle](https://img.shields.io/badge/Oracle-C74634?style=flat-square) **[Oracle Agentic AI Foundations Associate](https://catalog-education.oracle.com/ords/certview/sharebadge?id=D59E05D0965F08F7DAE878ACB6483A988C23D735DFE7BE2428B26C21C24365CD)** | Certification |
| ![Nebius](https://img.shields.io/badge/Nebius-111827?style=flat-square) **[Nebius AI CloudOps Engineer Certification – Associate](https://www.credly.com/earner/earned/share/3e9c449c-3d8b-4a45-a611-ee1ee133dd4a)** | Certification |
| ![Nebius](https://img.shields.io/badge/Nebius-111827?style=flat-square) **[Nebius Certified Agentic AI Builder – Associate](https://www.credly.com/badges/ce0f18dd-e5f6-4b13-ad57-ead6bd8d2489)** | Certification |
| ![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white) **[Databricks Generative AI Fundamentals](https://credentials.databricks.com/fdc06be3-6b26-4265-89a7-557dda130551)** | Learning credential |

---

<div align="center">

[![Explore my repositories](https://img.shields.io/badge/Explore%20my%20repositories-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Charan-polineni?tab=repositories)

</div>

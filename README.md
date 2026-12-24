<div align="center">

# Charan Polineni

### Senior AI/ML Engineer | Generative AI · Agentic AI · RAG · MLOps

**9+ years in technology · Grounded retrieval, Python engineering and production ML**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Agentic AI](https://img.shields.io/badge/Agentic%20AI-6957D8?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-0F766E?style=flat-square)

[![Python validation](https://github.com/Charan-polineni/energy-rag-assistant/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Charan-polineni/energy-rag-assistant/actions/workflows/tests.yml)

</div>



## 🌐 Connect

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Charan-polineni)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:charanv740@gmail.com)
[![Portfolio repositories](https://img.shields.io/badge/Explore%20Projects-0A7B83?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Charan-polineni?tab=repositories)

---

## Featured portfolio — engineering evidence

I prioritize projects that can be cloned, run, tested and inspected. These are independent portfolio demonstrations—not employer code or claims about production deployment.

| Project | Engineering work you can inspect | Reproducible evidence |
| --- | --- | --- |
| **[Energy RAG Assistant](https://github.com/Charan-polineni/energy-rag-assistant)** <br> <sub>Flagship · evidence-first retrieval</sub> | BM25 by default, optional Titan embedding retrieval with a local SQLite vector index, bounded source-aware evidence, citation validation, abstention, optional Bedrock Claude extractive generation, bounded local text ingestion and a loopback HTTP API. | [Architecture & quick start](https://github.com/Charan-polineni/energy-rag-assistant#readme) · [Benchmark methodology](https://github.com/Charan-polineni/energy-rag-assistant#measure-retrieval-on-the-demo-data) · [CI history](https://github.com/Charan-polineni/energy-rag-assistant/actions) |
| **[Fraud Detection ML Pipeline](https://github.com/Charan-polineni/fraud-detection-nn)** | 50,000 synthetic transactions, leakage-aware train/validation/test split, training-only resampling, validation-based threshold selection and held-out evaluation. | [Metrics, confusion matrix & reproduction steps](https://github.com/Charan-polineni/fraud-detection-nn#readme) |
| **[Agentic AI Compliance Assistant](https://github.com/Charan-polineni/agentic-ai-compliance-assistant)** | Deterministic plan–evaluate–report workflow, structured findings, input validation and human review boundaries. | [Architecture, demo & tests](https://github.com/Charan-polineni/agentic-ai-compliance-assistant#readme) · [CI](https://github.com/Charan-polineni/agentic-ai-compliance-assistant/actions) |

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

Additional prototypes: [Banking AI Chatbot](https://github.com/Charan-polineni/banking--ai-chatbot) (keyword routing; not a connected bank agent) and [Resilient API Monitor](https://github.com/Charan-polineni/resilient-api-monitor) (local service monitoring).

**How to read this portfolio:** production experience is described separately in the About section; the repositories above demonstrate selected engineering patterns using synthetic or fictional data. Each project documents what is implemented, how to reproduce it, and what it does not claim.

## About me

I'm an AI/ML engineer with 9+ years in technology, from Python application development to machine learning and enterprise generative AI.

- **Enterprise AI:** My production experience includes Claude on Amazon Bedrock, RAG pipelines, semantic search and multi-turn conversation management.
- **Engineering:** I build Python APIs and cloud-based ML services with an emphasis on deployment, testing, monitoring and maintainability.
- **Applied machine learning:** Loan risk scoring, fraud detection and telecom anomaly detection are core experience areas; portfolio demonstrations use synthetic data.
- **Reliable AI:** I focus on grounded answers, retrieval evaluation, latency, cost, least-privilege access and human oversight.
- **Currently exploring:** Agent orchestration, Model Context Protocol (MCP), and practical LLM evaluation through personal projects and ongoing learning.


## 🧰 Core technology stack

### AI, GenAI & Agentic AI

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LLMs](https://img.shields.io/badge/LLMs-6E40C9?style=for-the-badge)
![Generative AI](https://img.shields.io/badge/Generative%20AI-8B5CF6?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-0F766E?style=for-the-badge)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-2563EB?style=for-the-badge)
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-475569?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-7C3AED?style=for-the-badge)
![Tool Calling](https://img.shields.io/badge/Tool%20Calling-0E7490?style=for-the-badge)
![Structured Outputs](https://img.shields.io/badge/Structured%20Outputs-0F766E?style=for-the-badge)

### Retrieval, search & data

![OpenSearch](https://img.shields.io/badge/Amazon%20OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![BM25](https://img.shields.io/badge/BM25-334155?style=for-the-badge)
![Embeddings](https://img.shields.io/badge/Embeddings-7C3AED?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

### Machine learning & MLOps

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Amazon SageMaker](https://img.shields.io/badge/Amazon%20SageMaker-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Model Evaluation](https://img.shields.io/badge/Model%20Evaluation-0F766E?style=for-the-badge)
![Feature Engineering](https://img.shields.io/badge/Feature%20Engineering-2563EB?style=for-the-badge)

### Cloud, APIs & engineering

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Azure AI](https://img.shields.io/badge/Azure%20AI-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-0A7B83?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

<sub>Badges and skills below are grouped by relevance. They represent experience and working knowledge at different depths—not a claim of equal production expertise across every tool.</sub>

## Engineering focus

| Generative AI | Agentic systems | ML engineering |
| :--- | :--- | :--- |
| Grounded retrieval and citations | Tool calling and orchestration | Model evaluation and deployment |
| Hybrid search and RAG evaluation | Human oversight and guardrails | Monitoring and reproducible pipelines |
| Amazon Bedrock and Claude | LangGraph and MCP exploration | Python APIs and AWS infrastructure |

<details>
<summary><strong>Technical skills and tools</strong> — expand for the full stack</summary>

The stack below reflects my production experience and wider technical toolkit; familiarity with a tool does not imply production deployment expertise.

### Generative AI & Agentic Systems

![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-FF9900?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-0F766E?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-6255DB?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-171717?style=flat-square)
![LLM Evaluation](https://img.shields.io/badge/LLM%20Evaluation-8B5CF6?style=flat-square)

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-7C3AED?style=flat-square)
![Tool Calling](https://img.shields.io/badge/Tool%20Calling-0891B2?style=flat-square)
![Structured Outputs](https://img.shields.io/badge/Structured%20Outputs-DB2777?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-9333EA?style=flat-square)
![Human-in-the-Loop](https://img.shields.io/badge/Human--in--the--Loop-D97706?style=flat-square)

### Retrieval & knowledge engineering

![Hybrid Search](https://img.shields.io/badge/Hybrid%20Search-2563EB?style=flat-square)
![BM25](https://img.shields.io/badge/BM25-0D9488?style=flat-square)
![Embeddings](https://img.shields.io/badge/Embeddings-7C3AED?style=flat-square)
![Reranking](https://img.shields.io/badge/Reranking-DB2777?style=flat-square)
![Document Chunking](https://img.shields.io/badge/Document%20Chunking-EA580C?style=flat-square)
![Metadata Filtering](https://img.shields.io/badge/Metadata%20Filtering-0284C7?style=flat-square)
![Source Citations](https://img.shields.io/badge/Source%20Citations-059669?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square)

### Semantic search & data

![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-167D9A?style=flat-square)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-E11D48?style=flat-square)
![Pinecone](https://img.shields.io/badge/Pinecone-7C3AED?style=flat-square)

### Data engineering & streaming

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square)
![ETL / ELT](https://img.shields.io/badge/ETL%20%2F%20ELT-0D9488?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square)

### Programming & APIs

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-0E7490?style=flat-square)

![Async Python](https://img.shields.io/badge/Async%20Python-3776AB?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square)
![API Integration](https://img.shields.io/badge/API%20Integration-0891B2?style=flat-square)
![Retries & Timeouts](https://img.shields.io/badge/Retries%20%26%20Timeouts-D97706?style=flat-square)
![Circuit Breakers](https://img.shields.io/badge/Circuit%20Breakers-7C3AED?style=flat-square)

### Machine Learning

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-2C6FBB?style=flat-square)

### AWS Cloud & MLOps

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![SageMaker](https://img.shields.io/badge/SageMaker-FF9900?style=flat-square)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square)
![ECS](https://img.shields.io/badge/ECS-E97200?style=flat-square)
![CloudWatch](https://img.shields.io/badge/CloudWatch-E7157B?style=flat-square)

![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square)
![API Gateway](https://img.shields.io/badge/API%20Gateway-FF4F8B?style=flat-square)
![EventBridge](https://img.shields.io/badge/EventBridge-FF4F8B?style=flat-square)
![ECS Fargate](https://img.shields.io/badge/ECS%20Fargate-FF9900?style=flat-square)
![CI/CD](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square)

### AI Reliability & Security

![Pytest](https://img.shields.io/badge/Pytest-0F766E?style=flat-square)
![Guardrails](https://img.shields.io/badge/Guardrails-0F766E?style=flat-square)
![Retrieval Evaluation](https://img.shields.io/badge/Retrieval%20Evaluation-0F766E?style=flat-square)
![Observability](https://img.shields.io/badge/Observability-0F766E?style=flat-square)
![IAM & SSO](https://img.shields.io/badge/IAM%20%26%20SSO-0F766E?style=flat-square)

![RAGAS](https://img.shields.io/badge/RAGAS-7C3AED?style=flat-square)
![DeepEval](https://img.shields.io/badge/DeepEval-DB2777?style=flat-square)
![TruLens](https://img.shields.io/badge/TruLens-0891B2?style=flat-square)
![Human Review](https://img.shields.io/badge/Human%20Review-D97706?style=flat-square)
![OAuth 2.0](https://img.shields.io/badge/OAuth%202.0-2563EB?style=flat-square)
![JWT](https://img.shields.io/badge/JWT-9333EA?style=flat-square)
![Cost Monitoring](https://img.shields.io/badge/Cost%20Monitoring-059669?style=flat-square)

### AI-assisted engineering

![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square)
![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-8957E5?style=flat-square&logo=githubcopilot&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-2563EB?style=flat-square)

### Additional learning

Azure AI service concepts (production cloud experience is primarily AWS).

</details>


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

<div align="center">

# Hamza Bouali

**Data & AI Engineer** · Rabat / Casablanca, Morocco

[![Portfolio](https://img.shields.io/badge/Portfolio-hamza--bouali.me-000000?style=flat-square&logo=react&logoColor=white)](https://hamza-bouali.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hamza%20Bouali-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hamza-bouali-4b11861a1/)
[![Email](https://img.shields.io/badge/Email-hamzabouali322%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:hamzabouali322@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Hamza--Bouali-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Hamza-Bouali)
[![DataCamp](https://img.shields.io/badge/Certified-DataCamp-05930C?style=flat-square&logo=datacamp&logoColor=white)](https://www.datacamp.com/)

</div>

---

## About Me

Data & AI Engineer with experience building backend, data, and AI-driven systems. Strong Python background with hands-on work on APIs, AI applications, data pipelines, and system integrations. I build AI-powered applications with Gemini, LangChain, RAG, embeddings, vector search, and conversational agents, as well as React/TypeScript business applications. Experienced in PostgreSQL, Oracle, Docker, cloud services, and performance optimization, including an **89% reduction in pipeline execution time**. Engineering graduate of ESI Rabat, with a strong interest in AI-native software development and developer productivity.

---

## 🎓 Education

| Period | Degree | Institution |
|---|---|---|
| 2023 – 2026 | **Engineering Degree — Data & Software Systems** | École des Sciences de l'Information (ESI), Rabat |
| 2021 – 2023 | **CPGE — Mathematics & Physics** | CPGE Mohammed VI, Kenitra |
| 2021 | **Baccalaureate in Mathematical Sciences (Option B)** | High school, Rabat |

> ESI focus areas: Software Engineering · Data Engineering · Machine Learning · Databases · Distributed Systems · Cloud Computing · Web Development

---

## 💼 Professional Experience

### 🟡 Venture Studio Data & AI Associate — *GENESIS Founders*, Casablanca *(Dec 2026 – Present)*
- Structure and maintain the venture studio's data repositories, ensuring data quality
- Build dashboards to track opportunities, portfolio startups, and key performance indicators
- Develop knowledge bases, RAG pipelines, and AI assistants or agents
- Support technical teams and startup CTOs in building AI-powered prototypes, demos, and MVPs
- Prepare and structure data, then evaluate AI models, APIs, and tools
- Deploy prototypes and document technical decisions, data, and results
- Automate internal workflows using no-code/low-code tools, APIs, and AI assistants
- Monitor emerging tools, models, and best practices in Data & AI

### 🔵 Data / Software Engineering Intern — *Veolia Software Solutions*, Rabat *(Feb 2026 – Aug 2026)*
- Migrated and refactored **807 Silver dbt models** from Microsoft Fabric to PostgreSQL, adapting business logic for an on-premise data platform
- Built reusable **Python/Meltano ingestion connectors** for Oracle and PostgreSQL sources, supporting incremental loads and reconciliation
- Redesigned ingestion and reconciliation with **parallel processing**, cutting execution time from ~6 hours to 40 minutes (**89% faster**)
- Implemented **idempotent load and merge strategies** so recurring ingestion jobs can be rerun safely
- Containerized data services with Docker and Podman; worked across Bronze, Silver, and Gold layers in an Agile team

### 🟣 Data & AI Engineer — Freelance — *OBG Incub*, Rabat *(Jul 2023 – Nov 2025)*
- Developed full-stack features for external clients: Next.js frontend and backend logic for AI-powered services
- Integrated an AI chatbot (LangChain, Qdrant, OpenAI API) and a collaborative-filtering recommendation engine
- Designed backend RAG pipeline logic and deployed services on AWS ECS with CI/CD via GitHub Actions

### 🟠 Data Analyst Intern — *Decathlon*, Casablanca *(Jun – Aug 2025)*
- Built a pipeline extracting and consolidating data from 5 internal systems (14 GB)
- Designed a self-serve dashboard adopted by 9 stakeholders, saving 2 hours per day

### 🟢 AI & Deep Learning Intern — *AiLand*, Rabat *(Jan 2024)*
- Developed NLP workflows for **Moroccan Arabic sentiment analysis** across Arabic- and Latin-script social media text
- Contributed to a social-listening dashboard: sentiment, keyword extraction, language identification, opinion mining, and hate-speech detection
- Prepared and analyzed multilingual, unstructured text with deep-learning models to turn social content into actionable signals

---

## 🚀 Projects

### [MemorAI](https://memorai.tech) — AI-Powered Conversational Assistant *(2025)*
> FastAPI conversational assistant for text, URLs, PDFs, images, search queries, and reminders; integrated with WhatsApp and validated with 51 test users

- Integrated **Gemini** and **LangChain** for contextual responses, intent handling, and retrieval-based question answering
- Document chunking, embeddings, and **FAISS / Qdrant** retrieval, with conversation history for multi-turn context
- **Twilio** and **AWS S3** integrations for messaging and media storage

**Stack:** Python · FastAPI · Gemini · LangChain · Qdrant · FAISS · Twilio · AWS S3

---

### SmartLinee — Business Operations Web Application *(2025)*
> React/TypeScript app for users, orders, leads, billing, support, dashboards, and AI-agent management

- Protected routing, authentication state, reusable components, Redux state management, and Django API integration
- Operational dashboards and a reusable UI component library built with Webpack/Vite, Storybook, Tailwind CSS, and Material UI

**Stack:** React · TypeScript · Redux · Webpack · Vite · Axios · Firebase · Storybook

---

### Spotter — Fuel Station Route Planning API *(2025)*
> Django REST API that finds fuel stations along planned driving routes

- Geospatial distance calculations and route-based filtering
- Import and normalization workflows for thousands of station records, including duplicate handling and location processing
- Integration with geocoding and external mapping services

**Stack:** Python · Django · REST API · Geospatial Processing · PostgreSQL / SQLite

---

### Data-as-a-Service Pipeline on Microsoft Fabric *(2025)*
> End-to-end data pipeline based on the Medallion architecture

- Extracted, processed, and analyzed data from clients' on-premises databases (~900 tables, 20 GB per client)
- Used Microsoft Fabric's unified platform — Lakehouse, OneLake, Data Pipelines, Dataflow Gen2 — to structure Bronze, Silver, and Gold layers
- JDBC-based connectivity for secure ingestion, refreshing 3x/day (40 min full load, 5 min incremental)

**Stack:** Microsoft Fabric · Lakehouse · OneLake · JDBC

---

### NYC Green Taxi Data Pipeline *(2025)*
> End-to-end ETL pipeline into a star-schema OLAP warehouse

- Moved ~50 GB of NYC Green Taxi trip data into dimension and fact tables optimized for analytics
- Apache Airflow DAG with monthly scheduling, automated data validation, and automatic schema creation
- Chunked inserts, connection pooling, and indexing; automated backfill across 71+ months of history, with full runs completing in ~5 minutes

**Stack:** Apache Airflow · Spark · Python · SQL

---

### NYC Taxi Operations Intelligence Platform (Databricks Migration) *(2025 – Present)*
> [Source](https://github.com/Hamza-Bouali/NYC-DATABRICKS) — Databricks migration of the on-premises NYC Taxi pipeline into governed lakehouse data products for fleet operations, finance, and compliance

- Rebuilt the pipeline on **Databricks + Unity Catalog**, using **Auto Loader** for incremental ingestion into a Bronze/Silver/Gold/Quarantine medallion architecture on **Delta Lake**
- Data-quality rules (invalid timestamps, zero-distance trips, duplicate business keys, negative fares) with quarantine tables for auditability instead of silent data loss
- Gold dimensional models (zone, date) and daily borough performance metrics via **Databricks SQL Warehouses**
- Deployed and orchestrated with **Databricks Asset Bundles**, replacing the original Docker/Terraform-based on-premises setup
- Published 3 AI/BI dashboards (Fleet Operations, Financial Performance, Compliance & Quality)

**Stack:** Databricks · Unity Catalog · Delta Lake · Auto Loader · Databricks SQL · Databricks Asset Bundles · PySpark

---

### Real-Time Bitcoin ML Pipeline *(2025)*
> End-to-end streaming data platform for live market analytics

- Ingested live BTC-USD prices into **Apache Kafka**, processed with **Spark Structured Streaming** for per-batch model training
- FastAPI backend and interactive Streamlit dashboard exposing real-time model metrics and batch predictions
- Multi-container architecture (Kafka, Zookeeper, Spark, dashboard, API) with Docker Compose, monitoring, and metrics persistence

**Stack:** Kafka · Spark · FastAPI · Streamlit · Docker Compose

---

### Banking BI System & Data Warehouse *(2024)*
> Enterprise data warehouse and analytics platform for banking operations

- **Star schema** Data Warehouse on SQL Server
- ETL processes with **SSIS** for ingestion and transformation of complex banking data
- Interactive **Power BI** dashboards with business KPIs and predictive insights
- Optimized DirectQuery / Import connections between Power BI and SQL Server

**Stack:** SQL Server · SSIS · Power BI · Python

---

### ML & Deep Learning Models From Scratch *(2024)*
> Full mathematical implementation of ML and DL algorithms

- **6 ML models**: Linear Regression, Logistic Regression, KNN, Decision Trees, Random Forest, SVM
- **4 DL architectures**: MLP, CNN, RNN, Autoencoder
- Backpropagation and optimization algorithms implemented from scratch, evaluated on real datasets

---

## 🛠️ Technical Skills

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL%20%2F%20T--SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

### Data Engineering & Pipelines
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apache-airflow&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![PySpark](https://img.shields.io/badge/Spark%20%2F%20PySpark-E25A1C?style=flat-square&logo=apache-spark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Meltano](https://img.shields.io/badge/Meltano-311772?style=flat-square)
![Kestra](https://img.shields.io/badge/Kestra-1A1A1A?style=flat-square)
![ETL/ELT](https://img.shields.io/badge/ETL%20%2F%20ELT-FF6B6B?style=flat-square)
![Hadoop](https://img.shields.io/badge/Hadoop%20%2F%20Hive-FF6200?style=flat-square&logo=apachehadoop&logoColor=white)

### Databases & Warehouses
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoft-sql-server&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-13AA52?style=flat-square&logo=mongodb&logoColor=white)
![Redshift](https://img.shields.io/badge/AWS%20Redshift-527FFF?style=flat-square)
![Azure DW](https://img.shields.io/badge/Azure%20Data%20Warehouse-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)

### AI & ML
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain%20%2F%20LangGraph-1C3C3C?style=flat-square)
![RAG](https://img.shields.io/badge/RAG%20%26%20AI%20Agents-412991?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant%20%2F%20FAISS-DC244C?style=flat-square)
![LLM](https://img.shields.io/badge/LLMs%20(Gemini%2C%20GPT%2C%20LLaMA)-412991?style=flat-square)
![Transformers](https://img.shields.io/badge/Transformers%20%2F%20NLP-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)

### Backend & APIs
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![REST](https://img.shields.io/badge/REST%20APIs%20%2F%20Pydantic-005571?style=flat-square)

### Frontend
![React](https://img.shields.io/badge/React%20%2F%20Next.js-61DAFB?style=flat-square&logo=react&logoColor=black)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)
![Vite](https://img.shields.io/badge/Vite%20%2F%20Webpack-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Material UI](https://img.shields.io/badge/Material%20UI-007FFF?style=flat-square&logo=mui&logoColor=white)
![Storybook](https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white)

### Cloud, DevOps & Integrations
![AWS](https://img.shields.io/badge/AWS%20(EC2%2C%20S3%2C%20Lambda%2C%20RDS%2C%20Glue%2C%20ECS)-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20%2F%20Podman-2496ED?style=flat-square&logo=docker&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square&logo=azure-devops&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-4285F4?style=flat-square&logo=github-actions&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=flat-square&logo=twilio&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20%2F%20Bash-FCC624?style=flat-square&logo=linux&logoColor=black)

### Visualization & BI
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=power-bi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-CC2927?style=flat-square)

---

## 📜 Certifications

| Domain | Certification |
|---|---|
| Data Engineering | Data Engineer Associate — *DataCamp* |
| Data Science | Data Science Core Designer Certificate |
| Machine Learning | Supervised Machine Learning — *Stanford / Coursera* |
| Python | Python Data Associate — *DataCamp* |
| Big Data | Databricks Fundamentals *(preparing Databricks Data Engineering Associate)* |

---

## 🏆 Awards & Recognition

| Ranking | Competition |
|---|---|
| 🥈 2nd Place | Hackathon MDFDS — Code ESI Club |
| 🥉 3rd Place | EAIC Data Competition |
| 🎯 Top 25 / 400 | Think AI — 2nd Edition |
| 📍 20th / Top 50 Morocco | MCPC — Moroccan Competitive Programming Championship |

---

## 👥 Leadership & Volunteering

- **Co-Head, Competitive Programming Cell** — CODE-ESI *(Sep 2024 – Jun 2025)*
  Mentoring engineers in algorithmic problem-solving

- **Treasurer** — JCMP-ESI *(Sep – Dec 2024)*
  Managed club finances and budgeting

- **Sponsorship & Events Committee Member** — Moroccan Days of Future Data Scientists *(May 2024 – Present)*
  Coordinated partnerships for national data science events

---

## 🌐 Languages

| Language | Level |
|---|---|
| Arabic | Native |
| French | Professional |
| English | Professional |

---

## 🎯 Interests

AI-native applications · AI agents · Backend engineering · Full-stack development · Data systems · Developer productivity

---

## 📈 GitHub Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Hamza-Bouali&show_icons=true&theme=radical&hide_border=true" alt="GitHub Stats" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Hamza-Bouali&theme=radical&hide_border=true" alt="GitHub Streak" />
</div>

---

<div align="center">
  <strong>Data Engineering · AI Engineering · Backend & Full-Stack · Cloud Data Solutions</strong><br/>
  <a href="mailto:hamzabouali322@gmail.com">hamzabouali322@gmail.com</a>
</div>

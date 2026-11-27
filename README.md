<h1 align="center">Hi, I'm Romain 👋</h1>

<p align="center">
  <strong>Data Scientist · AI Engineer · LLM Systems</strong><br>
  Chicago, IL · <a href="https://www.linkedin.com/in/romain-salvi-dsml/">LinkedIn</a> · <a href="https://github.com/salviromain">GitHub</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Generative_AI-6C4CE3?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/Data_Science-168AAD?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/Responsible_AI-2A9D8F?style=flat-square" alt="Responsible AI">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
</p>

I build AI and data science tools for real-world problems. I’m pursuing dual master’s degrees in Computer Science at the **University of Illinois Chicago** and Data Science & Engineering at **Politecnico di Torino**. Currently working at **Schnuck Markets** as **Data Science & Gen AI Intern** from May 2026.

## ✨ At a glance

| | Impact |
|---|---|
| 🛒 **Retail AI agent** | 18 monthly users · 219 monthly sessions · data delay cut from 1 day to 15 minutes |
| 🧾 **Ad proofing** | 100+ hours/week → ~5 hours/week · ~$4/week in API costs |
| 🏙️ **Civic data assistant** | Answer correctness 84.4% → 100% on 87 eval questions · 15/15 held out · 4.1 s p95 · ~$0.003/question |
| 📄 **Research** | Co-authored paper published in the AGI 2026 proceedings |

## 🚀 Selected projects

**Data Science & Gen AI Intern · Schnuck Markets** · Remote, St. Louis · Jun 2026–Present  
I owned both projects end to end—building, demos, analyst training, guides, and biweekly manager updates.

### 🛒 POS Exception Agent · Asset Protection
Natural-language analytics across billions of point-of-sale rows. Built efficient BigQuery views and read-only safeguards; the agent became the company’s most-used Gemini Enterprise agent in October 2026 (**18 monthly users, 219 sessions**). Prompt updates for Asset Protection terminology improved evaluation results from **35/35 standard questions to 40/40**. Shipped Gemini 2.5 Flash after comparing quality, latency, and cost.

**Tools:** Python · Google ADK · Vertex AI · Gemini Enterprise · BigQuery · SQL · Domo · Google Sheets API

### 🧾 Automated Ad-Proofing · Marketing
Automated checks of promotional PDFs against source pricing data. Marketing estimated proofing time fell from **100+ to about 5 hours/week**; API costs are about **$4/week**. Caught **33/33 planted price and size errors** in testing; adding embedded PDF text improved symbol-error detection. Expanding to more ad types.

**Tools:** Python · Gemini 2.5 · PyMuPDF · Pydantic · Jupyter · GCP · scheduled runs · Drive/Sheets APIs · Google Chat

> Schnuck Markets code, data, and implementation details are company property; I share this work at a high level.

### 🏙️ [Chicago Civic Data Assistant](https://github.com/salviromain/chicago-civic-assistant)
Ask about Chicago in plain English and get answers that cite their sources: **Text-to-SQL** over 1.8M+ 311 requests, building violations and permits, and **RAG** over the Municipal Code and the proposed 2027 budget, or both in one answer. It refuses when the sources don't support an answer. On 87 hand-built questions, fixes driven by an eval harness raised answer correctness from **84.4% to 100%** and SQL execution accuracy from **79.1% to 97.7%**; **15/15** on a held-out set scored once. **2.3 s / 4.1 s** p50/p95, about **$0.003** per question. Model-written SQL is parsed against an allow-list and run under a read-only role; deployed on Cloud Run with rate limits and an eval gate in CI.

**Tools:** Python · FastAPI · PostgreSQL · pgvector · Gemini · sqlglot · Docker · Cloud Run · Neon · GitHub Actions

### 🧠 [Discovering Machine Correlates of Consciousness](https://github.com/salviromain/mccviahat)
Pirouette Software research on hardware signals during LLM inference. Published in the **AGI 2026 proceedings** (Springer LNAI 16855). [Paper](https://arxiv.org/abs/2608.28824)

**Tools:** Python · llama.cpp · Docker · Linux `perf` · CloudLab

### 💬 [Does Empathetic AI Language Cause User Attachment?](https://github.com/salviromain/llm-empathy-causal-study)
Causal study estimating a **+0.73–0.77 point** average effect on a 1–7 attachment scale, with effects varying across users.

**Tools:** Python · Sentence Transformers · scikit-learn · pandas · Mistral Small

### 🤖 [Mitigating Sycophancy in LLMs](https://github.com/salviromain/RLHF_sycophancy)
Fine-tuning and evaluation pipeline exploring ways to reduce sycophantic model behavior.

**Tools:** Python · PyTorch · Transformers · TRL · PEFT · Unsloth

### 🎙️ [Speaker Age Estimation](https://github.com/salviromain/Age-Estimation-Regression)
Ridge regression model achieved **9.056 RMSE**; ranked **top 2 of 200** in the course leaderboard.

**Tools:** Python · pandas · NumPy · librosa · scikit-learn

### 🔎 [Spectral Clustering](https://github.com/salviromain/Spectral-Clustering)
Interactive MATLAB app; normalized-Laplacian spectral clustering reached **0.77 ARI** vs. **0.73** for K-means on modified Iris data.

**Tools:** MATLAB App Designer · `eigs` · inverse power method · DBSCAN · K-means

## 🧰 Languages & Tools

**Languages**  
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square" alt="SQL"> <img src="https://img.shields.io/badge/MATLAB-E16737?style=flat-square" alt="MATLAB"> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">

**AI & Machine Learning**  
<img src="https://img.shields.io/badge/Vertex%20AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Vertex AI"> <img src="https://img.shields.io/badge/Google%20ADK-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google ADK"> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"> <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas"> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"> <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic"> <img src="https://img.shields.io/badge/EconML-204B7B?style=flat-square" alt="EconML">

**Cloud, Data & APIs**  
<img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud"> <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white" alt="BigQuery"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square" alt="pgvector"> <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Apache Spark"> <img src="https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=white" alt="Hadoop"> <img src="https://img.shields.io/badge/Domo-8B5CF6?style=flat-square&logo=domo&logoColor=white" alt="Domo"> <img src="https://img.shields.io/badge/Google%20Drive%20API-4285F4?style=flat-square&logo=googledrive&logoColor=white" alt="Google Drive API"> <img src="https://img.shields.io/badge/Google%20Sheets%20API-34A853?style=flat-square&logo=googlesheets&logoColor=white" alt="Google Sheets API"> <img src="https://img.shields.io/badge/REST%20APIs-4B5563?style=flat-square" alt="REST APIs"> <img src="https://img.shields.io/badge/MCP-7C3AED?style=flat-square" alt="MCP">

**Development & Automation**  
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter"> <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Apache Airflow"> <img src="https://img.shields.io/badge/Google%20Apps%20Script-4285F4?style=flat-square&logo=googleappsscript&logoColor=white" alt="Google Apps Script"> <img src="https://img.shields.io/badge/Scheduled%20GCP%20runs-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Scheduled GCP runs"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Run"> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=white" alt="Linux"> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">

## 🤝 Connect

Open to Data Science and AI Engineering opportunities, applied research, and responsible AI.

[LinkedIn](https://www.linkedin.com/in/romain-salvi-dsml/) · [GitHub](https://github.com/salviromain)

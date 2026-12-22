# Romain Salvi

Data scientist and AI engineer in Chicago. I build LLM systems that answer from real data, and statistical models I test against the strongest baseline I can find. Open to data science and AI engineering roles.

- **AI Research Intern, Pirouette Software (2026):** research on hardware signals during LLM inference, with Prof. Ouri Wolfson. Published at AGI 2026 (Springer LNAI).
- **Data Science & Gen AI Intern, Schnuck Markets (May–December 2026):** built and shipped two production AI tools.
- **Education:** M.S. Computer Science, University of Illinois Chicago, and M.S. Data Science & Engineering, Politecnico di Torino, both December 2026.

  
## Outside of work

Italian and French, based in Chicago. Former semi-pro soccer player and goalkeeper coach.

[LinkedIn](https://www.linkedin.com/in/romain-salvi-dsml/) · [AGI 2026 paper](https://doi.org/10.1007/978-3-032-33195-3_18)

**Key:** 🟢 deployed  ·  🔵 research  ·  ⚪ course project

---

## At Schnuck Markets (May–December 2026)

I owned two production AI projects end to end, from requirements to analyst training. The code is company property, so there are no links.

🟢 **Text-to-SQL agent (Asset Protection).** **The company's most-used AI agent in October 2026.** Analysts ask questions in plain English over billions of point-of-sale rows. Cut the wait for data from 1 day to 15 minutes and query cost by 90%+, and answered 40/40 evaluation questions.
*Python, Google ADK, Vertex AI, Gemini, BigQuery*

🟢 **Automated ad proofing (Marketing).** **Cut proofing from 100+ hours a week to about 5, for about $4 a week.** Checks prices and sizes on promotional PDFs against source pricing data. Caught all 990 errors planted in testing.
*Python, Gemini, Pydantic, GCP*

---

## Projects

### 🟢 [Chicago Civic Data Assistant](https://github.com/salviromain/chicago-civic-assistant)
**100% correct on 87 test questions, vs. 27% for the same LLM without the data · 15/15 on a held-out set · live on Cloud Run**

Ask about Chicago in plain English and get an answer with a citation for every claim. An LLM router sends each question to Text-to-SQL over city records (1.8M+ 311 requests, violations, permits), to retrieval over the Municipal Code and 2027 budget, or to both.

- **Accurate:** I turned the model's recurring SQL mistakes into checks in code, raising SQL accuracy from 79% to 98%.
- **Safe:** generated SQL is parsed, restricted and run read-only. All 32 hostile test queries were refused, and an answer without a valid source becomes a refusal.
- **Fast and cheap:** 2.3 s median response, about $0.003 a question, with 199 tests and an evaluation gate in CI.

*Python, FastAPI, PostgreSQL + pgvector, Gemini, Docker, Cloud Run, GitHub Actions*

### 🟢 [Retail next-click recommender](https://github.com/salviromain/retail-next-click-recommender) · [try it live](https://za5m5dw7vhuesvbnqaaxnj5oby0cualw.lambda-url.us-east-1.on.aws/) (until Jan 21, 2027)
**64.8% Hit@10 on 50,000 held-out shopping sessions · built from 33 million clicks · 14 ms median warm run on AWS Lambda**

Predicts the next product a shopper will view from the clicks already made in their visit.

- **Two-stage system:** retrieval narrows 52,000+ products to 200 candidates, then a LightGBM ranker reorders them, beating my strongest baseline by 1.6 points.
- **Honest test:** the model was frozen before the final test was opened, and it only ever sees past visits.

*Python, LightGBM, DuckDB, AWS (S3, Lambda, CloudFormation) · [model card](https://github.com/salviromain/retail-next-click-recommender/blob/main/docs/model-card.md)*

### 🔵 [Machine Correlates of Consciousness](https://github.com/salviromain/mccviahat) · published at AGI 2026
**15,000+ inferences on Llama 3.1 models up to 405B · peer-reviewed paper in Springer LNAI**

Does the hardware running an LLM behave differently when the model reads emotional text? In the 70B and 405B models, a CPU power signal separated emotional from neutral text on every machine, and the result held after correcting for 66 tests. Vocabulary and topic could still explain it, so shuffled-word controls come next.

I built the automated pipeline on bare-metal servers and ran the randomized experiments and the statistics. Research at Pirouette Software with Prof. Ouri Wolfson (UIC).

*Python, llama.cpp, Docker, Linux `perf` · [paper](https://doi.org/10.1007/978-3-032-33195-3_18) · [arXiv](https://arxiv.org/abs/2608.28824)*

### 🔵 [Can a model beat the football betting market?](https://github.com/salviromain/soccer-market-model)
**Within 0.011 log loss of the closing odds, on 3,392 matches the model had never seen**

Match forecasts for Europe's top five leagues, tested against the hardest benchmark there is. The model comes close but doesn't beat the market, and I showed that the apparent betting profit came from price gaps between bookmakers, not from forecasting.

- **Models:** Dixon-Coles and XGBoost, blended, plus 20,000 simulated seasons for title and relegation odds.
- **Built so I couldn't fool myself:** the test set was opened once, the betting rule was fixed beforehand, and automated tests check for data leakage.

*Python, XGBoost, MLflow, Streamlit*

### ⚪ Course projects
- **[Reducing sycophancy in LLMs](https://github.com/salviromain/RLHF_sycophancy)** (with Andrea Bellocci): the model critiques and revises its own answers. GPT-4o judges preferred the revision 85% of the time with Mistral Small and 73% with Llama 3 8B; a weaker model, Mistral 7B, didn't benefit. *PyTorch, LoRA, Azure OpenAI*
- **[Does empathetic AI cause user attachment?](https://github.com/dangolofrancesco/llm-empathy-causal-study)** (with Francesco D'Angolo): causal study on 144,000+ chat turns. Empathetic replies raised attachment by about 0.75 points on a 7-point scale, and two independent estimators agree. *EconML, Sentence Transformers*
- **[Speaker age estimation](https://github.com/salviromain/Age-Estimation-Regression)** (with Mattia Sernia): top 2 of 200 students at predicting age from voice recordings. *librosa, scikit-learn*
- **[Spectral clustering from scratch](https://github.com/salviromain/Spectral-Clustering)** (with Mattia Sernia): own eigensolver; perfect score on spirals where K-means fails (ARI 1.00 vs. −0.01). *MATLAB*

---

## Tools I've used in the work above

**Languages:** Python, SQL, MATLAB
**ML and stats:** scikit-learn, XGBoost, LightGBM, PyTorch, Transformers, TRL / PEFT (LoRA), EconML, randomization tests, bootstrap intervals
**LLM systems:** Gemini (Vertex AI, ADK), Azure OpenAI, llama.cpp, pgvector retrieval, Text-to-SQL, LLM-judge evaluation
**Data and infrastructure:** PostgreSQL, BigQuery, FastAPI, Docker, Cloud Run, AWS (S3, Lambda, CloudFormation), GitHub Actions, MLflow, Linux `perf`

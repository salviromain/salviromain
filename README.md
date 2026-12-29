# Romain Salvi

**[Try my retail recommender live](https://za5m5dw7vhuesvbnqaaxnj5oby0cualw.lambda-url.us-east-1.on.aws/)** · [View the project on GitHub](https://github.com/salviromain/retail-next-click-recommender)

**[Try the Chicago data assistant live](https://civic-api-408605137306.us-east5.run.app/)** · No API key required

Italian and French Data scientist and AI engineer in Chicago, open to full-time data science and AI engineering roles.

- **Built the [most-used AI agent](#in-production-at-schnuck-markets-maydecember-2026) at Schnucks, a major Midwest grocery retailer**, turning a 1-day wait for data into 15 minutes refreshes and cutting query cost by 90%+.
- **Cut 100+ hours of manual proofing work a week to about 5** with an automated LLM pipeline that costs about $4 a week to run.
- **First author of a [peer-reviewed AI paper](https://doi.org/10.1007/978-3-032-33195-3_18)** (AGI 2026, Springer), then scaled the research up to Llama 3.1 405B.
- **Identified $350K in cost-reduction opportunities** with XGBoost cost models for Stellantis EV parts.
- **Shipped a [recommender you can try live](https://za5m5dw7vhuesvbnqaaxnj5oby0cualw.lambda-url.us-east-1.on.aws/)** and a [Chicago data assistant](https://github.com/salviromain/chicago-civic-assistant) that cites every answer.
- **Two master's degrees:** Computer Science (University of Illinois Chicago) and Data Science & Engineering (Politecnico di Torino, 110/110 cum laude).

[LinkedIn](https://www.linkedin.com/in/romain-salvi-dsml/) · [AGI 2026 paper (Springer)](https://doi.org/10.1007/978-3-032-33195-3_18)

---

## In production at Schnuck Markets (May–December 2026)

I owned both products end to end, from the first stakeholder meeting to production, demos and analyst training. The code is company property, so there are no links.

**AI Agent That Answers Sales Data Questions in Plain English (Text-to-SQL).** The company's most-used AI agent. Analysts ask questions in plain English and get answers from billions of point-of-sale rows. It replaced a third-party platform, spread from Asset Protection to multiple teams, and scored 40/40 on real stakeholder questions. Data in 15 minutes instead of a day, at under a tenth of the cost.
*Python, Google ADK, Vertex AI, Gemini, BigQuery*

**AI Pipeline That Finds Price and Size Errors in Weekly Ads.** 95% less manual work. Checks about 4,500 advertised items a week against source pricing data before they reach print. It caught all 990 errors planted in testing, with 97.5% precision, for about $4 a week.
*Python, Gemini, Pydantic, GCP*

---

## Projects

### [RAG and Text-to-SQL Assistant for Chicago City Data](https://github.com/salviromain/chicago-civic-assistant) · [try it live](https://civic-api-408605137306.us-east5.run.app/)
**From 27% to 100% correct: what the same LLM gets right on its own vs. inside my system · 15/15 on a held-out set · live on Cloud Run**

Ask about Chicago in plain English and get an answer with a citation for every claim. An LLM router, run as a LangGraph graph, sends each question to Text-to-SQL over city records (1.8M+ 311 requests, violations, permits), to retrieval over the Municipal Code and 2027 budget, or to both at once.

- **Accurate:** I turned the model's recurring SQL mistakes into [checks in code](https://github.com/salviromain/chicago-civic-assistant/blob/main/app/sql_review.py), raising SQL accuracy from 79% to 98%.
- **Safe:** generated SQL is parsed, restricted and run read-only. All 32 hostile test queries were refused, and an answer without a valid source becomes a refusal.
- **Live demo:** Open a saved example for an immediate cited answer, or complete a bot check and ask your own question. No account or API key required.
- **Performance:** 2.3 s median in the paid-tier evaluation, about $0.003 per question, with 209 tests and an evaluation gate in CI.

*Python, LangGraph, FastAPI, PostgreSQL + pgvector, Gemini, Docker, Cloud Run, GitHub Actions* · [code](https://github.com/salviromain/chicago-civic-assistant) · [build log](https://github.com/salviromain/chicago-civic-assistant/blob/main/docs/BUILD_LOG.md)

<a href="assets/chicago-civic-assistant.webp"><img src="assets/chicago-civic-assistant.webp" alt="Chicago Civic Data Assistant answering a heating question with citations to city records and the Municipal Code" width="300"></a>

### [E-commerce Product Recommender System](https://github.com/salviromain/retail-next-click-recommender) · [try it live](https://za5m5dw7vhuesvbnqaaxnj5oby0cualw.lambda-url.us-east-1.on.aws/) (until Jan 21, 2027)
**A complete recommender system, from 33 million raw clicks to a live AWS service · 64.8% Hit@10 on 50,000 unseen sessions · 14 ms median warm run**

Predicts the next product a shopper will view from the clicks already made in their visit.

- **Two-stage system:** retrieval narrows 52,000+ products to 200 candidates, then a LightGBM ranker reorders them, beating my strongest baseline by 1.6 points.
- **Honest test:** the model was frozen before the final test was opened, and it only ever sees past visits.

*Python, LightGBM, DuckDB, AWS (S3, Lambda, CloudFormation)* · [code](https://github.com/salviromain/retail-next-click-recommender) · [model card](https://github.com/salviromain/retail-next-click-recommender/blob/main/docs/model-card.md) · [AWS results](https://github.com/salviromain/retail-next-click-recommender/blob/main/docs/aws-demo-results.md)

<a href="assets/retail-recommender.webp"><img src="assets/retail-recommender.webp" alt="Retail recommender showing five ranked next-click predictions for a visit with two items" width="460"></a>

### [Published AI Research: How Emotional Text Affects an LLM's Hardware Signals](https://github.com/salviromain/mccviahat)
**First-author, peer-reviewed paper (Springer LNAI), since scaled up to one of the largest open LLMs, Llama 3.1 405B · 15,000+ inferences**

Paper: *Discovering Machine Correlates of Consciousness* (AGI 2026). Does the hardware running an LLM behave differently when the model reads emotional text? In the 70B and 405B models, a CPU power signal separated emotional from neutral text on every machine, and the result held after correcting for 66 tests.

I built the automated pipeline on bare-metal servers and ran the randomized experiments and the statistics. Research at Pirouette Software with Prof. Ouri Wolfson (UIC).

*Python, llama.cpp, Docker, Linux `perf`* · [code](https://github.com/salviromain/mccviahat) · [Springer paper](https://doi.org/10.1007/978-3-032-33195-3_18)

### [Soccer Match Prediction Model](https://github.com/salviromain/soccer-market-model)
**Goes toe to toe with the sharpest forecasters in sports: within 0.011 log loss of the closing odds on 3,392 unseen matches**

Match forecasts for Europe's top five leagues, tested against the hardest benchmark there is. I also traced the profit that simple betting strategies seem to show back to price gaps between bookmakers.

- **Models:** Dixon-Coles and XGBoost, blended, plus 20,000 simulated seasons for title and relegation odds.
- **Built so I couldn't fool myself:** the test set was opened once, the betting rule was fixed beforehand, and automated tests check for data leakage.

*Python, XGBoost, MLflow, Streamlit* · [code](https://github.com/salviromain/soccer-market-model) · [decision log](https://github.com/salviromain/soccer-market-model/blob/main/docs/decisions.md)

### Course projects
- **[Multi-Agent LLM Self-Critique Pipeline](https://github.com/salviromain/RLHF_sycophancy)** (with Andrea Bellocci): the model critiques and revises its own answers. GPT-4o judges preferred the revision 85% of the time with Mistral Small and 73% with Llama 3 8B. *PyTorch, LoRA, Azure OpenAI*
- **[Causal Study: Do Empathetic Chatbots Make Users More Emotionally Attached?](https://github.com/dangolofrancesco/llm-empathy-causal-study)** (with Francesco D'Angolo): causal study on 144,000+ chat turns. Empathetic replies raised attachment by 0.73 points on a 7-point scale (95% CI 0.62 to 0.85, matching estimate). *EconML, Sentence Transformers*
- **[Machine Learning Model That Predicts Age from Voice Recordings](https://github.com/salviromain/Age-Estimation-Regression)** (with Mattia Sernia): top 1% of the class (top 2 of 200), with acoustic features I engineered from raw audio. *librosa, scikit-learn*
- **[Spectral Clustering Algorithm from Scratch](https://github.com/salviromain/Spectral-Clustering)** (with Mattia Sernia): eigensolver written from the ground up; perfect score on spirals where K-means fails (ARI 1.00 vs. −0.01). *MATLAB*

## Outside of work

Fluent in English, French and Italian. Former semi-pro soccer player and goalkeeper coach.

---

## Tools I work with

**Languages:** Python, SQL, MATLAB
**ML and stats:** scikit-learn, XGBoost, LightGBM, PyTorch, Transformers, TRL / PEFT (LoRA), EconML, randomization tests, bootstrap intervals
**LLM systems:** LangGraph, Gemini (Vertex AI, ADK), Azure OpenAI, llama.cpp, pgvector retrieval, Text-to-SQL, LLM-judge evaluation
**Data and infrastructure:** PostgreSQL, BigQuery, Airflow, PySpark, FastAPI, Docker, Cloud Run, AWS (S3, Lambda, CloudFormation), GitHub Actions, MLflow, Linux `perf`

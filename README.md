# Romain Salvi

Data scientist and AI engineer in Chicago. I build LLM systems that answer from real data, and statistical models I test against the strongest baseline I can find. Open to data science and AI engineering roles.

- **AI Research Intern, Pirouette Software (2026):** M.S. thesis research on hardware signals during LLM inference, with Prof. Ouri Wolfson. Published at AGI 2026 (Springer LNAI).
- **Data Science & Gen AI Intern, Schnuck Markets (May–December 2026):** built and shipped two production AI tools.
- **Education:** M.S. Computer Science, University of Illinois Chicago, and M.S. Data Science & Engineering, Politecnico di Torino, both December 2026.

[LinkedIn](https://www.linkedin.com/in/romain-salvi-dsml/) · [AGI 2026 paper](https://doi.org/10.1007/978-3-032-33195-3_18)

**Color key:** ![deployed: in use or live](https://img.shields.io/badge/deployed-in_use_or_live-2E7D32?style=flat-square) ![research: paper, thesis or locked-test study](https://img.shields.io/badge/research-paper%2C_thesis_or_locked--test_study-1565C0?style=flat-square) ![course: graded project](https://img.shields.io/badge/course-graded_project-546E7A?style=flat-square)

---

## At Schnuck Markets (May–December 2026)

I owned two production projects end to end: building, evaluation, demos, analyst training and guides. Code and data are company property, so this section has no links.

![deployed: Schnucks](https://img.shields.io/badge/deployed-Schnucks-2E7D32?style=flat-square) ![usage: most-used Gemini Enterprise agent, Oct 2026](https://img.shields.io/badge/usage-most--used_Gemini_Enterprise_agent%2C_Oct_2026-2E7D32?style=flat-square) ![eval: 40/40](https://img.shields.io/badge/eval-40%2F40-2E7D32?style=flat-square)  
**POS exception agent (Asset Protection).** Analysts ask questions in plain English over billions of point-of-sale rows. I built the BigQuery views it queries and the read-only safeguards around it. In October 2026 it was the most-used agent on the company's Gemini Enterprise (18 monthly users, 219 sessions). It answers 40/40 of its evaluation questions after prompt changes for Asset Protection terms. I chose Gemini 2.5 Flash after comparing models on quality, latency and cost.
*Python, Google ADK, Vertex AI, BigQuery, SQL, Domo, Sheets API*

![deployed: Schnucks](https://img.shields.io/badge/deployed-Schnucks-2E7D32?style=flat-square) ![proofing time: 100+ → ~5 hrs/week](https://img.shields.io/badge/proofing_time-100%2B_%E2%86%92_~5_hrs%2Fweek-2E7D32?style=flat-square) ![testing: 33/33 planted errors caught](https://img.shields.io/badge/testing-33%2F33_planted_errors_caught-2E7D32?style=flat-square)  
**Automated ad proofing (Marketing).** Checks the prices and sizes on promotional PDFs against the source pricing data, on scheduled runs. Marketing estimates proofing time fell from 100+ to about 5 hours a week, for about $4 a week in API costs. In testing it caught 33 of 33 planted price and size errors; adding the PDF's embedded text to the model's input improved detection of symbol errors.
*Python, Gemini 2.5, PyMuPDF, Pydantic, GCP scheduled jobs, Drive/Sheets/Chat APIs*

---

## Projects

### [Chicago Civic Data Assistant](https://github.com/salviromain/chicago-civic-assistant)
![deployed: Cloud Run](https://img.shields.io/badge/deployed-Cloud_Run-2E7D32?style=flat-square) ![vs. same LLM alone: 27% → 100% correct](https://img.shields.io/badge/vs._same_LLM_alone-27%25_%E2%86%92_100%25_correct-2E7D32?style=flat-square) ![held-out: 15/15](https://img.shields.io/badge/held--out-15%2F15-2E7D32?style=flat-square)

Answers questions about Chicago from the city's data and law, with a citation for every claim. An LLM router sends each question to Text-to-SQL (1.8M+ 311 requests, building violations and permits in Postgres), to retrieval over the Municipal Code and the proposed 2027 budget (pgvector), or to both.

- **Why it's needed:** the same model without data or documents got 27% of the 87 eval questions right, and 17 of the 38 answers it gave were wrong, such as citing code sections that were replaced years ago and inventing budget amounts. With the pipeline: 100% on the 87, and 15/15 on a held-out set written before the final fixes and scored once.
- **Fixes came from reading failures, not from tuning prompts:** the model kept dropping city-generated 311 requests, counting duplicates and hiding ties behind `LIMIT 1`. These rules are now checked in code against the question's wording ([`sql_review.py`](https://github.com/salviromain/chicago-civic-assistant/blob/main/app/sql_review.py)), and a violation is sent back to the model to fix. SQL execution accuracy went from 79.1% to 97.7%.
- **The LLM never reaches the database directly:** its SQL is parsed with sqlglot (one `SELECT`, three tables, allow-listed functions; 32 hostile queries refused) and runs as a read-only role inside a read-only transaction with a timeout. Citations are built in code from the sources the model actually saw; an answer with no valid citation becomes a refusal.
- **Measured, not assumed:** one-change-at-a-time experiments (vector search beat hybrid BM25 + vector; a cross-encoder reranker and fixed-size chunks were rejected), an LLM judge checked by hand against 20 verdicts, and an eval gate in CI. 2.3 s / 4.1 s p50/p95, about $0.003 a question, on Cloud Run.

*Python, FastAPI, PostgreSQL + pgvector, sqlglot, Gemini, Docker, Cloud Run, GitHub Actions · 199 tests · [build log](https://github.com/salviromain/chicago-civic-assistant/blob/main/docs/BUILD_LOG.md)*

### [Can a model beat the football betting market?](https://github.com/salviromain/soccer-market-model)
![research: locked test, opened once](https://img.shields.io/badge/research-locked_test%2C_opened_once-1565C0?style=flat-square) ![gap to closing line: 0.011 log loss](https://img.shields.io/badge/gap_to_closing_line-0.011_log_loss-1565C0?style=flat-square)

Match-outcome models for Europe's top five leagues, tested against the hardest benchmark there is: the de-vigged Pinnacle / Betfair closing line.

- **Models:** Dixon-Coles with time decay, a prior for promoted teams and a goals/xG blend; an XGBoost Poisson goals model on as-of features (Elo, xG form, rest days including European fixtures, league-table stakes). Both output full scoreline grids, so 1X2 and Over/Under come from the same distribution.
- **Built so I couldn't fool myself:** walk-forward refits only, with leakage tests that edit future results and check that earlier forecasts don't change. Development, selection and a **locked test** (2024/25–2025/26) that the code refuses to forecast twice. The betting rule was committed before the test was opened.
- **Result:** on 3,392 test matches the final blend is 0.011 log loss behind the closing line (95% CI [0.007, 0.016]), with no sign of overfitting. It does **not** beat the market: combined with the closing price it gets a negative weight, and the pre-registered betting rule lost 11.5%, as the backtest predicted. A no-model control shows the apparent profit comes from price differences between bookmakers, not from forecasting.
- **Season Monte Carlo** (20,000 runs) for title, top-4 and relegation chances, checked on past seasons stopped at ¼, ½ and ¾ of the way through.

*Python, XGBoost, MLflow, Streamlit, uv · tests include leakage checks · [decision log](https://github.com/salviromain/soccer-market-model/blob/main/docs/decisions.md)*

### [Machine Correlates of Consciousness](https://github.com/salviromain/mccviahat) · Pirouette Software · M.S. thesis + AGI 2026 paper
![research: AGI 2026 + M.S. thesis](https://img.shields.io/badge/research-AGI_2026_%2B_M.S._thesis-1565C0?style=flat-square) ![result: 70B & 405B separate, Holm-corrected](https://img.shields.io/badge/result-70B_%26_405B_separate%2C_Holm--corrected-1565C0?style=flat-square)

Does the hardware running an LLM behave differently when the model reads emotional text? Thesis research at Pirouette Software, with Prof. Ouri Wolfson (UIC).

- **Setup:** Llama 3.1 8B, 70B and 405B (4-bit, llama.cpp in Docker) on reserved bare-metal CloudLab nodes, with hardware and kernel counters recorded by Linux `perf`. Emotional, neutral (matched for length in the model's own tokens) and copy-instruction control prompts, run in randomized rounds with a reboot between conditions so node, day and drift effects cancel. More than 15,000 inferences.
- **Analysis:** each prompt split into reading and writing phases; within-round differences, sign-flip randomization tests, and a Holm correction over all 66 tests.
- **Result:** while reading the prompt, the 70B and 405B separate emotional from neutral text in the CPU's core power-throttle signal on every machine, and still do when any one machine is left out. The 8B does not, and whole recordings show nothing. This is not yet shown to be about emotion: the texts also differ in vocabulary and topic, so shuffled-word controls come next.

*Python, llama.cpp, Docker, Linux `perf`, CloudLab · [paper](https://doi.org/10.1007/978-3-032-33195-3_18) (Springer LNAI 16855) · [arXiv](https://arxiv.org/abs/2608.28824)*

### [Mitigating sycophancy in LLMs](https://github.com/salviromain/RLHF_sycophancy) · with Andrea Bellocci
![course: UIC CS 594](https://img.shields.io/badge/course-UIC_CS_594-546E7A?style=flat-square) ![adversarial prompts: 84.5% revisions preferred](https://img.shields.io/badge/adversarial_prompts-84.5%25_revisions_preferred-546E7A?style=flat-square)

A model generates an answer, critiques it for sycophancy, and revises only if the critique found a problem; three GPT-4o judges compare the original and the revision. On Llama 3 8B, judges preferred 73% of needed revisions, and 84.5% on adversarial prompts that push toward a wrong answer. It helped large models (Mistral Small 85%) and not Mistral 7B (26%), whose critiques were too shallow. A second stage, LoRA fine-tuning Llama 3 8B on 958 critique traces to skip the extra calls, did not generalize; the report explains why.
*PyTorch, Transformers, TRL, PEFT, Unsloth, Azure OpenAI*

### [Does empathetic AI language cause user attachment?](https://github.com/dangolofrancesco/llm-empathy-causal-study) · with Francesco D'Angolo
![course: UIC CS 520](https://img.shields.io/badge/course-UIC_CS_520-546E7A?style=flat-square) ![effect: +0.73 to +0.77 on a 1–7 scale](https://img.shields.io/badge/effect-%2B0.73_to_%2B0.77_on_a_1%E2%80%937_scale-546E7A?style=flat-square)

Observational causal study on WildChat: 144,439 user–model turn pairs, with the reply's empathy and the user's next-message attachment each rated 1–7 by an LLM judge (Mistral Small). The user's own prompt drives both how empathetic the reply is and how attached the user becomes, so we estimated the effect two independent ways: matching on prompt embeddings (greedy and Hungarian, 899 pairs), and a doubly robust learner with random-forest nuisance models controlling for the prompt (PCA-reduced embeddings), the model, time of day and the user. They agree: high-empathy replies raise attachment by 0.73 points (95% CI 0.62–0.85) by matching and 0.77 by the DR learner, and the effect varies widely between conversations (CATE standard deviation 0.9).
*Python, EconML, Sentence Transformers, scikit-learn, SciPy, Mistral Small*

### Course projects
- **[Quadruped locomotion with domain randomization](https://github.com/MattiaSernia294330/quadruped-rl-locomotion)** (team of 4): PPO in MuJoCo with a shaped reward for reaching targets on slopes. Reaches a fixed target in 100% of test episodes, with fixed and with randomized limb masses; random targets only 24%. Earlier: REINFORCE, actor-critic and PPO with uniform domain randomization on Hopper ([code](https://github.com/salviromain/rl_mldl_25)).  
  ![fixed target: 100% reached](https://img.shields.io/badge/fixed_target-100%25_reached-546E7A?style=flat-square)
- **[Speaker age estimation](https://github.com/salviromain/Age-Estimation-Regression)** (with Mattia Sernia): 9.056 RMSE, ranked in the top 2 of 200 on the course leaderboard, with Ridge on degree-2 features from librosa (MFCCs, spectral features, speaking rate). Found that the "word count" feature counted English words only: 13% of samples showed zero words, 91% of them from Igbo speakers who were in fact talking.  
  ![leaderboard: top 2 of 200](https://img.shields.io/badge/leaderboard-top_2_of_200-546E7A?style=flat-square)
- **[Spectral clustering from scratch](https://github.com/salviromain/Spectral-Clustering)** (with Mattia Sernia): MATLAB app with k-NN graphs, normalized and unnormalized Laplacians, and our own inverse power method with deflation. ARI 1.00 on spirals where K-means gets −0.01; 0.77 vs 0.73 on Iris, because the normalized Laplacian separates the two close species.  
  ![ARI on spirals: 1.00 vs −0.01 K-means](https://img.shields.io/badge/ARI_on_spirals-1.00_vs_%E2%88%920.01_K--means-546E7A?style=flat-square)

---

## Tools I've used in the work above

**Languages:** Python, SQL, MATLAB
**ML and stats:** scikit-learn, XGBoost, PyTorch, Transformers, TRL / PEFT (LoRA), EconML, randomization tests, bootstrap intervals
**LLM systems:** Gemini (Vertex AI, ADK), Azure OpenAI, llama.cpp, pgvector retrieval, Text-to-SQL, LLM-judge evaluation
**Data and infrastructure:** PostgreSQL, BigQuery, FastAPI, Docker, Cloud Run, GitHub Actions, MLflow, Linux `perf`

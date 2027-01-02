# Romain Salvi

Applied AI engineer and data scientist in Chicago, open to full-time roles in the US.

**[Portfolio](https://salviromain.github.io/)** · [LinkedIn](https://www.linkedin.com/in/romain-salvi-dsml/)

## In production at Schnucks

I took two AI tools from first conversation to production at Schnucks, a Midwest grocery chain.

### The company's most-used AI agent

Asset protection analysts relied on a dashboard with day-old data that they couldn't question. I built an agent that answers their sales questions in plain English, from billions of records refreshed about every 15 minutes. It started with one team and spread to several.

- **Accurate:** I wrote the correct SQL by hand for 40 real questions. At first, the agent got 35 right. The five misses were all team jargon, and it reached 40 out of 40 once I taught it those terms.
- **Cheap:** I redesigned the data views and chose a smaller model that held up in testing, cutting the cost per query by more than 90%.
- **Safe:** It can only read data, never change it, and each person sees only what they're allowed to see.

*Google ADK · Vertex AI · Gemini · BigQuery*

### An ad checker that turned 100+ hours a week into about five

Every week, Marketing checked about 4,500 advertised items by hand before the flyers went out. I sat with the team to learn how they did it, then built a pipeline that does the first pass and sends them only what looks wrong.

- **How it works:** Gemini reads each PDF, code matches every item to the pricing data, and a second model call compares the pairs. People make the final decision.
- **Tested hard:** I planted 990 price and size errors in 30 flyers. It caught all 990, and 97.5% of its flags were real errors.
- **What went wrong first:** It missed changes as small as $4.99 becoming 4.99¢. Giving the model the PDF's own text along with the image fixed it.

*Gemini · Pydantic · Python · Google Cloud*

## Featured projects

### [Chicago Civic Data Assistant](https://github.com/salviromain/chicago-civic-assistant)

I built a Text-to-SQL and retrieval assistant that answers questions about Chicago with citations. It answered **77/77 answerable development questions** correctly and passed **all 15 held-out cases**, including two expected refusals. [Live demo](https://civic-api-408605137306.us-east5.run.app/) · [Evaluation](https://github.com/salviromain/chicago-civic-assistant#evaluation)

### [Retail Next-Click Recommender](https://github.com/salviromain/retail-next-click-recommender)

I built a two-stage recommender with behavioral retrieval and a LightGBM ranker, then deployed it on AWS Lambda. On 50,000 held-out shopping sessions, it reached **64.8% mean-session Hit@10 vs. 63.2% for the baseline**. [Final evaluation](https://github.com/salviromain/retail-next-click-recommender/blob/main/docs/final-evaluation-findings.md) · [AWS results](https://github.com/salviromain/retail-next-click-recommender/blob/main/docs/aws-demo-results.md)

### [LLM Inference Research](https://github.com/salviromain/mccviahat)

At Pirouette Software and UIC, I built a bare-metal measurement pipeline to study how CPU signals differed during LLM inference on emotional and neutral text. The work led to a **first-author, peer-reviewed paper at AGI 2026**, published by Springer. The follow-on study covered 15,000+ inferences. [Paper](https://doi.org/10.1007/978-3-032-33195-3_18)

### [Soccer Match Forecasts](https://github.com/salviromain/soccer-market-model)

I built walk-forward forecasts for Europe’s five major leagues and compared them with the closing odds on 3,392 held-out matches. The closing market scored better by **0.0114 in log loss**. [Dashboard](https://soccer-market-model.streamlit.app/) · [Locked-test results](https://github.com/salviromain/soccer-market-model/blob/main/docs/test_results.md)

## About

I have master’s degrees in Computer Science from the University of Illinois Chicago and Data Science and Engineering from Politecnico di Torino. I used XGBoost cost models to identify $350K in cost-reduction opportunities for Stellantis EV parts. I’m Italian and French and a former semi-pro soccer player.

Coursework includes [LLM self-critique](https://github.com/salviromain/RLHF_sycophancy), [chatbot empathy](https://github.com/dangolofrancesco/llm-empathy-causal-study), [speaker age estimation](https://github.com/salviromain/Age-Estimation-Regression) and [spectral clustering](https://github.com/salviromain/Spectral-Clustering).

# Agentic AI Local Market Monitoring System (LangGraph)

## Workflow
```mermaid
graph TD
  A[Daily data: sales, prices, supply, transactions, reviews] --> S[Supply chain agent]
  S --> I[Sales and inventory agent]
  S --> C[Customer agent]
  S --> F[Security and fraud agent]
  S --> P[Pricing agent]
  I --> D[Demand forecasting agent]
  C --> D
  F --> D
  P --> D
  D --> O[Coordinator: severity and memory]
  O -->|high or critical| R[RAG advisor: retrieve SOP and write action note]
  O -->|otherwise| E[End of tick]
  R --> E
```

## Components
- **Orchestration:** LangGraph state graph with parallel agents
- **LLM:** Qwen2.5-1.5B-Instruct (open source), loaded in fp16 on the T4 GPU
- **RAG:** multi-query, BM25 + MiniLM embeddings, rank fusion, cross-encoder re-ranking
- **Tools:** `check_stock`, `compare_prices`, `search_policy` (LLM picks the tool)
- **Memory:** LangGraph checkpointer holding past incidents (fresh thread on every run of the monitoring cell)
- **Communication:** shared message list between agents
- **Forecasting:** moving average, exponential smoothing and ridge + weekday are compared. The model is **selected on validation days 30-59** and **evaluated on the monitoring period, days 60-89**
- **Data:** synthetic, with injected anomalies for evaluation (days 0-59 history, days 60-89 monitored one day at a time)

## Evaluations in the notebook
Multi-agent vs single-rule baseline (precision, recall, F1), retrieval (BM25 vs dense vs hybrid vs full pipeline), sentiment (lexicon vs Qwen), forecasting (validation vs monitoring MAE/MAPE) and per-tick latency. A results summary is generated from the run's own numbers in section 9.

## How to run
Open `Q3_Market_Monitoring.ipynb` in Google Colab, select *Runtime > Change runtime type > T4 GPU* and choose *Run all*. The first run downloads about 3 GB of models. Outputs: `results.png`, `detection_results.csv`, `retrieval_results.csv`, `forecast_results.csv`, `sentiment_results.csv`.

Set the environment variable `OFFLINE=1` only to smoke-test the pipeline without model downloads; those numbers must not be submitted.

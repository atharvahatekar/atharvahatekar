<a href="https://atharvahatekar.github.io">
  <img src="assets/header.png" alt="Atharva Hatekar, Data Scientist" width="100%">
</a>

<p align="center">
  <a href="https://atharvahatekar.github.io"><img src="assets/btn-portfolio.svg" alt="Portfolio" width="118"></a>
  <a href="https://linkedin.com/in/atharvahatekar"><img src="assets/btn-linkedin.svg" alt="LinkedIn" width="112"></a>
  <a href="mailto:atharva.hatekar@outlook.com"><img src="assets/btn-email.svg" alt="Email" width="90"></a>
  <a href="https://atharvahatekar.github.io/cv.html"><img src="assets/btn-cv.svg" alt="CV" width="70"></a>
</p>

**Did the change work, and what will happen next?** I answer both questions with experiments, forecasts and machine learning. I started as a data analyst in hospitality pricing in India and moved into data science at Metso, an industrial technology company in Germany.

M.Sc. Artificial Intelligence, thesis graded 1.0. Based in Cottbus and **open to Data Scientist roles across Germany**.

## Featured: GridOdds

<a href="https://gridodds.streamlit.app"><img src="assets/gridodds.svg" alt="Chart of GridOdds forecasts for Texas electricity demand with 90% ranges and actual demand" width="100%"></a>

### [Day-ahead electricity demand forecasts that say how sure they are](https://gridodds.streamlit.app)

A hierarchical Bayesian model in PyMC forecasts next-day demand for 7 US grid regions. GitHub Actions refits it daily and logs each forecast publicly before the day begins. The app turns the uncertainty into a decision: how much power to schedule.

- **2.9% average error** over a 365-day backtest, against 7.5% for repeating last week
- **6% lower forecast loss** than LightGBM
- **89% of outcomes** inside the 90% ranges

`PyMC` `Hierarchical Bayes` `LightGBM` `Streamlit` `GitHub Actions`

<a href="https://gridodds.streamlit.app"><img src="assets/btn-live.svg" alt="Open live app" width="150"></a> <a href="https://github.com/atharvahatekar/gridodds"><img src="assets/btn-code.svg" alt="View code" width="104"></a>

## Results at work

<p align="center">
  <img src="assets/result-revpar.svg" alt="+4.5% RevPAR: 12-week randomized pricing test across 200+ properties" width="216">
  <img src="assets/result-mape.svg" alt="22% to 16% MAPE: XGBoost demand forecasts against the old baseline" width="216">
  <img src="assets/result-revenue.svg" alt="+8% revenue from campaigns at the same spend, after causal ROI analysis" width="216">
  <img src="assets/result-failures.svg" alt="17 of 17 confirmed plant failures caught that fixed thresholds had missed" width="216">
  <img src="assets/result-alarms.svg" alt="23% fewer false alarms with no confirmed event missed" width="216">
  <img src="assets/result-hours.svg" alt="12 hours a week of root-cause analysis saved with a Grafana dashboard" width="216">
</p>

## More projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/atharvahatekar/Enterprise-Agentic-RAG">
  <img src="https://raw.githubusercontent.com/atharvahatekar/Enterprise-Agentic-RAG/main/GIFS/Rec4-Guardrails-Gif.gif" alt="Demo of the RAG assistant blocking a prompt injection" width="100%">
</a>

### [Enterprise Agentic RAG](https://github.com/atharvahatekar/Enterprise-Agentic-RAG)

Multi-agent RAG with reranking, jailbreak guardrails, tracing and automated evaluation.

`LangGraph` `FastAPI` `Qdrant` `RAGAS`

</td>
<td width="50%" valign="top">

<a href="https://github.com/atharvahatekar/HYBRID-LOG-CLASSIFICATION-SYSTEM">
  <img src="https://raw.githubusercontent.com/atharvahatekar/HYBRID-LOG-CLASSIFICATION-SYSTEM/main/resources/arch.png" alt="Decision flow: regex first, then BERT embeddings, then an LLM" width="100%">
</a>

### [Hybrid Log Classification](https://github.com/atharvahatekar/HYBRID-LOG-CLASSIFICATION-SYSTEM)

Sends each log to the cheapest method that can handle it. 99% accuracy on 2,400+ logs, with 5 to 7% reaching the LLM.

`Sentence Transformers` `scikit-learn` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/atharvahatekar/Customer-Churn-Prediction-ML_Prod"><img src="assets/cover-churn.svg" alt="Churn pipeline: validate, track, ship and monitor" width="100%"></a>

### [Customer Churn MLOps](https://github.com/atharvahatekar/Customer-Churn-Prediction-ML_Prod)

XGBoost churn model on AWS, from data validation and experiment tracking to CI/CD, a containerised API and CloudWatch monitoring.

`XGBoost` `MLflow` `Docker` `AWS`

</td>
<td width="50%" valign="top">

<a href="https://github.com/atharvahatekar/Medical-SLM"><img src="assets/cover-slm.svg" alt="60M-parameter model trained on 60% general and 40% medical text, 6.2 points better on PubMedQA than medical-only training" width="100%"></a>

### [Medical SLM](https://github.com/atharvahatekar/Medical-SLM)

60M-parameter Transformer written from scratch. A 60/40 general-to-medical data mix beat medical-only training by 6.2 points on PubMedQA.

`PyTorch` `RoPE` `SwiGLU` `Latent attention`

</td>
</tr>
</table>

More: [DeepSeek V3 from scratch](https://github.com/atharvahatekar/DeepSeek-From-Scratch) · [GPT-2 from scratch](https://github.com/atharvahatekar/GPT2-From-Scratch) · [AI Trip Planner](https://github.com/atharvahatekar/AI-TRIP-PLANNER--MLOPS) · [all projects](https://atharvahatekar.github.io/projects.html)

## Toolkit

| Area | Tools and methods |
|:--|:--|
| **Experimentation** | `A/B and switchback tests` `power analysis` `bootstrap CIs` `difference-in-differences` `propensity matching` |
| **Machine learning** | `Bayesian modelling` `PyMC` `XGBoost` `scikit-learn` `PyTorch` `LSTM` `Prophet` `anomaly detection` `time series forecasting` |
| **Data** | `Python` `SQL` `Pandas` `NumPy` `PostgreSQL` `FastAPI` `gRPC` |
| **MLOps and cloud** | `Docker` `MLflow` `GitHub Actions` `Kubernetes` `Azure ML` `AWS SageMaker` |
| **BI and GenAI** | `Power BI` `Grafana` `Streamlit` `LangGraph` `RAG` `Hugging Face` `LoRA` |

## Experience

**Data Scientist (Master's Thesis), Metso** · 11/2025 – 06/2026<br>
Extended a Graph Deviation Network that caught all 17 confirmed failures fixed thresholds had missed, beating Adaptive-PCA and LSTM-VAE baselines.

**Data Scientist (Working Student), Metso** · 04/2025 – 10/2025<br>
Built forecasting and outlier detection models on 100+ live process signals and deployed them with Docker on Azure.

**Data Science Intern, Metso** · 10/2024 – 03/2025<br>
Built the gRPC pipeline into PostgreSQL and the plant's first Grafana KPI dashboard.

**Data Analyst, Dreamwarez** · 02/2021 – 02/2023<br>
Ran pricing experiments, demand forecasting, campaign ROI analysis and Power BI reporting for 200+ hospitality properties.

## Education

**M.Sc. Artificial Intelligence**, BTU Cottbus-Senftenberg · 2023 – 2026 · Grade 1.7, thesis 1.0<br>
Thesis Title:Unsupervised anomaly detection on non-stationary industrial multivariate time-series.<br>

**B.Tech. Computer Science and Engineering**, Lovely Professional University · 2017 – 2021 · Grade 2.0

## Misc

Publication: [Passenger Security Using Facial Emotion Recognition System](https://doi.org/10.13140/RG.2.2.31418.86726)<br>

Achievement: All India Rank 2,757 of 157,000+ candidates in GATE — top 1.76% (98.24th percentile) nationwide.<br>

Languages: English C1 · German A2 · Hindi and Marathi native

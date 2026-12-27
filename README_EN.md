[한국어](./README.md) | **English**

# Seokjun Lee

**Applied AI · LLM/RAG · Machine Learning · Data Science**

AI & Big Data undergraduate at Soonchunhyang University (expected to enter fourth year in 2027), interested in connecting data collection and analysis, model experimentation and validation, and runnable AI prototypes.

[**Portfolio website**](https://jun5007.github.io/) · [한국어 포트폴리오](https://jun5007.github.io/ko/) · [DACON official profile](https://dacon.io/myprofile/538894/competition) · [Publication record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

**Research interests:** machine learning, deep learning, LLM/RAG, data analysis, medical AI and time-series forecasting (exploratory interests). Preparing for graduate study, research internships and AI industry roles.

## Featured Projects

| Project | Focus | Results and verification boundaries |
|---|---|---|
| [AI CASE FILE](https://github.com/jun5007/AI-CASE-FILE) · Individual | Qwen3, QLoRA, LLM/VLM, Adaptive RAG, FastAPI | On 16 relevant queries, Recall@3 improved from 62.5% to 84.375% (Sparse → Adaptive). Independent Windows CPU functional checks: 433 passed, one skipped. CPU demo is rule-based; full GPU rerun remains unverified. My role: system design, experiment review and documentation. |
| [Monthly Industry Return Forecasting](https://github.com/jun5007/exchange-rate-synchronization) · Team | K-Means, Random Forest, Walk-Forward Validation | KSCI Summer Conference 2025 co-author. Built initial time-ordered forecasting prototype and co-implemented the final prediction component. Public R code does not reproduce the complete original study. |
| [DACON BARAM Wind Power Forecasting](https://github.com/jun5007/dacon-2026-baram-wind-forecast) · Individual | LightGBM, forward validation, physics-based features | Final Private 43/985 (top 4.4%), Public 76th (0.65569). The public notebook is a post-competition reconstruction, not the submitted code, and its score has not been measured. |
| [Regional Asthma Medication Usage Forecasting](https://github.com/jun5007/asthma-medication-forecast) → [Medical Insight AI](https://github.com/jun5007/medical-insight-ai) · Individual | Time-series forecasting, public data, LLM tool calling, Streamlit | **Forecast:** next-month usage from 17 regions × 96 months. 2025 test RMSE 0.2681, 23.4% lower than a last-month baseline. Actual coverage of the 90% interval was 75.0%, and a full pipeline rerun is unverified. **Service:** LLM demo for asking questions about the forecasts. The LLM can call only five allowlisted analysis tools, and an answer is blocked when its key figures differ from the tool results. The public version uses synthetic data; accuracy with a real LLM is unmeasured. |
| [Semiconductor YouTube Topic Analysis](https://github.com/jun5007/semiconductor-youtube-topic-analysis) · Individual | BERTopic, UMAP, HDBSCAN, Korean NLP | 4,826 analyzed comments, eight configurations compared, 26 topics. Full historical reproduction is limited by unavailable raw inputs. |
| [TOUCHLINE 26](https://github.com/jun5007/touchline-26-tactics) · Individual | Next.js, React, TypeScript, Vitest | Web app for choosing substitutions and tactics in six real 2026 World Cup Group A matches, then comparing them with the real manager's decisions. 13 missions; 132 unit tests passed. The fit score is a custom rule-based value, not a win probability. Unofficial project with no public deployment. |

### Explore code, experiments and results

- **LLM system:** [Getting started and CPU demo](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/GETTING_STARTED.md) · [Architecture](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/docs/ARCHITECTURE.md) · [AI usage and personal contributions](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/docs/AI_USAGE_AND_CONTRIBUTIONS.md)
- **Financial data research:** [Personal contributions](https://github.com/jun5007/exchange-rate-synchronization/blob/main/docs/CONTRIBUTIONS.md) · [Reproducibility](https://github.com/jun5007/exchange-rate-synchronization/blob/main/docs/REPRODUCIBILITY.md)
- **Competition:** [Official leaderboard](https://www.dacon.io/competitions/official/236690/leaderboard) · [Retrospective](https://github.com/jun5007/dacon-etri-human-understanding-2026/blob/main/reports/retrospective.md)
- **NLP visualizations:** [Topic-size distribution](https://github.com/jun5007/semiconductor-youtube-topic-analysis/blob/main/assets/topic-size-distribution.png) · [Company/time-period topic proportions](https://github.com/jun5007/semiconductor-youtube-topic-analysis/blob/main/assets/company-phase-topic-heatmap.png)
- **Public data analysis:** [Package dependency notebook](https://github.com/jun5007/genai-package-dependency-network/blob/main/notebooks/01_public_results_analysis.ipynb)

## Additional Projects

| Project | Scope |
|---|---|
| [SpendWise AI](https://github.com/jun5007/spendwise-ai) · Team of 5 | Streamlit app that analyzes spending from bank transaction files and compares spending choices. I built the shared app base, integrated the five members' projects, fixed bugs, and handled testing. Automated tests pass on Python 3.11–3.15. Tested only with synthetic transactions; live OpenAI calls are unverified. |
| [Generative AI Package Dependency Network](https://github.com/jun5007/genai-package-dependency-network) · Team | 50 packages, 250 version snapshots, 4,509 dependency edges. Public results notebook rerun documented; collection, analysis design, code integration and visualization. |
| [AI Music Scout](https://github.com/jun5007/ai-music-scout) · Individual | Natural-language music metadata retrieval; 5,000-song semantic-search pilot and 60-song synthetic demo. Human-rated recommendation quality and full-scale performance are unverified. |
| [Graduation Requirements Chatbot](https://github.com/jun5007/graduation-requirements-chatbot) · Individual | Rule-based tool that calculates remaining graduation requirements from course records and retrieves related documents. No LLM is used. It runs on fictional rules; accuracy on real university rules is unverified. |
| [News, Search Trends & Stock-Market Response](https://github.com/jun5007/issue-stock-eda) · Team | Data collection and organization, final consolidation and visualizations. Raw data are unavailable; historical figures have not been independently recalculated. |

## Experience & Research

### GIGIL Metama · AI & Innovation Intern

**June 25–July 17, 2026 | Philippines**

- Developed a machine-learning and Flask web-demo prototype with GPT and Codex assistance, ran it and demonstrated it to employees.
- Presented in English twice to the Metama team and then company leadership and team leads; incorporated feedback into the final presentation.
- Original source code is currently unavailable. Client and internal data/materials are not disclosed; subsequent commercial release is unverified.

### Research & Competitions

- **KSCI Summer Conference 2025 — Co-author:** Forecasting Monthly Industry Returns Using Exchange-Rate Sensitivity-Based Clustering and a Synchronization Index. Minsung Lee wrote and presented the paper. [Publication record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)
- **[DACON ETRI Human Understanding AI Challenge](https://github.com/jun5007/dacon-etri-human-understanding-2026)**: Individual participation. Public 1st (0.50143), Final Private 118th (0.59183). Reflected on the gap in terms of validation and model selection. Public code is a portfolio refactor; score reproduction is unverified.
- **[AI Technology Challenge for Port Problem Solving](https://github.com/jun5007/dacon-2026-port-ai-matching)**: Official rank 322/468; best recorded Public score 0.88095. Final submission policy code is public; the full training code is not included.
- **[Deepvoice Detection AI Challenge](https://github.com/jun5007/dacon-2026-deepvoice-detection)**: Official rank 372/480; best recorded Public total score 0.69123. Source code unavailable.
- **[Sungkyunkwan University Multimodal AI Bias Challenge](https://github.com/jun5007/dacon-2026-multimodal-ai-bias)**: Public 2nd (1), Final Private 33rd/263 (0.85952).
- **[Samsung Collegiate Programming Challenge: AI Challenge](https://github.com/jun5007/dacon-2026-samsung-scpc-ai)**: Round 1 Public 215th/640 (0.8686); did not advance to round 2. Hidden rank not public.
- **[BARAM 2026 Wind Power Forecasting](https://github.com/jun5007/dacon-2026-baram-wind-forecast)**: Public 76th (0.65569), Final Private 43rd/985 (0.65307).
- **[Newspaper & Broadcasting Reader Data Analysis Idea Competition](https://github.com/jun5007/dacon-2025-news-reader-analysis)**: Final 13th/46 (1.7 points, seven votes).

The [official DACON profile (리하르)](https://dacon.io/myprofile/538894/competition) recorded 7 ranked competitions and an overall platform rank of 1,328/173,206 (approximately top 0.77%) on December 25, 2026. BARAM finished in approximately the top 4.4% and has an achievement certificate; ETRI has a participation certificate. SKKU, Samsung, BARAM and reader-analysis materials are organized in separate public repositories; the port repository contains the final submission policy code, and deepvoice is a public documentation-only archive. Competition outcomes are distinct from code release and reproducibility status.

## Technical Experience

| Area | Tools |
|---|---|
| Programming & Data | Python · R · SQL · pandas · NumPy · tidyverse · Excel |
| Machine Learning | scikit-learn · LightGBM · Random Forest · K-Means |
| NLP & Generative AI | Sentence Transformers · BERTopic · RAG · QLoRA |
| Visualization & Workflow | Matplotlib · Seaborn · Jupyter Notebook · Git · GitHub · FastAPI |

## Education & Credentials

- B.S. student, Department of AI & Big Data, Soonchunhyang University
- Google Analytics Certification — issued June 12, 2026; expires June 12, 2027
- TOPCIT — 23rd: 200 · 24th: 190 · 25th: 308

Team results are distinguished from personal contributions. Each repository documents AI-assisted implementation, testing and writing where applicable, as well as limits on reproducing results with real data.

## GitHub activity & contact

[Repositories and activity](https://github.com/jun5007?tab=repositories) · [Portfolio](https://jun5007.github.io/) · [Official DACON activity](https://dacon.io/myprofile/538894/competition). No personal email address is published.

[한국어](./README.md) | **English**

# Seokjun Lee

**Applied AI · LLM/RAG · Machine Learning · Data Science**

AI & Big Data undergraduate at Soonchunhyang University (expected to enter fourth year in 2027), interested in connecting data collection and analysis, model experimentation and validation, and runnable AI prototypes.

[**Portfolio website**](https://jun5007.github.io/) · [한국어 포트폴리오](https://jun5007.github.io/ko/) · [DACON official profile](https://dacon.io/myprofile/538894/competition) · [Publication record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

**Application materials:** [CV PDF](https://jun5007.github.io/downloads/seokjun-lee-cv-en.pdf) · [Portfolio PDF](https://jun5007.github.io/downloads/seokjun-lee-portfolio-en.pdf) · [Project demos & evidence](https://jun5007.github.io/#evidence)

**Research interests:** machine learning, deep learning, LLM/RAG, data analysis, medical AI and time-series forecasting (exploratory interests). Preparing for graduate study, research internships and AI industry roles.

## Featured Projects

| Project | Focus | Results and verification boundaries |
|---|---|---|
| [AI CASE FILE](https://github.com/jun5007/AI-CASE-FILE) · Individual | Qwen3, QLoRA, LLM/VLM, Adaptive RAG, FastAPI | On 16 relevant queries, Recall@3 improved from 62.5% to 84.375% (Sparse → Adaptive). Independent Windows CPU functional checks: 433 passed, one skipped. CPU demo is rule-based; full GPU rerun remains unverified. My role: system design, experiment review and documentation. |
| [Monthly Industry Return Forecasting](https://github.com/jun5007/exchange-rate-synchronization) · Team | K-Means, Random Forest, Walk-Forward Validation | KSCI Summer Conference 2025 co-author. Built initial time-ordered forecasting prototype and co-implemented the final prediction component. Running the public R code on the preserved data showed no evidence that the synchronization feature improves forecasts. |
| [DACON BARAM Wind Power Forecasting](https://github.com/jun5007/dacon-2026-baram-wind-forecast) · Individual | LightGBM, forward validation, physics-based features | Final Private 43/985 (top 4.4%), Public 76th (0.65569). The post-competition notebook scores 0.630 on 2024 validation data, above 0.518 for a wind-speed-only baseline. No added benefit from the physics correction was established. |
| [Regional Asthma Medication Usage Forecasting](https://github.com/jun5007/asthma-medication-forecast) → [Medical Insight AI](https://github.com/jun5007/medical-insight-ai) · Individual | Time-series forecasting, public data, LLM tool calling, Streamlit | **Forecast:** next-month usage from 17 regions × 96 months. 2025 test RMSE 0.2681, 23.4% lower than a last-month baseline. It is also lower than a seasonal baseline, but that difference is uncertain. Actual coverage of the 90% interval was 75.0%. **Service:** LLM demo for asking questions about the forecasts. The LLM can call only five allowlisted analysis tools, and an answer is blocked when its key figures differ from the tool results. The public version uses synthetic data; mock answers mentioned 0/62 expected figures; accuracy with a real LLM is unmeasured. |
| [SpendWise AI](https://github.com/jun5007/spendwise-ai) · Team of 5 | Python, pandas, Streamlit, Playwright | App that analyzes spending from bank transaction files and compares spending choices. My role: built the shared app base, integrated the five-person team's individual modules, fixed bugs and handled testing. Windows record: 189 passed, 4 skipped; Linux CI example: 187 passed, 6 skipped; four separate Chromium integration checks passed. Tested only with synthetic transactions; live OpenAI calls are unverified. |

### Explore code, experiments and results

- **LLM system:** [Getting started and CPU demo](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/GETTING_STARTED.md) · [Architecture](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/docs/ARCHITECTURE.md) · [AI usage and personal contributions](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/docs/AI_USAGE_AND_CONTRIBUTIONS.md)
- **Financial data research:** [Personal contributions](https://github.com/jun5007/exchange-rate-synchronization/blob/main/docs/CONTRIBUTIONS.md) · [Reproducibility](https://github.com/jun5007/exchange-rate-synchronization/blob/main/docs/REPRODUCIBILITY.md)
- **Competition:** [Official leaderboard](https://www.dacon.io/competitions/official/236690/leaderboard) · [Retrospective](https://github.com/jun5007/dacon-etri-human-understanding-2026/blob/main/reports/retrospective.md)
- **NLP visualizations:** [Topic-size distribution](https://github.com/jun5007/semiconductor-youtube-topic-analysis/blob/main/assets/topic-size-distribution.png) · [Company/time-period topic proportions](https://github.com/jun5007/semiconductor-youtube-topic-analysis/blob/main/assets/company-phase-topic-heatmap.png)
- **Public data analysis:** [Package dependency notebook](https://github.com/jun5007/genai-package-dependency-network/blob/main/notebooks/01_public_results_analysis.ipynb)

## Additional Projects

| Project | Scope |
|---|---|
| [Semiconductor YouTube Topic Analysis](https://github.com/jun5007/semiconductor-youtube-topic-analysis) · Individual | BERTopic analysis of 4,826 Korean comments; eight configurations compared, 26 topics. Full historical reproduction is limited by unavailable raw inputs. |
| [TOUCHLINE 26](https://github.com/jun5007/touchline-26-tactics) · Individual | Next.js web app for choosing substitutions and tactics in six real 2026 World Cup Group A matches and comparing them with the real manager's decisions. 13 missions; 132 unit tests passed. The fit score is a custom rule-based value, not a win probability. Unofficial project with no public deployment. |
| [Generative AI Package Dependency Network](https://github.com/jun5007/genai-package-dependency-network) · Team | 50 packages, 250 version snapshots, 4,509 dependency edges. PageRank recomputed from the public edges matches at all five time points; collection, analysis design, code integration and visualization. |
| [AI Music Scout](https://github.com/jun5007/ai-music-scout) · Individual | Individual music-information retrieval and recommendation project combining Qwen3-4B, multilingual-E5 search, Python evidence validation and FastAPI. Historical original-project records document a 414,737-track metadata catalog, a 5,000-track semantic-search pilot, three GPU scenarios with 18 recommendations, and 161 passing regression tests. Public synthetic pilot (60 tracks, six queries): rule reranking nDCG@5 0.167→0.553; human-rated quality, actual model evaluation and full-scale performance are unverified. [Experiment record](https://github.com/jun5007/ai-music-scout/blob/main/docs/EXPERIMENT_RESULTS.md) |
| [Graduation Requirements Chatbot](https://github.com/jun5007/graduation-requirements-chatbot) · Individual | Rule-based tool that calculates remaining graduation requirements from course records and retrieves related documents. No LLM is used. On 22 new questions, the right document ranked first 77.3% of the time (27.3% for simple keyword search). Separate pilot (six official-source summaries, 12 AI-written queries): Top-1 12/12 (word TF-IDF 5/12). Real student queries and cohort-specific graduation decisions are unverified. |
| [Medication Bag Safety Check](https://github.com/jun5007/yakbongtu-check/blob/main/README_EN.md) · Individual | Individual self-directed project organizing medication lists and preparing pharmacist questions using public Korean DUR data. Catalog lookup covers 46,850 items in the standard-code snapshot; rule-lookup status coverage is 18.1% for OTC and 57.8% for prescription items. Top-3 name retrieval: 98.4% on 900 synthetic queries; ingredient-link audit added (enrichment not run); real bags, users and clinical performance unvalidated. I set the direction, tested the app and identified limitations; Claude assisted implementation and experiments. |
| [News, Search Trends & Stock-Market Response](https://github.com/jun5007/issue-stock-eda) · Team | Data collection and organization, final consolidation and visualizations. Historical figures were reproduced from private raw data. The 0.70 correlation between combined news/search attention and next-trading-day log volume falls to 0.07 after accounting for stock differences and same-day volume. |

## Experience & Research

### GIGIL Metama · AI & Innovation Intern

**June 25–July 17, 2026 | Philippines**

- Developed a machine-learning and Flask web-demo prototype with GPT and Codex assistance, ran it and demonstrated it to employees.
- Presented in English twice to the Metama team and then company leadership and team leads; incorporated feedback into the final presentation.
- Original source code is currently unavailable. Client and internal data/materials are not disclosed; subsequent commercial release is unverified.

### Research & Competitions

- **KSCI Summer Conference 2025 — Co-author:** Forecasting Monthly Industry Returns Using Exchange-Rate Sensitivity-Based Clustering and a Synchronization Index. Minsung Lee wrote and presented the paper. [Publication record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)
- **[DACON ETRI Human Understanding AI Challenge](https://github.com/jun5007/dacon-etri-human-understanding-2026)**: Individual competition participation and validation retrospective. Experiments used features from 12 sensor logs and per-target LightGBM models for seven targets. Historical records: Public 1st (0.50143), Final Private 118th/409 (0.59183), 195 submissions (account record checked 2026-12-25). Public-score-based candidate selection and an attempted label-inference experiment are documented; ranks are not evidence of generalization, an award or compliance. The public refactor has not reproduced either score. [Experiment limitations](https://github.com/jun5007/dacon-etri-human-understanding-2026#limitations) · [Competition rules](https://dacon.io/competitions/official/236690/overview/rules).
- **[AI Technology Challenge for Port Problem Solving](https://github.com/jun5007/dacon-2026-port-ai-matching)**: Official rank 322/468; best recorded Public score 0.88095. Final submission policy code is public; the full training code is not included.
- **[Deepvoice Detection AI Challenge](https://github.com/jun5007/dacon-2026-deepvoice-detection)**: Official rank 372/480; best recorded Public total score 0.69123. Source code unavailable.
- **[Sungkyunkwan University Multimodal AI Bias Challenge](https://github.com/jun5007/dacon-2026-multimodal-ai-bias)**: Participation record and data-leakage retrospective. The records document using answers from overlapping public questions and per-item edits; I do not present the rank as an achievement. [Score provenance and limitations](https://github.com/jun5007/dacon-2026-multimodal-ai-bias#public-10의-출처와-한계--where-the-public-10-came-from) · [Competition rules](https://dacon.io/competitions/official/236722/overview/rules).
- **[Samsung Collegiate Programming Challenge: AI Challenge](https://github.com/jun5007/dacon-2026-samsung-scpc-ai)**: Round 1 Public 215th/640 (0.8686); did not advance to round 2. Hidden rank not public.
- **[BARAM 2026 Wind Power Forecasting](https://github.com/jun5007/dacon-2026-baram-wind-forecast)**: Public 76th (0.65569), Final Private 43rd/985 (0.65307).
- **[Newspaper & Broadcasting Reader Data Analysis Idea Competition](https://github.com/jun5007/dacon-2025-news-reader-analysis)**: Final 13th/46 (1.7 points, seven votes).

The [official DACON profile (리하르)](https://dacon.io/myprofile/538894/competition) recorded 7 ranked competitions on December 25, 2026. I do not use the overall platform rank as a headline achievement. BARAM finished in approximately the top 4.4% and has an achievement certificate; ETRI has a participation certificate. SKKU, Samsung, BARAM and reader-analysis materials are organized in separate public repositories; the port repository contains the final submission policy code, and deepvoice is a public documentation-only archive. Competition outcomes are distinct from code release and reproducibility status.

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


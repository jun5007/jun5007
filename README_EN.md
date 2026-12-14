[한국어](./README.md) | English

# Seokjun Lee

## Profile

**Seeking entry-level roles in data analysis and applied AI development.** I work across data collection, validation, model experiments, interpretation, and small runnable services. My public projects distinguish reproducible evidence from results that still need verification.

## Featured Projects

### 1. Forecasting Monthly Industry Returns with Exchange-Rate Sensitivity and Synchronization

**Spring 2025 | Four-person team project**

A research project that used exchange-rate-sensitivity clusters and cross-industry synchronization signals to forecast next-month industry returns.

**My role**

- Consolidated stock-price data collected by each teammate with Minju Choo and prepared exchange-rate data collected by Chanki Hong for analysis.
- Built the initial Walk-Forward Validation forecasting prototype that preserved temporal order, then co-implemented the final prediction component with synchronization information with Minsung Lee.
- Wrote the code used to visualize the analysis results.
- Drafted the presentation sections on topic selection, motivation, differentiation from prior work, and future improvements, and reviewed the final deck.
- Minsung Lee wrote and presented the paper.

**Technology**

`R` `Random Forest` `K-Means` `Walk-Forward Validation`

**Outcome**

- The course project received strong feedback and was developed into a conference paper following the professor's recommendation.
- Participated as a co-author of a paper published in the KSCI Summer Conference 2025 proceedings.

[Repository](https://github.com/jun5007/exchange-rate-synchronization) · [Paper on DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

### 2. DACON ETRI Human Understanding AI Competition

**Spring 2026 | Individual participation**

An individual competition project in which I developed predictive models with the official DACON dataset and iteratively refined the validation strategy and models based on submission results.

**Approach and responsibilities**

- Reviewed publicly shared approaches from previous award recipients and strong participants, other competition cases, and feedback from peers who also participated.
- Used GPT to review ideas and experimental directions and Codex to assist code implementation.
- Made the final decision on whether to adopt each idea and what to test next by comparing DACON evaluation results.
- Explored and applied LightGBM-based experiments and ensembles to reduce reliance on a single public evaluation split.

**Technology**

`Python` `LightGBM` `Ensemble Learning` `GPT` `Codex`

**Outcome and learning**

- Recorded **1st / 0.50143** on the Public Leaderboard and **118th / 0.59183** on the Final Private Leaderboard.
- I drafted a paper based on the competition results, but decided not to submit it after reviewing the Final Private Leaderboard result.
- Learned that Public rank and generalization performance can diverge, reinforcing the importance of predefined local validation and final-model selection criteria.

[Repository](https://github.com/jun5007/dacon-etri-human-understanding-2026) · [Official Leaderboard](https://www.dacon.io/competitions/official/236690/leaderboard)

### 3. YouTube Topic Analysis of Samsung Electronics and SK Hynix

**Fall 2026 | Individual course project**

I collected and processed Korean YouTube comments related to Samsung Electronics and SK Hynix using the official YouTube Data API v3 and analyzed them with BERTopic. I compared topic shifts across four phases and manually reviewed topic labels proposed by an open-source LLM against keywords and representative documents.

**My role**

- Selected the topic and collected videos and comments through the YouTube Data API.
- Preprocessed the comments, generated Sentence Transformer embeddings, and compared eight UMAP/HDBSCAN configurations for BERTopic analysis.
- Manually reviewed LLM-assisted topic labels and visualized and interpreted company- and phase-level changes.

**Technology**

`Python` `YouTube Data API` `Sentence Transformers` `BERTopic` `UMAP` `HDBSCAN`

**Outcome**

- Analyzed 4,826 of 7,296 raw comments and identified 26 topics after comparing eight UMAP/HDBSCAN configurations.
- Selected the final configuration by considering topic count, outlier ratio, and practical interpretability together.

[Repository](https://github.com/jun5007/semiconductor-youtube-topic-analysis)

## Other Public Work

- **Generative AI Package Dependency Analysis** — A team study of 50 packages. Its [public results Notebook](https://github.com/jun5007/genai-package-dependency-network/blob/main/notebooks/01_public_results_analysis.ipynb) clean-runs on published outputs, but the original collection pipeline is not public. I collected data, proposed analysis approaches, integrated team code, and produced visualizations; Yonghyeon Eom presented the team work. [Repository](https://github.com/jun5007/genai-package-dependency-network)
- **News/Search Trends & Stock-Market Response** — I contributed to collection and organization, then completed data consolidation and main visualizations. The [public Notebook](https://github.com/jun5007/issue-stock-eda) is conditionally reproducible without the original data.
- **TOUCHLINE 26** — An interactive football decision tool that distinguishes official match facts from its own tactical-fit estimates. See the [repository](https://github.com/jun5007/touchline-26) for validation and deployment status.

## Unfinished Experiment & Retrospective

### Evidence-Grounded Music Recommendation Prototype (AI Music Scout)

An individual prototype connecting natural-language preferences, music metadata retrieval, Python validation rules, and a FastAPI UI. It reached a catalog-building pipeline, a 5,000-song semantic-search pilot, and a 60-song synthetic demo. **Human-rated recommendation quality and full-scale performance remain unverified**, so I do not present it as a finished service. The repository documents what worked, what stopped, and what I learned.

[Experiment repository](https://github.com/jun5007/ai-music-scout) · [Project status](https://github.com/jun5007/ai-music-scout/blob/main/docs/PROJECT_STATUS.md) · [Retrospective](https://github.com/jun5007/ai-music-scout/blob/main/docs/PROJECT_RETROSPECTIVE.md)

## Research & Competition

- [Forecasting Monthly Industry Returns Using Exchange-Rate Sensitivity-Based Clustering and a Synchronization Index](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990) — KSCI Summer Conference 2025, **Co-author**. Minsung Lee wrote and presented the paper.
- DACON ETRI Human Understanding AI Competition — **Individual participation**, **1st** on the Public Leaderboard and **118th** on the Final Private Leaderboard.
- [AI Technology Competition for Port Problem Solving](https://www.dacon.io/competitions/official/236771/overview/description) — **Individual participation** in a vessel entity-matching task.

## Experience

### GIGIL Metama — Internship in the Philippines

**June 25–July 17, 2026 | Collaborative project**

| Area | Experience |
|---|---|
| Challenge | Turn a previously paused AI-service idea into a technically grounded proposal |
| My contribution | Built a demonstration model and presentation prototype, incorporated my fellow intern's UI/UX feedback, and co-developed the proposal deck |
| Feedback | Used the team lead's feedback to explore finer distinctions needed in a real use case |
| Communication | Presented in English to company executives and team leads |
| Validation boundary | Presentation prototype only; no claim of field accuracy, product launch, or business impact |

**Reflection:** I learned that implementation is only part of communicating a technical proposal. I was nervous during the final presentation and prepared English subtitles without first checking the audience's language needs. In future presentations I will confirm the audience's language and background early and adapt both the explanation and subtitles.

The client, project topic, internal data, code, documents, and result figures remain confidential. This is a personal account, not an official company publication.

## Skills

| Skill | Applied experience |
|---|---|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | Data preprocessing, analysis, and machine learning experiments |
| ![SQL](https://img.shields.io/badge/SQL-336791?style=flat) | Basic querying with `SELECT`, `WHERE`, `GROUP BY`, and `JOIN` |
| ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) | Organizing analysis and experiment workflows |
| ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white) | Developing and running Python projects |
| ![Ensemble Learning](https://img.shields.io/badge/Ensemble_Learning-555555?style=flat) | Experiments that combine predictions from multiple models |

## Relevant Coursework

`Introduction to Data Science` `Data Mining` `Machine Learning` `Exploratory Data Analysis` `Unstructured Data Analysis` `Multivariate Analysis` `Applied Deep Learning` `Database` `Linux Systems and Applications` `Large Language Models` `Time Series Analysis` `Data Structures and Algorithms` `Open Source Software Applications`

## Certifications & Assessments

- **Google Analytics Certification (2026)** — Issued: June 12, 2026 · Expires: June 12, 2027
- **TOPCIT** — 23rd: 200 · 24th: 190 · 25th: 308

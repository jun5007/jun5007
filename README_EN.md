[한국어](./README.md) | **English**

# Seokjun Lee

AI & Big Data student at Soonchunhyang University focused on **data analysis and applied AI development**. My project work spans data collection and preprocessing, model experiments, validation, result interpretation, and small runnable services.

**Interests:** Applied AI · Machine Learning · NLP · Data Science · Financial Data · Reproducible Research

## Featured Projects

### 1. AI CASE FILE — LLM-Powered Detective Game

**2026 | Individual project**

A Korean detective game combining LLM-based suspect interviews, evidence retrieval, image observation, and rule-based evaluation.

- **System:** Qwen3-8B persona adapters with QLoRA, Adaptive RAG, Qwen3-VL image observation, FastAPI, and deterministic Python evaluation
- **Verification:** 434 server tests recorded as passing; 433 independent Windows CPU tests passed with one POSIX-only test skipped
- **Limitations:** The CPU demo is rule-based, not actual LLM/VLM inference. A fresh Linux GPU deployment still requires independent verification.
- **My work:** System design, experiment review, error and limitation analysis, documentation, and public-release review

[Repository](https://github.com/jun5007/AI-CASE-FILE)

### 2. Forecasting Monthly Industry Returns with Exchange-Rate Sensitivity and Synchronization

**Spring 2025 | Four-person team project**

A financial-data research project exploring next-month industry returns using exchange-rate-sensitivity clusters and cross-industry synchronization signals.

- **My role:** Collected and preprocessed assigned stock data, consolidated team data, and built the initial time-ordered Walk-Forward Validation forecasting prototype.
- **Joint implementation:** Co-implemented the final synchronization-aware prediction component with Minsung Lee; contributed visualizations and presentation materials.
- **Publication:** Co-author of a paper in the KSCI Summer Conference 2025 proceedings. Minsung Lee wrote and presented the paper.
- **Public scope:** The repository's R script is a separate portfolio implementation, not the complete original research pipeline. Source data are unavailable, so historical performance needs revalidation.

**Technology:** Python · R · K-Means · Random Forest · Walk-Forward Validation

[Repository](https://github.com/jun5007/exchange-rate-synchronization) · [Publication record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

### 3. DACON ETRI Human Understanding AI Challenge

**Spring 2026 | Individual participation**

Developed predictive models with the official competition data and iteratively reviewed model and validation choices.

- **Result:** 1st / 0.50143 on the Public Leaderboard · 118th / 0.59183 on the Final Private Leaderboard
- **Approach:** Compared LightGBM-based experiments and ensembles, then reviewed the gap between public scoring and generalization.
- **Learning:** Public scores and generalization can diverge; predefined local validation and model-selection criteria matter.
- The public code is a portfolio-refactored pipeline, not the original final submission package.

[Repository](https://github.com/jun5007/dacon-etri-human-understanding-2026) · [Official leaderboard](https://www.dacon.io/competitions/official/236690/leaderboard)

### 4. YouTube Topic Analysis of Samsung Electronics and SK Hynix

**Fall 2026 | Individual course project**

Collected and processed Korean-language YouTube comments, then used BERTopic to compare discussion topics across companies and time periods.

- Analyzed 4,826 comments from 7,296 raw comments
- Compared eight UMAP/HDBSCAN configurations and identified 26 topics
- Reviewed topic labels using keywords and representative documents, then visualized the findings
- Raw comments are not redistributed; only public-safe analysis outputs and documentation are provided.

**Technology:** Python · YouTube Data API · Sentence Transformers · BERTopic · UMAP · HDBSCAN

[Repository](https://github.com/jun5007/semiconductor-youtube-topic-analysis)

### 5. Generative AI Package Dependency Network Analysis

**Spring 2026 | Team project**

Analyzed the generative-AI Python package ecosystem using PyPI metadata and package dependency relationships.

- Public outputs: 50 packages · 250 version-snapshot rows · 4,509 dependency edges
- **My role:** Data collection, analysis-method proposals, team-code integration, and visualizations
- A results-analysis Notebook using public CSV files is available; the original collection and cleaning pipeline is not public. Yonghyeon Eom presented the project.

[Repository](https://github.com/jun5007/genai-package-dependency-network)

## Other Work

- **News, Search Trends & Stock-Market Response** — Participated in team data collection and organization, then completed the final data consolidation and visualizations. Source data are excluded and the public Notebook has limited reproducibility. [Repository](https://github.com/jun5007/issue-stock-eda)
- **AI Music Scout** — An individual prototype connecting natural-language preferences with music metadata retrieval. Reached a 5,000-song semantic-search pilot and a 60-song synthetic demo; human-rated recommendation quality was not validated. [Repository](https://github.com/jun5007/ai-music-scout)

## Experience

### GIGIL Metama — AI & Innovation Intern

**June 25–July 17, 2026 | Philippines**

- Reviewed AI/ML approaches, data requirements and potential uses, UX direction, and implementation options as part of AI & Innovation work.
- Consolidated findings into presentation materials, incorporated team-lead feedback, and presented in English to company leadership and team leads.
- Collaborated with an international team and developed experience in understanding workflows, applying feedback, and communicating technical ideas to stakeholders.

The specific work topic, client, internal data or documents, and detailed outcomes are not disclosed.

## Research & Competition

- **KSCI Summer Conference 2025 — Co-author:** Forecasting Monthly Industry Returns Using Exchange-Rate Sensitivity-Based Clustering and a Synchronization Index. Paper written and presented by Minsung Lee. [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)
- **DACON ETRI Human Understanding AI Challenge** — Individual participation, Public 1st / Final Private 118th.
- **AI Technology Challenge for Port Problem Solving** — Individual participation; entity matching between vessel records and catalog entries.

## Skills

| Area | Tools and experience |
|---|---|
| Programming | Python · R · SQL |
| Data | pandas · NumPy · tidyverse · Excel |
| Machine Learning | scikit-learn · LightGBM · Random Forest · K-Means |
| NLP & Generative AI | Sentence Transformers · BERTopic · LLM · RAG · QLoRA |
| Visualization | Matplotlib · Seaborn |
| Workflow | Jupyter Notebook · Git · GitHub |

## Education & Credentials

- **B.S. student, Department of AI & Big Data, Soonchunhyang University**
- **Google Analytics Certification (2026)** — Issued June 12, 2026 · Expires June 12, 2027
- **TOPCIT** — 23rd: 200 · 24th: 190 · 25th: 308

## Portfolio

- [Portfolio Website](https://jun5007.github.io/)
- [GitHub](https://github.com/jun5007)

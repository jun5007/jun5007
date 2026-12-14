한국어 | [English](./README_EN.md)

# 이석준 | Seokjun Lee

## Profile

**순천향대학교 AI빅데이터학과**

**지원 방향: 데이터 분석 및 응용 AI 개발 신입.** 데이터 수집·검증, 모델 실험, 결과 해석과 작은 실행 가능한 서비스까지 연결해 왔습니다. 공개 자료에는 재현 가능한 범위와 확인되지 않은 결과를 구분해 기록합니다.

## Featured Projects

### 1. 환율 민감도 기반 클러스터링과 산업별 월간 수익률 예측

**2025년 1학기 | 4인 팀 프로젝트**

환율 민감도 기반 군집과 산업 간 동조 정보를 활용해 다음 달 산업별 수익률을 예측한 연구 프로젝트입니다.

**내 역할**

- 각 팀원이 수집한 산업별 종목 주가 데이터를 추민주와 함께 통합하고, 홍찬기가 수집한 환율 데이터를 분석용으로 정리했습니다.
- 시간 순서를 보존한 Walk-Forward Validation 초기 예측 프로토타입을 구현하고, 이후 이민성과 동조 정보를 포함한 최종 예측 파트를 공동 구현했습니다.
- 분석 결과 시각화 코드를 작성했습니다.
- 발표자료의 주제 선정, 선정 이유, 기존 프로젝트와의 차별점, 향후 개선 방향을 작성하고 최종 자료를 검토했습니다.
- 논문 원고 작성과 발표는 이민성이 담당했습니다.

**기술**

`R` `Random Forest` `K-Means` `Walk-Forward Validation`

**성과**

- 수업 프로젝트에서 높은 평가를 받았고, 교수님의 논문화 권유를 받아 학술대회 논문으로 발전했습니다.
- KSCI 2025 하계학술대회 논문 공동저자로 참여했습니다.

[Repository](https://github.com/jun5007/exchange-rate-synchronization) · [DBpia 논문](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

### 2. DACON ETRI 휴먼이해 인공지능 논문경진대회

**2026년 1학기 | 개인 참가**

DACON 공식 데이터를 활용해 예측 모델을 개발하고, 제출 결과를 바탕으로 검증 방법과 모델을 반복적으로 개선한 프로젝트입니다.

**접근 및 내 역할**

- 전년도 수상자와 우수 참가자의 공개 접근법, 다른 참가자 사례, 함께 참가한 지인의 의견을 검토했습니다.
- GPT는 아이디어와 실험 방향을 검토하는 데, Codex는 코드 구현을 보조하는 데 활용했습니다.
- 각 아이디어의 적용 여부와 다음 실험 방향은 DACON 평가 결과를 비교해 직접 결정했습니다.
- Public 점수에 대한 의존을 줄이기 위해 LightGBM 기반 실험과 앙상블을 검토·적용했습니다.

**기술**

`Python` `LightGBM` `Ensemble Learning` `GPT` `Codex`

**성과와 배운 점**

- Public Leaderboard **1위 / 0.50143**, Final Private Leaderboard **118위 / 0.59183**를 기록했습니다.
- 대회 결과를 바탕으로 논문 초안까지 작성했으나, Final Private 결과를 확인한 뒤 최종 제출하지 않았습니다.
- Public 순위와 실제 일반화 성능이 다를 수 있음을 경험하며, 사전에 정한 로컬 검증과 제출 모델 선택 기준의 중요성을 배웠습니다.

[Repository](https://github.com/jun5007/dacon-etri-human-understanding-2026) · [Official Leaderboard](https://www.dacon.io/competitions/official/236690/leaderboard)

### 3. 삼성전자·SK하이닉스 YouTube 담론 토픽 분석

**2026년 2학기 | 개인 수업 프로젝트**

공식 YouTube Data API v3로 수집한 삼성전자·SK하이닉스 관련 한국어 댓글을 전처리하고 BERTopic으로 분석했습니다. 회사와 주가 흐름에 따라 나눈 네 시기별 토픽 변화를 비교하고, 오픈소스 LLM이 제안한 레이블을 키워드와 대표 문서를 바탕으로 직접 검토했습니다.

**내 역할**

- 주제를 선정하고 YouTube Data API로 분석 대상 영상과 댓글을 수집했습니다.
- 댓글 전처리와 Sentence Transformer 임베딩을 수행하고, UMAP/HDBSCAN 8개 설정을 비교해 BERTopic 분석을 진행했습니다.
- LLM이 제안한 토픽 레이블을 직접 검토하고, 결과를 시각화해 회사·시기별 변화를 해석했습니다.

**기술**

`Python` `YouTube Data API` `Sentence Transformers` `BERTopic` `UMAP` `HDBSCAN`

**성과**

- Raw 댓글 7,296개 중 4,826개를 최종 분석하고, UMAP/HDBSCAN 8개 설정을 비교해 BERTopic 26개 토픽을 도출했습니다.
- 토픽 수, outlier 비율, 실제 해석 가능성을 함께 비교해 최종 설정을 선택했습니다.

[Repository](https://github.com/jun5007/semiconductor-youtube-topic-analysis)

## 다른 공개 작업

- **생성형 AI 패키지 의존성 분석** — 50개 패키지의 공개 결과를 분석한 팀 프로젝트. [공개 결과 분석 Notebook](https://github.com/jun5007/genai-package-dependency-network/blob/main/notebooks/01_public_results_analysis.ipynb)은 재실행했지만 원본 수집·정제 파이프라인은 비공개입니다. 저는 데이터 수집, 분석 방법 제안, 코드 통합과 시각화를 맡았고 발표는 엄용현 팀원이 담당했습니다. [저장소](https://github.com/jun5007/genai-package-dependency-network)
- **뉴스·검색량과 주식시장 반응** — 팀의 데이터 수집·정리에 참여하고 최종 통합·시각화를 담당했습니다. [공개 Notebook](https://github.com/jun5007/issue-stock-eda)은 원본 데이터 없이 조건부로만 재현 가능합니다.
- **TOUCHLINE 26** — 공식 경기 사실과 프로젝트 자체 전술 적합도 추정을 구분한 인터랙티브 축구 의사결정 도구입니다. [저장소](https://github.com/jun5007/touchline-26)의 검증·배포 상태를 확인해 주세요.

## 미완료 실험과 회고

### 근거 검증형 음악 추천 실험 (AI Music Scout)

자연어 취향, 음악 메타데이터 검색, Python 검증 규칙, FastAPI 화면을 연결한 개인 프로토타입입니다. 카탈로그 구축·5,000곡 의미 검색 파일럿·합성 60곡 데모까지 진행했지만, **사람이 평가한 추천 품질과 전체 규모 성능을 검증하지 못해 채용용 완성 서비스로 제시하지 않습니다.** 구현 범위와 중단 지점, 배운 점을 별도로 기록했습니다.

[실험 저장소](https://github.com/jun5007/ai-music-scout) · [프로젝트 상태](https://github.com/jun5007/ai-music-scout/blob/main/docs/PROJECT_STATUS.md) · [회고](https://github.com/jun5007/ai-music-scout/blob/main/docs/PROJECT_RETROSPECTIVE.md)

## Research & Competition

- [환율 민감도 기반 클러스터링과 동조지수를 이용한 산업별 월간 수익률 예측](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990) — KSCI 2025 하계학술대회, **Co-author**. 논문 원고 작성과 발표는 이민성이 담당했습니다.
- DACON ETRI 휴먼이해 인공지능 논문경진대회 — **개인 참가**, Public Leaderboard **1위**, Final Private Leaderboard **118위**.
- [항만 문제해결을 위한 AI 기술 공모전](https://www.dacon.io/competitions/official/236771/overview/description) — **개인 참가**. 선박 기록과 카탈로그를 연결하는 개체 매칭 과제를 수행했습니다.

## Experience

### GIGIL Metama — 필리핀 인턴십

**2026.06.25–2026.07.17 | 팀 프로젝트**

| 관점 | 경험 |
|---|---|
| 과제 | 보류 중이던 AI 서비스 아이디어의 기술적 가능성을 검토하고 발표 가능한 제안으로 구체화 |
| 내 기여 | 데모용 모델과 발표용 프로토타입 구현, 동료의 UI/UX 의견 반영, 기획안·PPT 공동 작업 |
| 피드백 | 팀장의 의견을 받아 단순 판별보다 실제 사용 상황에서 필요한 세부 구분을 검토 |
| 전달 | 회사 경영진과 팀장진 앞에서 영어로 최종 발표 |
| 검증 한계 | 발표용 프로토타입이며 현장 성능, 제품 출시, 사업 성과는 주장하지 않음 |

**회고:** 기술을 구현하는 것만큼 청중의 배경과 언어를 확인하는 일이 중요했습니다. 발표 때 긴장했고 영어 자막만 준비해 설명이 충분히 전달되지 못한 경험을 했습니다. 이후에는 발표 전에 청중의 언어와 이해 수준을 확인하고, 핵심 내용과 자막을 그에 맞춰 준비하려고 합니다.

고객사, 프로젝트 주제, 내부 데이터·코드·문서와 결과 수치는 비밀유지 의무에 따라 공개하지 않습니다. 이 기록은 개인 경험이며 회사 공식 자료가 아닙니다.

## Skills

| Skill | 활용 경험 |
|---|---|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | 데이터 전처리, 분석, 머신러닝 실험 |
| ![SQL](https://img.shields.io/badge/SQL-336791?style=flat) | 기본 데이터 조회와 `SELECT`, `WHERE`, `GROUP BY`, `JOIN` |
| ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) | 분석 및 실험 과정 정리 |
| ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white) | Python 프로젝트 개발 및 실행 |
| ![Ensemble Learning](https://img.shields.io/badge/Ensemble_Learning-555555?style=flat) | 여러 모델의 예측을 결합한 실험 |

## Relevant Coursework

`데이터과학입문` `데이터마이닝` `머신러닝` `탐색적데이터분석` `비정형데이터분석` `다변량분석` `딥러닝응용` `데이터베이스` `Linux시스템과응용` `LLM` `시계열분석` `자료구조 및 알고리즘` `오픈소스SW활용`

## Certifications & Assessments

- **Google Analytics Certification (2026)** — 발급일: 2026.06.12 · 만료일: 2027.06.12
- **TOPCIT** — 제23회 200점 · 제24회 190점 · 제25회 308점

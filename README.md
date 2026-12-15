[English](./README_EN.md) | **한국어**

# 이석준 | Seokjun Lee

순천향대학교 AI빅데이터학과 학생으로, **데이터 분석과 응용 AI 개발**을 중심으로 프로젝트를 수행하고 있습니다. 데이터 수집·전처리부터 모델 실험, 검증, 결과 해석, 실행 가능한 서비스 구현까지 경험하고 있습니다.

**관심 분야:** Applied AI · Machine Learning · NLP · Data Science · Financial Data · Reproducible Research

## Featured Projects

### 1. AI CASE FILE — LLM 기반 추리 게임

**2026 | 개인 프로젝트**

Qwen 계열 언어모델과 QLoRA, Adaptive RAG, VLM을 결합해 용의자 심문과 증거 조사를 수행하는 한국어 추리 게임을 개발했습니다.

- **주요 구현:** Qwen3-8B 페르소나 어댑터, Sparse/Dense 검색을 결합한 Adaptive RAG, Qwen3-VL 이미지 관찰, FastAPI 웹 서비스, Python 기반 결정론적 판정
- **검증:** 서버 테스트 434개 통과 기록, 독립 Windows CPU 테스트 433개 통과 및 POSIX 전용 테스트 1개 제외
- **한계:** CPU 체험은 규칙 기반이며 실제 LLM/VLM 추론과 구분합니다. 새 Linux GPU 환경의 전체 실행은 별도 검증이 필요합니다.
- **기여:** 시스템 설계, 실험 결과 검토, 오류·한계 확인, 문서와 공개 범위 정리

[Repository](https://github.com/jun5007/AI-CASE-FILE)

### 2. 환율 민감도 기반 클러스터링과 산업별 월간 수익률 예측

**2025년 1학기 | 4인 팀 프로젝트**

환율 민감도에 따른 종목 군집과 산업 간 동조 정보를 활용해 다음 달 산업별 수익률을 예측한 금융 데이터 연구입니다.

- **내 역할:** 담당 종목 데이터 수집·전처리, 팀 데이터 통합, 초기 Walk-Forward Validation 예측 프로토타입 구현
- **공동 구현:** 이민성과 동조 정보를 포함한 최종 예측 파트를 공동 구현하고, 결과 시각화와 발표자료 작성·검토에 참여
- **논문:** 한국컴퓨터정보학회 2025 하계학술대회 논문 공동저자. 논문 원고 작성과 발표는 이민성이 담당했습니다.
- **공개 범위:** 공개 저장소의 R 코드는 포트폴리오용 별도 구현이며 원 연구 파이프라인 전체를 재현하지 않습니다. 원본 데이터가 없어 성능 재검증이 필요합니다.

**기술:** Python · R · K-Means · Random Forest · Walk-Forward Validation

[Repository](https://github.com/jun5007/exchange-rate-synchronization) · [논문 정보](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

### 3. DACON ETRI 휴먼이해 인공지능 챌린지

**2026년 1학기 | 개인 참가**

공식 대회 데이터를 활용해 예측 모델과 검증 방식을 반복적으로 개선했습니다.

- **결과:** Public Leaderboard 1위 / 0.50143 · Final Private Leaderboard 118위 / 0.59183
- **접근:** LightGBM 기반 실험과 앙상블을 비교하고, 제출 결과와 로컬 검증의 차이를 회고
- **배운 점:** Public 점수와 일반화 성능은 다를 수 있으므로 사전 정의한 로컬 검증과 모델 선택 기준이 중요합니다.
- 공개 코드는 당시 제출물 전체가 아닌 포트폴리오용 재구성 파이프라인입니다.

[Repository](https://github.com/jun5007/dacon-etri-human-understanding-2026) · [공식 리더보드](https://www.dacon.io/competitions/official/236690/leaderboard)

### 4. 삼성전자·SK하이닉스 YouTube 담론 토픽 분석

**2026년 2학기 | 개인 수업 프로젝트**

YouTube Data API로 수집한 한국어 댓글을 전처리하고 BERTopic으로 회사·시기별 담론 변화를 분석했습니다.

- Raw 댓글 7,296개 중 4,826개를 최종 분석
- UMAP/HDBSCAN 8개 설정을 비교하고 26개 토픽 도출
- 키워드와 대표 문서를 바탕으로 토픽 레이블을 검토하고 결과 시각화
- 원문 댓글은 재배포하지 않고 공개 가능한 분석 결과와 문서만 제공합니다.

**기술:** Python · YouTube Data API · Sentence Transformers · BERTopic · UMAP · HDBSCAN

[Repository](https://github.com/jun5007/semiconductor-youtube-topic-analysis)

### 5. 생성형 AI 패키지 의존성 네트워크 분석

**2026년 1학기 | 팀 프로젝트**

PyPI 메타데이터와 패키지 의존성 관계를 이용해 생성형 AI Python 패키지 생태계를 분석했습니다.

- 공개 결과: 패키지 50개 · 버전 스냅샷 250행 · 의존성 관계 4,509건
- **내 역할:** 데이터 수집, 분석 방법 제안, 팀 코드 통합, 시각화
- 공개 CSV 기반 결과 분석 Notebook은 제공하지만 원본 수집·정제 파이프라인은 공개하지 않습니다. 발표는 엄용현 팀원이 담당했습니다.

[Repository](https://github.com/jun5007/genai-package-dependency-network)

## Other Work

- **뉴스·검색량과 주식시장 반응 분석** — 팀 데이터 수집·정리에 참여하고 최종 데이터 통합과 시각화를 담당했습니다. 원본 데이터는 공개하지 않으며 공개 Notebook의 재현 범위는 제한적입니다. [Repository](https://github.com/jun5007/issue-stock-eda)
- **AI Music Scout** — 자연어 취향과 음악 메타데이터 검색을 연결한 개인 프로토타입입니다. 5,000곡 의미 검색 파일럿과 합성 60곡 데모까지 진행했으며, 사람 평가 기반 추천 품질은 검증하지 않았습니다. [Repository](https://github.com/jun5007/ai-music-scout)

## Experience

### GIGIL Metama — AI & Innovation Intern

**2026.06.25–2026.07.17 | 필리핀**

- AI·Innovation 업무와 관련해 적용 가능한 AI/ML 접근법, 데이터 요구사항과 활용 가능성, UX 방향, 구현 기술 옵션을 조사·검토했습니다.
- 검토 내용을 발표자료로 정리하고 팀장 피드백을 반영했으며, 회사 경영진과 팀장진 앞에서 영어로 발표했습니다.
- 해외 팀원과 협업하며 업무 흐름 파악, 피드백 반영, 기술 내용을 이해관계자에게 명확히 전달하는 경험을 쌓았습니다.

업무의 구체적인 주제, 고객사, 내부 데이터·문서 및 세부 결과는 공개하지 않습니다.

## Research & Competition

- **KSCI 2025 하계학술대회 논문 공동저자** — 환율 민감도 기반 클러스터링과 동조지수를 이용한 산업별 월간 수익률 예측. 논문 원고 작성과 발표: 이민성. [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)
- **DACON ETRI 휴먼이해 인공지능 챌린지** — 개인 참가, Public 1위 / Final Private 118위.
- **항만 문제해결을 위한 AI 기술 공모전** — 개인 참가, 선박 기록과 카탈로그를 연결하는 개체 매칭 과제 수행.

## Skills

| 분야 | 도구 및 경험 |
|---|---|
| Programming | Python · R · SQL |
| Data | pandas · NumPy · tidyverse · Excel |
| Machine Learning | scikit-learn · LightGBM · Random Forest · K-Means |
| NLP & Generative AI | Sentence Transformers · BERTopic · LLM · RAG · QLoRA |
| Visualization | Matplotlib · Seaborn |
| Workflow | Jupyter Notebook · Git · GitHub |

## Education & Credentials

- **순천향대학교 AI빅데이터학과**
- **Google Analytics Certification (2026)** — 발급 2026.06.12 · 만료 2027.06.12
- **TOPCIT** — 제23회 200점 · 제24회 190점 · 제25회 308점

## Portfolio

- [Portfolio Website](https://jun5007.github.io/)
- [GitHub](https://github.com/jun5007)

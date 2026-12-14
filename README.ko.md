[English](./README.md) | **한국어**

# 이석준

## 소개

순천향대학교 AI빅데이터학과 학생입니다. **데이터 분석·응용 AI 개발 신입**을 목표로 데이터 수집·검증부터 모델 실험, 결과 해석, 실행 가능한 서비스 구현까지 다룹니다. 공개 자료에는 실제 확인된 결과와 재검증이 필요한 결과를 구분합니다.

**관심 분야:** 데이터 분석 · 머신러닝 · 시계열 분석 · 금융 데이터 분석 · 데이터 전처리 · 재현 가능한 연구

## 주요 프로젝트

| 프로젝트 | 문제 | 내 역할 / 프로젝트 유형 | 상태 / 결과 | 저장소 |
|---|---|---|---|---|
| 생성형 AI 패키지 의존성 분석 | 중심 패키지, 의존성 커뮤니티, 구조적으로 유사한 대체 후보 파악 | 데이터 수집·분석 방법 제안·팀 코드 통합·시각화 담당. 발표는 엄용현 팀원 담당 | `PORTFOLIO_REFACTORED_VERSION` 공개 결과 분석 Notebook은 공개 CSV 6개로 깨끗한 전체 실행을 완료했으며, 원본 수집·정제 파이프라인은 공개하지 않았습니다. | [한국어 문서](https://github.com/jun5007/genai-package-dependency-network/blob/main/README.ko.md) · [Notebook](https://github.com/jun5007/genai-package-dependency-network/blob/main/notebooks/01_public_results_analysis.ipynb) |
| 환율 및 산업 수익률 Walk-Forward 분석 | 환율 민감도, 동조 피처, 다음 달 산업 수익률 분석 | 담당 종목 데이터를 공통 형식으로 수집·전처리했으며, Minsung Lee와 Walk-Forward Validation을 공동 개발했습니다. **Co-author이며, 논문 원고는 Minsung Lee가 작성했습니다.** | 일부 R 구현을 공개했으며, 원본 데이터가 없어 성능 재검증이 필요합니다. | [한국어 문서](https://github.com/jun5007/exchange-rate-synchronization/blob/main/README.ko.md) |
| 뉴스·검색 트렌드와 주식시장 반응 | 시장 관심도 proxy와 다음 거래일 가격·거래량 반응 탐색 | 팀원들과 네이버 검색량 수집 및 BIGKinds 뉴스 정리에 참여했고, 최종 데이터 통합 정리와 시각화를 담당했습니다. | 정리된 `PORTFOLIO_REFACTORED_VERSION` Notebook을 공개했으며 원본·파생 데이터는 제외했습니다. 정적 검사는 통과했지만 깨끗한 전체 실행은 검증하지 못해 과거 결과는 미검증 상태입니다. | [한국어 문서](https://github.com/jun5007/issue-stock-eda/blob/main/README.ko.md) · [Notebook](https://github.com/jun5007/issue-stock-eda/blob/main/notebooks/01_team_integrated_analysis.ipynb) |
| DACON ETRI 휴먼이해 챌린지 | 휴먼이해 AI 대회 제출 모델 평가 | **개인 참가** | **리더보드 단계 종료.** Public Leaderboard: **1위 / 0.50143** · Final Private Leaderboard: **118위 / 0.59183**. 공개 모듈형 파이프라인은 `PORTFOLIO_REFACTORED_VERSION`입니다. `test684` 계열은 확인된 Public 최고 후보이며, 남아 있는 과거 후보 중 실제 최종 제출 선택은 현재 기록만으로 확정되지 않았습니다. | [한국어 문서](https://github.com/jun5007/dacon-etri-human-understanding-2026/blob/main/README.ko.md) · [일정](https://www.dacon.io/competitions/official/236690/overview/schedule) · [리더보드](https://www.dacon.io/competitions/official/236690/leaderboard) |

## 추가 개인 프로젝트

- [삼성전자·SK하이닉스 YouTube 담론 토픽 분석](https://github.com/jun5007/semiconductor-youtube-topic-analysis) — 직접 수집한 한국어 댓글 4,826개로 26개 토픽을 구성한 수업 프로젝트. 원문 데이터는 공개하지 않으며, 시각화와 분석 범위를 저장소에 설명했습니다.
- [TOUCHLINE 26](https://github.com/jun5007/touchline-26) — 공식 경기 사실과 자체 전술 적합도 추정을 구분한 인터랙티브 축구 의사결정 도구. 검증·배포 상태는 저장소 문서를 기준으로 확인할 수 있습니다.

## 미완료 실험과 회고

### 근거 검증형 음악 추천 실험 (AI Music Scout)

자연어 취향, 음악 메타데이터 검색, Python 검증 규칙, FastAPI 화면을 연결한 개인 프로토타입입니다. 카탈로그 구축·5,000곡 의미 검색 파일럿·합성 60곡 데모까지 진행했지만 **사람이 평가한 추천 품질과 전체 규모 성능을 검증하지 못했습니다.** 구현 범위와 중단 지점, 배운 점을 기록한 실험입니다.

[실험 저장소](https://github.com/jun5007/ai-music-scout) · [프로젝트 상태](https://github.com/jun5007/ai-music-scout/blob/main/docs/PROJECT_STATUS.md) · [회고](https://github.com/jun5007/ai-music-scout/blob/main/docs/PROJECT_RETROSPECTIVE.md)

## 인턴십

### GIGIL Metama — 필리핀 인턴십

**2026.06.25–2026.07.17 | 팀 프로젝트**

- 보류 중이던 AI 서비스 아이디어를 발표 가능한 제안으로 구체화하며, 데모용 모델과 발표용 프로토타입을 직접 구현했습니다.
- 동료 인턴의 UI/UX 의견을 반영하고 기획안·PPT를 함께 준비했습니다. 팀장 피드백을 받아 실제 사용 상황에서 필요한 세부 구분을 검토했습니다.
- 회사 경영진과 팀장진 앞에서 영어로 발표했습니다. 긴장과 청중의 언어를 충분히 확인하지 못한 경험을 통해 발표 전 언어·배경 확인의 중요성을 배웠습니다.
- 발표용 프로토타입이며 현장 성능, 출시, 사업 성과는 주장하지 않습니다. 고객사와 프로젝트 주제, 내부 자료는 공개하지 않습니다.

## 대회 경험

아래 5개 기록은 **2026-08-25**에 DACON 공식 리더보드와 진출 공지에서 다시 확인했습니다. Public 단계와 Final Private 결과는 구분해 표시합니다.

| 대회 | 상태 | 참가 유형 | 확인된 결과 | 공식 기록 |
|---|---|---|---|---|
| DACON ETRI 휴먼이해 챌린지 | **리더보드 단계 종료** | **개인** | Public: **1위 / 0.50143** · Final Private: **118위 / 0.59183** | [일정](https://www.dacon.io/competitions/official/236690/overview/schedule) · [리더보드](https://www.dacon.io/competitions/official/236690/leaderboard) |
| 2026 성균관대학교 멀티모달 AI Bias 챌린지 | **종료** | **개인** | Public: **2위 · 1** · Final Private: **33위 / 263 · 0.85952** | [일정](https://www.dacon.io/competitions/official/236722/overview/schedule) · [리더보드](https://www.dacon.io/competitions/official/236722/leaderboard) |
| 2026 Samsung Collegiate Programming Challenge: AI 챌린지 | **1차 종료, 2차 미진출** | **개인** | 1차 Public: **215위 / 640 · 0.8686**. Hidden 순위는 공개되지 않았습니다. | [일정](https://www.dacon.io/competitions/official/236730/overview/schedule) · [리더보드](https://www.dacon.io/competitions/official/236730/leaderboard) · [2차 진출 공지](https://dacon.io/competitions/official/236730/talkboard/417055) |
| 제3회 풍력발전량 예측 AI 경진대회 - BARAM 2026 | **종료** | **개인** | Public: **76위 · 0.65569** · Final Private: **43위 / 985 · 0.65307** | [일정](https://www.dacon.io/competitions/official/236727/overview/schedule) · [리더보드](https://www.dacon.io/competitions/official/236727/leaderboard) |
| 2025 신문과 방송 독자 데이터 분석 아이디어 경진대회 | **종료** | **개인** | 최종: **13위 / 46 · 1.7점 · 투표 7개** | [일정](https://www.dacon.io/competitions/official/236606/overview/schedule) · [리더보드](https://www.dacon.io/competitions/official/236606/leaderboard) |

### ETRI에서 배운 점

Public 순위와 모델의 실제 일반화 성능은 다를 수 있다는 점을 배웠습니다. 모델 개발 전에 검증 방식과 최종 제출 기준을 정하고, 다음 대회에서는 사전에 정한 로컬 검증 기준과 실험 기록을 바탕으로 모델을 선택하겠습니다.

## 논문

- 이민성, 홍찬기, 추민주, 이석준, 우지영, “환율 민감도 기반 클러스터링과 동조지수를 이용한 산업별 월간 수익률 예측,” *한국컴퓨터정보학회 2025 하계학술대회 논문집*, 제33권 제2호, pp. 959–961, 2025.07.
  - 역할: **Co-author**
  - 관련 프로젝트: [환율 및 산업 수익률 분석 한국어 문서](https://github.com/jun5007/exchange-rate-synchronization/blob/main/README.ko.md)
  - 공식 논문 정보: [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

## 기술

| 분야 | 도구 |
|---|---|
| 프로그래밍 및 쿼리 | Python, R, SQL |
| 데이터 처리 | pandas, NumPy, tidyverse |
| 머신러닝 | scikit-learn, randomForest |
| 시각화 | Matplotlib, Seaborn |
| 분석 플랫폼 | Google Analytics |
| 분석 워크플로 | Jupyter Notebook, Excel |
| 버전 관리 | Git, GitHub |

## 자격

- **Google Analytics Certification (2026)** — Google Skillshop
  - 발급일: **2026-06-12**
  - 만료일: **2027-06-12**

## 포트폴리오 사이트

- [jun5007.github.io/ko](https://jun5007.github.io/ko/)

## 연락처

- [GitHub](https://github.com/jun5007)

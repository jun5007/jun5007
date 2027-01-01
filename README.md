[English](./README_EN.md) | **한국어**

# 이석준 · Seokjun Lee

**Applied AI · LLM/RAG · Machine Learning · Data Science**

순천향대학교 AI빅데이터학과 재학생으로 2027학년도 4학년 진학 예정입니다. 데이터 분석과 응용 AI를 공부하고 있습니다. 데이터를 수집·분석하고, 모델을 실험·검증하며, 결과를 실제로 사용해 볼 수 있는 프로토타입으로 연결하는 데 관심이 있습니다.

[**포트폴리오 웹사이트**](https://jun5007.github.io/ko/) · [English portfolio](https://jun5007.github.io/) · [DACON 공식 프로필](https://dacon.io/myprofile/538894/competition) · [학술논문 정보](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)

**지원용 자료:** [CV PDF](https://jun5007.github.io/downloads/seokjun-lee-cv-ko.pdf) · [Portfolio PDF](https://jun5007.github.io/downloads/seokjun-lee-portfolio-ko.pdf) · [프로젝트 시연·결과](https://jun5007.github.io/ko/#evidence)

**연구 관심 분야:** 머신러닝·딥러닝, LLM/RAG, 데이터 분석, 의료 AI, 시계열 예측 (탐색 중). 대학원·연구 인턴십과 AI 관련 실무를 함께 준비하고 있습니다.

## 대표 프로젝트

| 프로젝트 | 기술·분야 | 주요 결과와 검증 범위 |
|---|---|---|
| [AI CASE FILE](https://github.com/jun5007/AI-CASE-FILE) · 개인 | Qwen3, QLoRA, LLM/VLM, Adaptive RAG, FastAPI | 관련 질문 16개에서 Recall@3 62.5% → 84.375% (Sparse → Adaptive). 독립 Windows CPU 기능 테스트 433개 통과, 1개 제외. CPU 데모는 규칙 기반이며 전체 GPU 재실행은 미검증. 내 역할: 시스템 설계, 실험 평가·개선 및 문서화. |
| [산업별 월간 수익률 예측](https://github.com/jun5007/exchange-rate-synchronization) · 팀 | K-Means, Random Forest, Walk-Forward Validation | KSCI 2025 하계학술대회 논문 공동저자. 초기 시계열 예측 프로토타입 구현 및 최종 예측 파트 공동 구현. 공개 R 코드를 보관 자료로 실행한 결과, 동조 변수를 더해도 예측이 나아진다는 근거는 확인되지 않음. |
| [DACON BARAM 풍력발전량 예측](https://github.com/jun5007/dacon-2026-baram-wind-forecast) · 개인 | LightGBM, 시계열 검증, 물리 기반 피처 | Final Private 43위/985(상위 4.4%), Public 76위(0.65569). 대회 후 재구성한 Notebook의 2024년 검증 점수는 0.630으로 풍속만 쓴 기준선 0.518보다 높음. 물리 보정의 추가 효과는 확인되지 않음. |
| [지역별 천식 의약품 사용량 예측](https://github.com/jun5007/asthma-medication-forecast) → [Medical Insight AI](https://github.com/jun5007/medical-insight-ai) · 개인 | 시계열 예측, 공공데이터, LLM 도구 호출, Streamlit | **예측:** 17개 시도 × 96개월 데이터로 다음 달 사용량 예측. 2025년 평가 RMSE 0.2681로 직전 달 값 대비 23.4% 감소. 계절 기준모형보다도 낮지만 그 차이는 불확실함. 90% 예측구간의 실제 적중률은 75.0%. **서비스:** 예측 결과를 질문으로 조회하는 LLM 데모. LLM은 허용된 분석 도구 5개만 호출하고, 핵심 수치가 도구 결과와 다르면 답변을 차단. 공개본은 가상 데이터를 사용하며 모의 응답의 핵심 수치 언급 0/62를 확인했으며 실제 LLM 답변 정확도는 미측정. |
| [SpendWise AI](https://github.com/jun5007/spendwise-ai) · 5인 팀 | Python, pandas, Streamlit, Playwright | 은행 거래 파일로 소비를 분석하고 지출 선택을 비교하는 앱. 내 역할: 앱의 공통 기반 구현, 5인 팀의 개별 기능 통합, 오류 수정, 테스트. Windows 기록 189개 통과·4개 제외; Linux CI 예시 187개 통과·6개 제외, 별도 Chromium 통합 검사 4개 통과. 가상 거래로만 검증했으며 실제 OpenAI 호출은 미검증. |

### 코드·실험·결과 바로 보기

- **LLM 시스템:** [실행 가이드 및 CPU 데모](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/GETTING_STARTED.md) · [아키텍처](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/docs/ARCHITECTURE.md) · [AI 활용 및 개인 기여](https://github.com/jun5007/AI-CASE-FILE/blob/main/LLMfinal/docs/AI_USAGE_AND_CONTRIBUTIONS.md)
- **금융 데이터 연구:** [개인 기여 기록](https://github.com/jun5007/exchange-rate-synchronization/blob/main/docs/CONTRIBUTIONS.md) · [재현 범위](https://github.com/jun5007/exchange-rate-synchronization/blob/main/docs/REPRODUCIBILITY.md)
- **경진대회:** [공식 리더보드](https://www.dacon.io/competitions/official/236690/leaderboard) · [실험 회고](https://github.com/jun5007/dacon-etri-human-understanding-2026/blob/main/reports/retrospective.md)
- **NLP 결과 시각화:** [토픽 크기 분포](https://github.com/jun5007/semiconductor-youtube-topic-analysis/blob/main/assets/topic-size-distribution.png) · [기업·시기별 토픽 비율](https://github.com/jun5007/semiconductor-youtube-topic-analysis/blob/main/assets/company-phase-topic-heatmap.png)
- **공개 데이터 분석:** [패키지 의존성 Notebook](https://github.com/jun5007/genai-package-dependency-network/blob/main/notebooks/01_public_results_analysis.ipynb)

## 기타 프로젝트

| 프로젝트 | 내용 |
|---|---|
| [반도체 YouTube 담론 분석](https://github.com/jun5007/semiconductor-youtube-topic-analysis) · 개인 | BERTopic으로 한국어 댓글 4,826개를 분석. 8개 설정을 비교해 26개 토픽을 도출. 원문 데이터 미공개로 완전 재현은 제한적. |
| [TOUCHLINE 26](https://github.com/jun5007/touchline-26-tactics) · 개인 | 2026 월드컵 A조 실제 6경기의 교체와 전술을 골라 실제 감독의 선택과 비교하는 Next.js 웹 앱. 미션 13개, 단위 테스트 132개 통과. 적합도는 직접 정한 규칙값이며 승률이 아님. 비공식 프로젝트이고 공개 배포 주소는 없음. |
| [생성형 AI 패키지 의존성 분석](https://github.com/jun5007/genai-package-dependency-network) · 팀 | 50개 패키지, 250개 버전 스냅샷, 4,509개 관계. 공개된 관계 자료로 PageRank를 다시 계산해 5개 시점 모두 일치 확인; 수집·분석 설계·코드 통합·시각화 담당. |
| [AI Music Scout](https://github.com/jun5007/ai-music-scout) · 개인 | 자연어 취향, Qwen3-4B, multilingual-E5 검색, Python 근거 검증, FastAPI를 결합한 개인 음악 정보 검색·추천 프로젝트. 과거 원본 실험에서 414,737곡 메타데이터 카탈로그 구축, 5,000곡 의미 검색 파일럿, GPU 3개 시나리오·18곡 추천 실행, 회귀 테스트 161개 통과 기록. 공개본 합성 60곡·6개 질의의 규칙 재정렬 nDCG@5 0.167→0.553. 실제 사용자 추천 품질·실제 모델 평가·전체 규모 성능은 미검증. [실험 기록](https://github.com/jun5007/ai-music-scout/blob/main/docs/EXPERIMENT_RESULTS.md) |
| [졸업요건 챗봇](https://github.com/jun5007/graduation-requirements-chatbot) · 개인 | 학번과 이수내역으로 남은 졸업요건을 계산하고 관련 문서를 찾는 규칙 기반 도구. LLM은 사용하지 않음. 새로 만든 질문 22개에서 맞는 문서를 1순위로 찾은 비율 77.3%(단순 검색 27.3%). 별도 공식 자료 요약 6개·AI 작성 질의 12개에서 Top-1 12/12(단어 TF-IDF 5/12). 실제 학생 질문·학번별 졸업 판정은 미검증. |
| [약봉투 통합 안전 점검](https://github.com/jun5007/yakbongtu-check) · 개인 | 공공 DUR 데이터 기반 약 목록 정리·상담 준비용 개인 학습 프로젝트. 표준코드 스냅샷 46,850품목의 이름을 검색하며, 규칙 유무를 확인할 수 있는 비율은 일반 18.1%, 전문 57.8%. 합성 오류 900개에서 이름 검색 Top-3 98.4%; 성분 연결 점검 도구 추가(성분 보강 미실행); 실제 약봉투·사용자 및 임상 성능 미검증. 주제·사용성 검토·개선 방향은 본인, 구현·실험은 Claude 지원. |
| [뉴스·검색량과 주식시장 반응 분석](https://github.com/jun5007/issue-stock-eda) · 팀 | 데이터 수집·정리, 최종 데이터 통합과 시각화. 비공개 원자료로 과거 수치를 재현. 뉴스·검색량을 합친 이슈강도와 다음 거래일 로그 거래량의 상관 0.70은 종목 차이와 당일 거래량을 고려하면 0.07로 줄어듦. |

## 경험과 연구 활동

### GIGIL Metama · AI & Innovation Intern

**2026.06.25–2026.07.17 | 필리핀**

- GPT와 Codex를 활용하여 머신러닝 모델과 Flask 웹 데모 프로토타입을 개발하고, 실제 실행·직원 대상 시연을 수행했습니다.
- Metama 팀 및 회사 경영진·팀장진 앞에서 영어 발표를 2회 진행하고, 피드백을 반영해 최종 발표를 개선했습니다.
- 원본 소스코드는 현재 미확보이며, 고객·내부 데이터·자료 및 이후 상용 출시 여부는 공개 또는 확인하지 않습니다.

### 연구·경진대회

- **KSCI 2025 하계학술대회 공동저자:** 환율 민감도 기반 클러스터링과 동조지수를 이용한 산업별 월간 수익률 예측. 이민성이 원고 작성과 발표를 담당했습니다. [논문 정보](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12337990)
- **[DACON ETRI 휴먼이해 인공지능 챌린지](https://github.com/jun5007/dacon-etri-human-understanding-2026)**: 개인 참가 및 검증 회고. 12종 센서 로그로 특성을 만들고 7개 타깃별 LightGBM 모델을 실험했습니다. 기록된 과거 결과는 Public 1위(0.50143), Final Private 118위/409(0.59183), 제출 195회입니다(2026-12-25 공식 계정 확인 기록). Public 점수에 의존한 후보 선택과 정답 추정 시도가 기록되어 있으므로 순위는 모델 일반화 성능·수상·규정 적합성의 근거로 제시하지 않습니다. 공개 코드는 대회 후 재구성본이며 두 점수를 재현하지 않았습니다. [실험 기록 및 한계](https://github.com/jun5007/dacon-etri-human-understanding-2026#limitations) · [대회 규정](https://dacon.io/competitions/official/236690/overview/rules).
- **[항만 문제해결을 위한 AI 기술 공모전](https://github.com/jun5007/dacon-2026-port-ai-matching)**: 공식 322위/468, Public 최고 0.88095. 최종 제출 정책 코드 공개, 전체 학습 코드는 미포함.
- **[딥보이스 범죄 대응 AI 탐지](https://github.com/jun5007/dacon-2026-deepvoice-detection)**: 공식 372위/480, Public 최고 총점 0.69123. 소스코드 미확보.
- **[성균관대학교 멀티모달 AI Bias 챌린지](https://github.com/jun5007/dacon-2026-multimodal-ai-bias)**: 참가 기록 및 데이터 누수 회고. 평가 문항과 겹치는 공개 자료의 정답 활용 및 문항별 수정이 기록되어 있어 순위를 성과로 제시하지 않습니다. [점수 출처와 한계](https://github.com/jun5007/dacon-2026-multimodal-ai-bias#public-10의-출처와-한계--where-the-public-10-came-from) · [대회 규정](https://dacon.io/competitions/official/236722/overview/rules).
- **[Samsung Collegiate Programming Challenge: AI 챌린지](https://github.com/jun5007/dacon-2026-samsung-scpc-ai)**: 1차 Public 215위/640 (0.8686), 2차 미진출. Hidden 순위 비공개.
- **[BARAM 2026 풍력발전량 예측](https://github.com/jun5007/dacon-2026-baram-wind-forecast)**: Public 76위 (0.65569), Final Private 43위/985 (0.65307).
- **[신문과 방송 독자 데이터 분석 아이디어 경진대회](https://github.com/jun5007/dacon-2025-news-reader-analysis)**: 최종 13위/46 (1.7점, 투표 7개).

[DACON 공식 프로필 (리하르)](https://dacon.io/myprofile/538894/competition) 기준, 2026년 12월 25일 기준 공식 성적 등록 7개 대회. 전체 플랫폼 순위는 대표 성과로 사용하지 않습니다. BARAM 최종 상위 약 4.4% 및 업적 인증서, ETRI 참가 인증서를 확인했습니다. 성균관대·삼성·BARAM·독자 분석 소스는 개별 공개 저장소로 정리했고, 항만은 최종 제출 정책 코드를 공개했으며, 딥보이스는 공개 문서 전용 저장소입니다. 성적과 코드 공개·재현 상태는 별개입니다.

## 기술 및 활용 경험

| 분야 | 도구 |
|---|---|
| Programming & Data | Python · R · SQL · pandas · NumPy · tidyverse · Excel |
| Machine Learning | scikit-learn · LightGBM · Random Forest · K-Means |
| NLP & Generative AI | Sentence Transformers · BERTopic · RAG · QLoRA |
| Visualization & Workflow | Matplotlib · Seaborn · Jupyter Notebook · Git · GitHub · FastAPI |

## 학력 및 자격

- 순천향대학교 AI빅데이터학과
- Google Analytics Certification — 2026.06.12 발급, 2027.06.12 만료
- TOPCIT — 제23회 200점 · 제24회 190점 · 제25회 308점

팀 프로젝트는 개인 기여와 팀 성과를 구분합니다. AI 도구가 지원한 구현·테스트·문서 작성 범위 및 실제 데이터 재현의 한계는 각 저장소에서 확인할 수 있습니다.

## GitHub 활동과 연락

[공개 저장소 및 활동](https://github.com/jun5007?tab=repositories) · [포트폴리오](https://jun5007.github.io/ko/) · [DACON 공식 활동](https://dacon.io/myprofile/538894/competition). 별도 이메일 주소는 공개하지 않습니다.


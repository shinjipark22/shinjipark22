# 생성형 AI 사용자 유형화

생성형 AI 사용자 100명의 인터뷰를 분석해 사용자 유형 네 개를 도출하고, 유형에 맞춘 답변의 효과를 별도 참가자 100명을 대상으로 평가한 연구이다.

| 항목 | 내용 |
|---|---|
| 기간 | 2026.03 ~ 2026.10 |
| 소속 | 세종대학교 HCC Lab 팀 연구, NAVER-AI 가치 포럼 |
| 맡은 일 | 인터뷰 챗봇 설계와 시험, 잠재프로파일분석(LPA), 유형별 답변 작성, 설문 사이트 개발, 실험 결과 분석 |
| 팀 공동 | 질적 코딩 |
| 사용 기술 | Python, Streamlit, Gemini, NumPy, pandas |
| 논문 | Developing a Generative AI User Typology Through LLM-Assisted Qualitative Coding and Latent Profile Analysis (공저, 투고) |

코드와 데이터는 참가자 정보 보호를 위해 공개하지 않는다.

## 1. 연구 배경

생성형 AI의 사용 동기는 생산성, 호기심, 학습, 재미, 사회적 상호작용 등으로 다양하다(Skjuve et al., 2024). 사용 의도에 따라 AI의 성능에 대한 평가와 만족도도 달라질 수 있다(Wang et al., 2024). 사용자에게 적합한 답변을 설계하려면 사용자 간 차이를 이해할 필요가 있다.

기존 유형화 연구는 신뢰, 유용성, 만족도 등 미리 선정한 지표로 사용자를 구분하였다(Saihi & Ahmed, 2026). 이 방식에서는 지표에 포함되지 않은 인식과 행동의 차이가 유형에 반영되기 어렵다. 본 연구는 사용자가 진술한 경험에서 속성을 도출하고, 이를 기준으로 유형을 구성하였다.

## 2. 연구 방법

```mermaid
flowchart LR
    A[챗봇 인터뷰<br/>100명] --> B[질적 코딩<br/>속성 32개]
    B --> C[분석 축 선정<br/>6개]
    C --> D[LPA<br/>유형 4개]
    D --> E[사용자 평가<br/>별도 100명]
```

### 2.1 인터뷰 챗봇

고정된 서술형 설문은 응답이 불충분해도 추가 질문을 할 수 없다. 챗봇은 응답에 따라 추가 질문을 할 수 있다(Xiao et al., 2020). 수집할 정보를 미리 정하고 대화로 채우는 구조(Wei et al., 2024)를 참고하여, 정보 12개를 네 단계로 나누어 질문하는 챗봇을 설계하였다.

| 단계 | 수집 정보 |
|---|---|
| 사용 의도 | 주요 사용 목적과 이유, 자주 하는 질문 |
| AI 리터러시 | 사람과 AI의 판단 구분, 지시 방식, 검증 기준, 책임 |
| 신뢰 | 능력과 유용성, 정직성과 공정성, 책임감 |
| 사회적 실재감 | 이해받는 느낌, 맥락 유지, 사람 같은 말투 |

챗봇은 한 번에 하나의 질문을 제시하고, 응답이 짧으면 예시를 들어 다시 질문한다. 필요한 정보가 수집되면 단계를 종료하며, 다음 단계에는 이전 단계의 요약을 전달하여 중복 질문을 줄인다.

본 인터뷰에 앞서 LLM으로 만든 가상 사용자 10명으로 챗봇을 시험하였다. 시험에서는 "몰라요"와 같은 응답도 의견으로 정리되는 문제가 확인되었다. 본 인터뷰용 챗봇에는 참가자가 말하지 않은 내용을 추측하지 않고 빈칸으로 기록하는 규칙을 적용하였다.

본 인터뷰에는 18세부터 80세까지 100명이 참여하였다. 수집한 응답은 2,291개이며, 전체 정보 1,200개 중 98.7%가 채워졌다. 평균 소요 시간은 29분이었다.

### 2.2 질적 코딩

인터뷰 응답은 오픈코딩과 축코딩 절차(Corbin & Strauss, 1990)에 따라 팀원들과 공동으로 분석하였으며, LLM을 분석 도구로 활용하였다.

- **오픈코딩:** 응답을 의미 단위 3,259개로 나누고, 유사한 개념을 묶어 범주 8개와 속성 32개를 도출하였다. 각 속성에는 낮음, 중간, 높음의 기준을 정의하였다.
- **축코딩:** AI 사용의 조건, 맥락, 행동, 결과를 연결하였다. LLM 세 개가 독립적으로 분석한 결과를 원문과 대조한 뒤 통합하였다.

### 2.3 유형 도출

참가자의 50% 이상에게서 관측되고 참가자 간 분산이 0.10 이상인 속성 6개를 분석 축으로 선정하였다. 축별 점수를 0에서 1 사이로 환산한 뒤, 점수 패턴이 유사한 집단을 찾는 LPA(Spurk et al., 2020)를 적용하였다. 인터뷰에서 언급되지 않은 축은 결측으로 두고 관측된 축만 계산에 사용하였다.

유형 수는 1개부터 6개까지의 모델을 비교하여 결정하였다. BIC는 모델의 적합도와 복잡도를 함께 고려하는 지표이며 낮을수록 좋다. 5개와 6개 모델은 분산이 0에 가깝게 수렴하여 제외하였다. 이러한 모델에서는 우도가 비정상적으로 커질 수 있다(Chen et al., 2008). 나머지 모델 중 BIC가 가장 낮은 4개 모델을 선택하였다.

| 유형 수 | 1개 | 2개 | 3개 | 4개 | 5개 | 6개 |
|---|---|---|---|---|---|---|
| BIC | 400.1 | 371.6 | 335.9 | **276.4** | 제외 | 제외 |

### 2.4 사용자 평가

사용자 특성을 반영한 설계의 효과는 과제와 사용자에 따라 달라질 수 있다(Findlater & Gajos, 2009). 이를 확인하기 위해 인터뷰에 참여하지 않은 100명을 대상으로 맞춤 답변과 비맞춤 답변을 비교하였다.

평가 자료는 이어폰, 의자, 재킷에 대한 쇼핑 상담 대화이다. 제품 정보와 최종 추천은 동일하게 유지하고 답변 방식만 유형별로 다르게 작성하였다.

| 유형 | 답변 방식 |
|---|---|
| 균형적 중도형 | 정보 출처와 후보의 한계를 함께 설명 |
| 관계 몰입형 | 따뜻한 말투로 이전 대화를 연결 |
| 독립적 위임형 | 이전 대화를 언급하지 않고 필요한 정보만 제시 |
| 정밀 도구주의형 | 이전 조건을 누적하여 판단하고 검증을 요청 |

설문 사이트는 Streamlit으로 직접 개발하였다.

![설문 사이트 화면](images/user-typology-survey.png)

- **유형 배정:** 7점 척도 문항 6개의 응답을 LPA 모델에 입력하여 유형을 계산한다.
- **조건 제시:** 소속 확률이 가장 높은 유형의 답변(맞춤)과 가장 낮은 유형의 답변(비맞춤)을 제품별로 제시한다. 참가자는 총 6회 평가한다.
- **순서 통제:** 두 조건의 제시 순서를 반대로 구성한 설문 두 종을 운영한다.
- **응답 품질 관리:** 대화를 끝까지 확인해야 평가 문항이 활성화되며, 회차마다 주의 확인 문항을 포함한다.
- **시간 기록:** 회차별 시작 시각과 종료 시각을 저장한다.

## 3. 연구 결과

### 3.1 사용자 유형

![유형별 여섯 축 평균](images/user-typology-profiles.png)

| 유형 | 인원 | 특징 |
|---|---|---|
| 균형적 중도형 | 9명 | 여섯 축이 대체로 중간 수준이며 편향 인식이 가장 높음 |
| 관계 몰입형 | 28명 | AI를 사람처럼 인식하고 대화 맥락을 이어감 |
| 독립적 위임형 | 8명 | AI를 도구로 인식하고 질문을 개별적으로 요청함 |
| 정밀 도구주의형 | 55명 | AI를 도구로 인식하면서 대화 맥락을 이어감 |

관계 몰입형과 정밀 도구주의형은 모두 대화 맥락의 연속성이 높았으나, AI를 사람처럼 인식하는 정도에서는 차이를 보였다. 대화의 연속성과 AI에 대한 관계적 인식은 구분되는 특성으로 나타났다.

### 3.2 맞춤 답변 평가

전체 참가자에서는 세 항목 모두 맞춤 답변의 평균이 높았으나 통계적으로 유의한 차이는 없었다.

| 전체 (100명) | 맞춤 | 비맞춤 | 차이 | p |
|---|---|---|---|---|
| 만족도 | 5.673 | 5.575 | +0.098 | .329 |
| 적합도 | 5.540 | 5.413 | +0.127 | .363 |
| 유용성 | 5.720 | 5.707 | +0.013 | .895 |

설문 응답 경향은 응답 시간에 따라 달라질 수 있다(Malhotra, 2008). 참가자를 응답 시간에 따라 세 집단으로 나누고 선형혼합모형으로 탐색적 분석을 실시하였다. p값에는 Holm 보정을 적용하였다. 응답 시간이 긴 집단에서 맞춤 답변의 만족도와 적합도가 유의하게 높았으며, 나머지 두 집단에서는 유의한 차이가 없었다.

| 응답 시간이 긴 집단 (33명) | 맞춤 | 비맞춤 | 차이 | 보정 p |
|---|---|---|---|---|
| 만족도 | 5.990 | 5.606 | +0.384 | .005 |
| 적합도 | 5.939 | 5.465 | +0.475 | .006 |
| 유용성 | 5.965 | 5.707 | +0.258 | .174 |

## 4. 결론

본 연구는 사용자 경험에서 도출한 속성을 정량적 유형화, 답변 설계, 사용자 평가로 연결하는 분석 절차를 제안하였다. 유형 간 비교 결과는 답변을 설계할 때 관계적 표현과 대화 맥락의 연결을 별도 요소로 다룰 수 있음을 시사한다. 맞춤 답변의 효과는 일부 집단의 탐색적 분석에서만 확인되어 추가 검증이 필요하다.

### 한계와 후속 연구

- 응답 시간에 대화를 읽은 시간과 문항에 답한 시간이 함께 포함되어 있어, 두 시간을 구분한 측정이 필요하다.
- 균형적 중도형과 독립적 위임형의 인원이 각각 9명과 8명으로 적어, 새로운 표본에서 유형의 재현성을 확인해야 한다.
- 유형 도출에는 인터뷰 코딩 점수를, 사용자 평가에는 자기보고 문항을 사용하여 두 측정 방식의 일치도를 확인해야 한다.
- 평가가 미리 작성한 쇼핑 상담 대화로 한정되어, 실제 대화와 다른 과제에서의 검증이 필요하다.

## 참고문헌

- Chen, J., Tan, X., & Zhang, R. (2008). Inference for normal mixtures in mean and variance. *Statistica Sinica, 18*(2), 443-465.
- Corbin, J. M., & Strauss, A. (1990). Grounded theory research: Procedures, canons, and evaluative criteria. *Qualitative Sociology, 13*(1), 3-21. https://doi.org/10.1007/BF00988593
- Findlater, L., & Gajos, K. Z. (2009). Design space and evaluation challenges of adaptive graphical user interfaces. *AI Magazine, 30*(4), 68-73. https://doi.org/10.1609/aimag.v30i4.2268
- Malhotra, N. (2008). Completion time and response order effects in web surveys. *Public Opinion Quarterly, 72*(5), 914-934. https://doi.org/10.1093/poq/nfn050
- Saihi, A., & Ahmed, V. (2026). Uncovering adoption personas for generative AI in higher education: A clustering-based segmentation approach. *International Journal of Educational Technology in Higher Education, 23*, Article 7. https://doi.org/10.1186/s41239-026-00583-z
- Skjuve, M., Brandtzaeg, P. B., & Følstad, A. (2024). Why do people use ChatGPT? Exploring user motivations for generative conversational AI. *First Monday, 29*(1). https://doi.org/10.5210/fm.v29i1.13541
- Spurk, D., Hirschi, A., Wang, M., Valero, D., & Kauffeld, S. (2020). Latent profile analysis: A review and "how to" guide of its application within vocational behavior research. *Journal of Vocational Behavior, 120*, Article 103445. https://doi.org/10.1016/j.jvb.2020.103445
- Wang, J., Mo, F., Ma, W., Sun, P., Zhang, M., & Nie, J.-Y. (2024). A user-centric multi-intent benchmark for evaluating large language models. *Proceedings of EMNLP 2024*, 3588-3612. https://doi.org/10.18653/v1/2024.emnlp-main.210
- Wei, J., Kim, S., Jung, H., & Kim, Y.-H. (2024). Leveraging large language models to power chatbots for collecting user self-reported data. *Proceedings of the ACM on Human-Computer Interaction, 8*(CSCW1), Article 87. https://doi.org/10.1145/3637364
- Xiao, Z., Zhou, M. X., Liao, Q. V., Mark, G., Chi, C., Chen, W., & Yang, H. (2020). Tell me about yourself: Using an AI-powered chatbot to conduct conversational surveys with open-ended questions. *ACM Transactions on Computer-Human Interaction, 27*(3), Article 15. https://doi.org/10.1145/3381804

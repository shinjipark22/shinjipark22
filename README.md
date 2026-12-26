![header](https://capsule-render.vercel.app/api?type=waving&color=3B5BA5&height=180&section=header&text=Shinji%20Park&fontSize=64&fontColor=ffffff)

## Tech Stack

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" /> <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />

<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" /> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" /> <img src="https://img.shields.io/badge/vLLM-2B2B2B?style=flat-square" /> <img src="https://img.shields.io/badge/Unsloth-2B2B2B?style=flat-square" /> <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white" />

## Experience

- 세종대학교 HCC Lab 학부연구생 (2026.03 ~ 2026.10)
- 네이버 부스트캠프 AI Tech 8기 NLP 수료 (2025.09 ~ 2026.02)
- 인공지능&빅데이터 연합동아리 BITAmin 15기 수료 (2025.01 ~ 2026.02)
- 세종대학교 데이터사이언스학과 (2022.02 ~ )

## Main Projects

| 프로젝트 | 기간 | 설명 | 사용 기술 | 링크 |
|---|---|---|---|---|
| **멀티 에이전트 건설적 논쟁 시스템** | 2026.03 ~ 2026.07 | AI 에이전트들과 직접 논쟁하는 웹 서비스의 AI 파트를 만들고 47명 실험을 설계해 분석했다. 건설적 논쟁의 상호작용 품질이 일반 토론보다 높았다(p = .036). | LangGraph, vLLM, Qwen2.5-32B, FastAPI, Streamlit | [GitHub](https://github.com/shinjipark22/SJU-Capstone-Multi-Agent-Debater-AI) |
| **생성형 AI 사용자 유형화** | 2026.03 ~ 2026.10 | HCC Lab, NAVER-AI 가치 포럼 공동 연구. 인터뷰 챗봇을 설계해 100명의 사용 경험을 모으고 잠재프로파일분석으로 유형 네 개를 도출했다. 설문 사이트를 직접 개발해 유형별 맞춤 답변을 새로운 100명에게 평가받았다. | Streamlit, Gemini, NumPy, LPA | [연구 설명](docs/user-typology.md) |
| **Mind Gym** | 2026.01 ~ 2026.02 | 네이버클라우드 기업 프로젝트. 말하기 어려운 상황을 AI와 연습하는 서비스의 코치 모델을 맡았다. 학습 데이터를 직접 만들어 개입 판단 정확도를 82.6%에서 90.1%로 높였다. | Qwen2.5-14B, LoRA, Unsloth | [GitHub](https://github.com/shinjipark22/pro-nlp-finalproject-nlp-07), [모델](https://huggingface.co/shinjipark/Qwen2.5_14B_coach_v10) |
| **MarketSignal** | 2026.09 | 비씨카드 소비데이터 공모전 출품작. 유튜브와 네이버 검색 데이터로 유행 아이템의 6개월 뒤 수요를 예측하는 트렌드 분석을 맡았다. AUC 0.912, 유행 아이템만 보면 0.756. | TimesFM, Kiwi, YouTube Data API | 비공개 |

## Other Projects

| 프로젝트 | 기간 | 설명 | 사용 기술 | 링크 |
|---|---|---|---|---|
| 수능형 문제 풀이 모델 | 2025.12 ~ 2026.01 | DeepSeek Distill Qwen2.5 32B를 SFT로 학습하고 Wikipedia RAG와 hard voting 앙상블을 실험했다. Public Macro F1 0.8212. | Unsloth, transformers, trl, RAG | [GitHub](https://github.com/shinjipark22/pro-nlp-generationfornlp-nlp-07) |
| ODQA | 2025.12 | Kiwi BM25와 bge-m3를 결합한 하이브리드 리트리버를 구현했다. Recall@20 0.9323. | transformers, sentence-transformers, rank-bm25 | [GitHub](https://github.com/shinjipark22/pro-nlp-mrc-nlp-07) |
| 다관점 뉴스 추천 | 2026.02 | BITAmin 프로젝트. 정치와 사회적 편향을 고려한 그래프 기반 뉴스 추천 시스템. 뉴스 수집 Airflow 파이프라인과 언론사 편향도 라벨링을 맡았다. | Airflow, pandas, BeautifulSoup | [GitHub](https://github.com/shinjipark22/politics_article_recommendation) |
| 문장 윤리성 분류 | 2026.01 ~ 2026.02 | BERT 계열 모델을 파인튜닝해 비윤리적 문장을 분류했다. KcBERT 테스트 F1 0.8747. | PyTorch, transformers, datasets | [GitHub](https://github.com/shinjipark22/text_ethics_project) |
| 일기 공감 피드백 API | 2026.02 ~ 2026.03 | 일기 텍스트에 구조화된 공감 피드백을 돌려주는 API와 도서 추천 모듈을 만들었다. | FastAPI, OpenAI API, bge-m3, kiwipiepy | [GitHub](https://github.com/shinjipark22/diary_empathy_project) |
| XAI 수면 데이터 분석 | 2025.03 ~ 2025.05 | BITAmin 프로젝트. 수면 지표 6개만 쓰는 RandomForest로 수면 이상을 찾고(검증 F1 0.913) 변수 중요도로 해석했다. | scikit-learn, MiniRocket, SHAP | [GitHub](https://github.com/shinjipark22/bitamintimeseries) |

## Awards & Certificates

- 2026 AI SW 해커톤 장려상 (팀 프로젝트 기여도 채점 에이전트)
- ADsP (데이터분석 준전문가)

## Contact

shinjipark22@naver.com

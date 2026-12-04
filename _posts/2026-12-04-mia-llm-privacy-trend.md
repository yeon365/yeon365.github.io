---
title: "[논문 트렌드 분석] AI 모델 프라이버시와 Membership Inference Attack(MIA) 연구 동향"
date: 2026-12-04 17:41:00 +0900
categories: [논문/컨퍼런스]
tags: [paper-review, mia, membership-inference, llm-privacy, usenix-security, ieee-sp]
---

## 1. 연구 주제 선정 배경

최근 대규모 언어 모델(LLM)을 비롯한 인공지능 기술이 빠르게 발전하면서 다양한 산업과 서비스에서 AI 모델이 활용되고 있습니다. 이러한 모델은 방대한 텍스트, 이미지, 사용자 데이터 등을 학습하여 높은 성능을 달성하지만, 학습 데이터에 개인정보나 저작권이 있는 데이터가 포함될 수 있다는 프라이버시·보안 이슈가 함께 제기됩니다.

AI 모델은 학습 데이터를 단순 저장하는 데 그치지 않고, 학습 과정에서 데이터의 특징과 패턴을 파라미터와 내부 표현에 반영합니다. 이 때문에 모델에 직접 접근하지 못하는 외부 사용자라도 모델의 출력이나 응답 양상을 분석하여 학습 데이터에 관한 정보를 유추할 수 있습니다. 이를 대표하는 공격 기법이 **멤버십 추론 공격(Membership Inference Attack, MIA)**으로, 특정 데이터 레코드가 모델의 학습 데이터셋에 포함되었는지 추정하는 공격입니다.

본 글에서는 전통적인 머신러닝 모델에서 시작된 MIA 연구가 대규모 언어 모델로 확장되고, 출력 확률 접근이 제한된 환경과 문장 내부 구간·토크나이저 같은 세밀한 구성 요소로까지 넓어지는 흐름을 다섯 편의 논문을 중심으로 살펴봅니다.

---

## 2. 선행 연구 분석

### 2-1. Membership Inference Attacks Against Machine Learning Models (2017)
* **저자 및 학회:** Reza Shokri et al. · IEEE Symposium on Security and Privacy (S&P) 2017
* **참고 링크:** [IEEE S&P 2017](https://ieeexplore.ieee.org/document/7958568)

#### 연구 배경 및 문제점
초기 머신러닝 보안 연구는 예측 정확도나 적대적 예제(Adversarial Example) 등에 초점이 맞춰져 있었고, 모델의 예측 결과를 통해 학습 데이터 포함 여부를 역추적할 수 있다는 프라이버시 위험은 상대적으로 덜 주목받았습니다. 공격자가 블랙박스 API의 출력 분포만 관찰해도 특정 샘플의 학습 여부를 추론할 수 있는지가 핵심 문제였습니다.

#### 핵심 아이디어 및 방법론
* **Shadow Model(그림자 모델) 학습:** 공격 대상 모델의 동작과 유사하게 모방한 여러 개의 Shadow Model을 학습합니다.
* **공격 모델(Attack Model) 학습:** 각 Shadow Model에 학습 데이터(in)와 비학습 데이터(out)를 입력해 얻은 예측 결과 차이를 수집하고, 이를 바탕으로 '학습됨 vs 학습되지 않음'을 판별하는 이진 분류기 형태의 공격 모델을 학습합니다.
* **추론 적용:** 타깃 모델의 예측 결과를 공격 모델에 넣어 대상 데이터의 멤버십을 추정합니다.

#### 의의와 한계
모델 내부 가중치에 접근하지 않고도 외부 예측 결과만으로 학습 데이터 노출 위험이 존재함을 실증했다는 큰 의의가 있습니다. 반면 Shadow Model을 다수 학습하기 위한 데이터와 연산 비용이 크고, 타깃 모델의 구조나 학습 데이터 분포 가정에 따라 성능 편차가 생길 수 있습니다.

---

### 2-2. Membership Inference Attacks from First Principles (2022)
* **저자 및 학회:** Nicholas Carlini et al. · IEEE Symposium on Security and Privacy (S&P) 2022
* **참고 링크:** [IEEE S&P 2022](https://ieeexplore.ieee.org/document/9833649)

#### 연구 배경 및 문제점
기존 MIA 연구들은 주로 평균적인 정확도(Accuracy) 위주로 성능을 비교했지만, 실제 프라이버시 침해 관점에서는 **오탐(False Positive, 학습되지 않은 데이터를 학습되었다고 잘못 판별하는 경우)**을 극도로 낮춘 조건에서 얼마나 많은 실제 멤버를 찾아내는지가 중요합니다. 무작정 많이 찍어 맞추는 수준으로는 실제 개인정보 노출 판별의 신뢰도가 떨어집니다.

#### 핵심 아이디어 및 방법론
* **LiRA(Likelihood Ratio Attack) 제안:** 여러 Shadow Model을 활용해 데이터가 학습에 포함되었을 때와 포함되지 않았을 때의 모델 출력 분포(예: 로짓/신뢰도 변환 값)를 각각 모델링합니다.
* **우도비(Likelihood Ratio) 기반 판별:** 관측된 타깃 모델의 출력이 '포함 분포'와 '미포함 분포' 중 어디에 더 부합하는지 우도비를 계산해 멤버십을 판정합니다.
* **저오탐(Low-FPR) 중심 평가:** 평균 정확도뿐 아니라 매우 낮은 FPR 구간에서의 TPR(True Positive Rate)을 핵심 지표로 삼아 정밀한 탐지 성능을 검증했습니다.

#### 의의와 한계
통계적 우도비 관점에서 MIA를 정식화하고 저오탐 영역의 평가 기준을 확립한 대표 연구입니다. 다만 다수의 Shadow Model 기반 분포 추정은 여전히 연산 자원과 분포 가정을 요구하며, 파라미터와 데이터가 방대하고 개별 샘플의 기억 강도가 상대적으로 약한 LLM 환경에서는 기존 신호만으로는 한계가 드러납니다.

---

## 3. 중심 논문 분석

### 3-1. Towards Label-Only Membership Inference Attack against Pre-trained Large Language Models (2025)
* **저자 및 학회:** Yu He et al. · USENIX Security Symposium 2025, pp. 1609–1628
* **참고 링크:** [USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/he-yu)

#### 연구 배경 및 문제 정의
대규모 언어 모델(LLM)은 방대한 코퍼스를 학습하므로 개별 데이터가 모델에 남기는 흔적이 작고, 실제 상용 LLM API 환경에서는 토큰별 확률이나 로짓(Logits) 대신 **생성된 텍스트(Label/Output Text)**만 반환하는 경우가 많습니다. 기존 로짓·확률 기반 공격은 이러한 **Label-only 환경**에서 그대로 쓰기 어렵다는 문제가 있습니다.

이 논문은 *"내부 출력 확률에 직접 접근하지 않고 생성된 텍스트만으로도 사전학습 LLM의 학습 데이터 포함 여부를 추정할 수 있는가?"*라는 문제에서 출발합니다.

#### 핵심 아이디어 및 방법론: PETAL
* **PETAL(Per-Token Semantic Similarity):** 모델이 생성한 토큰과 입력 토큰 사이의 의미적 유사도를 바탕으로 출력 확률을 근사하는 기법입니다.
* **동작 과정:**
  1. 대상 텍스트를 토큰 단위로 분할합니다.
  2. LLM에 입력하여 생성 토큰을 얻습니다.
  3. 입력 토큰과 생성 토큰 간의 의미적 유사도를 산출합니다.
  4. 대리 모델(Surrogate)을 통해 의미적 유사도로부터 토큰 확률을 근사합니다.
  5. 근사된 확률로 문장의 Perplexity(혼란도)를 계산합니다.
  6. 학습 데이터가 모델에 더 익숙하게 반영될 경우 상대적으로 낮은 Perplexity가 나타날 수 있다는 점을 바탕으로 멤버십을 추정합니다.

#### 평가 방법 및 결과
WikiMIA, MIMIR 등의 벤치마크와 다수의 공개 LLM을 대상으로 실험을 수행한 결과, PETAL은 기존 Label-only 공격 기법보다 향상된 탐지 성능을 보였으며 일부 로짓 기반 공격과도 견줄 만한 결과를 나타냈습니다.

#### 의의와 한계
출력 확률·로짓 접근이라는 강한 가정을 완화하여 실제 서비스와 가까운 Label-only 환경에서도 MIA 가능성을 입증했다는 점이 핵심 의의입니다. 한편 확률 근사를 위한 대리 모델 의존성과 근사 오차가 존재하며, 모델 아키텍처·디코딩 설정·데이터 특성에 따라 성능이 달라질 수 있으므로 방어 기법 연구와 병행되어야 합니다.

---

## 4. 후속 및 확장 연구 분석

### 4-1. Window-based Membership Inference Attacks Against Fine-tuned Large Language Models (2026)
* **저자 및 학회:** Yuetian Chen et al. · USENIX Security Symposium 2026
* **참고 링크:** [USENIX Security 2026](https://www.usenix.org/conference/usenixsecurity26)

#### 연구 배경 및 문제점
문장 전체의 평균 손실(Loss)이나 전역 점수만 계산하면, 긴 시퀀스 속에서 특정 구간이나 토큰에만 강하게 남은 미세한 학습 흔적이 평균값에 묻혀 희석될 수 있습니다. 특히 미세조정(Fine-tuned)된 LLM에서는 전체 문장 평균만으로는 멤버와 비멤버의 차이를 충분히 포착하지 못하는 경우가 발생합니다.

#### 핵심 아이디어 및 방법론: WBC
* **WBC(Window-Based Comparison):** 입력 텍스트를 여러 크기의 작은 구간(Window)으로 나누어 국소적인 신호를 비교합니다.
* 대상 모델과 참조 모델 간 구간별 Loss 차이를 계산한 뒤, 각 구간의 판별 결과에 대한 투표(Voting)와 다중 윈도우 크기 결과를 종합하여 최종 멤버십을 판단합니다.

#### 평가 결과 및 의의
여러 데이터셋 평가에서 기존 전역 비교 기법 대비 높은 AUC와 저오탐 구간에서의 탐지율 향상을 보였습니다. 전체 평균이 아닌 **국소 구간 단위의 미세한 기억 흔적**이 MIA에서 중요한 단서가 될 수 있음을 보여주며, PETAL이 토큰 의미 유사도로 세밀한 신호를 포착하려 한 시도와 맞닿아 있습니다.

---

### 4-2. Membership Inference Attacks on Tokenizers of Large Language Models (2026)
* **저자 및 학회:** Meng Tong et al. · USENIX Security Symposium 2026
* **참고 링크:** [USENIX Security 2026](https://www.usenix.org/conference/usenixsecurity26)

#### 연구 배경 및 문제점
기존 MIA는 주로 학습된 모델 본체(가중치·출력)를 대상으로 삼았으나, LLM 파이프라인 앞단에는 텍스트를 하위 단위로 분할하는 **토크나이저(Tokenizer)**가 존재합니다. 토크나이저의 어휘(Vocabulary)나 병합 규칙 역시 학습 코퍼스의 영향을 받으므로, 토크나이저 자체에서도 데이터 포함 흔적이 드러날 수 있습니다.

#### 핵심 아이디어 및 방법론
* 모델 본체가 아닌 **Tokenizer**를 공격 대상으로 삼는 다각도의 멤버십 추론 기법을 탐구하고 대규모 샘플로 검증했습니다.
* 토크나이저 기반 노출 위험을 줄이기 위한 적응형 방어 방안도 함께 제시했습니다.

#### 의의와 한계
AI 프라이버시 위험이 모델 출력이나 가중치에만 국한되지 않고 **전처리·토크나이저 같은 구성 요소**로도 확장될 수 있음을 보여줍니다. 다만 토크나이저 수준의 멤버십 추론이 곧바로 개별 민감 정보의 완전한 복원이나 직접적 침해로 이어지는지는 토크나이저 학습 데이터와 대상 데이터의 관계를 추가로 따져봐야 합니다.

---

## 5. 총 5편의 연구 흐름 및 트렌드 분석

| 구분 | 논문 | 핵심 초점 |
| :--- | :--- | :--- |
| **선행 1** | Shokri et al. (IEEE S&P 2017) | Shadow Model 기반 블랙박스 MIA 프레임워크 제시 |
| **선행 2** | Carlini et al. (IEEE S&P 2022) | LiRA 우도비 접근 및 저오탐(Low-FPR) 평가 기준 확립 |
| **중심** | He et al. (USENIX Security 2025) | 출력 확률 미제공(Label-only) 환경에서 토큰 의미 유사도(PETAL)로 사전학습 LLM 공격 |
| **후속 1** | Chen et al. (USENIX Security 2026) | 문장 전체 평균 대신 국소 구간(Window) 기반 비교(WBC)로 미세 신호 포착 |
| **후속 2** | Tong et al. (USENIX Security 2026) | 공격 표적을 모델 본체에서 LLM Tokenizer 구성 요소로 확장 |

이 흐름에서 읽히는 세 가지 주요 트렌드는 다음과 같습니다.

1. **공격 대상의 확장 (전통 ML → LLM):** 모델 예측 확률을 다루던 초기 머신러닝 MIA에서 출발해, 방대한 사전학습·파인튜닝 코퍼스를 품은 LLM의 데이터 프라이버시 문제로 중심축이 이동했습니다.
2. **가정 조건의 현실화 (확률·로짓 → Label-only):** 실제 API 환경에서 내부 확률 정보가 가려지는 상황을 반영해, 생성된 텍스트와 의미·근사 신호만으로 추론하는 방향으로 발전했습니다.
3. **분석 단위의 세분화 및 구성 요소 확대:** 문장 전체의 평균치에 머무르지 않고 토큰·국소 윈도우 단위의 세밀한 흔적을 살피거나, 토크나이저 같은 파이프라인 구성 요소의 노출 가능성까지 함께 들여다보고 있습니다.

---

## 6. 향후 연구 발전 방향 및 나의 생각

앞으로 AI 모델 프라이버시 연구는 텍스트 중심 LLM을 넘어 **멀티모달 모델(Vision-Language Model 등)**로 더욱 넓어질 것이라고 봅니다. 이미지·음성·텍스트가 결합된 모델은 시각적 개인정보나 도메인 특화 민감 데이터를 학습할 수 있으므로, 텍스트 기반 MIA뿐 아니라 모달리티 간 결합 표현에서의 멤버십 노출 분석도 중요해질 것입니다.

또한 공격 기법이 정교해질수록 **방어 기술과 현실적 위협 모델링**의 균형이 필수적입니다. 차등 개인정보 보호(Differential Privacy), 학습 데이터 중복 제거(Deduplication), 비식별화 같은 방어 기법이 실제 유용성(Utility)과 연산 비용 사이에서 어떤 트레이드오프를 가지는지 함께 검증되어야 합니다. 아울러 상용 API의 질의 제한(Rate Limit)이나 출력 제약 등 실제 서비스 환경의 제약 조건을 반영한 평가가 병행될 때, 연구 결과가 현장 보안 대책으로 더 실질적으로 이어질 수 있다고 생각합니다.

---

## 7. 결론

다섯 편의 논문을 따라가 보면 Membership Inference Attack 연구는 *"모델 출력에서 학습 흔적을 찾아낼 수 있는가"*에서 출발해 *"제한된 출력 정보로도 가능한가"*, *"더 미세한 구간이나 토크나이저에서도 드러나는가"*로 정교화되어 왔습니다. 학습 데이터를 직접 공개하지 않더라도 모델과 그 구성 요소에 남는 흔적을 통해 프라이버시 위험이 발생할 수 있는 만큼, 공격 탐지와 방어 기법, 현실적 환경 평가를 함께 고려하는 접근이 앞으로 더욱 중요해질 것입니다.

---

## 📚 참고문헌
1. Shokri, R. et al. (2017). *Membership Inference Attacks Against Machine Learning Models*. IEEE Symposium on Security and Privacy (S&P).
2. Carlini, N. et al. (2022). *Membership Inference Attacks from First Principles*. IEEE Symposium on Security and Privacy (S&P).
3. He, Y. et al. (2025). *Towards Label-Only Membership Inference Attack against Pre-trained Large Language Models*. USENIX Security Symposium, pp. 1609–1628.
4. Chen, Y. et al. (2026). *Window-based Membership Inference Attacks Against Fine-tuned Large Language Models*. USENIX Security Symposium.
5. Tong, M. et al. (2026). *Membership Inference Attacks on Tokenizers of Large Language Models*. USENIX Security Symposium.

---
title: "[논문 리뷰] 출력 확률을 공개하지 않는 LLM에서도 학습 데이터 포함 여부를 알아낼 수 있을까? (PETAL, USENIX Security 2025)"
date: 2026-12-04 20:09:00 +0900
categories: [논문/컨퍼런스]
tags: [paper-review, mia, label-only, llm-privacy, petal, usenix-security-2025]
---

## 1. 논문 선정

* **논문 제목:** Towards Label-Only Membership Inference Attack against Pre-trained Large Language Models
* **저자:** Yu He, Boheng Li, Liu Liu, Zhongjie Ba, Wei Dong, Yiming Li, Zhan Qin, Kui Ren, Chun Chen
* **학회:** 34th USENIX Security Symposium (USENIX Security 2025)
* **발표 연도:** 2025년
* **논문 링크:** https://www.usenix.org/conference/usenixsecurity25/presentation/he-yu
* **연구 분야:** AI 모델 프라이버시, Membership Inference Attack(MIA)

---

## 2. 연구 배경과 문제의식

최근 대규모 언어 모델(LLM)은 방대한 양의 텍스트 데이터를 학습하여 문장을 생성하거나 질문에 답하는 등 다양한 작업을 수행합니다. 이러한 모델은 학습 과정에서 많은 정보를 습득하지만, 이 과정에서 학습 데이터에 포함된 개인정보나 저작권이 있는 자료가 모델에 기억될 수 있다는 문제가 발생합니다.

이와 관련된 대표적인 보안 위협이 **Membership Inference Attack(MIA, 멤버십 추론 공격)**입니다. MIA는 공격자가 특정 데이터가 모델의 학습 데이터에 포함되었는지를 추정하는 공격으로, 개인정보나 저작물의 학습 포함 여부 확인은 물론 머신 언러닝(Machine Unlearning) 이후 특정 데이터 영향이 실제로 제거되었는지 검증하는 데에도 활용될 수 있습니다.

기존의 LLM 대상 MIA 연구는 주로 모델이 출력하는 확률값이나 로짓(Logits)을 이용했습니다. 학습에 사용된 문장은 모델이 상대적으로 더 잘 기억하고 있을 가능성이 높아 더 높은 확률이나 낮은 손실(Loss)을 보일 수 있기 때문입니다. 하지만 실제 상용 LLM 서비스에서는 사용자가 내부 확률값 전체를 확인하지 못하고 생성된 텍스트만 받는 경우가 많으며, 기존 공격 방식은 모델의 내부 정보 접근을 전제한다는 한계가 있었습니다.

본 논문은 **모델의 내부 확률값을 확인할 수 없고 생성된 텍스트만 볼 수 있는 Label-only 환경에서도 학습 데이터 포함 여부를 알아낼 수 있을까?**라는 질문에 답하기 위해, 출력 토큰의 의미적 유사도를 활용해 확률값을 근사하는 **PETAL** 기법을 제안합니다.

---

## 3. 핵심 아이디어와 방법론

### 3-1. 기존 Label-only 공격의 한계
모델의 확률값을 사용하지 않고 생성된 결과만으로 공격하는 방식을 **Label-only Membership Inference Attack**이라고 합니다. 기존 Label-only 공격 중 하나는 입력 문장을 일부 변형한 뒤 모델의 반응 변화를 관찰하는 강건성(Robustness) 기반 접근으로, 학습된 데이터일수록 입력이 조금 바뀌어도 원래 내용을 유지할 것이라는 가정에 기반합니다.

하지만 본 논문은 사전학습된 LLM에서 이러한 방식이 효과적이지 않음을 실험으로 보입니다.
1. **LLM의 뛰어난 일반화 능력:** 방대한 사전학습을 거친 LLM은 학습 데이터와 비학습 데이터 모두에 대해 비슷한 수준의 출력을 내놓을 수 있어 두 집단 간 차이를 구분하기 어렵습니다.
2. **입력 변경 방식의 한계:** 단어 치환이나 역번역 등 표면적인 입력 변형만으로는 학습 여부로 인한 미세한 차이를 포착하기에 부족합니다.

실제로 기존 강건성 기반 Label-only 공격은 AUC가 0.5 안팎에 머물러 무작위 추측과 큰 차이를 보이지 않았습니다. 이에 따라 본 논문은 입력 변형에 따른 출력 유지 여부 대신, **모델이 생성한 토큰과 원래 문장 토큰 사이의 의미적 관계**에 주목했습니다.

### 3-2. PETAL의 핵심 아이디어
**PETAL(PEr-Token semAntic simiLarity)**은 토큰 단위의 의미적 유사도를 이용해 모델의 출력 확률을 추정하는 방법입니다.

언어 모델이 특정 문맥에서 어떤 단어를 생성했다면 그 단어는 모델이 높게 평가한 후보 중 하나일 가능성이 큽니다. 이때 생성된 단어와 원래 문장에 있던 단어의 의미적 유사도가 높다면, 원래 단어 역시 모델이 어느 정도 높은 확률로 예측했을 가능성이 있다고 볼 수 있습니다. 예를 들어 문맥 뒤에 `'love'`가 와야 하는 상황에서 `'king'`이 생성되었더라도 두 단어 간 의미적 유사도가 높다면 원래 단어의 예측 확률 역시 비교적 높았을 것이라고 유추하는 원리입니다.

### 3-3. PETAL의 동작 과정

> **전체 흐름 요약**  
> 대리 모델에서 의미적 유사도와 확률의 관계 학습 → 공격 대상 모델에서 토큰별 의미적 유사도 측정 → 확률 근사 → Perplexity 계산 → 학습 데이터 포함 여부 추정

1. **대리 모델을 이용한 데이터 수집:** 공격 대상 모델의 확률값을 볼 수 없으므로, 확률값을 확인할 수 있는 별도의 공개 언어 모델을 **대리 모델(Surrogate Model)**로 두고 문장 입력에 따른 토큰별 실제 확률값과 의미적 유사도를 수집합니다.
2. **의미적 유사도와 확률 사이의 관계 학습:** 수집한 데이터를 바탕으로 단순 선형 회귀(Univariate Linear Regression)를 수행해, 의미적 유사도에 따른 토큰 확률 변화 관계를 나타내는 기울기와 절편을 구합니다.
3. **공격 대상 모델의 의미적 유사도 측정:** 공격 대상 모델(Target Model)에 문장의 앞부분을 입력하고, 생성된 토큰과 실제 다음 토큰 사이의 의미적 유사도를 계산합니다(대상 모델의 내부 확률값은 사용하지 않음).
4. **확률 근사 및 Perplexity 계산:** 대리 모델에서 학습한 선형 회귀 관계로 공격 대상 모델의 토큰별 확률을 근사한 뒤 **Perplexity**를 계산합니다. 값이 낮을수록 모델이 해당 문장을 더 자연스럽게 예측했다고 해석하며, 상대적으로 Perplexity가 낮은 문장을 학습 데이터에 포함되었을 가능성이 높은 데이터로 추정합니다.

---

## 4. 실험 및 평가 결과

### 4-1. 실험 환경
PETAL의 성능을 검증하기 위해 **WikiMIA**와 **MIMIR** 데이터셋을 사용했습니다.
* **WikiMIA:** 문서의 사건 시점과 모델 공개 시점 등을 활용해 사전학습 데이터 포함 여부를 평가하도록 구성된 벤치마크입니다.
* **MIMIR:** 학습 데이터와 비학습 데이터 간 분포 차이를 줄여 멤버십 추론을 더 어렵게 만든 벤치마크입니다.

모델은 Pythia, OPT, Falcon, LLaMA 계열 등 5개의 공개 사전학습 LLM을 대상으로 실험했으며, 다음 세 가지 지표를 활용했습니다.
* **AUC:** 학습·비학습 데이터를 구분하는 전반적 성능(0.5는 무작위 수준, 1에 가까울수록 우수).
* **Balanced Accuracy:** 클래스 불균형을 보완해 양쪽 집단의 정확도를 균형 있게 평가하는 지표.
* **TPR@1%FPR:** 오탐률(FPR)을 1%로 제한했을 때 실제 학습 데이터를 찾아내는 비율(TPR)로, 오탐 억제가 중요한 프라이버시 평가에서 핵심적인 지표입니다.

### 4-2. 주요 실험 결과
논문 Table 1에서 **Pythia-6.9B**와 **WikiMIA** 기준으로 비교한 주요 결과는 다음과 같습니다.

| 공격 방식 | 공격 설정 | AUC | Balanced Accuracy | TPR@1%FPR |
| :--- | :--- | :---: | :---: | :---: |
| PPL Attack | Logits-based | 0.64 | 0.62 | 6.2% |
| MIN-K% PROB | Logits-based | 0.66 | 0.63 | 8.8% |
| Robustness + WS | Label-only | 0.49 | 0.52 | 0.3% |
| Robustness + RS | Label-only | 0.50 | 0.51 | 0.3% |
| **PETAL** | **Label-only** | **0.64** | **0.62** | **4.9%** |

기존 Label-only 공격들이 AUC 0.49~0.50, TPR@1%FPR 0.3%로 거의 무작위 수준에 머물렀던 반면, PETAL은 출력 확률 없이도 **AUC 0.64, Balanced Accuracy 0.62, TPR@1%FPR 4.9%**를 기록하며 기존 Logits 기반 공격에 근접한 성능을 보였습니다. 다만 MIN-K% PROB(AUC 0.66, TPR@1%FPR 8.8%)보다는 일부 지표에서 낮으므로, 모든 지표에서 압도한다기보다 **제한된 Label-only 조건에서 의미 있는 돌파구를 만들었다**는 점이 핵심입니다.

### 4-3. 실제 상용 모델에 대한 실험
공개 모델뿐 아니라 **GPT-3.5-Turbo-Instruct**(AUC 0.67)와 **Gemini-1.5-Flash**(AUC 0.61)에 대해서도 실험을 진행하여, 내부 확률값이나 모델 구조가 비공개된 상용 모델 환경에서도 PETAL이 적용될 수 있음을 보였습니다. 다만 상용 모델은 정확한 사전학습 데이터 공개 여부가 불확실하므로, 해당 수치만으로 모든 상용 LLM에서 동일한 공격 성능이 보장된다고 단정하기는 어렵습니다.

### 4-4. 논문의 한계점과 아쉬운 점
1. **대리 모델 의존성:** 확률 추정을 위해 별도의 대리 모델을 학습·활용해야 하므로 추가 연산 비용이 들고, 대리 모델과 대상 모델 간 특성이 다르면 확률 근사 오차가 발생할 수 있습니다.
2. **데이터 특성에 따른 성능 편차:** LaTeX 수식이나 특수문자가 많은 arXiv 데이터에서는 일부 확률 기반 공격보다 낮은 성능을 보였으며, 이는 의미적 유사도 기반 접근이 텍스트 형식과 도메인 특성에 영향을 받을 수 있음을 보여줍니다.
3. **방어 기법의 한계:** 데이터 중복 제거, MemGuard, 차등 프라이버시(DP) 등을 함께 검토했으나, 중복 제거는 효과가 제한적이었고 MemGuard는 의미적 유사도를 이용하는 PETAL을 막는 데 한계가 있었으며, 대규모 LLM 사전학습에 DP를 적용하기에는 연산 비용이 큽니다. 공격 기법 고도화에 비해 실용적이고 효과적인 방어 연구가 더 필요하다는 점이 아쉽게 느껴집니다.

---

## 5. 느낀 점과 앞으로의 확장 가능성

이번 논문을 읽으며 AI 모델의 개인정보 보호는 단순히 입출력 데이터를 암호화하거나 접근을 통제하는 수준을 넘어, **모델과 그 응답 속에 남는 학습 흔적을 외부에서 얼마나 추론할 수 있는가**까지 함께 다루어야 하는 문제라는 점을 다시금 느꼈습니다. 특히 내부 확률값이 가려진 Label-only 제약을 우회하기 위해 토큰 간 의미적 유사도로 확률을 근사한 아이디어가 인상적이었습니다. 동시에 모든 데이터셋과 모델에서 높은 AUC가 보장되는 것은 아니므로, 실제 위험 평가에 쓰려면 다양한 환경에서의 추가 검증이 필요합니다.

### 5-1. 앞으로 더 읽어볼 논문
* **Membership Inference Attacks from First Principles (IEEE S&P 2022):** 우도비(LiRA) 기반 MIA의 이론적 토대와 저오탐(Low-FPR) 평가 관점을 다지기 위한 연구
* **Window-based Membership Inference Attacks Against Fine-tuned Large Language Models (USENIX Security 2026):** 문장 전체 평균이 아닌 국소 구간(Window) 비교로 멤버십을 탐지하는 접근으로, PETAL과는 다른 결로 세밀한 신호를 다루는 점이 흥미로움
* **Membership Inference Attacks on Tokenizers of Large Language Models (USENIX Security 2026):** 모델 본체뿐 아니라 토크나이저 역시 학습 데이터 노출의 대상이 될 수 있음을 보여주는 확장 연구

### 5-2. 이후 방향성
먼저 공개된 PETAL 코드와 WikiMIA 데이터셋으로 실험을 재현한 뒤, **대리 모델의 크기와 구조를 달리했을 때 확률 근사 오차와 최종 AUC가 어떻게 변하는지** 비교해 보고 싶습니다. 또한 모델의 정상적인 생성 품질(Utility)을 해치지 않으면서도 멤버십 추론 공격 성능을 낮출 수 있는 **실용적인 방어 기법**을 적용·비교해 보고자 합니다. 나아가 이미지 생성 모델 연구 경험을 살려, **텍스트 LLM을 넘어 이미지 생성 모델 등 다른 AI 모델에서도 학습 데이터 포함 흔적이 어떻게 나타나는지** 확장해 보고 싶습니다.

---

## 6. 참고문헌

[1] Yu He, Boheng Li, Liu Liu, Zhongjie Ba, Wei Dong, Yiming Li, Zhan Qin, and Chun Chen, "Towards Label-Only Membership Inference Attack against Pre-trained Large Language Models," *34th USENIX Security Symposium (USENIX Security 25)*, 2025, pp. 1609–1628. 논문 원문: https://www.usenix.org/system/files/usenixsecurity25-he-yu.pdf

[2] Nicholas Carlini et al., "Membership Inference Attacks from First Principles," *2022 IEEE Symposium on Security and Privacy*, 2022, pp. 1897–1914.

[3] Yuetian Chen et al., "Window-based Membership Inference Attacks Against Fine-tuned Large Language Models," *USENIX Security Symposium*, 2026.

[4] Meng Tong et al., "Membership Inference Attacks on Tokenizers of Large Language Models," *USENIX Security Symposium*, 2026.

>기술 면접 연습 플랫폼 'Q-FEED'의 AI 모델 추론 성능을 분석하고, 서비스 요구사항에 부합하는 최적화 전략을 제시합니다.
>

## 1. STT Service : **Faster-Whisper(larve-v3-turbo)**
### 1.1 핵심 요구사항 및 KPI
기술 면접의 특성을 고려하여 **정확도**와 **실시간성**을 최우선 지표로 설정합니다.

| **우선순위** | **구분** | **주요 요구사항** | **평가 지표 (KPI)** | **목표 수준** |
| --- | ------- | --- | --- | --- |
| 1 | **정확도** | 전문 용어(프레임워크, 알고리즘 등) 및 한국어 인식 중요 | **WER / CER** | 필요 시 한국어 특화 Fine-tuning |
| 2 | **속도** | 면접과 같은 자연스러운 대화 흐름을 위한 낮은 latency 응답 | **Latency / RTF** | Streaming (SSE) 지원 필수 |
| 3 | **비용** | 제한된 예산(Runpod 지원금) 내 효율적 운영 | **Cost per min** | 상용 API 대비 50% 이상 절감 |

---

### 1.2 모델 비교 분석
상용 API와 오픈소스 모델을 비교한 결과, **스트리밍 지원 여부**와 **한국어 성능** 가능성에서 결정적인 차이가 발생했습니다.

| 지표 | Google Cloud STT | Azure Speech | OpenAI Whisper API | Self-hosted faster-whisper |
|------|------------------|--------------|--------------------|-----------------------------|
| **한국어 정확도** | 벤치마크 최하위 | 하위권 (구글보다 양호) | 양호 (훈련 데이터 비중 낮음) | whisper와 동일 성능 + fine-tuning 가능 |
| **스트리밍(SSE)** | 지원 (latency 높음) | 지원 (단일 화자 적합) | **미지원** (배치만 가능) | whisper-streaming으로 구현 가능 |
| **비용** | $0.016/min (standard)<br>$0.004/min (batch) | $0.016/min (standard)<br>$0.033/min (streaming) | $0.006/min | **처리시간 기준 과금**<br>Runpod: $0.00025/sec |
| **속도** | 1x (기준) | 1x | 1x | **4x 빠름** |
| **VRAM 요구량** | 클라우드 관리 | 클라우드 관리 | 클라우드 관리 | ~6GB (turbo 기준) |
| 적합성 | ❌ 부적 | ❌ 부적 | ❌ 부적 | ✅ **채택** |

### 1.3 최종 선정: Self-hosted Faster-Whisper

**💡 선정 근거**

1) 최적화 엔진을 통한 압도적 속도<br>
  Faster Whisper는 Transformer 추론에 최적화된 엔진(**CTranslate2**)과 **8-bit 양자화(Quantization)**를 적용하여, 기본 모델 대비 **4배 이상의 속도 향상**을 달성했습니다. 경량화된 모델임에도 정확도 손실 없이 메모리 효율과 처리량을 극대화하여, 빠른 응답 속도가 필수적인 본 서비스에 최적이라 판단했습니다.

2) Streaming 지원<br>
  기존 API 호출 방식으로는 구현이 어려운 **'Whisper Streaming'**을 지원합니다. 이를 통해 **SSE(Server-Sent Events)** 기반으로 텍스트를 백엔드에 실시간 전송할 수 있어, 끊김 없는 사용자 경험을 제공할 수 있습니다.

3) 확장성과 성능의 균형 (large-v3-turbo)<br>
  응답 속도와 정확도 사이에서 가장 이상적인 균형을 갖춘 **large-v3-turbo**를 MVP 모델로 채택했습니다. 추후 한국어 인식률 개선이 필요할 경우, 자체 **Fine-tuning**이 가능하다는 점도 확장성 측면에서 주요하게 고려되었습니다.(turbo 정확도가 부족하다고 판단될 경우 정확도가 더 높은 large-v3로 고려하고 있음)

4) Serverless 기반 비용 최적화 <br>
  요청이 있을 때만 과금되는 **RunPod Serverless** 구조를 채택하여 비용 효율성을 높였습니다. 특히 빠른 추론 속도 덕분에 동일한 양의 요청을 처리할 때 **API 사용 대비 비용 절감 효과**를 기대할 수 있습니다.

**💡 최적화 방법**

- Fine tuning : 

## 2. Answer Analyzer : 

### 2.1 핵심 요구사항 및 KPI
Answer Analyzer는 후속 파이프라인(꼬리질문 생성, 피드백 생성)의 게이트키퍼 역할을 수행합니다. 불필요한 LLM 호출을 조기 차단하여 비용과 latency를 최적화하는 것이 핵심입니다.

| **우선순위** | **구분** | **주요 요구사항** | **평가 지표 (KPI)** | **목표 수준** |
| --- | ------- | --- | --- | --- |
| 1 | **속도** | 실시간 면접 흐름 유지를 위한 즉각적 분석 | **Latency (p95)** | < 500ms |
| 2 | **정확도** | Bad-case 오분류 최소화 (False Negative 방지) | **Precision / Recall** | Recall > 95% (bad-case 누락 방지) |
| 3 | **비용** | 고빈도 호출 모듈로 비용 효율성 중요 | **Cost per call** | < $0.001/건 |
| 4 | **확장성** | 데이터 축적 후 자체 모델로 전환 가능 | **Migration readiness** | 학습 데이터 로깅 체계 구축 |

###2.2 모델 비교 분석


### 2.3 최종 선정 : Hybrid Pipeline (Rule-based + LLM)

## 3. LLM 기반 모듈 (Question Generator, Rubric Evaluator, Feedback Generator)
### 3.1 핵심 요구사항 및 KPI
### 3.2 모델 비교 분석
### 3.3 최종 선정 : 

## 4. Similarity Engine (VectorDB)
### 4.1 핵심 요구사항 및 KPI
### 4.2 모델 비교 분석
### 4.3 최종 선정 : 

## 5. TTS Service
### 5.1 핵심 요구사항 및 KPI
### 5.2 모델 비교 분석
### 5.3 최종 선정 : 




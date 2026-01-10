>기술 면접 연습 플랫폼 'Q-FEED'의 AI 모델 추론 성능을 분석하고, 서비스 요구사항에 부합하는 최적화 전략을 제시합니다.
>

## 1.STT Service

### 1.1 핵심 고려사항
기술 면접의 특성을 고려하여 정확도와 실시간성을 최우선 지표로 설정합니다.

| 우선순위 | 구분 | 요구사항 | 평가지표 | 목표수준 |
|------|-----------|-----------------------------|---------------|--------------------|
| 1 | **정확도** | 전문 용어(프레임워크, 알고리즘 등) 및 한국어 인식 중요 | WER / CER | 필요 시 한국어 특화 Fine-tuning  |
| 2 | **응답 속도** | 면접과 같은 자연스러운 대화 흐름을 위한 낮은 latency 응답 | Latency / RTF | Streaming (SSE) 지원 필수 |
| 4 | **비용** | 제한된 예산(Runpod 지원금) 내 효율적 운영 | Cost per min | 상용 API 대비 50% 이상 절감 |

기술 면접의 특성을 고려하여 **정확도**와 **실시간성**을 최우선 지표로 설정합니다.

| **우선순위** | **구분** | **주요 요구사항** | **평가 지표 (KPI)** | **목표 수준** |
| --- | --- | --- | --- | --- |
| **1** | **정확도** | 전문 용어(프레임워크, 알고리즘 등) 및 한국어 인식 중요 | **WER / CER** | 필요 시 한국어 특화 Fine-tuning |
| **2** | **응답속도** | 면접과 같은 자연스러운 대화 흐름을 위한 낮은 latency 응답 | **Latency / RTF** | Streaming (SSE) 지원 필수 |
| **3** | **비용** | 제한된 예산(Runpod 지원금) 내 효율적 운영 | **Cost per min** | 상용 API 대비 50% 이상 절감 |

---

## 2. 후보 솔루션 비교 분석

### 2.1 비교 대상

- Google Cloud Speech-to-Text
- Microsoft Azure Speech
- OpenAI Whisper API
- Self-hosted faster-whisper (Runpod)

### 2.2 상세 비교표

| 지표 | Google Cloud STT | Azure Speech | OpenAI Whisper API | Self-hosted faster-whisper |
|------|------------------|--------------|--------------------|-----------------------------|
| **한국어 정확도** | 벤치마크 최하위 | 하위권 (구글보다 양호) | 양호 (훈련 데이터 비중 낮음) | whisper와 동일 성능 + fine-tuning 가능 |
| **스트리밍(SSE)** | 지원 (latency 높음) | 지원 (단일 화자 적합) | **미지원** (배치만 가능) | whisper-streaming으로 구현 가능 |
| **비용** | $0.016/min (standard)<br>$0.004/min (batch) | $0.016/min (standard)<br>$0.033/min (streaming) | $0.006/min | **처리시간 기준 과금**<br>Runpod: $0.00025/sec |
| **속도** | 1x (기준) | 1x | 1x | **4x 빠름** |
| **VRAM 요구량** | 클라우드 관리 | 클라우드 관리 | 클라우드 관리 | ~6GB (turbo 기준) |
| 적합성 | ❌ 부적 | ❌ 부적 | ❌ 부적 | ✅ **채택** |
| 사유 | 영어권 최적화, 한국어 정확도가 치명적으로 낮음 | 가격 높음, 한국어 특화 없음| 한국어 성능 양호하나 **스트리밍 미지원**이 SSE 기반 서비스에 치명적 | 트리밍 구현 가능, 속도 4배, 비용 효율적, fine-tuning 가능 |

## 3. 선정 솔루션: faster-whisper

### 3.1 선정 근거
- 한국어 정확도 : 

#### 3.1.1 한국어 정확도 해결책

- **원본 Whisper의 한계**: 전체 훈련 데이터 중 비영어권 데이터가 17% 미만이며, 한국어는 그 중에서도 소수
- **Fine-tuning 가능성 검증됨**:
  - 약 1,000시간의 한국어 데이터로 fine-tuning 시 CER 크게 개선 (학술 연구 결과)
  - ENERZAi 사례: 5만 시간 한국어 데이터로 재훈련하여 3GB Whisper Large보다 정확한 13MB 모델 개발 성공

#### 3.1.2 스트리밍 대응

- OpenAI Whisper API는 스트리밍 미지원 (배치 처리만 가능)
- **Whisper-Streaming**: faster-whisper 백엔드 기반 실시간 모드 구현체 존재
- Self-adaptive latency 기반 스트리밍 정책으로 SOTA 성능 달성

#### 3.1.3 속도 및 비용

- **속도**: OpenAI Whisper 대비 **4배 빠름** (CTranslate2 inference engine 사용)
- **메모리**: 동일 정확도에서 더 적은 VRAM 사용
- **최적화**: 8-bit quantization으로 CPU/GPU 모두 효율 향상 가능
- **비용 구조**: Runpod serverless는 처리 시간 기준 과금 → 4배 빠른 처리 = 비용 75% 절감

### 3.2 비용 비교 (월 10,000분 오디오 처리 기준)

| 솔루션 | 월 예상 비용 | 비고 |
|--------|-------------|------|
| Google Cloud STT | ~$160 | Standard 기준 |
| Azure Speech | ~$160 | Standard 기준 |
| OpenAI Whisper API | ~$60 | 가장 저렴한 상용 API |
| **Runpod Serverless** | **~$20-40** | 처리시간 기준 과금 + 4배 빠른 처리 |

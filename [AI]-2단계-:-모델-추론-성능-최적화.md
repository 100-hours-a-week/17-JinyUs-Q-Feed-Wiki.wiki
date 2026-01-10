>기술 면접 연습 플랫폼 'Q-FEED'의 AI 모델 추론 성능을 분석하고, 서비스 요구사항에 부합하는 최적화 전략을 제시합니다.
>

## 2. 서비스 요구사항

### 2.1 핵심 고려사항

| 우선순위 | 요구사항 | 설명 |
|:--------:|----------|------|
| 1 | **한국어 정확도** | 한국인 대상 서비스로, 기술 면접 특성상 전문 용어(알고리즘명, 프레임워크명 등) 인식 정확도가 중요 |
| 2 | **스트리밍 지원** | REST API의 SSE를 활용한 실시간 텍스트 변환 제공 필요 |
| 3 | **응답 속도** | 면접 시뮬레이션의 자연스러운 대화 흐름을 위해 낮은 latency 필수 |
| 4 | **비용 효율성** | 스타트업 환경에서 지속 가능한 비용 구조 확보 |

### 2.2 평가 지표 정의

| 카테고리 | 지표 | 정의 | 중요도 |
|----------|------|------|:------:|
| **응답속도** | RTF (Real-Time Factor) | 오디오 길이 대비 처리 시간 비율 (처리시간 / 오디오길이) | 상 |
| | First Byte Latency | 요청 후 첫 번째 텍스트 결과 반환까지의 시간 | 상 |
| **정확도** | WER (Word Error Rate) | (삽입 + 삭제 + 대체 오류 수) / 전체 단어 수 × 100% | 최상 |
| | CER (Character Error Rate) | 한국어 특성상 음절 단위 오류율 측정 | 최상 |
| **처리 용량** | Throughput | 단위 시간당 처리 가능한 요청 수 (req/sec) | 중 |
| **비용** | Cost per Minute | 오디오 1분당 처리 비용 | 중 |

---

## 3. 후보 솔루션 비교 분석

### 3.1 비교 대상

- Google Cloud Speech-to-Text
- Microsoft Azure Speech
- OpenAI Whisper API
- Self-hosted faster-whisper (Runpod)

### 3.2 상세 비교표

| 지표 | Google Cloud STT | Azure Speech | OpenAI Whisper API | Self-hosted faster-whisper |
|------|------------------|--------------|--------------------|-----------------------------|
| **한국어 정확도** | ❌ 벤치마크 최하위 | △ 하위권 (구글보다 양호) | ○ 양호 (훈련 데이터 비중 낮음) | ◎ 동일 성능 + fine-tuning 가능 |
| **스트리밍(SSE)** | △ 지원 (latency 높음) | ○ 지원 (단일 화자 적합) | ❌ **미지원** (배치만 가능) | ◎ whisper-streaming으로 구현 가능 |
| **비용** | $0.016/min (standard) | $0.016/min (standard) | $0.006/min | **처리시간 기준 과금** |
| | $0.004/min (batch) | $0.033/min (streaming) | | Runpod: $0.00025/sec |
| **속도** | 1x (기준) | 1x | 1x | **4x 빠름** |
| **VRAM 요구량** | 클라우드 관리 | 클라우드 관리 | 클라우드 관리 | ~6GB (turbo 기준) |
| **VRAM 요구량** | 클라우드 관리 | 클라우드 관리 | 클라우드 관리 | ~6GB (turbo 기준) |
| **VRAM 요구량** | 클라우드 관리 | 클라우드 관리 | 클라우드 관리 | ~6GB (turbo 기준) |



### 3.3 솔루션별 결론

| 솔루션 | 적합성 | 사유 |
|--------|:------:|------|
| Google Cloud STT | ❌ 부적합 | 영어권 최적화, 한국어 정확도가 치명적으로 낮음 |
| Azure Speech | ❌ 부적합 | 가격 높음, 한국어 특화 없음 |
| OpenAI Whisper API | ❌ 부적합 | 한국어 성능 양호하나 **스트리밍 미지원**이 SSE 기반 서비스에 치명적 |
| **faster-whisper** | ✅ **채택** | 스트리밍 구현 가능, 속도 4배, 비용 효율적, fine-tuning 가능 |

---

## 4. 선정 솔루션: faster-whisper

### 4.1 선정 근거

#### 4.1.1 한국어 정확도 해결책

- **원본 Whisper의 한계**: 전체 훈련 데이터 중 비영어권 데이터가 17% 미만이며, 한국어는 그 중에서도 소수
- **Fine-tuning 가능성 검증됨**:
  - 약 1,000시간의 한국어 데이터로 fine-tuning 시 CER 크게 개선 (학술 연구 결과)
  - ENERZAi 사례: 5만 시간 한국어 데이터로 재훈련하여 3GB Whisper Large보다 정확한 13MB 모델 개발 성공

#### 4.1.2 스트리밍 대응

- OpenAI Whisper API는 스트리밍 미지원 (배치 처리만 가능)
- **Whisper-Streaming**: faster-whisper 백엔드 기반 실시간 모드 구현체 존재
- Self-adaptive latency 기반 스트리밍 정책으로 SOTA 성능 달성

#### 4.1.3 속도 및 비용

- **속도**: OpenAI Whisper 대비 **4배 빠름** (CTranslate2 inference engine 사용)
- **메모리**: 동일 정확도에서 더 적은 VRAM 사용
- **최적화**: 8-bit quantization으로 CPU/GPU 모두 효율 향상 가능
- **비용 구조**: Runpod serverless는 처리 시간 기준 과금 → 4배 빠른 처리 = 비용 75% 절감

### 4.2 비용 비교 (월 10,000분 오디오 처리 기준)

| 솔루션 | 월 예상 비용 | 비고 |
|--------|-------------|------|
| Google Cloud STT | ~$160 | Standard 기준 |
| Azure Speech | ~$160 | Standard 기준 |
| OpenAI Whisper API | ~$60 | 가장 저렴한 상용 API |
| **Runpod Serverless** | **~$20-40** | 처리시간 기준 과금 + 4배 빠른 처리 |

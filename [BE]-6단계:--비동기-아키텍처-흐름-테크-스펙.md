# **비동기 아키텍처 설계 (Async Architecture Design)**

## **배경 (Background)**

### **프로젝트 목표 (Objective)**

**사용자 경험을 저해하지 않으면서** AI 피드백, TTS/STT 처리, 알림 발송 등 **시간이 오래 걸리는 작업**을 효율적으로 처리하기 위한 비동기 아키텍처를 설계한다.

### **문제 정의 (Problem)**

**비즈니스 문제**

- AI 피드백 생성(LLM 호출)은 5~30초가 소요되어 동기 처리 시 사용자 대기 시간이 과도하게 길어진다.
- TTS/STT 처리도 수초가 소요되어 실시간 응답에 포함하면 UX가 크게 저하된다.
- 알림 발송은 대량 사용자에게 동시에 전송해야 하므로 순차 처리 시 지연이 발생한다.
- 외부 API(LLM, FCM, STT) 장애 시 메인 서비스에 영향을 최소화해야 한다.

**기술적 문제**

- 이벤트 순서 보장과 exactly-once 처리가 필요한 작업이 존재한다.
- 재시도 시 중복 처리(Idempotency) 문제를 해결해야 한다.
- Worker 장애 시 데이터 유실 없이 복구할 수 있어야 한다.
- 시스템 간 결합도를 낮추면서도 일관성을 유지해야 한다.

### **가설 (Hypothesis)**

- **이벤트 기반 아키텍처(EDA)** 와 **메시지 큐(Kafka)** 를 도입하면, 핵심 비즈니스 로직과 부가 처리(AI 피드백, 알림 등)를 분리하여 **서비스 응답성을 50% 이상 개선**하고, **시스템 결합도를 낮춰** 장애 전파를 방지할 수 있다.

---

## **목표가 아닌 것 (Non-goals)**

1. **CQRS(Command Query Responsibility Segregation) 도입**
   - 현재는 단순 이벤트 기반 비동기 처리만 적용
   - 향후 트래픽 증가 시 검토

2. **Event Sourcing**
   - 이벤트를 유일한 진실의 원천(Source of Truth)으로 사용하지 않음
   - DB가 여전히 주요 데이터 저장소

3. **분산 트랜잭션 (Saga 패턴)**
   - 현재는 단일 DB + 이벤트 발행 구조
   - 마이크로서비스 분리 시 검토

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **전체 데이터 흐름 다이어그램**

### 동기 + 비동기 통합 아키텍처

```mermaid
flowchart TB
    subgraph Client["클라이언트"]
        Web[Web App]
        Mobile[Mobile App]
    end

    subgraph API["API Gateway"]
        REST[REST API<br/>Spring Boot]
    end

    subgraph Sync["동기 처리 영역"]
        Controller[Controller]
        AppService[Application Service]
        DomainService[Domain Service]
        DB[(PostgreSQL)]
        Cache[(Redis)]
    end

    subgraph Async["비동기 처리 영역"]
        Kafka[Apache Kafka]

        subgraph Workers["Worker 서비스"]
            FeedbackWorker[AI Feedback Worker]
            STTWorker[STT Worker]
            TTSWorker[TTS Worker]
            NotificationWorker[Notification Worker]
            TimeoutWorker[Session Timeout Worker]
        end

        DLQ[Dead Letter Queue]
    end

    subgraph External["외부 서비스"]
        LLM[OpenAI API<br/>LLM]
        FCM[Firebase Cloud Messaging]
        STTService[STT Service<br/>Whisper/Clova]
        TTSService[TTS Service]
        S3[AWS S3<br/>File Storage]
    end

    Web --> REST
    Mobile --> REST
    REST --> Controller
    Controller --> AppService
    AppService --> DomainService
    AppService <--> DB
    AppService <--> Cache

    AppService -->|이벤트 발행| Kafka

    Kafka --> FeedbackWorker
    Kafka --> STTWorker
    Kafka --> TTSWorker
    Kafka --> NotificationWorker
    Kafka --> TimeoutWorker

    FeedbackWorker --> LLM
    FeedbackWorker --> DB
    STTWorker --> STTService
    STTWorker --> DB
    TTSWorker --> TTSService
    TTSWorker --> S3
    NotificationWorker --> FCM
    NotificationWorker --> DB

    Workers -.->|실패 시| DLQ

    style Kafka fill:#f9a825
    style DLQ fill:#ff6b6b
```

---

## **비동기 이벤트 흐름 정의**

### 이벤트 카탈로그

| 이벤트명 | 발행 시점 | Producer | Consumer | 설명 |
|----------|----------|----------|----------|------|
| `AnswerSubmitted` | 답변 제출 완료 시 | AnswerApplicationService | AIFeedbackWorker | AI 피드백 생성 트리거 |
| `AudioFileUploaded` | 음성 파일 업로드 시 | FileUploadService | STTWorker | STT 변환 트리거 |
| `VideoFileUploaded` | 비디오 파일 업로드 시 | FileUploadService | STTWorker | 비디오에서 음성 추출 후 STT |
| `FeedbackCompleted` | AI 피드백 생성 완료 시 | AIFeedbackWorker | NotificationWorker | 피드백 완료 알림 발송 |
| `FeedbackFailed` | AI 피드백 생성 실패 시 | AIFeedbackWorker | AlertService | 관리자 알림/모니터링 |
| `FollowUpRequested` | 꼬리질문 생성 요청 시 | SessionApplicationService | FollowUpWorker | LLM 기반 꼬리질문 생성 |
| `TTSRequested` | TTS 생성 요청 시 | QuestionService | TTSWorker | 질문 음성 생성 |
| `SessionCreated` | 세션 생성 시 | SessionApplicationService | TimeoutScheduler | 타임아웃 스케줄 등록 |
| `NotificationRequested` | 알림 발송 요청 시 | Various | NotificationWorker | 푸시 알림 발송 |
| `CampaignTriggered` | 캠페인 발송 시작 시 | CampaignScheduler | NotificationWorker | 대량 알림 발송 |

---

### 핵심 이벤트 흐름 상세

#### 1. 답변 제출 → AI 피드백 흐름

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant API as API Server
    participant DB as PostgreSQL
    participant Kafka
    participant Worker as AI Feedback Worker
    participant LLM as OpenAI API
    participant Noti as Notification Worker
    participant FCM

    Client->>API: POST /api/v1/interview/answers
    API->>DB: ANSWER 저장 (status=SUBMITTED)
    API->>API: 즉각 피드백 생성 (동기)
    API->>Kafka: AnswerSubmitted 이벤트 발행
    API-->>Client: 201 Created (ai_feedback_status=PROCESSING)

    Note over Kafka,Worker: 비동기 처리 시작

    Kafka->>Worker: AnswerSubmitted 소비
    Worker->>DB: status=AI_FEEDBACK_PROCESSING 업데이트
    Worker->>LLM: 피드백 생성 요청
    LLM-->>Worker: 피드백 결과
    Worker->>DB: ANSWER_METRIC 저장
    Worker->>DB: answer_ai_feedback 업데이트
    Worker->>DB: status=COMPLETED 업데이트
    Worker->>Kafka: FeedbackCompleted 이벤트 발행

    Kafka->>Noti: FeedbackCompleted 소비
    Noti->>DB: USER_NOTIFICATION 저장
    Noti->>FCM: 푸시 알림 발송
    FCM-->>Client: 푸시 알림 수신
```

#### 2. 실전 모드 세션 흐름

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant API as API Server
    participant DB as PostgreSQL
    participant Kafka
    participant TTS as TTS Worker
    participant LLM as LLM Worker
    participant Timeout as Timeout Scheduler

    Client->>API: POST /api/v1/interview/sessions
    API->>DB: PRACTICE_SESSION 생성 (status=READY)
    API->>DB: 초기 질문 선정
    API->>Kafka: TTSRequested 이벤트 발행
    API->>Kafka: SessionCreated 이벤트 발행
    API-->>Client: 201 Created (session_id, first_question)

    par TTS 생성
        Kafka->>TTS: TTSRequested 소비
        TTS->>TTS: 음성 파일 생성
        TTS->>DB: tts_audio_url 업데이트
    and 타임아웃 스케줄 등록
        Kafka->>Timeout: SessionCreated 소비
        Timeout->>Timeout: 10분 후 타임아웃 스케줄 등록
    end

    Note over Client,API: 답변 제출
    Client->>API: POST /sessions/{id}/answers
    API->>Kafka: AnswerSubmitted 이벤트 발행
    API->>Kafka: FollowUpRequested 이벤트 발행
    API-->>Client: 201 Created

    Kafka->>LLM: FollowUpRequested 소비
    LLM->>LLM: 꼬리질문 생성
    LLM->>DB: QUESTION 저장
    LLM->>DB: QUESTION_HIER 업데이트
    LLM->>Kafka: TTSRequested 이벤트 발행
```

#### 3. 알림 발송 흐름

```mermaid
sequenceDiagram
    autonumber
    participant Trigger as Trigger Source
    participant Kafka
    participant Worker as Notification Worker
    participant DB as PostgreSQL
    participant FCM
    participant Device as User Device

    alt 개별 알림
        Trigger->>Kafka: NotificationRequested 발행
    else 캠페인 알림
        Trigger->>Kafka: CampaignTriggered 발행
    end

    Kafka->>Worker: 이벤트 소비
    Worker->>DB: 대상 사용자 조회
    Worker->>DB: USER_NOTIFICATION 저장

    loop 배치 처리 (100건 단위)
        Worker->>DB: USER_DEVICE 토큰 조회
        Worker->>FCM: 푸시 발송 요청 (배치)

        alt 성공
            FCM-->>Worker: 200 OK
            Worker->>DB: NOTIFICATION_TARGET 상태 업데이트 (DELIVERED)
        else 토큰 만료
            FCM-->>Worker: InvalidRegistration
            Worker->>DB: USER_DEVICE 비활성화
            Worker->>DB: NOTIFICATION_TARGET 상태 업데이트 (FAILED)
        else 일시적 실패
            FCM-->>Worker: 5xx Error
            Worker->>Kafka: 재시도 이벤트 발행
        end
    end
```

---

## **메시지 브로커/큐 설계**

### Kafka 선정 이유

| 항목 | Kafka | RabbitMQ | AWS SQS |
|------|-------|----------|---------|
| **처리량** | 매우 높음 | 중간 | 중간 |
| **메시지 순서 보장** | 파티션 내 보장 | 큐 내 보장 | FIFO 큐만 보장 |
| **메시지 재처리** | 오프셋 기반 가능 | 제한적 | 불가능 |
| **확장성** | 매우 높음 | 중간 | 높음 |
| **데이터 보존** | 장기 보존 가능 | 소비 후 삭제 | 14일 제한 |
| **DW 연동** | 용이 (Connect) | 추가 개발 필요 | 추가 개발 필요 |

**선정 근거**: AI 피드백 이벤트의 **재처리 필요성**, **DW 확장성**, **높은 처리량** 요구사항 충족

### Topic 설계

```yaml
# Kafka Topic 구성
topics:
  # ============== Answer 도메인 ==============
  - name: qfeed.answer.submitted
    partitions: 6
    replication-factor: 3
    retention.ms: 604800000  # 7일
    cleanup.policy: delete
    description: "답변 제출 이벤트"

  - name: qfeed.answer.feedback-completed
    partitions: 3
    replication-factor: 3
    retention.ms: 604800000
    description: "AI 피드백 완료 이벤트"

  - name: qfeed.answer.feedback-failed
    partitions: 1
    replication-factor: 3
    retention.ms: 2592000000  # 30일
    description: "AI 피드백 실패 이벤트"

  # ============== Session 도메인 ==============
  - name: qfeed.session.created
    partitions: 3
    replication-factor: 3
    retention.ms: 604800000
    description: "세션 생성 이벤트"

  - name: qfeed.session.follow-up-requested
    partitions: 6
    replication-factor: 3
    retention.ms: 604800000
    description: "꼬리질문 생성 요청 이벤트"

  # ============== Media 도메인 ==============
  - name: qfeed.media.audio-uploaded
    partitions: 3
    replication-factor: 3
    retention.ms: 604800000
    description: "음성 파일 업로드 이벤트"

  - name: qfeed.media.tts-requested
    partitions: 3
    replication-factor: 3
    retention.ms: 604800000
    description: "TTS 생성 요청 이벤트"

  # ============== Notification 도메인 ==============
  - name: qfeed.notification.requested
    partitions: 6
    replication-factor: 3
    retention.ms: 604800000
    description: "알림 발송 요청 이벤트"

  - name: qfeed.notification.campaign-triggered
    partitions: 3
    replication-factor: 3
    retention.ms: 604800000
    description: "캠페인 발송 트리거 이벤트"

  # ============== Dead Letter Queue ==============
  - name: qfeed.dlq.feedback
    partitions: 1
    replication-factor: 3
    retention.ms: 2592000000  # 30일
    description: "AI 피드백 DLQ"

  - name: qfeed.dlq.notification
    partitions: 1
    replication-factor: 3
    retention.ms: 2592000000
    description: "알림 발송 DLQ"

  - name: qfeed.dlq.media
    partitions: 1
    replication-factor: 3
    retention.ms: 2592000000
    description: "미디어 처리 DLQ"
```

### 파티션 키 전략

| Topic | Partition Key | 이유 |
|-------|---------------|------|
| `qfeed.answer.submitted` | `answer_id` | 동일 답변 이벤트 순서 보장 |
| `qfeed.session.created` | `session_id` | 동일 세션 이벤트 순서 보장 |
| `qfeed.notification.requested` | `account_id` | 동일 사용자 알림 순서 보장 |
| `qfeed.notification.campaign-triggered` | `campaign_id` | 캠페인별 처리 |
| `qfeed.media.*` | `file_id` | 동일 파일 처리 순서 보장 |

---

### 이벤트 스키마 정의

#### AnswerSubmitted Event

```java
/**
 * 답변 제출 이벤트
 */
public record AnswerSubmittedEvent(
    // 이벤트 메타데이터
    String eventId,           // UUID
    String eventType,         // "ANSWER_SUBMITTED"
    Instant eventTime,        // 이벤트 발생 시각
    String source,            // "answer-service"

    // 페이로드
    Long answerId,            // 답변 ID
    Long accountId,           // 사용자 ID
    Long questionId,          // 질문 ID
    String sessionId,         // 세션 ID (nullable)
    String answerContent,     // 답변 내용
    AnswerType answerType,    // PRACTICE/REAL/PORTFOLIO
    String audioUrl,          // 음성 파일 URL (nullable)
    String videoUrl,          // 비디오 파일 URL (nullable)

    // 추적 정보
    String traceId,           // 분산 추적 ID
    Integer retryCount        // 재시도 횟수
) {
    public static AnswerSubmittedEvent create(Answer answer, String traceId) {
        return new AnswerSubmittedEvent(
            UUID.randomUUID().toString(),
            "ANSWER_SUBMITTED",
            Instant.now(),
            "answer-service",
            answer.getAnswerId(),
            answer.getAccountId(),
            answer.getQuestionId(),
            answer.getSessionId(),
            answer.getAnswerContent(),
            answer.getType(),
            answer.getAudioUrl(),
            answer.getVideoUrl(),
            traceId,
            0
        );
    }
}
```

#### FeedbackCompletedEvent

```java
/**
 * AI 피드백 완료 이벤트
 */
public record FeedbackCompletedEvent(
    // 이벤트 메타데이터
    String eventId,
    String eventType,         // "FEEDBACK_COMPLETED"
    Instant eventTime,
    String source,            // "feedback-worker"

    // 페이로드
    Long answerId,
    Long accountId,
    Map<String, Integer> metrics,     // 평가 지표별 점수
    String overallComment,            // 종합 코멘트
    List<String> strengths,           // 강점
    List<String> improvements,        // 개선점

    // 추적 정보
    String traceId,
    String correlationId      // 원본 AnswerSubmitted eventId
) {}
```

#### NotificationRequestedEvent

```java
/**
 * 알림 발송 요청 이벤트
 */
public record NotificationRequestedEvent(
    // 이벤트 메타데이터
    String eventId,
    String eventType,         // "NOTIFICATION_REQUESTED"
    Instant eventTime,
    String source,

    // 페이로드
    Long targetAccountId,             // 수신자 ID
    NotificationType notificationType, // PUSH, IN_APP
    String notificationCode,          // 알림 템플릿 코드
    Map<String, String> templateParams, // 템플릿 파라미터
    String deepLink,                  // 딥링크 URL
    Priority priority,                // HIGH, NORMAL, LOW

    // 추적 정보
    String traceId,
    String correlationId      // 관련 이벤트 ID
) {}
```

### JSON Schema (Avro 대안)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AnswerSubmittedEvent",
  "type": "object",
  "required": ["eventId", "eventType", "eventTime", "answerId", "accountId", "questionId"],
  "properties": {
    "eventId": {
      "type": "string",
      "format": "uuid"
    },
    "eventType": {
      "type": "string",
      "const": "ANSWER_SUBMITTED"
    },
    "eventTime": {
      "type": "string",
      "format": "date-time"
    },
    "source": {
      "type": "string"
    },
    "answerId": {
      "type": "integer"
    },
    "accountId": {
      "type": "integer"
    },
    "questionId": {
      "type": "integer"
    },
    "sessionId": {
      "type": ["string", "null"]
    },
    "answerContent": {
      "type": "string"
    },
    "answerType": {
      "type": "string",
      "enum": ["PRACTICE_INTERVIEW", "REAL_INTERVIEW", "PORTFOLIO_INTERVIEW"]
    },
    "traceId": {
      "type": "string"
    },
    "retryCount": {
      "type": "integer",
      "default": 0
    }
  }
}
```

---

## **비동기 작업 (Worker) 로직**

### Worker 아키텍처

```mermaid
classDiagram
    class AbstractEventWorker~T~ {
        <<abstract>>
        #KafkaConsumer consumer
        #RetryTemplate retryTemplate
        #MeterRegistry metrics
        +consume(ConsumerRecord~String, T~ record)
        #abstract process(T event)
        #handleError(T event, Exception e)
        #publishToDLQ(T event, Exception e)
        #recordMetrics(T event, Duration duration)
    }

    class AIFeedbackWorker {
        -LLMClient llmClient
        -AnswerRepository answerRepository
        -AnswerMetricRepository metricRepository
        -EventPublisher eventPublisher
        +process(AnswerSubmittedEvent event)
        -generateFeedback(String answerContent)
        -saveMetrics(Long answerId, FeedbackResult result)
        -publishCompletion(Long answerId, FeedbackResult result)
    }

    class STTWorker {
        -STTClient sttClient
        -AnswerRepository answerRepository
        -FileRepository fileRepository
        +process(AudioUploadedEvent event)
        -transcribe(String audioUrl)
        -updateAnswerContent(Long answerId, String text)
    }

    class TTSWorker {
        -TTSClient ttsClient
        -S3Client s3Client
        -QuestionRepository questionRepository
        +process(TTSRequestedEvent event)
        -generateAudio(String text)
        -uploadToS3(byte[] audio)
        -updateTTSUrl(Long questionId, String url)
    }

    class NotificationWorker {
        -FCMClient fcmClient
        -NotificationRepository notificationRepository
        -DeviceRepository deviceRepository
        +process(NotificationRequestedEvent event)
        -resolveDeviceTokens(Long accountId)
        -sendPush(List~String~ tokens, PushPayload payload)
        -handleInvalidTokens(List~String~ invalidTokens)
    }

    AbstractEventWorker~T~ <|-- AIFeedbackWorker
    AbstractEventWorker~T~ <|-- STTWorker
    AbstractEventWorker~T~ <|-- TTSWorker
    AbstractEventWorker~T~ <|-- NotificationWorker
```

### AI Feedback Worker 구현

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class AIFeedbackWorker extends AbstractEventWorker<AnswerSubmittedEvent> {

    private final LLMClient llmClient;
    private final AnswerRepository answerRepository;
    private final AnswerMetricRepository metricRepository;
    private final EventPublisher eventPublisher;

    private static final int MAX_RETRY_COUNT = 3;
    private static final int LLM_TIMEOUT_SECONDS = 60;

    @Override
    @KafkaListener(
        topics = "qfeed.answer.submitted",
        groupId = "feedback-worker-group",
        containerFactory = "feedbackKafkaListenerContainerFactory"
    )
    public void consume(ConsumerRecord<String, AnswerSubmittedEvent> record) {
        super.consume(record);
    }

    @Override
    @Transactional
    protected void process(AnswerSubmittedEvent event) {
        log.info("Processing feedback for answerId={}, traceId={}",
                 event.answerId(), event.traceId());

        // 1. 멱등성 체크
        if (isAlreadyProcessed(event.answerId())) {
            log.info("Already processed answerId={}", event.answerId());
            return;
        }

        // 2. 상태 업데이트: PROCESSING
        updateAnswerStatus(event.answerId(), AnswerStatus.AI_FEEDBACK_PROCESSING);

        try {
            // 3. LLM 호출로 피드백 생성
            FeedbackResult result = generateFeedback(event);

            // 4. 평가 지표 저장
            saveMetrics(event.answerId(), result);

            // 5. 답변 엔티티 업데이트
            updateAnswerFeedback(event.answerId(), result);

            // 6. 상태 업데이트: COMPLETED
            updateAnswerStatus(event.answerId(), AnswerStatus.COMPLETED);

            // 7. 완료 이벤트 발행
            publishCompletionEvent(event, result);

            log.info("Feedback completed for answerId={}", event.answerId());

        } catch (LLMTimeoutException | LLMRateLimitException e) {
            // 재시도 가능한 에러
            handleRetryableError(event, e);
        } catch (Exception e) {
            // 재시도 불가능한 에러
            handlePermanentError(event, e);
        }
    }

    private FeedbackResult generateFeedback(AnswerSubmittedEvent event) {
        String prompt = buildFeedbackPrompt(event.questionId(), event.answerContent());

        LLMResponse response = llmClient.chat(
            LLMRequest.builder()
                .model("gpt-4")
                .systemPrompt(FEEDBACK_SYSTEM_PROMPT)
                .userPrompt(prompt)
                .timeout(Duration.ofSeconds(LLM_TIMEOUT_SECONDS))
                .build()
        );

        return FeedbackParser.parse(response.getContent());
    }

    private void handleRetryableError(AnswerSubmittedEvent event, Exception e) {
        if (event.retryCount() < MAX_RETRY_COUNT) {
            log.warn("Retryable error for answerId={}, retry={}/{}",
                     event.answerId(), event.retryCount(), MAX_RETRY_COUNT);

            // 지수 백오프로 재시도 이벤트 발행
            AnswerSubmittedEvent retryEvent = event.withRetryCount(event.retryCount() + 1);
            long delayMs = calculateBackoffDelay(event.retryCount());

            eventPublisher.publishWithDelay("qfeed.answer.submitted", retryEvent, delayMs);
            updateAnswerStatus(event.answerId(), AnswerStatus.FAILED_RETRYABLE);

        } else {
            handlePermanentError(event, e);
        }
    }

    private void handlePermanentError(AnswerSubmittedEvent event, Exception e) {
        log.error("Permanent error for answerId={}", event.answerId(), e);

        updateAnswerStatus(event.answerId(), AnswerStatus.FAILED);
        publishToDLQ(event, e);

        // 실패 이벤트 발행 (모니터링/알림용)
        eventPublisher.publish("qfeed.answer.feedback-failed",
            FeedbackFailedEvent.create(event, e.getMessage()));
    }

    private long calculateBackoffDelay(int retryCount) {
        // 1분, 5분, 30분
        return switch (retryCount) {
            case 0 -> 60_000L;
            case 1 -> 300_000L;
            case 2 -> 1_800_000L;
            default -> 1_800_000L;
        };
    }

    private boolean isAlreadyProcessed(Long answerId) {
        return answerRepository.findById(answerId)
            .map(answer -> answer.getStatus() == AnswerStatus.COMPLETED)
            .orElse(false);
    }
}
```

### Notification Worker 구현

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class NotificationWorker extends AbstractEventWorker<NotificationRequestedEvent> {

    private final FCMClient fcmClient;
    private final NotificationRepository notificationRepository;
    private final DeviceRepository deviceRepository;
    private final TemplateEngine templateEngine;

    private static final int BATCH_SIZE = 100;

    @Override
    @KafkaListener(
        topics = "qfeed.notification.requested",
        groupId = "notification-worker-group",
        containerFactory = "notificationKafkaListenerContainerFactory"
    )
    public void consume(ConsumerRecord<String, NotificationRequestedEvent> record) {
        super.consume(record);
    }

    @Override
    @Transactional
    protected void process(NotificationRequestedEvent event) {
        log.info("Processing notification for accountId={}, type={}",
                 event.targetAccountId(), event.notificationCode());

        // 1. 멱등성 체크
        if (isAlreadyProcessed(event.eventId())) {
            log.info("Notification already processed: eventId={}", event.eventId());
            return;
        }

        // 2. 알림 설정 확인
        if (!isNotificationEnabled(event.targetAccountId(), event.notificationType())) {
            log.info("Notification disabled for accountId={}", event.targetAccountId());
            return;
        }

        // 3. 인앱 알림 저장
        UserNotification notification = saveInAppNotification(event);

        // 4. 푸시 알림 발송
        if (event.notificationType() == NotificationType.PUSH) {
            sendPushNotification(event, notification);
        }
    }

    private void sendPushNotification(NotificationRequestedEvent event,
                                       UserNotification notification) {
        // 디바이스 토큰 조회
        List<UserDevice> devices = deviceRepository
            .findActiveByAccountId(event.targetAccountId());

        if (devices.isEmpty()) {
            log.info("No active devices for accountId={}", event.targetAccountId());
            return;
        }

        // 메시지 렌더링
        String title = templateEngine.render(event.notificationCode() + "_title",
                                              event.templateParams());
        String body = templateEngine.render(event.notificationCode() + "_body",
                                             event.templateParams());

        // FCM 발송
        FCMBatchRequest request = FCMBatchRequest.builder()
            .tokens(devices.stream().map(UserDevice::getToken).toList())
            .notification(FCMNotification.builder()
                .title(title)
                .body(body)
                .build())
            .data(Map.of(
                "notification_id", notification.getId().toString(),
                "deep_link", event.deepLink()
            ))
            .build();

        FCMBatchResponse response = fcmClient.sendBatch(request);

        // 결과 처리
        handleFCMResponse(response, devices, notification);
    }

    private void handleFCMResponse(FCMBatchResponse response,
                                    List<UserDevice> devices,
                                    UserNotification notification) {
        for (int i = 0; i < response.getResults().size(); i++) {
            FCMResult result = response.getResults().get(i);
            UserDevice device = devices.get(i);

            if (result.isSuccess()) {
                log.debug("Push sent successfully to device={}", device.getId());
            } else if (result.isInvalidToken()) {
                // 만료된 토큰 비활성화
                deviceRepository.deactivate(device.getId());
                log.warn("Invalid token for device={}, deactivating", device.getId());
            } else {
                // 일시적 실패 - 재시도 큐로 이동
                log.warn("Temporary failure for device={}: {}",
                         device.getId(), result.getError());
            }
        }
    }
}
```

---

### 트랜잭션 분리 전략

```mermaid
flowchart TB
    subgraph "동기 트랜잭션 (API 서버)"
        T1[트랜잭션 시작]
        V1[요청 검증]
        S1[Answer 저장]
        S2[즉각 피드백 생성]
        T1E[트랜잭션 커밋]
        E1[이벤트 발행]
    end

    subgraph "비동기 트랜잭션 (Worker)"
        C1[이벤트 소비]
        T2[트랜잭션 시작]
        U1[상태 업데이트: PROCESSING]
        T2E1[트랜잭션 커밋 #1]

        L1[LLM 호출 - 트랜잭션 외부]

        T3[트랜잭션 시작]
        S3[ANSWER_METRIC 저장]
        U2[Answer 피드백 업데이트]
        U3[상태 업데이트: COMPLETED]
        T3E[트랜잭션 커밋 #2]

        E2[완료 이벤트 발행]
    end

    T1 --> V1 --> S1 --> S2 --> T1E --> E1
    E1 -.->|Kafka| C1
    C1 --> T2 --> U1 --> T2E1 --> L1 --> T3
    T3 --> S3 --> U2 --> U3 --> T3E --> E2

    style L1 fill:#ffeb3b,stroke:#fbc02d
```

**핵심 원칙:**

1. **외부 호출은 트랜잭션 외부에서 수행**
   - LLM, FCM, STT 등 외부 API 호출은 DB 트랜잭션에 포함하지 않음
   - 외부 호출 타임아웃으로 인한 트랜잭션 장애 방지

2. **상태 업데이트는 별도 트랜잭션으로 분리**
   - PROCESSING 상태는 외부 호출 전 커밋
   - 결과 저장은 외부 호출 완료 후 새 트랜잭션에서 수행

3. **이벤트 발행은 트랜잭션 커밋 후 수행**
   - Transactional Outbox 패턴 적용 가능
   - 또는 트랜잭션 커밋 후 이벤트 발행

---

### 멱등성 (Idempotency) 보장

```java
/**
 * 멱등성 보장을 위한 추상 클래스
 */
public abstract class IdempotentEventWorker<T extends BaseEvent> {

    private final RedisTemplate<String, String> redisTemplate;
    private static final String PROCESSED_KEY_PREFIX = "event:processed:";
    private static final Duration IDEMPOTENCY_TTL = Duration.ofHours(24);

    /**
     * 이벤트 처리 (멱등성 보장)
     */
    public final void processWithIdempotency(T event) {
        String idempotencyKey = PROCESSED_KEY_PREFIX + event.getEventId();

        // 1. 이미 처리된 이벤트인지 확인
        Boolean isNew = redisTemplate.opsForValue()
            .setIfAbsent(idempotencyKey, "processing", IDEMPOTENCY_TTL);

        if (Boolean.FALSE.equals(isNew)) {
            log.info("Event already processed: eventId={}", event.getEventId());
            return;
        }

        try {
            // 2. 실제 처리
            process(event);

            // 3. 처리 완료 마킹
            redisTemplate.opsForValue().set(idempotencyKey, "completed", IDEMPOTENCY_TTL);

        } catch (Exception e) {
            // 4. 실패 시 키 삭제 (재시도 허용)
            redisTemplate.delete(idempotencyKey);
            throw e;
        }
    }

    protected abstract void process(T event);
}
```

**멱등성 보장 레벨:**

| 작업 | 멱등성 보장 방식 | 설명 |
|------|------------------|------|
| AI 피드백 생성 | eventId + DB 상태 체크 | 이미 COMPLETED면 스킵 |
| 알림 발송 | eventId + Redis 중복 체크 | 24시간 내 동일 이벤트 스킵 |
| STT 변환 | answerId + transcription 존재 여부 | 이미 변환됐으면 스킵 |
| 상태 업데이트 | Optimistic Lock (version) | 버전 충돌 시 재조회 후 재시도 |

---

## **장애 복구 및 모니터링**

### 재시도 정책

```java
/**
 * 재시도 정책 설정
 */
@Configuration
public class RetryConfig {

    @Bean
    public RetryTemplate feedbackRetryTemplate() {
        return RetryTemplate.builder()
            .maxAttempts(3)
            .exponentialBackoff(
                Duration.ofMinutes(1),      // 초기 대기
                2.0,                         // 배수
                Duration.ofMinutes(30)       // 최대 대기
            )
            .retryOn(RetryableException.class)
            .notRetryOn(PermanentException.class)
            .withListener(new RetryMetricsListener())
            .build();
    }
}

/**
 * 재시도 가능 여부 판단
 */
public class ExceptionClassifier {

    private static final Set<Class<? extends Exception>> RETRYABLE = Set.of(
        LLMTimeoutException.class,
        LLMRateLimitException.class,
        FCMTemporaryFailureException.class,
        STTServiceUnavailableException.class,
        SocketTimeoutException.class,
        ConnectException.class
    );

    private static final Set<Class<? extends Exception>> PERMANENT = Set.of(
        LLMInvalidRequestException.class,
        FCMInvalidTokenException.class,
        InvalidFileFormatException.class,
        QuestionNotFoundException.class
    );

    public static boolean isRetryable(Exception e) {
        return RETRYABLE.stream().anyMatch(c -> c.isInstance(e));
    }
}
```

### 재시도 흐름

```
1차 시도 (즉시) → 실패
    ↓
1차 재시도 (1분 후) → 실패
    ↓
2차 재시도 (5분 후) → 실패
    ↓
3차 재시도 (30분 후) → 실패
    ↓
DLQ 이동 + 알림 발송
```

### Dead Letter Queue (DLQ) 처리

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class DLQProcessor {

    private final KafkaTemplate<String, Object> kafkaTemplate;
    private final AlertService alertService;
    private final DLQRepository dlqRepository;

    /**
     * DLQ로 메시지 이동
     */
    public void moveToDeadLetterQueue(Object event, Exception error, String originalTopic) {
        DLQMessage dlqMessage = DLQMessage.builder()
            .originalTopic(originalTopic)
            .originalEvent(serializeEvent(event))
            .errorMessage(error.getMessage())
            .errorStackTrace(getStackTrace(error))
            .failedAt(Instant.now())
            .retryCount(extractRetryCount(event))
            .build();

        // 1. DLQ 토픽으로 발행
        String dlqTopic = "qfeed.dlq." + extractDomain(originalTopic);
        kafkaTemplate.send(dlqTopic, dlqMessage);

        // 2. DB에 기록 (추적용)
        dlqRepository.save(dlqMessage.toEntity());

        // 3. 관리자 알림
        if (isCriticalEvent(event)) {
            alertService.sendCriticalAlert(
                "DLQ 메시지 발생",
                String.format("Topic: %s, Error: %s", originalTopic, error.getMessage())
            );
        }

        log.error("Message moved to DLQ: topic={}, error={}",
                  originalTopic, error.getMessage());
    }

    /**
     * DLQ 메시지 재처리 (관리자 수동 트리거)
     */
    @Transactional
    public void reprocessDLQMessage(Long dlqMessageId) {
        DLQMessageEntity entity = dlqRepository.findById(dlqMessageId)
            .orElseThrow(() -> new NotFoundException("DLQ message not found"));

        // 원본 토픽으로 재발행
        kafkaTemplate.send(entity.getOriginalTopic(),
                          deserializeEvent(entity.getOriginalEvent()));

        // 재처리 완료 마킹
        entity.markAsReprocessed();
        dlqRepository.save(entity);

        log.info("DLQ message reprocessed: id={}", dlqMessageId);
    }
}
```

### DLQ 관리 API

```java
@RestController
@RequestMapping("/admin/api/v1/dlq")
@RequiredArgsConstructor
public class DLQAdminController {

    private final DLQProcessor dlqProcessor;
    private final DLQRepository dlqRepository;

    /**
     * DLQ 메시지 목록 조회
     */
    @GetMapping
    public ApiResponse<Page<DLQMessageResponse>> getDLQMessages(
            @RequestParam(required = false) String topic,
            @RequestParam(required = false) DLQStatus status,
            Pageable pageable) {
        return ApiResponse.success(dlqRepository.findByFilters(topic, status, pageable)
            .map(DLQMessageResponse::from));
    }

    /**
     * DLQ 메시지 재처리
     */
    @PostMapping("/{messageId}/reprocess")
    public ApiResponse<Void> reprocessMessage(@PathVariable Long messageId) {
        dlqProcessor.reprocessDLQMessage(messageId);
        return ApiResponse.success();
    }

    /**
     * DLQ 메시지 일괄 재처리
     */
    @PostMapping("/batch-reprocess")
    public ApiResponse<BatchReprocessResponse> batchReprocess(
            @RequestBody BatchReprocessRequest request) {
        int processed = dlqProcessor.batchReprocess(request.getMessageIds());
        return ApiResponse.success(new BatchReprocessResponse(processed));
    }
}
```

---

### 모니터링 메트릭

```java
@Component
@RequiredArgsConstructor
public class AsyncMetrics {

    private final MeterRegistry meterRegistry;

    // 이벤트 처리 카운터
    private Counter processedEvents(String topic, String status) {
        return Counter.builder("qfeed.async.events.processed")
            .tag("topic", topic)
            .tag("status", status)  // success, failed, retried
            .register(meterRegistry);
    }

    // 처리 시간 히스토그램
    private Timer processingTime(String topic) {
        return Timer.builder("qfeed.async.processing.duration")
            .tag("topic", topic)
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(meterRegistry);
    }

    // 큐 깊이 게이지
    private Gauge queueDepth(String topic) {
        return Gauge.builder("qfeed.async.queue.depth",
                () -> getKafkaLag(topic))
            .tag("topic", topic)
            .register(meterRegistry);
    }

    // DLQ 카운터
    private Counter dlqCounter(String topic) {
        return Counter.builder("qfeed.async.dlq.count")
            .tag("topic", topic)
            .register(meterRegistry);
    }

    // LLM 호출 메트릭
    private Timer llmLatency() {
        return Timer.builder("qfeed.llm.latency")
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(meterRegistry);
    }
}
```

### 핵심 모니터링 지표

| 카테고리 | 메트릭 | 임계값 | 알림 조건 |
|----------|--------|--------|-----------|
| **처리량** | events.processed.rate | - | - |
| **지연시간** | processing.duration.p95 | 5s | > 10s |
| **성공률** | events.success.rate | 99% | < 95% |
| **큐 깊이** | queue.depth | 1000 | > 5000 |
| **DLQ 건수** | dlq.count.rate | 0 | > 10/min |
| **LLM 지연** | llm.latency.p95 | 10s | > 30s |
| **Worker 상태** | worker.health | UP | DOWN |

### 알림 정책

```yaml
# Prometheus AlertManager 룰 예시
groups:
  - name: qfeed-async
    rules:
      # 높은 실패율 알림
      - alert: HighEventFailureRate
        expr: |
          sum(rate(qfeed_async_events_processed{status="failed"}[5m]))
          / sum(rate(qfeed_async_events_processed[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "이벤트 실패율 5% 초과"
          description: "최근 5분간 이벤트 실패율이 {{ $value | humanizePercentage }}입니다."

      # 큐 적체 알림
      - alert: KafkaConsumerLag
        expr: kafka_consumer_lag > 5000
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Kafka Consumer Lag 증가"
          description: "Topic {{ $labels.topic }}의 lag이 {{ $value }}건입니다."

      # DLQ 메시지 발생 알림
      - alert: DLQMessageAccumulating
        expr: increase(qfeed_async_dlq_count[1h]) > 10
        labels:
          severity: warning
        annotations:
          summary: "DLQ 메시지 누적"
          description: "최근 1시간 동안 {{ $value }}건의 DLQ 메시지가 발생했습니다."

      # LLM 응답 지연 알림
      - alert: LLMHighLatency
        expr: histogram_quantile(0.95, qfeed_llm_latency_bucket) > 30
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "LLM 응답 지연"
          description: "LLM P95 응답 시간이 {{ $value }}초입니다."

      # Worker 다운 알림
      - alert: WorkerDown
        expr: up{job="feedback-worker"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Worker 서비스 다운"
          description: "{{ $labels.instance }}가 응답하지 않습니다."
```

---

## **Consumer Group 및 확장 전략**

### Consumer Group 설계

```yaml
consumer-groups:
  # AI 피드백 처리
  feedback-worker-group:
    topics:
      - qfeed.answer.submitted
    instances: 3
    max-poll-records: 10
    max-poll-interval-ms: 300000  # 5분 (LLM 호출 시간 고려)

  # STT 처리
  stt-worker-group:
    topics:
      - qfeed.media.audio-uploaded
    instances: 2
    max-poll-records: 5
    max-poll-interval-ms: 180000  # 3분

  # TTS 처리
  tts-worker-group:
    topics:
      - qfeed.media.tts-requested
    instances: 2
    max-poll-records: 20
    max-poll-interval-ms: 60000  # 1분

  # 알림 발송
  notification-worker-group:
    topics:
      - qfeed.notification.requested
      - qfeed.notification.campaign-triggered
    instances: 4
    max-poll-records: 100
    max-poll-interval-ms: 60000
```

### 확장 시나리오

```
Phase 1 (1,000 DAU):
├── API 서버: 2대
├── Kafka: 3-broker 클러스터
├── Feedback Worker: 2대
├── Notification Worker: 2대
└── 기타 Worker: 각 1대

Phase 2 (10,000 DAU):
├── API 서버: 4대
├── Kafka: 5-broker 클러스터
├── Feedback Worker: 5대 (파티션 6개)
├── Notification Worker: 6대 (파티션 6개)
└── 기타 Worker: 각 2대

Phase 3 (100,000 DAU):
├── API 서버: Auto-scaling (8-16대)
├── Kafka: 7-broker 클러스터 + 파티션 증설
├── Feedback Worker: Auto-scaling (10-20대)
├── Notification Worker: Auto-scaling (10-20대)
└── 기타 Worker: Auto-scaling
```

---

## **배치 처리 설계**

### 세션 타임아웃 배치

```java
@Component
@Slf4j
@RequiredArgsConstructor
public class SessionTimeoutScheduler {

    private final SessionRepository sessionRepository;
    private static final int TIMEOUT_MINUTES = 10;
    private static final int BATCH_SIZE = 100;

    /**
     * 10분마다 타임아웃 세션 처리
     */
    @Scheduled(fixedRate = 600000)  // 10분
    @SchedulerLock(name = "sessionTimeout", lockAtMostFor = "9m")
    public void processTimeoutSessions() {
        Instant cutoff = Instant.now().minus(TIMEOUT_MINUTES, ChronoUnit.MINUTES);
        int totalProcessed = 0;

        while (true) {
            List<Session> timeoutSessions = sessionRepository
                .findByStatusAndUpdatedAtBefore(
                    SessionStatus.IN_PROGRESS,
                    cutoff,
                    PageRequest.of(0, BATCH_SIZE)
                );

            if (timeoutSessions.isEmpty()) {
                break;
            }

            for (Session session : timeoutSessions) {
                try {
                    session.timeout();
                    sessionRepository.save(session);
                    totalProcessed++;

                    log.info("Session timed out: sessionId={}", session.getId());
                } catch (Exception e) {
                    log.error("Failed to timeout session: sessionId={}",
                             session.getId(), e);
                }
            }
        }

        log.info("Session timeout batch completed: processed={}", totalProcessed);
    }
}
```

### 캠페인 발송 스케줄러

```java
@Component
@Slf4j
@RequiredArgsConstructor
public class CampaignScheduler {

    private final CampaignRepository campaignRepository;
    private final EventPublisher eventPublisher;

    /**
     * 1분마다 예약된 캠페인 실행
     */
    @Scheduled(fixedRate = 60000)
    @SchedulerLock(name = "campaignTrigger", lockAtMostFor = "55s")
    public void triggerScheduledCampaigns() {
        Instant now = Instant.now();

        List<Campaign> scheduledCampaigns = campaignRepository
            .findByStatusAndScheduledAtBefore(CampaignStatus.SCHEDULED, now);

        for (Campaign campaign : scheduledCampaigns) {
            try {
                // 캠페인 상태 업데이트
                campaign.start();
                campaignRepository.save(campaign);

                // 캠페인 트리거 이벤트 발행
                eventPublisher.publish(
                    "qfeed.notification.campaign-triggered",
                    CampaignTriggeredEvent.from(campaign)
                );

                log.info("Campaign triggered: campaignId={}, targetCount={}",
                         campaign.getId(), campaign.getTargetCount());

            } catch (Exception e) {
                log.error("Failed to trigger campaign: campaignId={}",
                         campaign.getId(), e);
            }
        }
    }
}
```

---

## **사용 기술**

| 항목 | 선택 | 비고 |
|------|------|------|
| **메시지 브로커** | Apache Kafka 3.x | 이벤트 기반 아키텍처, DW 확장성 |
| **Consumer Framework** | Spring Kafka | Spring Boot 통합 |
| **스케줄링** | ShedLock + Spring Scheduler | 분산 환경 단일 실행 보장 |
| **멱등성 캐시** | Redis | 24시간 TTL 이벤트 중복 체크 |
| **모니터링** | Prometheus + Grafana | 메트릭 수집 및 시각화 |
| **알림** | Prometheus AlertManager | 임계값 기반 알림 |
| **로깅** | ELK Stack | 분산 로그 수집 및 검색 |
| **추적** | Jaeger / Zipkin | 분산 트레이싱 |

---

# **이외 고려사항들 (Other Considerations)**

## 성능 (Performance)

### 목표 SLA

```
이벤트 발행 지연: < 100ms
Consumer Lag: < 1,000건 (정상 시)
AI 피드백 완료: 평균 30초, P95 60초
알림 발송: 평균 2초, P95 5초
STT 변환: 평균 10초, P95 30초
TTS 생성: 평균 3초, P95 10초
```

### 처리량 목표

```
Peak 시간대 (20:00-22:00):
├── 답변 제출: 100 req/min
├── AI 피드백 생성: 100 events/min
├── 알림 발송: 500 events/min
└── 전체 이벤트: 1,000 events/min
```

---

## 보안 (Security)

- **이벤트 페이로드 암호화**: 민감 정보(답변 내용) 암호화
- **Topic ACL**: Producer/Consumer별 권한 분리
- **네트워크 격리**: Kafka는 내부 네트워크에서만 접근
- **감사 로그**: 모든 이벤트 처리 이력 기록

---

## 운영 안정성 (Reliability)

### 장애 시나리오 및 대응

| 장애 유형 | 영향 | 대응 방안 |
|----------|------|-----------|
| **Kafka 브로커 장애** | 이벤트 발행/소비 지연 | 3-broker 클러스터, replication-factor 3 |
| **Worker 장애** | 이벤트 처리 지연 | Consumer Group 자동 리밸런싱 |
| **LLM API 장애** | AI 피드백 지연 | 재시도 + DLQ + 폴백 메시지 |
| **FCM 장애** | 푸시 알림 실패 | 재시도 + 인앱 알림 보장 |
| **Redis 장애** | 멱등성 체크 불가 | DB 폴백 체크 |

### 복구 절차

```
1. Worker 장애 복구:
   - Kubernetes가 자동 재시작
   - Consumer Group 리밸런싱으로 자동 복구
   - 처리 중이던 메시지는 재처리됨 (멱등성 보장)

2. Kafka 장애 복구:
   - 브로커 재시작 시 자동 복구
   - 파티션 리더 선출 자동 진행
   - 컨슈머 리밸런싱 후 재개

3. DLQ 메시지 처리:
   - 관리자 확인 후 원인 분석
   - 수정 후 일괄 재처리 또는 수동 처리
```

---

# **함께 논의하고 싶은 내용 (Open Questions)**

### 1. Transactional Outbox 패턴 도입

**질문**: DB 트랜잭션과 이벤트 발행의 원자성을 보장하기 위해 Outbox 패턴을 도입할 것인가?

**현재 방식**:
- 트랜잭션 커밋 후 이벤트 발행
- 커밋 후 발행 실패 시 이벤트 유실 가능

**Outbox 패턴**:
```
1. DB 트랜잭션 내에서 OUTBOX 테이블에 이벤트 저장
2. 별도 프로세스가 OUTBOX → Kafka 발행
3. 발행 완료 후 OUTBOX 레코드 삭제
```

**논의 포인트**:
- 복잡도 증가 vs 이벤트 유실 방지
- Debezium CDC 활용 여부

### 2. Event Schema Registry 도입

**질문**: Kafka Schema Registry를 도입하여 이벤트 스키마를 관리할 것인가?

**장점**:
- 스키마 버전 관리
- 하위 호환성 검증
- Producer-Consumer 간 계약 보장

**단점**:
- 추가 인프라 운영 부담
- 초기 학습 비용

### 3. 우선순위 기반 처리

**질문**: 이벤트에 우선순위를 부여하여 중요한 작업을 먼저 처리할 것인가?

**예시**:
- HIGH: 실전 모드 AI 피드백 (사용자 대기 중)
- NORMAL: 연습 모드 AI 피드백
- LOW: 통계 집계, 로그 처리

**구현 방안**:
- 별도 토픽 분리 (`feedback-high`, `feedback-normal`)
- 또는 헤더 기반 필터링

---

# **용어 정의 (Glossary)**

### 이벤트 기반 아키텍처 용어

- **Event**: 시스템에서 발생한 의미 있는 상태 변경
- **Producer**: 이벤트를 발행하는 컴포넌트
- **Consumer**: 이벤트를 구독하여 처리하는 컴포넌트
- **Topic**: Kafka에서 이벤트가 저장되는 논리적 채널
- **Partition**: Topic 내의 병렬 처리 단위
- **Consumer Group**: 동일 이벤트를 처리하는 Consumer 그룹

### 장애 처리 용어

- **DLQ (Dead Letter Queue)**: 처리 실패한 메시지를 저장하는 별도 큐
- **Retry**: 일시적 실패 시 재시도
- **Backoff**: 재시도 간격을 점진적으로 늘리는 전략
- **Idempotency**: 동일 작업을 여러 번 수행해도 결과가 같은 특성
- **At-least-once**: 최소 1회 이상 전달 보장 (중복 가능)
- **Exactly-once**: 정확히 1회 전달 보장

### 모니터링 용어

- **Consumer Lag**: 발행된 이벤트 대비 처리되지 않은 이벤트 수
- **Throughput**: 단위 시간당 처리량
- **Latency**: 이벤트 발행부터 처리 완료까지 소요 시간
- **P95/P99**: 상위 5%/1%를 제외한 최대 응답 시간

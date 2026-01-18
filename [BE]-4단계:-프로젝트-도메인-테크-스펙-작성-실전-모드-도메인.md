# **배경 (Background)**

- **프로젝트 목표 (Objective):** 실전 면접 환경을 시뮬레이션하여 사용자의 **면접 실전 감각을 30% 향상**시키고 **AI 면접관과의 상호작용을 통한 답변 완성도를 25% 개선**하여 실제 면접 합격률 제고에 기여한다.
    - **핵심 결과 1**: 실전 모드 완료율 70% 달성 (세션 시작 대비 완료)
    - **핵심 결과 2**: 꼬리질문 대응률 85% 달성 (depth 2까지 답변 완료)
    - **핵심 결과 3**: 영상 녹화 활용률 60% 달성 (셀프 모니터링 참여)
    - **핵심 결과 4**: 실전 모드 재방문률 40% 달성 (7일 이내 재시도)
- **문제 정의 (Problem):**

    **비즈니스 문제**

    - **실전 감각 부족**: 연습 모드는 답변 작성에 집중하지만, 실제 면접처럼 시간 압박과 꼬리질문 대응 연습 부재
    - **일방향 학습의 한계**: 질문 → 답변 → 피드백 구조만으로는 면접관과의 상호작용 경험 부족
    - **자기 모니터링 어려움**: 본인의 답변 태도, 말투, 시간 배분을 객관적으로 확인할 수단 없음
    - **개인화 질문 수요**: 포트폴리오 기반 질문은 실제 면접에서 높은 빈도로 출현하나, 준비 수단 부족

    **기술적 문제**

    - **꼬리질문 생성 복잡도**: 이전 답변 컨텍스트를 유지하며 최대 depth 3까지 자연스러운 질문 생성 필요
    - **영상 처리 부하**: 사용자별 영상 녹화 파일 저장 및 스트리밍 인프라 설계 필요
    - **포트폴리오 파싱**: PDF/이미지에서 핵심 정보 추출 후 LLM 컨텍스트로 전환하는 전처리 파이프라인 구축
- **가설 (Hypothesis):** **TTS 기반 AI 면접관**과 **컨텍스트 기반 꼬리질문** **영상 녹화 기능**을 결합하여 실제 면접과 유사한 환경을 제공하면 사용자의 **실전 대응 능력**과 **자기 모니터링 역량**이 향상되어 실제 면접 합격률이 증가할 것이다.

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

### 1. AI 면접관 얼굴/아바타 렌더링

- **이유**: V2 범위는 음성 기반 면접관으로 제한, 시각적 요소는 V3 이후 검토
- **향후 계획**: 3D 아바타 또는 면접관 페르소나 비디오 추가
- **현재 지원**: TTS 음성만

### 2. 실시간 AI 피드백 (답변 중 중단/개입)

- **이유**: 답변 제출 후 백그라운드 분석으로 처리
- **향후 계획**: WebSocket 기반 실시간 피드백
- **현재 지원**: 답변 완료 후 키워드 체크 + AI 상세 피드백

### 3. 비언어 분석 (표정, 시선, 제스처)

- **이유**: 기술 난이도 높고 3개월 내 안정화 어려움
- **향후 계획**: Computer Vision 모델 통합
- **현재 지원**: 영상 녹화 후 셀프 모니터링만

### 4. 다국어 지원

- **이유**: 초기 타겟은 한국어 면접 준비생
- **향후 계획**: 영어 면접 모드 추가
- **현재 지원**: 한국어만

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 추상화 클래스 다이어그램

```mermaid
classDiagram
  class InterviewSessionController {
    +createSession(SessionCreateRequest): ApiResponse~SessionCreateResponse~
    +submitAnswer(String sessionId, AnswerSubmitRequest): ApiResponse~AnswerSubmitResponse~
    +getFollowUpQuestion(String sessionId, Long answerId, Integer depth): ApiResponse~FollowUpQuestionResponse~
    +updateSessionStatus(String sessionId, SessionStatusUpdateRequest): ApiResponse~SessionStatusUpdateResponse~
    +getAnswers(AnswerListRequest): ApiResponse~AnswerListResponse~
    +getAnswerDetail(Long answerId, List~String~ expand): ApiResponse~AnswerDetailResponse~
    +getFeedback(Long answerId): ApiResponse~FeedbackResponse~
  }

  class SessionApplicationService {
    +createSession(Long accountId, SessionCreateRequest): SessionCreateResponse
    +submitAnswer(String sessionId, Long accountId, AnswerSubmitRequest): AnswerSubmitResponse
    +generateFollowUpQuestion(String sessionId, Long accountId, Long answerId, Integer depth): FollowUpQuestionResponse
    +updateSessionStatus(String sessionId, Long accountId, SessionStatus status): SessionStatusUpdateResponse
    +getAnswers(Long accountId, AnswerListRequest): AnswerListResponse
    +getAnswerDetail(Long accountId, Long answerId, List~String~ expand): AnswerDetailResponse
    +getFeedback(Long accountId, Long answerId): FeedbackResponse
  }

  class SessionDomainService {
    +createSession(Long accountId, SessionMode mode, SessionSettings settings): Session
    +validateSessionOwnership(Session session, Long accountId): void
    +validateActiveSessionLimit(Long accountId): void
    +transitionStatus(Session session, SessionStatus nextStatus): void
    +canGenerateFollowUpQuestion(Session session, Integer currentDepth): boolean
    +isTerminalStatus(SessionStatus status): boolean
  }

  class QuestionDomainService {
    +selectInitialQuestions(List~QuestionType~ types, Integer count): List~Question~
    +generateFollowUpQuestion(Answer answer, Integer depth): Question
    +buildFollowUpPrompt(Answer answer, Integer depth): String
  }

  class AnswerDomainService {
    +createAnswer(Session session, Question question, String answerText, String videoUrl): Answer
    +extractKeywords(Answer answer): List~KeywordCheckResponse~
    +validateAnswerOwnership(Answer answer, Long accountId): void
    +checkDuplicateAnswer(Session session, Question question): void
  }

  class FeedbackDomainService {
    +getFeedbackStatus(Long answerId): FeedbackStatus
    +getFeedbackDetail(Long answerId): FeedbackDetailResponse
    +publishFeedbackEvent(Long answerId): void
  }

  class VideoProcessingService {
    +uploadVideo(MultipartFile file, String sessionId): VideoUploadResult
    +generateThumbnail(String videoUrl): String
    +validateVideoFile(MultipartFile file): void
  }

  class TTSService {
    +generateAudio(String text): String
    +getCachedAudio(Long questionId): String
  }

  class LLMService {
    +generateFollowUpQuestion(String prompt): String
    +generateFeedback(String answerText, Long questionId): FeedbackResult
  }

  class SessionRepository {
    +save(Session session): Session
    +findById(String sessionId): Optional~Session~
    +countByAccountIdAndStatusIn(Long accountId, List~SessionStatus~ statuses): Long
    +findByAccountIdAndStatusIn(Long accountId, List~SessionStatus~ statuses): List~Session~
  }

  class QuestionRepository {
    +findById(Long questionId): Optional~Question~
    +findByTypeIn(List~QuestionType~ types, Pageable pageable): List~Question~
    +save(Question question): Question
  }

  class AnswerRepository {
    +save(Answer answer): Answer
    +findById(Long answerId): Optional~Answer~
    +findByAccountIdAndFilters(Long accountId, AnswerListRequest request, Pageable pageable): Page~Answer~
    +existsBySessionIdAndQuestionId(String sessionId, Long questionId): boolean
  }

  class AnswerMetricRepository {
    +findByAnswerId(Long answerId): List~AnswerMetric~
    +saveAll(List~AnswerMetric~ metrics): List~AnswerMetric~
  }

  class Session {
    -String sessionId
    -Long accountId
    -SessionMode mode
    -SessionStatus status
    -Integer currentDepth
    -Instant createdAt
    -Instant updatedAt
    +transitionTo(SessionStatus nextStatus): void
    +isOwner(Long accountId): boolean
    +isActive(): boolean
  }

  class Question {
    -Long questionId
    -Long categoryId
    -String title
    -String content
    -Integer depth
    +isFollowUp(): boolean
  }

  class Answer {
    -Long answerId
    -String sessionId
    -Long questionId
    -Long accountId
    -String answerText
    -String videoUrl
    -Instant createdAt
    +isOwner(Long accountId): boolean
  }

  class AnswerMetric {
    -Long answerId
    -Long metricId
    -Integer score
  }

  InterviewSessionController --> SessionApplicationService

  SessionApplicationService --> SessionDomainService
  SessionApplicationService --> QuestionDomainService
  SessionApplicationService --> AnswerDomainService
  SessionApplicationService --> FeedbackDomainService
  SessionApplicationService --> VideoProcessingService
  SessionApplicationService --> TTSService
  SessionApplicationService --> LLMService

  SessionApplicationService --> SessionRepository
  SessionApplicationService --> QuestionRepository
  SessionApplicationService --> AnswerRepository
  SessionApplicationService --> AnswerMetricRepository

  SessionDomainService --> SessionRepository
  AnswerDomainService --> AnswerRepository
  QuestionDomainService --> QuestionRepository
  QuestionDomainService --> LLMService
  FeedbackDomainService --> AnswerMetricRepository
  FeedbackDomainService --> LLMService
```

**구현 상세:**

### Controller 계층
- `InterviewSessionController`
    - 요청을 DTO로 역직렬화하고 **형식 검증(Bean Validation)** 후 Application Service로 위임
    - 인증 정보에서 `accountId` 추출하여 Service로 전달
    - HTTP 상태 코드 결정 (200, 202, 400, 403, 404, 409)

### Application Service 계층
- `SessionApplicationService`
    - **유스케이스 오케스트레이션** 담당 (트랜잭션 경계)
    - 세션 생성: 활성 세션 제한 확인 → 세션 생성 → 초기 질문 선정 → TTS 생성
    - 답변 제출: 소유권 확인 → 비디오 업로드 → 답변 저장 → 키워드 추출 → AI 피드백 이벤트 발행
    - 꼬리질문 생성: depth 검증 → LLM 호출 → TTS 생성 → 질문 저장
    - 상태 변경: 소유권 확인 → 상태 전이 규칙 검증 → 상태 업데이트

### Domain Service 계층
- `SessionDomainService`
    - 세션 생성 규칙 및 **상태 전이 규칙** 캡슐화
    - 허용 전이: READY→IN_PROGRESS, READY→CANCELED, IN_PROGRESS→COMPLETED/CANCELED/TIMEOUT
    - 사용자당 활성 세션(READY/IN_PROGRESS) 1개 제한 검증
    - 꼬리질문 생성 가능 여부 판단 (depth ≤ 3)

- `QuestionDomainService`
    - 질문 선정 및 생성 로직 담당
    - 질문 타입별 초기 질문 선정 (랜덤 또는 가중치 기반)
    - 답변 기반 꼬리질문 생성 (LLM 프롬프트 구성)

- `AnswerDomainService`
    - 답변 생성 및 키워드 추출 로직 담당
    - 답변 저장 및 영상 URL 연결
    - 핵심 키워드 즉시 추출 (동기 처리)
    - 중복 답변 방지 검증

- `FeedbackDomainService`
    - AI 피드백 상태 조회 및 상세 조회
    - Kafka 이벤트 발행 (비동기 피드백 생성)

### Infrastructure Service 계층
- `VideoProcessingService`: 비디오 업로드, 썸네일 생성, 파일 검증
- `TTSService`: 텍스트→음성 변환, 캐싱
- `LLMService`: 꼬리질문 생성, AI 피드백 생성

### Entity/VO
- `Session`: 세션 상태 관리, 소유권 확인, 활성 상태 판단
- `Question`: 질문 정보, 꼬리질문 여부 판단
- `Answer`: 답변 정보, 소유권 확인
- `AnswerMetric`: 평가 지표별 점수 (0-100)

### Service 계층 상세 시그니처

#### SessionApplicationService

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class SessionApplicationService {

    /**
     * 실전 모드 세션 생성
     * @throws ConcurrentSessionException 이미 활성 세션이 존재하는 경우 (409)
     */
    @Transactional
    public SessionCreateResponse createSession(Long accountId, SessionCreateRequest request)
            throws ConcurrentSessionException;

    /**
     * 답변 제출
     * @throws SessionNotFoundException 세션이 존재하지 않는 경우 (404)
     * @throws SessionAccessDeniedException 본인 세션이 아닌 경우 (403)
     * @throws InvalidSessionStatusException 세션 상태가 IN_PROGRESS가 아닌 경우 (400)
     * @throws DuplicateAnswerException 동일 질문에 대한 중복 답변인 경우 (409)
     */
    @Transactional
    public AnswerSubmitResponse submitAnswer(String sessionId, Long accountId, AnswerSubmitRequest request)
            throws SessionNotFoundException, SessionAccessDeniedException,
                   InvalidSessionStatusException, DuplicateAnswerException;

    /**
     * 꼬리질문 생성
     * @throws SessionNotFoundException 세션이 존재하지 않는 경우 (404)
     * @throws SessionAccessDeniedException 본인 세션이 아닌 경우 (403)
     * @throws InvalidSessionStatusException 세션 상태가 IN_PROGRESS가 아닌 경우 (400)
     * @throws AnswerNotFoundException 답변이 존재하지 않는 경우 (404)
     * @throws MaxDepthExceededException 최대 depth를 초과한 경우 (400)
     */
    @Transactional
    public FollowUpQuestionResponse generateFollowUpQuestion(
            String sessionId, Long accountId, Long answerId, Integer depth)
            throws SessionNotFoundException, SessionAccessDeniedException,
                   InvalidSessionStatusException, AnswerNotFoundException, MaxDepthExceededException;

    /**
     * 세션 상태 변경
     * @throws SessionNotFoundException 세션이 존재하지 않는 경우 (404)
     * @throws SessionAccessDeniedException 본인 세션이 아닌 경우 (403)
     * @throws InvalidStatusTransitionException 허용되지 않는 상태 전이인 경우 (400)
     */
    @Transactional
    public SessionStatusUpdateResponse updateSessionStatus(
            String sessionId, Long accountId, SessionStatus status)
            throws SessionNotFoundException, SessionAccessDeniedException, InvalidStatusTransitionException;

    /**
     * 답변 목록 조회 (본인 답변만)
     */
    public AnswerListResponse getAnswers(Long accountId, AnswerListRequest request);

    /**
     * 답변 상세 조회
     * @throws AnswerNotFoundException 답변이 존재하지 않는 경우 (404)
     * @throws AnswerAccessDeniedException 본인 답변이 아닌 경우 (403)
     */
    public AnswerDetailResponse getAnswerDetail(Long accountId, Long answerId, List<String> expand)
            throws AnswerNotFoundException, AnswerAccessDeniedException;

    /**
     * AI 피드백 조회
     * @throws AnswerNotFoundException 답변이 존재하지 않는 경우 (404)
     * @throws AnswerAccessDeniedException 본인 답변이 아닌 경우 (403)
     */
    public FeedbackResponse getFeedback(Long accountId, Long answerId)
            throws AnswerNotFoundException, AnswerAccessDeniedException;
}
```

#### SessionDomainService

```java
@Service
@RequiredArgsConstructor
public class SessionDomainService {

    private static final int MAX_ACTIVE_SESSIONS = 1;
    private static final int MAX_FOLLOW_UP_DEPTH = 3;

    /**
     * 새 세션 생성
     * @return 생성된 Session 엔티티
     */
    public Session createSession(Long accountId, SessionMode mode, SessionSettings settings);

    /**
     * 세션 소유권 검증
     * @throws SessionAccessDeniedException 본인 세션이 아닌 경우
     */
    public void validateSessionOwnership(Session session, Long accountId)
            throws SessionAccessDeniedException;

    /**
     * 활성 세션 제한 검증 (사용자당 1개)
     * @throws ConcurrentSessionException 이미 활성 세션이 존재하는 경우
     */
    public void validateActiveSessionLimit(Long accountId)
            throws ConcurrentSessionException;

    /**
     * 세션 상태 전이
     * @throws InvalidStatusTransitionException 허용되지 않는 상태 전이인 경우
     */
    public void transitionStatus(Session session, SessionStatus nextStatus)
            throws InvalidStatusTransitionException;

    /**
     * 꼬리질문 생성 가능 여부 확인
     * @return depth가 MAX_FOLLOW_UP_DEPTH 이하인 경우 true
     */
    public boolean canGenerateFollowUpQuestion(Session session, Integer currentDepth);

    /**
     * 종료 상태 여부 확인
     * @return COMPLETED, CANCELED, TIMEOUT인 경우 true
     */
    public boolean isTerminalStatus(SessionStatus status);
}
```

#### AnswerDomainService

```java
@Service
@RequiredArgsConstructor
public class AnswerDomainService {

    /**
     * 답변 생성
     * @return 생성된 Answer 엔티티
     */
    public Answer createAnswer(Session session, Question question, String answerText, String videoUrl);

    /**
     * 핵심 키워드 추출 (동기 처리)
     * @return 키워드 체크 결과 목록
     */
    public List<KeywordCheckResponse> extractKeywords(Answer answer);

    /**
     * 답변 소유권 검증
     * @throws AnswerAccessDeniedException 본인 답변이 아닌 경우
     */
    public void validateAnswerOwnership(Answer answer, Long accountId)
            throws AnswerAccessDeniedException;

    /**
     * 중복 답변 검증
     * @throws DuplicateAnswerException 동일 세션에서 동일 질문에 대한 답변이 이미 존재하는 경우
     */
    public void checkDuplicateAnswer(Session session, Question question)
            throws DuplicateAnswerException;
}
```

#### QuestionDomainService

```java
@Service
@RequiredArgsConstructor
public class QuestionDomainService {

    /**
     * 초기 질문 선정
     * @param types 질문 유형 목록 (CS, SYSTEM_DESIGN 등)
     * @param count 선정할 질문 수
     * @return 선정된 질문 목록
     */
    public List<Question> selectInitialQuestions(List<QuestionType> types, Integer count);

    /**
     * 꼬리질문 생성 (LLM 호출)
     * @param answer 부모 답변
     * @param depth 생성할 꼬리질문의 depth
     * @return 생성된 Question 엔티티
     * @throws MaxDepthExceededException depth가 3을 초과하는 경우
     */
    public Question generateFollowUpQuestion(Answer answer, Integer depth)
            throws MaxDepthExceededException;

    /**
     * 꼬리질문 생성용 LLM 프롬프트 구성
     * @return LLM에 전달할 프롬프트 문자열
     */
    public String buildFollowUpPrompt(Answer answer, Integer depth);
}
```

#### FeedbackDomainService

```java
@Service
@RequiredArgsConstructor
public class FeedbackDomainService {

    /**
     * 피드백 처리 상태 조회
     * @return PROCESSING, COMPLETED, FAILED 중 하나
     */
    public FeedbackStatus getFeedbackStatus(Long answerId);

    /**
     * 피드백 상세 조회
     * @return 레이더 차트 점수, 종합 코멘트, 강점/개선점 포함
     */
    public FeedbackDetailResponse getFeedbackDetail(Long answerId);

    /**
     * AI 피드백 생성 이벤트 발행 (Kafka)
     * @param answerId 피드백 생성 대상 답변 ID
     */
    public void publishFeedbackEvent(Long answerId);
}
```

## **데이터베이스 스키마 (ERD)**

```mermaid
erDiagram
    USER_ACCOUNT ||--|{ ANSWER_SESSION : "1:N"
    QUESTION ||--|{ ANSWER : "1:N"
    QUESTION ||--|{ QUESTION_HIER : "1:N"
    ANSWER ||--|{ ANSWER_METRIC : "1:N"
    ANSWER ||--|{ ANSWER_HASHTAG : "1:N"
    METRIC ||--|{ ANSWER_METRIC : "1:N"
    HASHTAG ||--|{ ANSWER_HASHTAG : "1:N"

```

| 테이블명 | 역할 | 주요 컬럼 |
| --- | --- | --- |
| **ANSWER_SESSION** | 세션 관리 (메인 질문 + 꼬리질문 그룹핑) | answer_session_id (UUID), account_id, answer_session_mode, answer_session_status, answer_session_current_depth |
| **ANSWER** | 답변 저장 (텍스트, AI 피드백) | answer_id, question_id, account_id, answer_content, answer_ai_feedback |
| **ANSWER_METRIC** | 평가 지표별 점수 | answer_id, metric_id, answer_metric_score (0-100) |
| **QUESTION** | 질문 정보 | question_id, question_category_id, question_title |
| **QUESTION_HIER** | 꼬리질문 계층 (Nested Sets) | question_hier_id, question_id, question_hier_depth_no, lft, rgt |
| **METRIC** | 평가 지표 정의 | metric_id, metric_nm, metric_desc, metric_use_yn |

## **DDL (Data Definition Language)**

- 테이블 DDL
    
    ```sql
    -- ============================================================================
    -- ANSWER_SESSION: 면접 세션 관리
    -- ============================================================================
    CREATE TABLE ANSWER_SESSION (
        -- PK (UUID)
        answer_session_id VARCHAR(50) PRIMARY KEY,
    
        -- FK
        account_id BIGINT NOT NULL,
    
        -- 비즈니스 컬럼
        answer_session_mode VARCHAR(20) NOT NULL DEFAULT 'REAL_INTERVIEW',
        answer_session_status VARCHAR(20) NOT NULL DEFAULT 'READY',
        answer_session_current_depth INT NOT NULL DEFAULT 1,
    
        -- 메타데이터
        created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
        updated_at TIMESTAMP,
    
        -- 제약조건
        CONSTRAINT chk_session_mode CHECK (answer_session_mode IN (
            'PRACTICE_INTERVIEW', 'REAL_INTERVIEW', 'PORTFOLIO_INTERVIEW'
        )),
        CONSTRAINT chk_session_status CHECK (answer_session_status IN (
            'READY', 'IN_PROGRESS', 'COMPLETED', 'TIMEOUT'
        )),
        CONSTRAINT chk_session_depth CHECK (answer_session_current_depth BETWEEN 1 AND 3)
    );
    
    COMMENT ON TABLE ANSWER_SESSION IS '면접 세션 관리 (메인 질문 + 꼬리질문 그룹핑)';
    COMMENT ON COLUMN ANSWER_SESSION.answer_session_id IS '세션 UUID (PK, API URL 노출용)';
    COMMENT ON COLUMN ANSWER_SESSION.account_id IS '사용자 식별자 (FK: USER_ACCOUNT)';
    COMMENT ON COLUMN ANSWER_SESSION.answer_session_mode IS '세션 모드: PRACTICE_INTERVIEW/REAL_INTERVIEW/PORTFOLIO_INTERVIEW';
    COMMENT ON COLUMN ANSWER_SESSION.answer_session_status IS '세션 상태: READY/IN_PROGRESS/COMPLETED/TIMEOUT';
    COMMENT ON COLUMN ANSWER_SESSION.answer_session_current_depth IS '현재 질문 depth (1=메인, 2=1차꼬리, 3=2차꼬리)';
    
    -- ============================================================================
    -- ANSWER: 사용자 답변 저장
    -- ============================================================================
    CREATE TABLE ANSWER (
        -- PK
        answer_id BIGSERIAL PRIMARY KEY,
    
        -- FK
        question_id BIGINT NOT NULL,
        account_id BIGINT NOT NULL,
        answer_session_id VARCHAR(50),
    
        -- 비즈니스 컬럼
        answer_content TEXT,
        answer_ai_feedback TEXT,
    
        -- 메타데이터
        created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
        updated_at TIMESTAMP,
        deleted_at TIMESTAMP
    );
    
    COMMENT ON TABLE ANSWER IS '사용자 면접 답변 저장';
    COMMENT ON COLUMN ANSWER.answer_id IS '답변 식별자 (PK)';
    COMMENT ON COLUMN ANSWER.question_id IS '질문 식별자 (FK: QUESTION)';
    COMMENT ON COLUMN ANSWER.account_id IS '사용자 식별자 (FK: USER_ACCOUNT)';
    COMMENT ON COLUMN ANSWER.answer_session_id IS '세션 식별자 (FK: ANSWER_SESSION, NULL=독립 답변)';
    COMMENT ON COLUMN ANSWER.answer_content IS '답변 내용 (TEXT)';
    COMMENT ON COLUMN ANSWER.answer_ai_feedback IS 'AI 생성 피드백 (TEXT)';
    COMMENT ON COLUMN ANSWER.deleted_at IS '삭제 일시 (Soft Delete)';
    
    -- ============================================================================
    -- ANSWER_METRIC: 답변 평가 점수 (N:M 관계)
    -- ============================================================================
    CREATE TABLE ANSWER_METRIC (
        -- 복합 PK
        answer_id BIGINT NOT NULL,
        metric_id BIGINT NOT NULL,
    
        -- 비즈니스 컬럼
        answer_metric_score INT NOT NULL,
    
        -- 메타데이터
        created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
        updated_at TIMESTAMP,
    
        -- 제약조건
        PRIMARY KEY (answer_id, metric_id),
        CONSTRAINT chk_metric_score CHECK (answer_metric_score BETWEEN 0 AND 100)
    );
    
    COMMENT ON TABLE ANSWER_METRIC IS '답변 평가 지표별 점수';
    COMMENT ON COLUMN ANSWER_METRIC.answer_id IS '답변 식별자 (FK: ANSWER)';
    COMMENT ON COLUMN ANSWER_METRIC.metric_id IS '평가 지표 식별자 (FK: METRIC)';
    COMMENT ON COLUMN ANSWER_METRIC.answer_metric_score IS '평가 점수 (0-100)';
    
    ```
    
- Index DDL
    
    ```sql
    -- ============================================================================
    -- ANSWER_SESSION 인덱스
    -- ============================================================================
    CREATE INDEX idx_session_account_status
    ON ANSWER_SESSION (account_id, answer_session_status);
    
    CREATE INDEX idx_session_status_updated
    ON ANSWER_SESSION (answer_session_status, updated_at);
    
    -- ============================================================================
    -- ANSWER 인덱스
    -- ============================================================================
    CREATE INDEX idx_answer_question
    ON ANSWER (question_id);
    
    CREATE INDEX idx_answer_account
    ON ANSWER (account_id);
    
    CREATE INDEX idx_answer_session
    ON ANSWER (answer_session_id);
    
    CREATE INDEX idx_answer_account_question
    ON ANSWER (account_id, question_id);
    
    CREATE INDEX idx_answer_created
    ON ANSWER (created_at);
    
    CREATE INDEX idx_answer_deleted
    ON ANSWER (deleted_at);
    
    CREATE INDEX idx_answer_account_created
    ON ANSWER (account_id, created_at, deleted_at);
    
    -- ============================================================================
    -- ANSWER_METRIC 인덱스
    -- ============================================================================
    CREATE INDEX idx_answer_metric_metric
    ON ANSWER_METRIC (metric_id);
    
    CREATE INDEX idx_answer_metric_score
    ON ANSWER_METRIC (answer_metric_score);
    
    CREATE INDEX idx_answer_metric_answer_score
    ON ANSWER_METRIC (answer_id, answer_metric_score);
    
    ```
    

## CASCADE 구현 요약

### 1. 세션 삭제 체인

```mermaid
graph TD
    PS[ANSWER_SESSION 삭제]

    subgraph "답변 CASCADE"
        AN[ANSWER<br/>CASCADE]
        AM[ANSWER_METRIC<br/>CASCADE]
        AH[ANSWER_HASHTAG<br/>CASCADE]
    end

    PS --> AN
    AN --> AM
    AN --> AH

    style PS fill:#ff6b6b,stroke:#c92a2a,stroke-width:3px
    style AN fill:#ffa8a8
    style AM fill:#ffd8a8
    style AH fill:#ffd8a8

```

### 2. 사용자 탈퇴 체인

```mermaid
graph TD
    UA[USER_ACCOUNT 삭제<br/>Application 처리]

    subgraph "세션 시스템"
        PS[ANSWER_SESSION<br/>CASCADE]
        AN[ANSWER<br/>CASCADE]
        AM[ANSWER_METRIC<br/>CASCADE]
        AH[ANSWER_HASHTAG<br/>CASCADE]
    end

    UA --> PS
    UA --> AN
    AN --> AM
    AN --> AH

    style UA fill:#ff6b6b,stroke:#c92a2a,stroke-width:3px
    style PS fill:#ffa8a8
    style AN fill:#ffa8a8
    style AM fill:#ffd8a8
    style AH fill:#ffd8a8

```

### 영향 분석

| 삭제 대상 | 예상 건수 (세션 1개 기준) | 영향도 |
| --- | --- | --- |
| ANSWER_SESSION | 1개 | 저 |
| ANSWER | 3~10개 (메인 + 꼬리질문) | 중 |
| ANSWER_METRIC | 15~50개 (답변당 5개 지표) | 고 |
| ANSWER_HASHTAG | 10~30개 | 중 |

**주의사항**:

- 세션 삭제는 모든 답변 및 평가 이력 삭제
- 운영 정책: 세션은 COMPLETED/TIMEOUT 상태로 변경 권장 (물리적 삭제 X)

## **Exception 및 에러 코드 정의**

### Exception 계층 구조

```java
/**
 * 비즈니스 예외 기본 클래스
 * 모든 도메인 예외는 이 클래스를 상속
 */
public abstract class BusinessException extends RuntimeException {

    private final ErrorCode errorCode;

    protected BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }

    protected BusinessException(ErrorCode errorCode, String customMessage) {
        super(customMessage);
        this.errorCode = errorCode;
    }

    public ErrorCode getErrorCode() {
        return errorCode;
    }

    public int getStatus() {
        return errorCode.getStatus();
    }
}
```

### 세션 관련 Exception

```java
/**
 * 세션을 찾을 수 없는 경우 (404 Not Found)
 */
public class SessionNotFoundException extends BusinessException {

    public SessionNotFoundException(String sessionId) {
        super(ErrorCode.SESSION_NOT_FOUND,
              String.format("세션을 찾을 수 없습니다: %s", sessionId));
    }
}

/**
 * 세션 접근 권한이 없는 경우 (403 Forbidden)
 */
public class SessionAccessDeniedException extends BusinessException {

    public SessionAccessDeniedException(String sessionId, Long accountId) {
        super(ErrorCode.SESSION_ACCESS_DENIED,
              String.format("세션에 대한 접근 권한이 없습니다: sessionId=%s, accountId=%d", sessionId, accountId));
    }
}

/**
 * 이미 활성 세션이 존재하는 경우 (409 Conflict)
 */
public class ConcurrentSessionException extends BusinessException {

    public ConcurrentSessionException(Long accountId) {
        super(ErrorCode.CONCURRENT_SESSION_EXISTS,
              String.format("이미 진행 중인 세션이 있습니다: accountId=%d", accountId));
    }
}

/**
 * 허용되지 않는 상태 전이인 경우 (400 Bad Request)
 */
public class InvalidStatusTransitionException extends BusinessException {

    public InvalidStatusTransitionException(SessionStatus from, SessionStatus to) {
        super(ErrorCode.INVALID_STATUS_TRANSITION,
              String.format("허용되지 않는 상태 전이입니다: %s → %s", from, to));
    }
}

/**
 * 세션 상태가 유효하지 않은 경우 (400 Bad Request)
 * 예: IN_PROGRESS가 아닌 상태에서 답변 제출 시도
 */
public class InvalidSessionStatusException extends BusinessException {

    public InvalidSessionStatusException(SessionStatus current, SessionStatus required) {
        super(ErrorCode.INVALID_SESSION_STATUS,
              String.format("세션 상태가 올바르지 않습니다. 현재: %s, 필요: %s", current, required));
    }
}
```

### 답변 관련 Exception

```java
/**
 * 답변을 찾을 수 없는 경우 (404 Not Found)
 */
public class AnswerNotFoundException extends BusinessException {

    public AnswerNotFoundException(Long answerId) {
        super(ErrorCode.ANSWER_NOT_FOUND,
              String.format("답변을 찾을 수 없습니다: %d", answerId));
    }
}

/**
 * 답변 접근 권한이 없는 경우 (403 Forbidden)
 */
public class AnswerAccessDeniedException extends BusinessException {

    public AnswerAccessDeniedException(Long answerId, Long accountId) {
        super(ErrorCode.ANSWER_ACCESS_DENIED,
              String.format("답변에 대한 접근 권한이 없습니다: answerId=%d, accountId=%d", answerId, accountId));
    }
}

/**
 * 동일 질문에 대한 중복 답변인 경우 (409 Conflict)
 */
public class DuplicateAnswerException extends BusinessException {

    public DuplicateAnswerException(String sessionId, Long questionId) {
        super(ErrorCode.DUPLICATE_ANSWER,
              String.format("이미 해당 질문에 대한 답변이 존재합니다: sessionId=%s, questionId=%d", sessionId, questionId));
    }
}
```

### 질문 관련 Exception

```java
/**
 * 최대 꼬리질문 depth 초과 (400 Bad Request)
 */
public class MaxDepthExceededException extends BusinessException {

    private static final int MAX_DEPTH = 3;

    public MaxDepthExceededException(Integer requestedDepth) {
        super(ErrorCode.MAX_DEPTH_EXCEEDED,
              String.format("최대 질문 depth(%d)를 초과했습니다. 요청된 depth: %d", MAX_DEPTH, requestedDepth));
    }
}
```

### ErrorCode Enum 정의

```java
/**
 * 에러 코드 정의
 * 형식: {도메인}_{에러유형}
 */
@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    // ==================== 세션 관련 (SESSION) ====================
    SESSION_NOT_FOUND(404, "S001", "세션을 찾을 수 없습니다"),
    SESSION_ACCESS_DENIED(403, "S002", "세션에 대한 접근 권한이 없습니다"),
    CONCURRENT_SESSION_EXISTS(409, "S003", "이미 진행 중인 세션이 있습니다"),
    INVALID_STATUS_TRANSITION(400, "S004", "허용되지 않는 상태 전이입니다"),
    INVALID_SESSION_STATUS(400, "S005", "세션 상태가 올바르지 않습니다"),

    // ==================== 답변 관련 (ANSWER) ====================
    ANSWER_NOT_FOUND(404, "A001", "답변을 찾을 수 없습니다"),
    ANSWER_ACCESS_DENIED(403, "A002", "답변에 대한 접근 권한이 없습니다"),
    DUPLICATE_ANSWER(409, "A003", "이미 해당 질문에 대한 답변이 존재합니다"),

    // ==================== 질문 관련 (QUESTION) ====================
    QUESTION_NOT_FOUND(404, "Q001", "질문을 찾을 수 없습니다"),
    MAX_DEPTH_EXCEEDED(400, "Q002", "최대 질문 depth를 초과했습니다"),

    // ==================== 피드백 관련 (FEEDBACK) ====================
    FEEDBACK_NOT_READY(202, "F001", "피드백 생성 중입니다"),
    FEEDBACK_GENERATION_FAILED(500, "F002", "피드백 생성에 실패했습니다"),

    // ==================== 비디오 관련 (VIDEO) ====================
    VIDEO_UPLOAD_FAILED(500, "V001", "비디오 업로드에 실패했습니다"),
    INVALID_VIDEO_FORMAT(400, "V002", "지원하지 않는 비디오 형식입니다"),
    VIDEO_SIZE_EXCEEDED(400, "V003", "비디오 크기가 제한을 초과했습니다"),

    // ==================== 공통 (COMMON) ====================
    INVALID_INPUT(400, "C001", "입력값이 올바르지 않습니다"),
    INTERNAL_SERVER_ERROR(500, "C002", "서버 내부 오류가 발생했습니다"),
    UNAUTHORIZED(401, "C003", "인증이 필요합니다"),
    FORBIDDEN(403, "C004", "접근 권한이 없습니다");

    private final int status;
    private final String code;
    private final String message;
}
```

### 공통 ErrorResponse DTO

```java
/**
 * API 에러 응답 DTO
 */
public record ErrorResponse(
    String code,          // 에러 코드 (예: "S001")
    String message,       // 에러 메시지
    String detail,        // 상세 설명 (Optional)
    Instant timestamp,    // 발생 시각
    String path           // 요청 경로
) {

    public static ErrorResponse of(ErrorCode errorCode, String detail, String path) {
        return new ErrorResponse(
            errorCode.getCode(),
            errorCode.getMessage(),
            detail,
            Instant.now(),
            path
        );
    }

    public static ErrorResponse of(ErrorCode errorCode, String path) {
        return of(errorCode, null, path);
    }
}
```

**API 응답 예시:**

```json
{
  "code": "S003",
  "message": "이미 진행 중인 세션이 있습니다",
  "detail": "이미 진행 중인 세션이 있습니다: accountId=12345",
  "timestamp": "2026-01-18T10:30:00Z",
  "path": "/api/v1/interview/sessions"
}
```

### HTTP 상태 코드 매핑

| HTTP Status | ErrorCode | 설명 |
|-------------|-----------|------|
| **400 Bad Request** | `INVALID_STATUS_TRANSITION` | 허용되지 않는 상태 전이 |
| | `INVALID_SESSION_STATUS` | 세션 상태 불일치 (예: READY 상태에서 답변 제출) |
| | `MAX_DEPTH_EXCEEDED` | 꼬리질문 최대 depth 초과 (>3) |
| | `INVALID_VIDEO_FORMAT` | 지원하지 않는 비디오 형식 |
| | `VIDEO_SIZE_EXCEEDED` | 비디오 크기 초과 (>100MB) |
| | `INVALID_INPUT` | Bean Validation 실패 |
| **401 Unauthorized** | `UNAUTHORIZED` | 인증 토큰 없음/만료 |
| **403 Forbidden** | `SESSION_ACCESS_DENIED` | 타인의 세션 접근 |
| | `ANSWER_ACCESS_DENIED` | 타인의 답변 접근 |
| | `FORBIDDEN` | 일반 권한 거부 |
| **404 Not Found** | `SESSION_NOT_FOUND` | 세션 미존재 |
| | `ANSWER_NOT_FOUND` | 답변 미존재 (또는 Soft Delete) |
| | `QUESTION_NOT_FOUND` | 질문 미존재 |
| **409 Conflict** | `CONCURRENT_SESSION_EXISTS` | 이미 활성 세션 존재 (사용자당 1개 제한) |
| | `DUPLICATE_ANSWER` | 동일 질문에 대한 중복 답변 |
| **500 Internal Server Error** | `VIDEO_UPLOAD_FAILED` | 비디오 업로드 실패 |
| | `FEEDBACK_GENERATION_FAILED` | AI 피드백 생성 실패 |
| | `INTERNAL_SERVER_ERROR` | 예상치 못한 서버 오류 |

### GlobalExceptionHandler

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusinessException(
            BusinessException e, HttpServletRequest request) {

        log.warn("Business exception: {} - {}", e.getErrorCode(), e.getMessage());

        ErrorResponse response = ErrorResponse.of(
            e.getErrorCode(),
            e.getMessage(),
            request.getRequestURI()
        );

        return ResponseEntity
            .status(e.getStatus())
            .body(response);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(
            MethodArgumentNotValidException e, HttpServletRequest request) {

        String detail = e.getBindingResult().getFieldErrors().stream()
            .map(error -> error.getField() + ": " + error.getDefaultMessage())
            .collect(Collectors.joining(", "));

        log.warn("Validation exception: {}", detail);

        ErrorResponse response = ErrorResponse.of(
            ErrorCode.INVALID_INPUT,
            detail,
            request.getRequestURI()
        );

        return ResponseEntity
            .status(HttpStatus.BAD_REQUEST)
            .body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleException(
            Exception e, HttpServletRequest request) {

        log.error("Unexpected exception", e);

        ErrorResponse response = ErrorResponse.of(
            ErrorCode.INTERNAL_SERVER_ERROR,
            request.getRequestURI()
        );

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(response);
    }
}
```

## **API 명세 (API Specifications)**

- **목차:**
1. [실전 모드 시작 API](#실전-모드-시작-API)
2. [실전 모드 답변 제출 API](#실전-모드-답변-제출-API)
3. [실전 모드 꼬리질문 조회 API](#실전-모드-꼬리질문-조회-API)
4. [실전 모드 상태 변경 API](#실전-모드-상태-변경-API)
5. [답변 조회 API](#답변-조회-API)
6. [답변 상세 조회 API](#답변-상세-조회-API)
7. [AI 피드백 조회 API](#AI-피드백-조회-API)

---

### 실전 모드 시작 API

- **API 명세:** `POST /api/v1/interview/sessions`
    - Request Body

        ```json
        {
          "mode": "REAL_INTERVIEW",
          "question_types": ["CS", "SYSTEM_DESIGN"],
          "enable_follow_up": true,
          "settings": {
            "answer_time_limit": 600
          }
        }
        ```

        - **구현 상세:**
            - **요청 (Request Body):**
                - `mode`: `SessionMode` (Enum, Required)
                    - 허용 값: `PRACTICE_INTERVIEW`, `REAL_INTERVIEW`, `PORTFOLIO_INTERVIEW`
                - `question_types`: `List<QuestionType>` (Optional)
                    - 허용 값: `CS`, `SYSTEM_DESIGN`
                - `enable_follow_up`: `Boolean` (Optional, 기본값 true)
                - `settings`: `SessionSettings` (Optional)

        ```java
        public record SessionCreateRequest(
            SessionMode mode,
            List<QuestionType> questionTypes,
            Boolean enableFollowUp,
            SessionSettings settings
        ) {}
        ```

    - Response

        ```json
        {
          "message": "real_session_created",
          "data": {
            "session_id": "uuid-12345",
            "session_status": "READY",
            "mode": "REAL_INTERVIEW",
            "accumulate_questions": 3,
            "current_question_index": 1,
            "first_question": {
              "question_id": 1,
              "tts_audio_url": "https://cdn.qfeed.com/audio/q1.mp3",
              "text": "프로세스와 스레드의 차이를 설명해주세요"
            }
          }
        }
        ```

        - **구현 상세:**
            - **응답 (Response Body):**
                - `session_id`: `String` (UUID, 세션 고유 식별자)
                - `session_status`: `SessionStatus` (Enum, 세션 상태)
                - `mode`: `SessionMode` (Enum, 세션 모드)
                - `accumulate_questions`: `Integer` (총 질문 수)
                - `current_question_index`: `Integer` (현재 질문 순서, 1-based)
                - `first_question`: `QuestionResponse` (첫 번째 질문 정보)
                    - `question_id`: `Long` (질문 식별자)
                    - `tts_audio_url`: `String` (TTS 음성 URL)
                    - `text`: `String` (질문 텍스트)

        ```java
        public record SessionCreateResponse(
            String sessionId,
            SessionStatus sessionStatus,
            SessionMode mode,
            Integer accumulateQuestions,
            Integer currentQuestionIndex,
            QuestionResponse firstQuestion
        ) {}

        public record QuestionResponse(
            Long questionId,
            String ttsAudioUrl,
            String text
        ) {}
        ```

        - **설계 포인트:**
            - 세션 생성 시 `session_status`는 항상 `READY`로 반환
            - `first_question`에 TTS URL 포함하여 즉시 음성 재생 가능
            - `accumulate_questions`로 전체 진행률 UI 표시 지원

    - Enum 정의

        ```java
        public enum SessionMode {
            PRACTICE_INTERVIEW,
            REAL_INTERVIEW,
            PORTFOLIO_INTERVIEW
        }

        public enum QuestionType {
            CS,
            SYSTEM_DESIGN,
            PORTFOLIO_INTERVIEW
        }
        ```

    - Validation 정의
        - **DTO(Bean Validation):** "요청 형식/범위" 검증
            - `mode` 필수
        - **Service:** "유스케이스 규칙" 검증
            - 실전 모드 한정: 사용자당 READY 또는 IN_PROGRESS 상태 세션 1개만 허용
            - 기존 활성 세션(READY/IN_PROGRESS)이 있으면 생성 거부 (409 Conflict)
            - 사용자별 일일 세션 생성 제한 (선택적)
        - **Domain(Entity/VO):** "불변 조건(invariant)" 강제
            - 세션 생성 시 상태는 READY로 고정
- **권한:**
    - 로그인 사용자 (`IsAuthenticatedUser`)
- **구현 상세:**
    - 처리 흐름:
        1. 인증 토큰에서 `account_id` 추출
        2. 활성 세션 확인 (READY 또는 IN_PROGRESS 상태) - 존재 시 409 Conflict 반환
        3. PRACTICE_SESSION 생성 (UUID, status=READY)
        4. 초기 질문 선정 (question_types 기반)
        5. 첫 번째 질문 TTS 생성
        6. 응답 반환

---

### 실전 모드 답변 제출 API

- **API 명세:** `POST /api/v1/interview/sessions/{session_id}/answers`
    - Request Body

        ```json
        {
          "question_id": 1,
          "video_file": "{file_name}.webm",
          "answer_text": "프로세스는 실행 중인..."
        }
        ```

        - **구현 상세:**
            - **요청 (Request Body):**
                - `session_id`: `String` (Path Variable, UUID, 세션 식별자)
                - `question_id`: `Long` (Required, 질문 식별자)
                - `video_file`: `MultipartFile` (Required, 비디오 파일)
                - `answer_text`: `String` (Required, 답변 텍스트)
            - **Content-Type:** `multipart/form-data`

        ```java
        public record AnswerSubmitRequest(
            @NotNull @Positive Long questionId,
            @NotNull MultipartFile videoFile,
            @NotBlank @Size(max = 5000) String answerText
        ) {}
        ```
    - Response

        ```json
        {
          "message": "real_answer_submitted",
          "data": {
            "answer_id": 101,
            "video_url": "https://cdn.qfeed.com/videos/session-uuid/q1-answer.mp4",
            "video_thumbnail": "https://cdn.qfeed.com/thumbnails/q1.jpg",
            "immediate_feedback": {
              "keywords": [
                {"keyword": "프로세스", "included": true},
                {"keyword": "스레드", "included": true}
              ]
            },
            "ai_feedback_status": "processing",
            "next_question": {
              "question_id": 2,
              "text": "HTTP와 HTTPS의 차이는?"
            }
          }
        }
        ```

        - **구현 상세:**
            - **응답 (Response Body):**
                - `answer_id`: `Long` (답변 식별자)
                - `video_url`: `String` (업로드된 비디오 URL)
                - `video_thumbnail`: `String` (비디오 썸네일 URL)
                - `immediate_feedback`: `ImmediateFeedbackResponse` (즉각 피드백)
                    - `keywords`: `List<KeywordCheckResponse>` (키워드 체크 결과)
                - `ai_feedback_status`: `FeedbackStatus` (Enum, AI 피드백 처리 상태)
                - `next_question`: `QuestionResponse` (Optional, 다음 질문)

        ```java
        public record AnswerSubmitResponse(
            Long answerId,
            String videoUrl,
            String videoThumbnail,
            ImmediateFeedbackResponse immediateFeedback,
            FeedbackStatus aiFeedbackStatus,
            QuestionResponse nextQuestion
        ) {}

        public record ImmediateFeedbackResponse(
            List<KeywordCheckResponse> keywords
        ) {}

        public record KeywordCheckResponse(
            String keyword,
            Boolean included
        ) {}
        ```

        - **설계 포인트:**
            - `immediate_feedback`는 동기 처리 (즉시 반환)
            - `ai_feedback_status`는 `PROCESSING`으로 반환, 별도 API로 폴링
            - `next_question`이 `null`이면 모든 질문 완료

    - Validation 정의
        - **DTO(Bean Validation):** "요청 형식/범위" 검증
            - `question_id` 필수, 양수
            - `answer_text` 필수, 최대 5000자
            - `video_file` 필수, 최대 100MB, 허용 확장자(webm, mp4)
        - **Service:** "유스케이스 규칙" 검증
            - 본인 세션 소유권 확인
            - 세션 상태가 IN_PROGRESS인지 확인
            - 해당 질문에 대한 중복 답변 방지
        - **Domain(Entity/VO):** "불변 조건(invariant)" 강제
            - 답변 생성 시 `created_at` 자동 설정

- **권한:**
    - 로그인 사용자 (`IsAuthenticatedUser`): 본인 세션만 접근 가능
- **구현 상세:**
    - 처리 흐름:
        1. 세션 소유권 및 상태 검증 (IN_PROGRESS 상태만 허용)
        2. 비디오 파일 저장 (FILE 테이블) + 썸네일 생성
        3. ANSWER 테이블에 저장 (session_id, question_id, answer_text, video_url)
        4. 즉각 피드백: 핵심 키워드 체크리스트 반환 (동기)
        5. AI 피드백: Kafka 이벤트 발행 (비동기)
        6. 다음 질문 정보 반환 (없으면 null)
    - **중요**: 질문마다 개별 비디오 녹화

---

### 실전 모드 꼬리질문 조회 API

- **API 명세:** `GET /api/v1/interview/sessions/{session_id}/questions`
    - Query String
        - `answer_id`: `Long` (Required, 부모 답변 ID)
        - `depth`: `Integer` (Required, 1-3)
    - Response

        ```json
        {
          "message": "follow_up_question_generated",
          "data": {
            "question_id": 1001,
            "parent_answer_id": 101,
            "depth": 2,
            "tts_audio_url": "https://cdn.qfeed.com/audio/followup1.mp3",
            "text": "그렇다면 컨텍스트 스위칭 비용을 줄이려면 어떻게 해야 할까요?"
          }
        }
        ```

        - **구현 상세:**
            - **응답 (Response Body):**
                - `question_id`: `Long` (생성된 꼬리질문 식별자)
                - `parent_answer_id`: `Long` (부모 답변 식별자)
                - `depth`: `Integer` (질문 깊이, 2=1차 꼬리, 3=2차 꼬리)
                - `tts_audio_url`: `String` (TTS 음성 URL)
                - `text`: `String` (질문 텍스트)

        ```java
        public record FollowUpQuestionResponse(
            Long questionId,
            Long parentAnswerId,
            Integer depth,
            String ttsAudioUrl,
            String text
        ) {}
        ```

        - **설계 포인트:**
            - LLM 호출로 답변 컨텍스트 기반 꼬리질문 생성
            - 최대 depth 3 제한 (depth 4 요청 시 400 Bad Request)
            - TTS URL 포함하여 즉시 음성 재생 가능

    - Validation 정의
        - **DTO(Bean Validation):** "요청 형식/범위" 검증
            - `answer_id` 필수, 양수
            - `depth` 필수, 1-3 범위
        - **Service:** "유스케이스 규칙" 검증
            - 본인 세션 소유권 확인
            - 세션 상태가 IN_PROGRESS인지 확인
            - 해당 답변이 현재 세션에 속하는지 확인
            - depth 제한 검증 (요청 depth > 현재 질문의 depth + 1 불가)
        - **Domain(Entity/VO):** "불변 조건(invariant)" 강제
            - 꼬리질문 생성 시 부모 답변과의 관계 설정

- **권한:**
    - 로그인 사용자 (`IsAuthenticatedUser`): 본인 세션만 조회 가능
- **구현 상세:**
    - 처리 흐름:
        1. 세션 소유권 및 상태 검증 (IN_PROGRESS 상태만 허용)
        2. 부모 답변 존재 및 소속 세션 확인
        3. depth 유효성 검증 (최대 3)
        4. LLM 호출: 답변 컨텍스트 기반 꼬리질문 생성
        5. TTS 생성 (음성 URL)
        6. QUESTION_HIER 테이블에 계층 정보 저장
        7. 응답 반환

---

### 실전 모드 상태 변경 API

- **API 명세:** `PATCH /api/v1/interview/sessions/{session_id}/status`
    - Request Body

        ```json
        {
          "status": "COMPLETED"
        }
        ```

        - **구현 상세:**
            - **요청 (Request Body):**
                - `status`: `SessionStatus` (Enum, Required)
                    - 허용 값: `IN_PROGRESS`, `COMPLETED`, `CANCELED`
                    - `TIMEOUT`은 배치 처리 전용 (API 요청 불가)

        ```java
        public record SessionStatusUpdateRequest(
            @NotNull SessionStatus status
        ) {}
        ```

    - Response

        ```json
        {
          "message": "session_completed",
          "data": {
            "session_id": "uuid-12345",
            "status": "COMPLETED",
            "previous_status": "IN_PROGRESS",
            "updated_at": "2026-01-15T10:30:00Z"
          }
        }
        ```

        - **구현 상세:**
            - **응답 (Response Body):**
                - `session_id`: `String` (UUID, 세션 식별자)
                - `status`: `SessionStatus` (Enum, 변경 후 상태)
                - `previous_status`: `SessionStatus` (Enum, 변경 전 상태)
                - `updated_at`: `Instant` (상태 변경 시각, ISO 8601)

        ```java
        public record SessionStatusUpdateResponse(
            String sessionId,
            SessionStatus status,
            SessionStatus previousStatus,
            Instant updatedAt
        ) {}
        ```

        - **설계 포인트:**
            - `previous_status` 포함하여 상태 변경 이력 추적 가능
            - `TIMEOUT`은 배치 처리 전용, 클라이언트 API 요청 불가
            - 상태 전이 규칙 위반 시 400 Bad Request 반환

    - Enum 정의

        ```java
        public enum SessionStatus {
            READY,
            IN_PROGRESS,
            COMPLETED,
            CANCELED,
            TIMEOUT
        }
        ```

    - Validation 정의
        - **DTO(Bean Validation):** "요청 형식/범위" 검증
            - `status` 필수 (Enum)
            - `TIMEOUT` 값 요청 시 거부 (배치 전용)
        - **Service:** "유스케이스 규칙" 검증
            - 허용 상태 전이:
                - READY → IN_PROGRESS (사용자가 시작 버튼 클릭)
                - READY → CANCELED (시작 전 취소)
                - IN_PROGRESS → COMPLETED (모든 질문 답변 완료)
                - IN_PROGRESS → CANCELED (사용자 직접 중단)
                - IN_PROGRESS → TIMEOUT (10분 무응답, 배치 처리 전용)
        - **Domain(Entity/VO):** "불변 조건(invariant)" 강제
            - 본인 세션만 상태 변경 가능
            - 종료 상태(COMPLETED/CANCELED/TIMEOUT)에서 다른 상태로 전이 불가

- **권한:**
    - 로그인 사용자 (`IsAuthenticatedUser`): 본인 세션만 종료 가능
- **구현 상세:**
    - 처리 흐름:
        1. 세션 소유권 확인
        2. 현재 상태 조회
        3. 상태 전이 규칙 검증
        4. `PRACTICE_SESSION.status` 업데이트
        5. `updated_at` 갱신
        6. 응답 반환 (이전 상태 포함)
    - 허용 상태 전이:
        - `READY → IN_PROGRESS` (시작)
        - `READY → CANCELED` (시작 전 취소)
        - `IN_PROGRESS → COMPLETED` (정상 완료)
        - `IN_PROGRESS → CANCELED` (사용자 중단)
        - `IN_PROGRESS → TIMEOUT` (10분 무응답, 배치 처리)

---

### 답변 조회 API

- **API 명세:** `GET /api/v1/answers`
    - Query Parameters (모두 선택)
        - `type`: `SessionMode` (Enum, 세션 모드 필터)
        - `category`: `QuestionCategory` (Enum, 질문 카테고리 필터)
        - `date_from`: `LocalDate` (시작 날짜, YYYY-MM-DD)
        - `date_to`: `LocalDate` (종료 날짜, YYYY-MM-DD)
        - `page`: `Integer` (페이지 번호, 기본 1)
        - `size`: `Integer` (페이지 크기, 기본 20, 최대 100)
        - `expand`: `String` (확장 필드, `question`, `feedback`)

        ```java
        public record AnswerListRequest(
            SessionMode type,
            QuestionCategory category,
            LocalDate dateFrom,
            LocalDate dateTo,
            @Min(1) Integer page,
            @Min(1) @Max(100) Integer size,
            List<String> expand
        ) {}
        ```

    - Response

        ```json
        {
          "message": "learning_records_retrieval_success",
          "data": {
            "records": [
              {
                "answer_id": 123,
                "type": "PRACTICE_INTERVIEW",
                "question": {
                  "question_id": 1,
                  "title": "프로세스와 스레드의 차이는?",
                  "category": "OS"
                },
                "answered_at": "2026-01-10T14:30:00Z",
                "feedback_available": true
              }
            ],
            "pagination": {
              "current_page": 1,
              "total_pages": 5,
              "total_items": 100,
              "page_size": 20
            }
          }
        }
        ```

        - **구현 상세:**
            - **응답 (Response Body):**
                - `records`: `List<AnswerSummaryResponse>` (답변 목록)
                    - `answer_id`: `Long` (답변 식별자)
                    - `type`: `SessionMode` (Enum, 세션 모드)
                    - `question`: `QuestionSummaryResponse` (질문 요약, expand 시)
                    - `answered_at`: `Instant` (답변 시각, ISO 8601)
                    - `feedback_available`: `Boolean` (AI 피드백 완료 여부)
                - `pagination`: `PaginationResponse` (페이지네이션 정보)

        ```java
        public record AnswerListResponse(
            List<AnswerSummaryResponse> records,
            PaginationResponse pagination
        ) {}

        public record AnswerSummaryResponse(
            Long answerId,
            SessionMode type,
            QuestionSummaryResponse question,
            Instant answeredAt,
            Boolean feedbackAvailable
        ) {}

        public record QuestionSummaryResponse(
            Long questionId,
            String title,
            QuestionCategory category
        ) {}

        public record PaginationResponse(
            Integer currentPage,
            Integer totalPages,
            Long totalItems,
            Integer pageSize
        ) {}
        ```

        - **설계 포인트:**
            - `expand` 파라미터로 응답 필드 선택적 확장
            - `feedback_available`로 피드백 조회 가능 여부 사전 확인
            - Cursor 기반 페이지네이션 고려 (대량 데이터 시)

    - Enum 정의

        ```java
        public enum QuestionCategory {
            OS,
            NETWORK,
            DB,
            DATA_STRUCTURE,
            ALGORITHM
        }
        ```

    - Validation 정의
        - **DTO(Bean Validation):** "요청 형식/범위" 검증
            - `page` 1 이상
            - `size` 1-100
            - `date_from` ≤ `date_to` (날짜 범위 유효성)
        - **Service:** "유스케이스 규칙" 검증
            - 본인 답변만 조회
            - 삭제된 답변 제외 (`deleted_at IS NULL`)

- **권한:**
    - 로그인 사용자 (`IsAuthenticatedUser`): 본인 답변만 조회 가능
- **구현 상세:**
    - 처리 흐름:
        1. 인증 토큰에서 `account_id` 추출
        2. 필터 조건 적용 (type, category, date_from, date_to)
        3. 페이지네이션 적용 (page, size)
        4. expand 파라미터에 따라 연관 데이터 조회
        5. 응답 조립 및 반환

---

### 답변 상세 조회 API

- **API 명세:** `GET /api/v1/answers/{answer_id}`
    - Path Variable
        - `answer_id`: `Long` (Required, 답변 식별자)
    - Query Parameters (모두 선택)
        - `expand`: `List<String>` (확장 필드: `question`, `feedback`, `immediate_feedback`)
    - Response

        ```json
        {
          "message": "record_retrieval_success",
          "data": {
            "answer_id": 123,
            "type": "PRACTICE_INTERVIEW",
            "question": {
              "question_id": 1,
              "title": "프로세스와 스레드의 차이는?",
              "category": "OS"
            },
            "answer": {
              "answer_text": "프로세스는 실행 중인 프로그램의 인스턴스이고...",
              "video_url": "https://cdn.qfeed.com/videos/answer123.mp4",
              "answered_at": "2026-01-10T14:30:00Z"
            },
            "immediate_feedback": {
              "keywords": [
                {"keyword": "프로세스", "included": true},
                {"keyword": "스레드", "included": true}
              ]
            },
            "ai_feedback": {
              "status": "completed",
              "radar_chart": {
                "logic_structure": 80,
                "concept_accuracy": 95
              }
            }
          }
        }
        ```

        - **구현 상세:**
            - **응답 (Response Body):**
                - `answer_id`: `Long` (답변 식별자)
                - `type`: `SessionMode` (Enum, 세션 모드)
                - `question`: `QuestionSummaryResponse` (질문 정보, expand 시)
                - `answer`: `AnswerContentResponse` (답변 내용)
                    - `answer_text`: `String` (답변 텍스트)
                    - `video_url`: `String` (비디오 URL, 실전 모드)
                    - `answered_at`: `Instant` (답변 시각)
                - `immediate_feedback`: `ImmediateFeedbackResponse` (즉각 피드백, expand 시)
                - `ai_feedback`: `AiFeedbackSummaryResponse` (AI 피드백 요약, expand 시)

        ```java
        public record AnswerDetailResponse(
            Long answerId,
            SessionMode type,
            QuestionSummaryResponse question,
            AnswerContentResponse answer,
            ImmediateFeedbackResponse immediateFeedback,
            AiFeedbackSummaryResponse aiFeedback
        ) {}

        public record AnswerContentResponse(
            String answerText,
            String videoUrl,
            Instant answeredAt
        ) {}

        public record AiFeedbackSummaryResponse(
            FeedbackStatus status,
            Map<String, Integer> radarChart
        ) {}
        ```

        - **설계 포인트:**
            - `expand` 파라미터로 응답 필드 선택적 확장
            - `video_url`은 실전 모드(REAL_INTERVIEW)에서만 반환
            - `ai_feedback.status`로 피드백 처리 상태 확인

    - Validation 정의
        - **DTO(Bean Validation):** "요청 형식/범위" 검증
            - `answer_id` 양수
        - **Service:** "유스케이스 규칙" 검증
            - 본인 답변만 조회
            - 삭제된 답변 조회 불가 (404 Not Found)
        - **Domain(Entity/VO):** "불변 조건(invariant)" 강제
            - 없음

- **권한:**
    - 로그인 사용자 (`IsAuthenticatedUser`): 본인 답변만 조회 가능 (403 Forbidden)
- **구현 상세:**
    - 처리 흐름:
        1. 답변 존재 및 소유권 확인
        2. expand 파라미터에 따라 연관 데이터 조회
        3. 응답 조립 및 반환

---

### AI 피드백 조회 API

- **API 명세:** `GET /api/v1/interviews/answers/{answer_id}/feedback`
    - Path Variable
        - `answer_id`: `Long` (Required, 답변 식별자)
    - Response (200 OK - 완료)

        ```json
        {
          "message": "feedback_retrieval_success",
          "data": {
            "answer_id": 1,
            "feedback": {
              "status": "completed",
              "radar_chart": {
                "logic_structure": {"label": "논리 구조", "score": 60},
                "concept_accuracy": {"label": "개념 정확도", "score": 100},
                "example_usage": {"label": "예시 활용", "score": 40},
                "completeness": {"label": "답변 완성도", "score": 80}
              },
              "overall_comment": "논리 구조와 예시 활용을 보강하면 더 좋은 답변이 될 수 있습니다",
              "strengths": ["개념 정확도가 우수합니다"],
              "improvements": ["논리적 흐름 보완", "구체적 예시 추가"]
            }
          }
        }
        ```

        - **구현 상세:**
            - **응답 (Response Body - 200 OK):**
                - `answer_id`: `Long` (답변 식별자)
                - `feedback`: `FeedbackDetailResponse` (피드백 상세)
                    - `status`: `FeedbackStatus` (Enum, 피드백 상태)
                    - `radar_chart`: `Map<String, RadarChartItemResponse>` (평가 지표별 점수)
                    - `overall_comment`: `String` (종합 코멘트)
                    - `strengths`: `List<String>` (강점 목록)
                    - `improvements`: `List<String>` (개선점 목록)

        ```java
        public record FeedbackResponse(
            Long answerId,
            FeedbackDetailResponse feedback
        ) {}

        public record FeedbackDetailResponse(
            FeedbackStatus status,
            Map<String, RadarChartItemResponse> radarChart,
            String overallComment,
            List<String> strengths,
            List<String> improvements
        ) {}

        public record RadarChartItemResponse(
            String label,
            Integer score
        ) {}
        ```

    - Response (202 Accepted - 처리 중)

        ```json
        {
          "message": "feedback_processing",
          "data": {
            "status": "processing",
            "estimated_time": 30
          }
        }
        ```

        - **구현 상세:**
            - **응답 (Response Body - 202 Accepted):**
                - `status`: `FeedbackStatus` (Enum, `PROCESSING`)
                - `estimated_time`: `Integer` (예상 대기 시간, 초)

        ```java
        public record FeedbackProcessingResponse(
            FeedbackStatus status,
            Integer estimatedTime
        ) {}
        ```

        - **설계 포인트:**
            - 200 OK: 피드백 생성 완료, 상세 결과 반환
            - 202 Accepted: 피드백 생성 중, 폴링 필요
            - `estimated_time`으로 클라이언트 폴링 간격 조절

    - Enum 정의

        ```java
        public enum FeedbackStatus {
            PROCESSING,
            COMPLETED,
            FAILED
        }
        ```

    - Validation 정의
        - **DTO(Bean Validation):** "요청 형식/범위" 검증
            - `answer_id` 양수
        - **Service:** "유스케이스 규칙" 검증
            - 본인 답변만 조회
            - 답변 존재 확인
        - **Domain(Entity/VO):** "불변 조건(invariant)" 강제
            - 없음

- **권한:**
    - 로그인 사용자 (`IsAuthenticatedUser`): 본인 답변만 조회 가능
- **구현 상세:**
    - 처리 흐름:
        1. 답변 존재 및 소유권 확인
        2. AI 피드백 처리 상태 조회
        3. 처리 중이면 202 Accepted + 예상 대기 시간 반환
        4. 완료 시 ANSWER_METRIC 테이블에서 평가 점수 조회
        5. 레이더 차트 데이터 + 종합 판정 조립
        6. 200 OK 반환

## **사용 기술**

- **Backend:** JAVA / Spring Boot
- **Database:** PostgreSQL
- **Cache:** Redis
- **AI/LLM:** OpenAI API (꼬리질문 생성, AI 피드백)
- **TTS:** 음성 합성 (AI 면접관 음성)
- **Video Storage:** CDN (답변 영상 저장)
- **STT:** 음성 → 텍스트 변환 (선택적)

# **이외 고려사항들 (Other Considerations)**

### 성능 (Performance)

### 목표 SLA

```
실전 모드 시작 API: 평균 응답 시간 500ms 이하
답변 제출 API: 평균 응답 시간 1s 이하 (비디오 업로드 제외)
꼬리질문 생성 API: 평균 응답 시간 2s 이하 (LLM 호출 포함)
AI 피드백 조회 API: 평균 응답 시간 100ms 이하
```

### 최적화 전략

1. **DB 인덱스**
    - 세션 조회: `idx_session_account_status (account_id, answer_session_status)`
    - 답변 조회: `idx_answer_account_created (account_id, created_at, deleted_at)`
    - 타임아웃 감지: `idx_session_status_updated (answer_session_status, updated_at)`
2. **캐싱**
    - 질문 목록: Redis 캐시 (TTL 1시간)
    - TTS 오디오 URL: CDN 캐시
    - 사용자 세션 상태: Redis 캐시 (TTL 10분)
3. **비동기 처리**
    - AI 피드백 생성: 백그라운드 처리 (Kafka 이벤트)
    - 비디오 업로드: 비동기 업로드 후 상태 업데이트

### 보안 (Security)

### 1. 세션 접근 제어

- **본인 세션만 접근**: session의 account_id와 요청자 일치 확인
- **403 Forbidden**: 타인의 세션 접근 시
- **UUID 사용**: 세션 ID 예측 불가능

### 2. 비디오 보안

- **Private URL**: 서명된 URL로 비디오 접근 제한
- **TTL 적용**: 비디오 URL 만료 시간 설정
- **본인만 조회**: 비디오 소유자만 접근 가능

### 3. Rate Limiting

- 세션 생성: 시간당 10회 제한
- 답변 제출: 분당 10회 제한
- 꼬리질문 조회: 분당 30회 제한

### 확장성 (Scalability)

### 수평 확장 전략

```
현재: API 서버 1대, Worker 1대
Phase 1 (1,000명): API 2대, Worker 2대
Phase 2 (10,000명): API 4대, Worker 5대, Kafka 3-broker 클러스터
Phase 3 (100,000명): API Auto-scaling, Worker 10대+, RDS Read Replica
```

### 병목 지점 및 대응

| 구간 | 예상 병목 | 대응 방안 |
| --- | --- | --- |
| **LLM 호출** | 꼬리질문 생성 지연 | 캐싱, 프롬프트 최적화 |
| **비디오 업로드** | 대용량 파일 처리 | 청크 업로드, CDN 분산 |
| **TTS 생성** | 음성 합성 지연 | 미리 생성, 캐싱 |
| **DB 조회** | 답변 목록 조회 | 인덱스 최적화, Redis 캐시 |

### 운영 안정성 (Reliability)

### 1. 타임아웃 세션 처리

```
배치 작업 (10분 간격):
- IN_PROGRESS 상태 && updated_at < NOW() - 10분
- → TIMEOUT 상태로 변경

처리 쿼리:
UPDATE PRACTICE_SESSION
SET answer_session_status = 'TIMEOUT', updated_at = NOW()
WHERE answer_session_status = 'IN_PROGRESS'
  AND updated_at < NOW() - INTERVAL '10 minutes';
```

### 2. 동시 세션 방지

```java
// 세션 생성 전 확인 (READY 또는 IN_PROGRESS 상태 세션 존재 여부)
long activeSessionCount = sessionRepository.countByAccountIdAndStatusIn(
    accountId, List.of(SessionStatus.READY, SessionStatus.IN_PROGRESS));
if (activeSessionCount > 0) {
    throw new ConcurrentSessionException("이미 진행 중인 세션이 있습니다.");
    // HTTP 409 Conflict 반환
}
```

### 3. 장애 대응

| 장애 유형 | 대응 방안 |
| --- | --- |
| **LLM 장애** | 기본 꼬리질문 풀에서 선택, 복구 후 재생성 |
| **TTS 장애** | 텍스트 질문만 표시, 복구 후 TTS 생성 |
| **비디오 업로드 실패** | 재시도 3회, 텍스트만 저장 옵션 |
| **DB 장애** | Read Replica Failover |

# **함께 논의하고 싶은 내용 (Open Questions)**

### 1. 꼬리질문 최대 depth

**질문**: 현재 최대 depth 3 (메인 + 2차 꼬리질문)으로 설정되어 있는데, 적절한가?

**현재 생각**:
- depth 3이면 실제 면접과 유사한 수준
- 너무 깊으면 사용자 피로도 증가

**논의 포인트**:
- 사용자 테스트 후 조정 여부
- 모드별 depth 차등 적용 (실전=3, 연습=2)

### 2. 세션 타임아웃 시간

**질문**: 현재 10분으로 설정되어 있는데, 적절한가?

**비즈니스 관점**:
- 실제 면접은 답변당 2-3분
- 생각 정리 + 답변 = 5분 내외

**논의 포인트**:
- 답변별 타임아웃 vs 세션 전체 타임아웃
- 타임아웃 경고 알림 시점

### 3. 영상 저장 보관 기간

**질문**: 사용자 녹화 영상을 얼마나 보관할 것인가?

**제안안**:
```
기본: 30일 보관
프리미엄: 90일 보관
다운로드: 사용자가 직접 다운로드 후 영구 보관
```

**논의 포인트**:
- 스토리지 비용 vs 사용자 가치
- GDPR 등 개인정보 보관 규정

### 4. AI 피드백 재평가

**질문**: 동일 답변에 대해 AI 피드백 재평가를 허용할 것인가?

**현재 생각**:
- AI 모델 업데이트 시 재평가 필요성
- 사용자 요청에 의한 재평가?

**논의 포인트**:
- 재평가 비용 (LLM 호출)
- 이전 피드백 이력 보존 여부

# **용어 정의 (Glossary)**

### 세션 모드 (Session Mode)

- **PRACTICE_INTERVIEW**: 연습 모드 - 시간 압박 없이 학습 중심
- **REAL_INTERVIEW**: 실전 모드 - 실제 면접과 유사한 환경, TTS 면접관
- **PORTFOLIO_INTERVIEW**: 포트폴리오 모드 - 프로젝트 기반 개인화 질문

### 세션 상태 (Session Status)

- **READY**: 세션 생성됨, 아직 시작 전 (시작 버튼 대기)
- **IN_PROGRESS**: 사용자가 면접 진행 중 (시작 버튼 클릭 후)
- **COMPLETED**: 모든 질문 답변 완료, 정상 종료
- **CANCELED**: 사용자 직접 중단 (시작 전 취소 또는 진행 중 중단)
- **TIMEOUT**: 타임아웃으로 인한 자동 종료 (10분 무응답, 배치 처리)

### depth (질문 깊이)

- **depth 1**: 메인 질문 (ex: "프로세스와 스레드의 차이는?")
- **depth 2**: 1차 꼬리질문 (ex: "컨텍스트 스위칭 비용은?")
- **depth 3**: 2차 꼬리질문 (ex: "스레드 풀의 장점은?") - 최대 깊이

### 피드백 타입

- **즉각 피드백 (Immediate Feedback)**: 답변 제출 즉시 반환, 핵심 키워드 포함 여부 체크
- **AI 피드백 (AI Feedback)**: 백그라운드 처리, 다차원 평가 점수 + 개선점

### 평가 지표 (Metric)

- **논리 구조 (Logic Structure)**: 답변의 논리적 흐름과 구성
- **개념 정확도 (Concept Accuracy)**: 기술 개념의 정확성
- **예시 활용 (Example Usage)**: 구체적 예시 제시 능력
- **답변 완성도 (Completeness)**: 질문에 대한 포괄적 답변 여부

### 기술 용어

- **TTS (Text-to-Speech)**: 텍스트를 음성으로 변환 (AI 면접관 음성)
- **STT (Speech-to-Text)**: 음성을 텍스트로 변환 (답변 녹음 전사)
- **LLM (Large Language Model)**: 꼬리질문 생성, AI 피드백에 사용
- **CDN (Content Delivery Network)**: 영상/오디오 파일 전송 최적화

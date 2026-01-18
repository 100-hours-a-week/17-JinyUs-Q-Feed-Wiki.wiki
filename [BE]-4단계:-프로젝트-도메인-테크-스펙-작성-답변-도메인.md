## **배경 (Background)**

### **프로젝트 목표 (Objective)**

- 사용자가 질문에 답변하고 피드백을 확인하는 흐름을 표준화하여 **학습 기록의 품질**을 높이고, AI 피드백 기반 개선 루프를 통해 **학습 리텐션**을 높인다.
- Answer 도메인은 다음을 “제품 핵심 루프”로 삼는다.
    1. 질문 조회 → 2) 답변 제출(음성/텍스트/비디오) → 3) 즉각 피드백 → 4) AI 피드백(비동기) → 5) 학습 기록 조회/복습

### **문제 정의 (Problem)**

**비즈니스 문제**

- 답변 작성 후 피드백을 확인하지 않으면 학습 효과가 낮아진다.
- 답변이 쌓일수록 “내가 뭘 얼마나 했는지”가 보이지 않으면 복습 행동이 줄어든다.
- 실전/연습/포트폴리오 모드별로 답변 특성이 달라서, 동일한 UX/API로 처리하지 않으면 복잡도가 상승한다.

**기술적 문제**

- 답변 제출은 파일 업로드(음성/비디오) + 텍스트 + 비동기 평가(LLM)로 이어지는 파이프라인이라 **중복 처리**, **실패 추적**, **재처리**가 필수.
- 조회 API는 트래픽이 커질수록 조인 비용이 증가하므로 `expand` 패턴과 인덱스 설계가 중요.
- AI 피드백은 “처리 중/완료/실패” 상태 모델과 재시도 정책이 필요하다.

### **가설 (Hypothesis)**

- “답변 제출 → 즉각 피드백 제공 → AI 피드백 완료 알림 → 재방문”의 루프를 안정적으로 만들면, 사용자의 **복습 빈도와 리텐션**이 상승한다.
- 중복 방지키/상태머신/재시도 이력을 갖추면 운영 품질이 확보되고, 실패 분석을 통해 개선이 가능하다.

---

## **목표가 아닌 것 (Non-goals)**

1. **실시간 스트리밍 평가(녹화 중 실시간 분석)**
    - 현재는 “답변 제출 후 비동기 처리”만 지원
2. **사용자 생성 태그**
    - 태그는 서버 고정 제공(HASHTAG)만
3. **AI 피드백 알고리즘의 고도화(개인화/최적화)**
    - 초기에는 규칙 기반 즉각 피드백 + LLM 기반 비동기 평가로 제한

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **추상화 클래스 다이어그램**

```mermaid
classDiagram
  class AnswerController {
    +submitAnswer(request): ApiResponse~AnswerSubmitResponse~
    +getAnswers(query): ApiResponse~AnswerListResponse~
    +getAnswerDetail(answerId, expand): ApiResponse~AnswerDetailResponse~
  }

  class AnswerApplicationService {
    +submit(command): AnswerSubmitResult
    +getList(query): AnswerListResult
    +getDetail(answerId, query): AnswerDetailResult
  }

  class ImmediateFeedbackService {
    +evaluate(questionId, answerText): ImmediateFeedback
  }

  class AiFeedbackOrchestrator {
    +enqueue(answerId): void
  }

  class AnswerRepository
  class QuestionRepository
  class FileRepository
  class AnswerMetricRepository
  class MetricRepository
  class AnswerHashtagRepository

  class Answer
  class AnswerMetric
  class Metric

  AnswerController --> AnswerApplicationService
  AnswerApplicationService --> AnswerRepository
  AnswerApplicationService --> QuestionRepository
  AnswerApplicationService --> FileRepository
  AnswerApplicationService --> ImmediateFeedbackService
  AnswerApplicationService --> AiFeedbackOrchestrator
  AnswerApplicationService --> AnswerMetricRepository
  AnswerApplicationService --> MetricRepository
  AnswerApplicationService --> AnswerHashtagRepository

```

**구현 상세**

- `AnswerController`
    - multipart/form-data(음성/비디오) + 텍스트 입력을 DTO로 변환
    - Bean Validation으로 기본 형식 검증 후 Application Service에 위임
- `AnswerApplicationService`
    - 유스케이스 오케스트레이션(저장/즉각피드백/비동기평가 enqueue)
- `ImmediateFeedbackService`
    - “질문별 핵심 키워드 체크리스트” 같은 즉각 피드백 제공(동기)
- `AiFeedbackOrchestrator`
    - Kafka 이벤트 발행(비동기 피드백 파이프라인 트리거)
    - 실패/재시도는 워커/소비자 측에서 관리(최소 재시도 정책 포함)

### Service 계층 상세 시그니처

#### AnswerApplicationService

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class AnswerApplicationService {

    /**
     * 답변 제출 (연습/단일 답변)
     * @throws QuestionNotFoundException 질문이 존재하지 않는 경우 (404)
     * @throws QuestionDisabledException 질문이 비활성화된 경우 (400)
     * @throws InvalidFileFormatException 파일 형식이 유효하지 않은 경우 (400)
     * @throws FileSizeExceededException 파일 크기가 초과된 경우 (400)
     * @throws FileUploadFailedException 파일 업로드에 실패한 경우 (500)
     */
    @Transactional
    public AnswerSubmitResult submit(Long accountId, AnswerSubmitCommand command)
            throws QuestionNotFoundException, QuestionDisabledException,
                   InvalidFileFormatException, FileSizeExceededException, FileUploadFailedException;

    /**
     * 세션 기반 답변 제출 (실전 모드)
     * @throws SessionNotFoundException 세션이 존재하지 않는 경우 (404)
     * @throws SessionAccessDeniedException 본인 세션이 아닌 경우 (403)
     * @throws InvalidSessionStatusException 세션 상태가 유효하지 않은 경우 (409)
     * @throws QuestionNotFoundException 질문이 존재하지 않는 경우 (404)
     * @throws DuplicateAnswerException 동일 질문에 대한 중복 답변인 경우 (409)
     */
    @Transactional
    public AnswerSubmitResult submitWithSession(Long accountId, String sessionId, AnswerSubmitCommand command)
            throws SessionNotFoundException, SessionAccessDeniedException,
                   InvalidSessionStatusException, QuestionNotFoundException, DuplicateAnswerException;

    /**
     * 답변 목록 조회 (본인 답변만)
     * @throws InvalidCursorException 커서 형식이 유효하지 않은 경우 (400)
     */
    public AnswerListResult getList(Long accountId, AnswerListQuery query)
            throws InvalidCursorException;

    /**
     * 답변 상세 조회
     * @throws AnswerNotFoundException 답변이 존재하지 않는 경우 (404)
     * @throws AnswerAccessDeniedException 본인 답변이 아닌 경우 (403)
     */
    public AnswerDetailResult getDetail(Long accountId, Long answerId, AnswerDetailQuery query)
            throws AnswerNotFoundException, AnswerAccessDeniedException;

    /**
     * AI 피드백 조회
     * @throws AnswerNotFoundException 답변이 존재하지 않는 경우 (404)
     * @throws AnswerAccessDeniedException 본인 답변이 아닌 경우 (403)
     */
    public FeedbackResult getFeedback(Long accountId, Long answerId)
            throws AnswerNotFoundException, AnswerAccessDeniedException;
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
    public Answer createAnswer(Long accountId, Long questionId, String answerContent,
                               String audioUrl, String videoUrl, AnswerType type);

    /**
     * 답변 소유권 검증
     * @throws AnswerAccessDeniedException 본인 답변이 아닌 경우
     */
    public void validateOwnership(Answer answer, Long accountId)
            throws AnswerAccessDeniedException;

    /**
     * 답변 상태 전이
     * @throws InvalidAnswerStatusTransitionException 허용되지 않는 상태 전이인 경우
     */
    public void transitionStatus(Answer answer, AnswerStatus nextStatus)
            throws InvalidAnswerStatusTransitionException;

    /**
     * 중복 답변 검증 (세션 내 동일 질문)
     * @throws DuplicateAnswerException 이미 답변이 존재하는 경우
     */
    public void checkDuplicateAnswer(String sessionId, Long questionId)
            throws DuplicateAnswerException;

    /**
     * 답변 텍스트 유효성 검증
     * @throws InvalidAnswerContentException 답변 내용이 유효하지 않은 경우
     */
    public void validateAnswerContent(String answerText, String audioUrl)
            throws InvalidAnswerContentException;
}
```

#### ImmediateFeedbackService

```java
@Service
@RequiredArgsConstructor
public class ImmediateFeedbackService {

    /**
     * 즉각 피드백 생성 (동기 처리)
     * @param questionId 질문 ID
     * @param answerText 답변 텍스트
     * @return 키워드 체크리스트 기반 즉각 피드백
     */
    public ImmediateFeedback evaluate(Long questionId, String answerText);

    /**
     * 핵심 키워드 추출
     * @return 질문별 핵심 키워드 목록
     */
    public List<Keyword> extractKeywords(Long questionId);

    /**
     * 키워드 포함 여부 체크
     * @return 키워드별 포함 여부 결과
     */
    public List<KeywordCheckResult> checkKeywords(String answerText, List<Keyword> keywords);
}
```

#### AiFeedbackOrchestrator

```java
@Service
@RequiredArgsConstructor
public class AiFeedbackOrchestrator {

    /**
     * AI 피드백 생성 이벤트 발행 (Kafka)
     * @param answerId 피드백 생성 대상 답변 ID
     * @throws FeedbackEnqueueFailedException 이벤트 발행에 실패한 경우
     */
    public void enqueue(Long answerId)
            throws FeedbackEnqueueFailedException;

    /**
     * 피드백 처리 상태 조회
     * @return PROCESSING, COMPLETED, FAILED, FAILED_RETRYABLE 중 하나
     */
    public FeedbackStatus getStatus(Long answerId);

    /**
     * 피드백 재시도 요청
     * @throws FeedbackRetryNotAllowedException 재시도가 허용되지 않는 경우
     */
    public void requestRetry(Long answerId)
            throws FeedbackRetryNotAllowedException;
}
```

#### FileUploadService

```java
@Service
@RequiredArgsConstructor
public class FileUploadService {

    /**
     * 파일 업로드 (음성/비디오)
     * @throws InvalidFileFormatException 파일 형식이 유효하지 않은 경우
     * @throws FileSizeExceededException 파일 크기가 초과된 경우
     * @throws FileUploadFailedException 업로드에 실패한 경우
     */
    public FileUploadResult upload(MultipartFile file, FileType fileType)
            throws InvalidFileFormatException, FileSizeExceededException, FileUploadFailedException;

    /**
     * 파일 형식 검증
     * @throws InvalidFileFormatException MIME 타입이 허용 목록에 없는 경우
     */
    public void validateFormat(MultipartFile file, FileType fileType)
            throws InvalidFileFormatException;

    /**
     * 파일 크기 검증
     * @throws FileSizeExceededException 파일 크기가 제한을 초과한 경우
     */
    public void validateSize(MultipartFile file, FileType fileType)
            throws FileSizeExceededException;
}
```

#### STTService

```java
@Service
@RequiredArgsConstructor
public class STTService {

    /**
     * 음성 → 텍스트 변환 (동기)
     * @param audioUrl 음성 파일 URL
     * @return 변환된 텍스트
     * @throws STTProcessingException 변환에 실패한 경우
     */
    public String transcribe(String audioUrl)
            throws STTProcessingException;

    /**
     * 변환 상태 조회
     * @return PROCESSING, COMPLETED, FAILED 중 하나
     */
    public TranscriptionStatus getStatus(Long answerId);
}
```

## **데이터베이스 스키마 (ERD)**

### **주요 테이블(Answer 도메인 중심)**

| 테이블명 | 역할 | 주요 컬럼 |
| --- | --- | --- |
| **ANSWER** | 사용자 답변 원본 | answer_id, question_id, account_id, answer_content, answer_ai_feedback |
| **ANSWER_METRIC** | 답변 평가 점수(레이더 차트) | answer_id, metric_id, answer_metric_score |
| **METRIC** | 평가 지표 | metric_id, metric_nm, metric_desc, use_yn |
| **ANSWER_HASHTAG** | 답변-태그 매핑 | answer_id, tag_id |
| **HASHTAG** | 태그 | tag_id, tag_nm |
| **FILE** | 음성/비디오 파일 | file_id, file_url, file_mime_type |
| **ANSWER_SESSION** | 실전/세션 기반 답변 흐름 | answer_session_id, account_id, mode, status, current_depth |

# **CASCADE 구현**

## 1) 유저 중심 CASCADE (account 삭제 시)

```mermaid
graph TD
  UA[USER_ACCOUNT 삭제<br/>Application 처리]
  AN[ANSWER<br/>CASCADE/Soft Delete]
  AM[ANSWER_METRIC<br/>CASCADE]
  AH[ANSWER_HASHTAG<br/>CASCADE]
  AS[ANSWER_SESSION<br/>CASCADE]

  UA -.->|account_id| AN
  AN -->|answer_id| AM
  AN -->|answer_id| AH
  UA -.->|account_id| AS

```

- `ANSWER`는 보관 정책에 따라:
    - **Soft Delete**(deleted_at/use_yn 같은 컬럼이 필요) 또는
    - 물리 삭제 + 하위 매핑(ANSWER_METRIC/ANSWER_HASHTAG) CASCADE

## 2) 질문 중심 CASCADE (question 삭제 시)

- 질문은 플랫폼 공용 데이터라 물리 삭제보다 `use_yn=false`가 더 자연스러움
- 즉, 질문 삭제로 Answer가 삭제되기보다는:
    - 질문 비활성화(use_yn=false)
    - Answer는 그대로 유지(과거 학습기록)

---

# **Exception 및 에러 코드 정의**

## Exception 계층 구조

```java
/**
 * 비즈니스 예외 기본 클래스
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

## 답변 관련 Exception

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

/**
 * 답변 내용이 유효하지 않은 경우 (400 Bad Request)
 */
public class InvalidAnswerContentException extends BusinessException {

    public InvalidAnswerContentException(String reason) {
        super(ErrorCode.INVALID_ANSWER_CONTENT,
              String.format("답변 내용이 유효하지 않습니다: %s", reason));
    }
}

/**
 * 답변 상태 전이가 허용되지 않는 경우 (400 Bad Request)
 */
public class InvalidAnswerStatusTransitionException extends BusinessException {

    public InvalidAnswerStatusTransitionException(AnswerStatus from, AnswerStatus to) {
        super(ErrorCode.INVALID_ANSWER_STATUS_TRANSITION,
              String.format("허용되지 않는 답변 상태 전이입니다: %s → %s", from, to));
    }
}
```

## 질문 관련 Exception

```java
/**
 * 질문을 찾을 수 없는 경우 (404 Not Found)
 */
public class QuestionNotFoundException extends BusinessException {

    public QuestionNotFoundException(Long questionId) {
        super(ErrorCode.QUESTION_NOT_FOUND,
              String.format("질문을 찾을 수 없습니다: %d", questionId));
    }
}

/**
 * 질문이 비활성화된 경우 (400 Bad Request)
 */
public class QuestionDisabledException extends BusinessException {

    public QuestionDisabledException(Long questionId) {
        super(ErrorCode.QUESTION_DISABLED,
              String.format("비활성화된 질문입니다: %d", questionId));
    }
}
```

## 파일 관련 Exception

```java
/**
 * 파일 형식이 유효하지 않은 경우 (400 Bad Request)
 */
public class InvalidFileFormatException extends BusinessException {

    public InvalidFileFormatException(String mimeType, List<String> allowedTypes) {
        super(ErrorCode.INVALID_FILE_FORMAT,
              String.format("지원하지 않는 파일 형식입니다: %s (허용: %s)", mimeType, String.join(", ", allowedTypes)));
    }
}

/**
 * 파일 크기가 초과된 경우 (400 Bad Request)
 */
public class FileSizeExceededException extends BusinessException {

    public FileSizeExceededException(long actualSize, long maxSize) {
        super(ErrorCode.FILE_SIZE_EXCEEDED,
              String.format("파일 크기가 제한을 초과했습니다: %dMB (최대: %dMB)", actualSize / 1024 / 1024, maxSize / 1024 / 1024));
    }
}

/**
 * 파일 업로드에 실패한 경우 (500 Internal Server Error)
 */
public class FileUploadFailedException extends BusinessException {

    public FileUploadFailedException(String reason) {
        super(ErrorCode.FILE_UPLOAD_FAILED,
              String.format("파일 업로드에 실패했습니다: %s", reason));
    }
}
```

## 피드백 관련 Exception

```java
/**
 * 피드백 이벤트 발행에 실패한 경우 (500 Internal Server Error)
 */
public class FeedbackEnqueueFailedException extends BusinessException {

    public FeedbackEnqueueFailedException(Long answerId) {
        super(ErrorCode.FEEDBACK_ENQUEUE_FAILED,
              String.format("피드백 생성 요청에 실패했습니다: answerId=%d", answerId));
    }
}

/**
 * 피드백 재시도가 허용되지 않는 경우 (400 Bad Request)
 */
public class FeedbackRetryNotAllowedException extends BusinessException {

    public FeedbackRetryNotAllowedException(Long answerId, FeedbackStatus status) {
        super(ErrorCode.FEEDBACK_RETRY_NOT_ALLOWED,
              String.format("피드백 재시도가 허용되지 않습니다: answerId=%d, status=%s", answerId, status));
    }
}
```

## STT 관련 Exception

```java
/**
 * STT 처리에 실패한 경우 (500 Internal Server Error)
 */
public class STTProcessingException extends BusinessException {

    public STTProcessingException(String reason) {
        super(ErrorCode.STT_PROCESSING_FAILED,
              String.format("음성 변환에 실패했습니다: %s", reason));
    }
}
```

## 커서/페이지네이션 관련 Exception

```java
/**
 * 커서 형식이 유효하지 않은 경우 (400 Bad Request)
 */
public class InvalidCursorException extends BusinessException {

    public InvalidCursorException(String cursor) {
        super(ErrorCode.INVALID_CURSOR,
              String.format("유효하지 않은 커서입니다: %s", cursor));
    }
}
```

## ErrorCode Enum 정의

```java
/**
 * Answer 도메인 에러 코드 정의
 */
@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    // ==================== 답변 관련 (ANSWER) ====================
    ANSWER_NOT_FOUND(404, "A001", "답변을 찾을 수 없습니다"),
    ANSWER_ACCESS_DENIED(403, "A002", "답변에 대한 접근 권한이 없습니다"),
    DUPLICATE_ANSWER(409, "A003", "이미 해당 질문에 대한 답변이 존재합니다"),
    INVALID_ANSWER_CONTENT(400, "A004", "답변 내용이 유효하지 않습니다"),
    INVALID_ANSWER_STATUS_TRANSITION(400, "A005", "허용되지 않는 답변 상태 전이입니다"),

    // ==================== 질문 관련 (QUESTION) ====================
    QUESTION_NOT_FOUND(404, "Q001", "질문을 찾을 수 없습니다"),
    QUESTION_DISABLED(400, "Q002", "비활성화된 질문입니다"),

    // ==================== 파일 관련 (FILE) ====================
    INVALID_FILE_FORMAT(400, "F001", "지원하지 않는 파일 형식입니다"),
    FILE_SIZE_EXCEEDED(400, "F002", "파일 크기가 제한을 초과했습니다"),
    FILE_UPLOAD_FAILED(500, "F003", "파일 업로드에 실패했습니다"),

    // ==================== 피드백 관련 (FEEDBACK) ====================
    FEEDBACK_NOT_READY(202, "FB001", "피드백 생성 중입니다"),
    FEEDBACK_GENERATION_FAILED(500, "FB002", "피드백 생성에 실패했습니다"),
    FEEDBACK_ENQUEUE_FAILED(500, "FB003", "피드백 생성 요청에 실패했습니다"),
    FEEDBACK_RETRY_NOT_ALLOWED(400, "FB004", "피드백 재시도가 허용되지 않습니다"),

    // ==================== STT 관련 (STT) ====================
    STT_PROCESSING_FAILED(500, "ST001", "음성 변환에 실패했습니다"),

    // ==================== 세션 관련 (SESSION) ====================
    SESSION_NOT_FOUND(404, "S001", "세션을 찾을 수 없습니다"),
    SESSION_ACCESS_DENIED(403, "S002", "세션에 대한 접근 권한이 없습니다"),
    INVALID_SESSION_STATUS(409, "S003", "세션 상태가 유효하지 않습니다"),

    // ==================== 페이지네이션 관련 (PAGINATION) ====================
    INVALID_CURSOR(400, "P001", "유효하지 않은 커서입니다"),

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

## 공통 ErrorResponse DTO

```java
/**
 * API 에러 응답 DTO
 */
public record ErrorResponse(
    String code,          // 에러 코드 (예: "A001")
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
  "code": "A001",
  "message": "답변을 찾을 수 없습니다",
  "detail": "답변을 찾을 수 없습니다: 12345",
  "timestamp": "2026-01-18T10:30:00Z",
  "path": "/api/v1/answers/12345"
}
```

## HTTP 상태 코드 매핑

| HTTP Status | ErrorCode | 설명 |
|-------------|-----------|------|
| **400 Bad Request** | `INVALID_ANSWER_CONTENT` | 답변 내용 유효성 검증 실패 |
| | `INVALID_ANSWER_STATUS_TRANSITION` | 허용되지 않는 답변 상태 전이 |
| | `QUESTION_DISABLED` | 비활성화된 질문에 답변 시도 |
| | `INVALID_FILE_FORMAT` | 지원하지 않는 파일 형식 |
| | `FILE_SIZE_EXCEEDED` | 파일 크기 초과 (최대 10MB/100MB) |
| | `FEEDBACK_RETRY_NOT_ALLOWED` | 재시도 불가능한 상태에서 재시도 요청 |
| | `INVALID_CURSOR` | 커서 형식 오류 |
| | `INVALID_INPUT` | Bean Validation 실패 |
| **401 Unauthorized** | `UNAUTHORIZED` | 인증 토큰 없음/만료 |
| **403 Forbidden** | `ANSWER_ACCESS_DENIED` | 타인의 답변 접근 |
| | `SESSION_ACCESS_DENIED` | 타인의 세션 접근 |
| | `FORBIDDEN` | 일반 권한 거부 |
| **404 Not Found** | `ANSWER_NOT_FOUND` | 답변 미존재 (또는 Soft Delete) |
| | `QUESTION_NOT_FOUND` | 질문 미존재 |
| | `SESSION_NOT_FOUND` | 세션 미존재 |
| **409 Conflict** | `DUPLICATE_ANSWER` | 동일 질문에 대한 중복 답변 |
| | `INVALID_SESSION_STATUS` | 세션 상태 불일치 (COMPLETED/CANCELED 등) |
| **500 Internal Server Error** | `FILE_UPLOAD_FAILED` | 파일 업로드 실패 |
| | `FEEDBACK_GENERATION_FAILED` | AI 피드백 생성 실패 |
| | `FEEDBACK_ENQUEUE_FAILED` | Kafka 이벤트 발행 실패 |
| | `STT_PROCESSING_FAILED` | STT 변환 실패 |
| | `INTERNAL_SERVER_ERROR` | 예상치 못한 서버 오류 |

## GlobalExceptionHandler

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

---

## **API 명세 (API Specifications)**

- **목차:**
1. [답변 목록 조회 API]
2. [답변 상세 조회 API]
3. [실전모드 답변 제출API]
4. [AI 피드백 조회 API]

---

## 1. 답변 목록 조회 API

### API

- `GET /api/v1/answers`

### Request

- Header: `Authorization: Bearer {access_token}`
- Query(모두 선택):
    - `type`: `PRACTICE_INTERVIEW | REAL_INTERVIEW | PORTFOLIO_INTERVIEW`
    - `category`: `OS | NETWORK | DB | DATA_STRUCTURE | ALGORITHM`
    - `date_from`, `date_to`: `YYYY-MM-DD`
    - `limit`: 기본 10, 최대 50
    - `cursor`: 다음 페이지 조회용 커서
    - `expand`: `question, feedback`

### Cursor Spec (정렬/커서 규칙)

- 정렬 기준: `created_at DESC, answer_id DESC` (동일 created_at tie-breaker)
- 커서 payload:
    - `last_created_at`: `YYYY-MM-DDTHH:mm:ss`
    - `last_answer_id`: Long
- `cursor` 전달 방식:
    - `cursor = Base64(JSON.stringify({last_created_at, last_answer_id}))`

### Response (200)

- `message`: `learning_records_retrieval_success`
- `data.records[]`:
    - answer_id
    - type
    - answered_at
    - (expand=question) question 정보 포함
    - (expand=feedback) feedback_available 등 요약 포함

### 설계 이유

- 조회 전용이므로 GET
- 필터/기간/페이지네이션은 표현 방식이므로 Query로 처리
- `expand`로 payload 폭발 방지 + 필요 시 조인 수행

### 구현 상세

- **권한/소유권:** `ANSWER.account_id = :accountId`가 강제 조건
- **성능 최적화**
    - `expand`가 없으면 `ANSWER` 단독 조회로 끝낸다
    - `expand`는 batch 조회로 N+1 방지
- 처리 로직 :
    1. **인증 토큰에서 `account_id`(현재 사용자) 추출**
    2. **요청 파라미터 유효성 검증**
        - `type`: 허용 enum만
        - `category`: 허용 enum만
        - `date_from`, `date_to`: `YYYY-MM-DD` 파싱, `date_from <= date_to` 검증
        - `limit`: 1~100 (최대값 제한)
        - `expand`: 허용값 집합(`question`, `feedback`)만
        - `cursor`(있다면):
            - Base64 decode → JSON parse
            - `last_created_at` timestamp 파싱 가능해야 함
            - `last_answer_id` 양수 Long
    3. ANSWER 기반으로 목록 조회(본인 소유만)
        - 조건:
            - `account_id = :accountId`
            - `type = :type`
            - `question_ctg = :category` (QUESTION join 없이 Answer에 category가 없다면 질문을 통해 필터링 필요 → 정책 결정)
            - `created_at between :date_from~:date_to`
        - 정렬:
            - `ORDER BY created_at DESC, answer_id DESC`
        - 조회 개수:
            - `LIMIT :limit + 1`
                - 다음 페이지 존재 여부(has_next) 판단용
    4. has_next / next_cursor 계산
        - 조회 결과가 `limit + 1`개이면:
            - has_next = true
            - 마지막 1개는 버리고 limit개만 응답에 포함
        - `next_cursor`는 “이번 응답의 마지막 record” 기준으로 생성:
            - `next_cursor.last_created_at = lastRecord.created_at`
            - `next_cursor.last_answer_id = lastRecord.answer_id`
            - 이를 JSON → Base64로 인코딩해 응답에 포함
    5. **expand=question 이면 질문 배치 조회**
        - 목록의 `question_id`를 IN으로 묶어 `QUESTION` batch 조회 후 매핑
        - `use_yn=false`인 질문도 과거 답변이므로 **조회 가능**
    6. **expand=feedback 이면 피드백 요약 배치 조회**
        - `ANSWER_METRIC`를 `answer_id IN (...)`으로 batch 조회
        - 요약만 필요한 경우:
            - `feedback_available = exists(answer_metric or answer_ai_feedback)`
            - `ai_feedback_status`는 `ANSWER.answer_status_cd` 기반으로 매핑
    7. **응답 DTO 변환 후 반환**
        - `records[]` 구성
        - `unread_count` 같은 집계가 필요하면 별도 쿼리/캐시 사용
    - 트랜잭션 관리
    - 조회 전용: **READ ONLY 트랜잭션**
    - 격리: READ COMMITTED

---

## 2. 답변 상세 조회 API

### API

- `GET /api/v1/answers/{answer_id}`

### Request

- Header: `Authorization: Bearer {access_token}`
- Path: `answer_id`
- Query: `expand=question, feedback, immediate_feedback`

### Response (200)

- `message`: `record_retrieval_success`
- `data`:
    - Answer 본문/파일 URL
    - Question(옵션)
    - Immediate feedback(옵션)
    - AI feedback(옵션)

### 권한

- **본인 소유 Answer만 조회 가능**
    - `ANSWER.account_id == current_user.account_id` 아니면 403

### 구현 상세

- 핵심은 “단건 조회 + 소유권 검증”
- expand에 따라 추가 조인/추가 조회 수행
- 단건 조회는 “SELECT + 소유권 검증”이 핵심
- expand에 따른 응답 계약을 고정해야 프론트가 안정적으로 구현 가능
- 즉각 피드백 저장 정책
    - 상세 조회에서 immediate_feedback 제공
- 처리 로직 :
    1. 인증 토큰에서 `account_id` 추출
    2. Path Variable 유효성 검증
        - `answer_id` 숫자형/양수
    3. ANSWER 단건 조회
    4. 소유권 검증
        - `ANSWER.account_id != :accountId` → `403 forbidden`
    5. expand 파싱 및 추가 조회
        - `expand=question`:
            - `QUESTION` 조회 후 포함
        - `expand=feedback`:
            - `ANSWER.answer_status_cd` 확인
            - COMPLETED면 `ANSWER_METRIC`, `ANSWER.answer_ai_feedback` 포함
            - PROCESSING이면 `ai_feedback_status=PROCESSING`만 제공
            - FAILED면 `ai_feedback_status=FAILED`
        - `expand=immediate_feedback`:
            - 즉각 피드백을 DB에 저장하지 않는다면 재계산 불가 → 저장 정책 확정 필요
    6. 응답 DTO 반환
    
    ### 트랜잭션 관리
    
    - READ ONLY 트랜잭션

---

## 3. 답변 제출 API (연습/단일 답변)

### API

- `POST /api/v1/interview/answers`
- Content-Type: `multipart/form-data`

### Request

- Header: `Authorization: Bearer {access_token}`
- Body:
    - `question_id` (필수)
    - `audio_file` (선택)
    - `answer_text` (선택)

### Response (201)

- `message`: `answer_submitted_success`
- `data`:
    - answer_id
    - transcribed_text
    - audio_url
    - immediate_feedback.keywords[]
    - ai_feedback_status: `processing`

### 구현상세

- 처리 로직 :
    1. 인증 토큰에서 `account_id` 추출
    2. 요청 유효성 검증
        - `question_id` 필수
        - `answer_text` 또는 `audio_file` 중 최소 1개 필수
        - 파일이 있으면:
            - MIME allowlist(예: audio/*)
            - 크기 제한 10MB
    3. QUESTION 존재/사용 여부 검증
        - 없으면 404 `question_not_found`
        - 비활성(use_yn=false)이면 정책:
            - 차단(400) 또는 허용(과거 질문 답변 가능) 중 하나 확정
    4. 멱등성 키 처리
        - 헤더 `Idempotency-Key`가 있으면 Redis에 `idemp:{accountId}:{key}`로 저장(TTL 10분)
        - 이미 존재하면 이전 결과 반환(200)
    5. 파일 저장
        - FILE row 생성(메타데이터)
        - 스토리지 업로드(S3 등)
        - 업로드 성공 후 `file_url` 확정
    6. STT 처리 여부 결정
        - `audio_file` 제출이면:
            - STT 동기(제출 응답에 transcribed_text 포함)
    7. ANSWER 생성 및 상태 세팅
        - `answer_content = answer_text || stt_text`
        - `answer_status_cd`:
            - 텍스트만: `IMMEDIATE_FEEDBACK_READY` 또는 `SUBMITTED`(정책)
            - 오디오+동기 STT: STT 완료 후 `IMMEDIATE_FEEDBACK_READY`
    8. **즉각 피드백 생성(동기)**
        - `ImmediateFeedbackService.evaluate(questionId, answerText)`
        - 결과를 저장 정책에 따라:
            - 저장한다면 `ANSWER.answer_immediate_feedback_json`에 저장
            - 저장 안 하면 response에만 담기
    9. 비동기 AI 피드백 트리거 enqueue
        - Kafka 이벤트 발행: `ANSWER_AI_FEEDBACK_REQUESTED(answer_id)`
        - `answer_status_cd = AI_FEEDBACK_PROCESSING`으로 전이(권장: enqueue 성공 후)
    10. 응답 반환
    - `201 answer_submitted_success`
    - `ai_feedback_status = processing`

### **트랜잭션 관리**

- 원자적(단일 트랜잭션)
    - QUESTION 검증(읽기)
    - FILE 메타 저장(업로드 성공 후)
    - ANSWER 저장
- **비원자 처리**
    - Kafka 발행 + 워커 평가 + `ANSWER_METRIC` 저장 + `ANSWER.answer_ai_feedback` 업데이트
    - 알림(ANSWER_FEEDBACK) 발송

### 구현 상세

- **중복 제출 방지**
    - 기본은 비멱등(항상 새 answer 생성)
    - 네트워크 재전송만 막고 싶으면 `Idempotency-Key` 도입
- **상태 전이 규칙**
    - enqueue 성공: `AI_FEEDBACK_PROCESSING`
    - enqueue 실패: `FAILED_RETRYABLE` 또는 `SUBMITTED` 유지 후 재시도(정책 택1)
- **파일 업로드 방식 결정 필요**
    - 서버 multipart 업로드 후 presigned 방식으로 전환

---

## 4. 실전 세션 기반 답변 제출 API

### API

- `POST /api/v1/interview/sessions/{session_id}/answers`
- Content-Type: `multipart/form-data`

### Request

- `session_id` (Path)
- `question_id` (필수)
- `video_file` (필수)
- `answer_text` (필수)

### Response (201)

- answer_id, video_url, immediate_feedback, ai_feedback_status, next_question

### 구현 상세

- 처리 로직 :
    1. 인증 → `account_id` 추출
    2. Path 검증: `session_id` 형식(문자열/UUID) 검증
    3. **세션 조회 및 소유권 검증**
        - `ANSWER_SESSION.account_id == :accountId` 아니면 403
    4. 세션 상태 검증
        - `CREATED`, `IN_PROGRESS`만 허용
        - `COMPLETED/CANCELED/FAILED`면 409
    5. 요청 검증
        - `question_id` 필수
        - `video_file` 필수
        - `answer_text` 필수
    6. 파일 저장(FILE + 스토리지)
    7. ANSWER 생성
        - `type = REAL_INTERVIEW`
    8. 즉각 피드백 생성(동기)
    9. AI 피드백 enqueue(Kafka)
    10. 세션 진행 업데이트
        - `answer_session_current_depth += 1`
        - AI가 “종료 판단”이면 `ANSWER_SESSION.status = COMPLETED`
        - 계속 진행이면 `IN_PROGRESS`
    11. 응답 반환
        - `next_question` 포함 여부는 “질문 생성 방식”에 따라 결정
    
    ### 트랜잭션 관리
    
    - **원자적**
        - 세션 상태 검증 + Answer 생성 + depth 업데이트까지 한 트랜잭션
    - **비원자**
        - AI 평가 + 다음 질문 생성(있다면) + 알림

---

## 5. AI 피드백 조회 API

### API

- `GET /api/v1/interviews/answers/{answer_id}/feedback`

### Response

- 200: 완료
- 202: 처리 중
- 404: answer 없음
- 403: 본인 소유 아님

### 구현 상세

- 처리 로직 :
    1. 인증 → `account_id` 추출
    2. Path 검증: `answer_id`
    3. ANSWER 조회 + 소유권 검증
        - 없으면 404
        - 소유권 위반 403
    4. 상태 기반 응답 분기
        - `AI_FEEDBACK_PROCESSING`:
            - **202** 반환
            - data: `{ status: "PROCESSING", retry_after: 5 }`(권장)
        - `COMPLETED`:
            - **200** 반환
            - `ANSWER_METRIC`, `answer_ai_feedback` 포함
        - `FAILED_RETRYABLE`:
            - 202 또는 200(실패 상태 반환) 중 정책 택1
                
                (권장: 200 + status=FAILED, retry info)
                
        - `FAILED`:
            - 200 + status=FAILED + reason_code
    5. 응답 반환
    
    ### 트랜잭션 관리
    
    - READ ONLY
    
    ### 구현 상세
    
    - **피드백 데이터 소스**
        - 레이더 차트: `ANSWER_METRIC`
        - 코멘트: `ANSWER.answer_ai_feedback`
    - **Polling 최적화**
        - `Retry-After` 헤더
        - RateLimit: account 기준 분당 60회

---

# **사용 기술**

- Backend: Java / Spring Boot
- Database: **PostgreSQL**
- Cache: Redis
- Async: Kafka (AI 피드백 파이프라인)
- Storage: S3(or CDN) + FILE 테이블

---

# **이외 고려사항들**

## 성능 (Performance)

### 목표 SLA

```
답변 제출 API: 평균 500ms 이하 (파일 업로드 제외, 업로드 완료 후 서버 저장 기준)
답변 목록 조회: 평균 150ms 이하 (expand 미사용)
답변 상세 조회: 평균 200ms 이하 (expand=question,feedback)
AI 피드백 조회: 평균 100ms 이하
```

### 최적화 전략

1. **인덱스**
- `ANSWER(account_id, created_at DESC)` : “내 학습 기록 최신순”
- `ANSWER(question_id)` : 질문 기준 집계(통계/관리자)
- `ANSWER_METRIC(answer_id)` : 레이더 차트 조회
- `ANSWER_HASHTAG(answer_id)`, `ANSWER_HASHTAG(tag_id)` : 태그 기반 탐색
1. **expand 패턴**
- 기본 응답은 Answer 중심
- Question/Metric/Hashtag는 요청 시에만 포함
1. **캐싱**
- `METRIC` : TTL 1시간(거의 안 변함)
- `QUESTION` : TTL 1시간
- “최근 학습 기록 3개”: TTL 1분

---

## 보안 (Security)

- 소유권 검증: Answer/Session 모두 `account_id` 기반 403 처리
- 업로드 파일 검증:
    - MIME type allowlist
    - 최대 용량 제한
- Rate Limit(권장):
    - 답변 제출: 계정당 분당 N회(예: 10)
    - 피드백 조회: 계정당 분당 N회(예: 60)

---

## 운영 안정성 (Reliability)

### 재시도 메커니즘(비동기 피드백)

- LLM/외부 API 실패:
    - Retryable vs Permanent 구분
    - 최대 3회 재시도 + 지수 백오프(1m, 5m, 30m)
    - DLQ 적재 후 수동 재처리

### 모니터링

- 피드백 처리 성공률
- 워커 처리 지연(P95 latency)

---

## 데이터 정합성 (Data Consistency)

### 1) 중복 방지

- 답변 제출은 기본적으로 비멱등이지만, “재전송 중복 생성”은 막아야 함
    - 권장: `Idempotency-Key` + Redis TTL 10분
    - 또는 업로드 완료 후 서버에서 “최근 N초 내 동일 question_id 제출” 탐지(보조)

---

# **함께 논의하고 싶은 내용 (Open Questions)**

1. **ANSWER_METRIC 스코어 범위 정의**
    - score의 범위(0~100?)지정 필요
    - metric별 label/최대값/가중치가 필요한지 여부

---

# **용어 정의 (Glossary)**

- **Answer**: 사용자가 질문에 대해 제출한 답변(텍스트/음성/비디오)
- **Immediate Feedback**: 제출 직후 동기적으로 제공되는 키워드 체크/간단 평가
- **AI Feedback**: 비동기 파이프라인(Kafka/Worker)로 생성되는 레이더 차트/총평/개선점
- **Metric**: 답변 평가 지표(논리 구조, 개념 정확도 등)
- **expand 패턴**: 기본 응답은 최소화하고 연관 리소스를 요청 시에만 포함하는 패턴

## 답변 상태 (Answer Status)

> ANSWER 하나가 “제출 → (선택) 음성 변환 → 즉각 피드백 → AI 평가 → 완료/실패” 흐름을 가지므로,
> 
> 
> 상태는 **파이프라인 기준 + 조회 API 계약 기준**으로 정의한다.
> 

### **ANSWER**

- **SUBMITTED**
    - 사용자가 답변을 제출하여 Answer 리소스가 생성된 상태
    - 파일 저장/DB 저장 완료
    - 아직 STT 또는 AI 피드백이 시작되지 않았을 수 있음
- **TRANSCRIBING**
    - 음성/비디오 답변에 대해 STT(음성 → 텍스트) 처리 중인 상태
    - 텍스트 답변만 제출한 경우는 이 상태를 거치지 않음
- **IMMEDIATE_FEEDBACK_READY**
    - 답변 텍스트가 준비되어 즉각 피드백(키워드 체크리스트 등) 생성이 가능한 상태
    - 클라이언트는 이 시점부터 immediate_feedback 조회 가능
- **AI_FEEDBACK_PROCESSING**
    - LLM/평가 파이프라인이 실행 중인 상태
    - 메트릭 산출, 요약 코멘트 생성 진행 단계
- **COMPLETED**
    - AI 피드백 생성이 모두 완료된 상태
    - 레이더 차트, 종합 평가, 개선 포인트 조회 가능
    - ANSWER_FEEDBACK 알림 발송 트리거 가능
- **FAILED_RETRYABLE**
    - 외부 API 오류, 타임아웃 등으로 인해 일시적으로 실패한 상태
    - 재시도 큐 대상 (exponential backoff)
- **FAILED**
    - 재시도 불가능한 영구 실패 상태
    - 파일 손상, 포맷 오류, 정책 위반, 재시도 횟수 초과 등
    - 피드백 API는 실패 상태로 응답

---

## AI 피드백 조회 상태 (Feedback Status – API 표현용)

- **PROCESSING**
    - AI 피드백 생성 중
    - HTTP 202 또는 200 + status=processing
- **COMPLETED**
    - 피드백 생성 완료
    - 레이더 차트, 종합 평가 제공
- **FAILED**
    - 피드백 생성 실패
    - 실패 사유 코드 포함 가능
- **NOT_AVAILABLE**
    - Answer는 존재하지만 피드백 대상이 아닌 경우(정책적 예외)

---

## 실전 면접 세션 상태 (Answer Session Status)

### **ANSWER_SESSION**

- **CREATED**
    - 세션 생성 완료
    - 아직 질문이 시작되지 않은 상태
- **IN_PROGRESS**
    - 면접 세션 진행 중
    - 질문/답변/꼬리질문 반복 단계
- **COMPLETED**
    - 정상 종료
    - 최대 질문 수 도달 또는 AI 종료 판단
- **CANCELED**
    - 사용자가 중도 종료
- **FAILED**
    - 시스템 오류로 인한 세션 종료

---

## 파이프라인 용어

- **즉각 피드백 (Immediate Feedback)**
    
    키워드 포함 여부, 필수 개념 체크 등 규칙 기반 피드백
    
    → Answer 생성 직후 제공, UX 즉시성 목적
    
- **AI 피드백 (AI Feedback)**
    
    LLM 기반 평가
    
    → 메트릭 점수, 레이더 차트, 종합 코멘트, 개선 포인트
    
- **STT (Speech To Text)**
    
    음성/비디오 답변을 텍스트로 변환하는 전처리 단계
    

---
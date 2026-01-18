# **배경 (Background)**

## **프로젝트 목표 (Objective)**

- 면접 질문의 **체계적 관리와 카테고리별 분류**를 통해 사용자에게 최적화된 학습 경로를 제공하고, **AI 기반 꼬리질문 생성**을 통해 실전 면접과 유사한 경험을 제공한다.
- Question 도메인은 다음을 핵심 목표로 삼는다:
    1. 질문 풀 관리 → 2) 카테고리/유형별 질문 제공 → 3) 꼬리질문 계층 구조 관리 → 4) 질문 검색 및 추천

## **문제 정의 (Problem)**

**비즈니스 문제**

- 질문 데이터가 체계적으로 관리되지 않으면 사용자에게 중복되거나 부적절한 질문이 제공될 수 있다.
- 꼬리질문의 계층 구조가 없으면 실전 면접처럼 깊이 있는 대화형 학습이 불가능하다.
- 질문 카테고리와 유형이 유연하지 않으면 새로운 도메인 추가 시 재배포가 필요해진다.

**기술적 문제**

- 꼬리질문의 계층 구조를 효율적으로 저장하고 조회하려면 Nested Sets 또는 Closure Table 같은 트리 모델이 필요하다.
- 질문 검색은 Full-Text Search가 필요하며, 인덱싱 전략이 중요하다.
- 질문의 비활성화(use_yn=false) 시 기존 답변과의 정합성을 유지해야 한다.

## **가설 (Hypothesis)**

- 질문을 **카테고리/유형별로 체계화**하고 **Nested Sets 기반 꼬리질문 계층 구조**를 제공하면, 사용자의 **학습 만족도와 실전 대응 능력**이 향상될 것이다.
- 질문 비활성화 정책과 Soft Delete를 적용하면 운영 안정성과 데이터 정합성이 확보된다.

---

# **목표가 아닌 것 (Non-goals)**

1. **사용자 생성 질문 (User-Generated Questions)**
    - 현재는 플랫폼에서 제공하는 질문만 지원
    - 향후 커뮤니티 기반 질문 등록 검토
2. **실시간 난이도 조정**
    - 현재는 고정된 질문 풀에서 랜덤/순차 제공
    - 향후 사용자 수준 기반 적응형 질문 시스템 검토
3. **다국어 질문 지원**
    - 초기에는 한국어 질문만 지원
    - 향후 영어 면접 질문 추가 검토

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **추상화 클래스 다이어그램**

```mermaid
classDiagram
  class QuestionController {
    +getQuestions(query): ApiResponse~QuestionListResponse~
    +getQuestionDetail(questionId): ApiResponse~QuestionDetailResponse~
    +searchQuestions(keyword): ApiResponse~QuestionSearchResponse~
    +getCategories(): ApiResponse~CategoryListResponse~
    +getFollowUpQuestions(questionId): ApiResponse~FollowUpQuestionListResponse~
  }

  class QuestionApplicationService {
    +getList(query): QuestionListResult
    +getDetail(questionId): QuestionDetailResult
    +search(keyword, filters): QuestionSearchResult
    +getCategories(): CategoryListResult
    +getFollowUpQuestions(questionId): FollowUpQuestionListResult
    +selectInitialQuestions(types, count): List~Question~
  }

  class QuestionDomainService {
    +validateQuestionExists(questionId): Question
    +validateQuestionActive(question): void
    +selectRandomQuestions(category, type, count): List~Question~
    +buildFollowUpHierarchy(rootQuestionId): QuestionTree
  }

  class FollowUpQuestionService {
    +generateFollowUpQuestion(answer, depth): Question
    +buildFollowUpPrompt(answer, depth): String
    +saveToHierarchy(parentQuestionId, newQuestion): QuestionHier
  }

  class QuestionRepository
  class QuestionCategoryRepository
  class QuestionHierRepository
  class QuestionHashtagRepository

  class Question
  class QuestionCategory
  class QuestionHier
  class Hashtag

  QuestionController --> QuestionApplicationService
  QuestionApplicationService --> QuestionDomainService
  QuestionApplicationService --> FollowUpQuestionService
  QuestionApplicationService --> QuestionRepository
  QuestionApplicationService --> QuestionCategoryRepository
  QuestionApplicationService --> QuestionHierRepository
  QuestionApplicationService --> QuestionHashtagRepository

  FollowUpQuestionService --> QuestionRepository
  FollowUpQuestionService --> QuestionHierRepository
```

**구현 상세**

### Controller 계층

- `QuestionController`
    - 질문 목록/상세/검색 요청 처리
    - Bean Validation으로 기본 형식 검증 후 Application Service에 위임
    - 카테고리 목록 조회 (캐시 활용)
    - 꼬리질문 계층 구조 조회

### Application Service 계층

- `QuestionApplicationService`
    - 유스케이스 오케스트레이션 (질문 조회, 검색, 필터링)
    - 캐싱 전략 적용 (카테고리, 자주 조회되는 질문)
    - expand 패턴 적용 (hashtags, category 등)

### Domain Service 계층

- `QuestionDomainService`
    - 질문 존재 여부 및 활성 상태 검증
    - 랜덤 질문 선정 로직 (가중치 적용 가능)
    - 꼬리질문 계층 구조 구축

- `FollowUpQuestionService`
    - LLM 기반 꼬리질문 생성
    - 프롬프트 구성 및 컨텍스트 관리
    - Nested Sets 모델 기반 계층 저장

### Service 계층 상세 시그니처

#### QuestionApplicationService

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class QuestionApplicationService {

    /**
     * 질문 목록 조회
     * @param query 필터 조건 (category, type, tags)
     * @return 페이지네이션된 질문 목록
     */
    public QuestionListResult getList(QuestionListQuery query);

    /**
     * 질문 상세 조회
     * @throws QuestionNotFoundException 질문이 존재하지 않는 경우 (404)
     */
    public QuestionDetailResult getDetail(Long questionId)
            throws QuestionNotFoundException;

    /**
     * 질문 검색 (Full-Text Search)
     * @param keyword 검색 키워드
     * @param filters 추가 필터 조건
     * @return 검색 결과
     */
    public QuestionSearchResult search(String keyword, QuestionSearchFilters filters);

    /**
     * 카테고리 목록 조회 (캐시 적용)
     * @return 활성화된 카테고리 목록
     */
    @Cacheable(value = "categories", key = "'all'")
    public CategoryListResult getCategories();

    /**
     * 꼬리질문 계층 조회
     * @throws QuestionNotFoundException 루트 질문이 존재하지 않는 경우 (404)
     */
    public FollowUpQuestionListResult getFollowUpQuestions(Long questionId)
            throws QuestionNotFoundException;

    /**
     * 초기 질문 선정 (세션 시작 시)
     * @param types 질문 유형 목록
     * @param count 선정할 질문 수
     * @return 선정된 질문 목록
     */
    public List<Question> selectInitialQuestions(List<QuestionType> types, Integer count);
}
```

#### QuestionDomainService

```java
@Service
@RequiredArgsConstructor
public class QuestionDomainService {

    /**
     * 질문 존재 여부 검증
     * @throws QuestionNotFoundException 질문이 존재하지 않는 경우
     */
    public Question validateQuestionExists(Long questionId)
            throws QuestionNotFoundException;

    /**
     * 질문 활성 상태 검증
     * @throws QuestionDisabledException 질문이 비활성화된 경우
     */
    public void validateQuestionActive(Question question)
            throws QuestionDisabledException;

    /**
     * 랜덤 질문 선정
     * @param category 카테고리 (Optional)
     * @param type 질문 유형 (Optional)
     * @param count 선정할 개수
     * @return 선정된 질문 목록
     */
    public List<Question> selectRandomQuestions(String category, QuestionType type, Integer count);

    /**
     * 꼬리질문 계층 구조 구축 (Nested Sets 기반)
     * @param rootQuestionId 루트 질문 ID
     * @return 계층 구조 트리
     */
    public QuestionTree buildFollowUpHierarchy(Long rootQuestionId);

    /**
     * 특정 깊이의 질문만 조회
     * @param depth 조회할 깊이 (1=메인, 2=1차 꼬리, 3=2차 꼬리)
     * @return 해당 깊이의 질문 목록
     */
    public List<Question> getQuestionsByDepth(Long rootQuestionId, Integer depth);
}
```

#### FollowUpQuestionService

```java
@Service
@RequiredArgsConstructor
public class FollowUpQuestionService {

    private static final int MAX_DEPTH = 3;

    /**
     * 꼬리질문 생성 (LLM 호출)
     * @param answer 부모 답변
     * @param depth 생성할 꼬리질문의 depth
     * @return 생성된 Question 엔티티
     * @throws MaxDepthExceededException depth가 3을 초과하는 경우
     * @throws FollowUpGenerationFailedException LLM 호출 실패 시
     */
    public Question generateFollowUpQuestion(Answer answer, Integer depth)
            throws MaxDepthExceededException, FollowUpGenerationFailedException;

    /**
     * 꼬리질문 생성용 LLM 프롬프트 구성
     * @return LLM에 전달할 프롬프트 문자열
     */
    public String buildFollowUpPrompt(Answer answer, Integer depth);

    /**
     * 꼬리질문을 계층 구조에 저장 (Nested Sets)
     * @param parentQuestionId 부모 질문 ID
     * @param newQuestion 새로 생성된 질문
     * @return 저장된 QuestionHier 엔티티
     * @throws QuestionNotFoundException 부모 질문이 존재하지 않는 경우
     */
    @Transactional
    public QuestionHier saveToHierarchy(Long parentQuestionId, Question newQuestion)
            throws QuestionNotFoundException;

    /**
     * Nested Sets의 Left/Right 값 재계산
     * @param parentNode 부모 노드
     */
    @Transactional
    public void recalculateNestedSetsValues(QuestionHier parentNode);
}
```

#### QuestionSearchService

```java
@Service
@RequiredArgsConstructor
public class QuestionSearchService {

    /**
     * Full-Text Search로 질문 검색
     * @param keyword 검색 키워드
     * @param filters 필터 조건 (category, type, use_yn)
     * @return 검색 결과 목록
     */
    public List<Question> search(String keyword, QuestionSearchFilters filters);

    /**
     * 자연어 검색 (MATCH ... AGAINST)
     * @param keyword 검색 키워드
     * @return 관련도순 정렬된 결과
     */
    public List<Question> naturalLanguageSearch(String keyword);

    /**
     * 태그 기반 질문 검색
     * @param tagIds 태그 ID 목록
     * @return 해당 태그가 달린 질문 목록
     */
    public List<Question> searchByTags(List<Long> tagIds);
}
```

---

## **데이터베이스 스키마 (ERD)**

### **주요 테이블 (Question 도메인 중심)**

| 테이블명 | 역할 | 주요 컬럼 |
| --- | --- | --- |
| **QUESTION** | 질문 정보 | question_id, question_content, question_type_cd, question_ctg, use_yn |
| **QUESTION_CATEGORY** | 카테고리 정의 | question_ctg, description |
| **QUESTION_HIER** | 꼬리질문 계층 (Nested Sets) | question_hier_tree_id, question_id, lft_no, rgt_no, depth_no |
| **QUESTION_HASHTAG** | 질문-태그 매핑 | question_id, tag_id |
| **HASHTAG** | 태그 정보 | tag_id, tag_nm |

### ERD 다이어그램

```mermaid
erDiagram
    QUESTION_CATEGORY ||--|{ QUESTION : "1:N"
    QUESTION ||--|{ QUESTION_HIER : "1:N"
    QUESTION ||--|{ QUESTION_HASHTAG : "1:N"
    QUESTION ||--|{ ANSWER : "1:N"
    HASHTAG ||--|{ QUESTION_HASHTAG : "1:N"
```

---

## **DDL (Data Definition Language)**

### QUESTION 테이블

```sql
-- ============================================================================
-- QUESTION: 면접 질문 정보
-- ============================================================================
CREATE TABLE QUESTION (
    -- PK
    question_id BIGSERIAL PRIMARY KEY,

    -- 비즈니스 컬럼
    question_content VARCHAR(200) NOT NULL,
    question_type_cd VARCHAR(50) NOT NULL,
    question_ctg VARCHAR(50) NOT NULL,
    use_yn BOOLEAN NOT NULL DEFAULT TRUE,

    -- 메타데이터
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP,
    deleted_at TIMESTAMP,

    -- 외래 키
    CONSTRAINT fk_question_category
        FOREIGN KEY (question_ctg) REFERENCES QUESTION_CATEGORY(question_ctg)
        ON DELETE RESTRICT
);

COMMENT ON TABLE QUESTION IS '면접 질문 정보';
COMMENT ON COLUMN QUESTION.question_id IS '질문 식별자 (PK)';
COMMENT ON COLUMN QUESTION.question_content IS '질문 내용 (최대 200자)';
COMMENT ON COLUMN QUESTION.question_type_cd IS '질문 유형 코드 (CS, SYSTEM_DESIGN, ALGORITHM 등)';
COMMENT ON COLUMN QUESTION.question_ctg IS '질문 카테고리 (FK: QUESTION_CATEGORY)';
COMMENT ON COLUMN QUESTION.use_yn IS '사용 여부 (true=활성, false=비활성)';
COMMENT ON COLUMN QUESTION.deleted_at IS '삭제 일시 (Soft Delete)';
```

### QUESTION_CATEGORY 테이블

```sql
-- ============================================================================
-- QUESTION_CATEGORY: 질문 카테고리 정의
-- ============================================================================
CREATE TABLE QUESTION_CATEGORY (
    -- PK (자연 키)
    question_ctg VARCHAR(50) PRIMARY KEY,

    -- 비즈니스 컬럼
    description VARCHAR(255),

    -- 메타데이터
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP
);

COMMENT ON TABLE QUESTION_CATEGORY IS '질문 카테고리 정의';
COMMENT ON COLUMN QUESTION_CATEGORY.question_ctg IS '카테고리 코드 (PK, 예: OS, NETWORK, DB)';
COMMENT ON COLUMN QUESTION_CATEGORY.description IS '카테고리 설명';
```

### QUESTION_HIER 테이블

```sql
-- ============================================================================
-- QUESTION_HIER: 꼬리질문 계층 구조 (Nested Sets 모델)
-- ============================================================================
CREATE TABLE QUESTION_HIER (
    -- PK
    question_hier_tree_id BIGSERIAL PRIMARY KEY,

    -- FK
    question_id BIGINT NOT NULL,

    -- Nested Sets 컬럼
    question_hier_lft_no INT NOT NULL,
    question_hier_rgt_no INT NOT NULL,
    question_hier_depth_no INT NOT NULL,
    question_hier_ord_no INT NOT NULL DEFAULT 1,

    -- 메타데이터
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- 외래 키
    CONSTRAINT fk_question_hier_question
        FOREIGN KEY (question_id) REFERENCES QUESTION(question_id)
        ON DELETE CASCADE,

    -- 제약조건
    CONSTRAINT chk_depth CHECK (question_hier_depth_no BETWEEN 1 AND 20),
    CONSTRAINT uk_question UNIQUE (question_id)
);

COMMENT ON TABLE QUESTION_HIER IS '꼬리질문 계층 구조 (Nested Sets 모델)';
COMMENT ON COLUMN QUESTION_HIER.question_hier_tree_id IS '트리 노드 식별자 (PK)';
COMMENT ON COLUMN QUESTION_HIER.question_id IS '질문 식별자 (FK: QUESTION)';
COMMENT ON COLUMN QUESTION_HIER.question_hier_lft_no IS 'Nested Sets Left 값';
COMMENT ON COLUMN QUESTION_HIER.question_hier_rgt_no IS 'Nested Sets Right 값';
COMMENT ON COLUMN QUESTION_HIER.question_hier_depth_no IS '계층 깊이 (1=메인, 2=1차꼬리, 3=2차꼬리)';
COMMENT ON COLUMN QUESTION_HIER.question_hier_ord_no IS '형제 노드 간 정렬 순서';
```

### QUESTION_HASHTAG 테이블

```sql
-- ============================================================================
-- QUESTION_HASHTAG: 질문-태그 매핑
-- ============================================================================
CREATE TABLE QUESTION_HASHTAG (
    -- 복합 PK
    question_id BIGINT NOT NULL,
    tag_id BIGINT NOT NULL,

    -- 메타데이터
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- 제약조건
    PRIMARY KEY (question_id, tag_id),

    -- 외래 키
    CONSTRAINT fk_question_hashtag_question
        FOREIGN KEY (question_id) REFERENCES QUESTION(question_id)
        ON DELETE CASCADE,
    CONSTRAINT fk_question_hashtag_tag
        FOREIGN KEY (tag_id) REFERENCES HASHTAG(tag_id)
        ON DELETE CASCADE
);

COMMENT ON TABLE QUESTION_HASHTAG IS '질문-태그 매핑';
COMMENT ON COLUMN QUESTION_HASHTAG.question_id IS '질문 식별자 (FK: QUESTION)';
COMMENT ON COLUMN QUESTION_HASHTAG.tag_id IS '태그 식별자 (FK: HASHTAG)';
```

### Index DDL

```sql
-- ============================================================================
-- QUESTION 인덱스
-- ============================================================================
CREATE INDEX idx_question_type
ON QUESTION (question_type_cd);

CREATE INDEX idx_question_ctg
ON QUESTION (question_ctg);

CREATE INDEX idx_question_type_ctg_use
ON QUESTION (question_type_cd, question_ctg, use_yn);

-- Full-Text Search 인덱스 (PostgreSQL)
CREATE INDEX idx_question_content_fts
ON QUESTION USING gin(to_tsvector('korean', question_content));

-- ============================================================================
-- QUESTION_HIER 인덱스
-- ============================================================================
CREATE INDEX idx_hier_lft_rgt
ON QUESTION_HIER (question_hier_lft_no, question_hier_rgt_no);

CREATE INDEX idx_hier_depth
ON QUESTION_HIER (question_hier_depth_no);

-- ============================================================================
-- QUESTION_HASHTAG 인덱스
-- ============================================================================
CREATE INDEX idx_question_hashtag_tag
ON QUESTION_HASHTAG (tag_id);
```

---

# **CASCADE 구현**

## 1) 질문 삭제 시 CASCADE

```mermaid
graph TD
    Q[QUESTION 삭제]
    QH[QUESTION_HASHTAG<br/>CASCADE]
    QHR[QUESTION_HIER<br/>CASCADE]
    AN[ANSWER<br/>CASCADE/정책 결정]

    Q --> QH
    Q --> QHR
    Q -.->|정책 결정 필요| AN

    style Q fill:#ff6b6b,stroke:#c92a2a,stroke-width:3px
    style QH fill:#ffd8a8
    style QHR fill:#ffd8a8
    style AN fill:#ffa8a8
```

**정책 결정:**
- `QUESTION` 삭제 시 `ANSWER`도 함께 삭제할지 여부
- **권장**: 질문은 `use_yn=false`로 비활성화만 하고, 물리적 삭제는 지양
- 이유: 기존 답변 데이터(학습 기록)가 유실되면 안 됨

## 2) 카테고리 삭제 시 RESTRICT

```mermaid
graph TD
    QC[QUESTION_CATEGORY 삭제 시도]
    Q[QUESTION이 참조 중?]
    RESTRICT[RESTRICT - 삭제 불가]
    DELETE[삭제 허용]

    QC --> Q
    Q -->|Yes| RESTRICT
    Q -->|No| DELETE

    style RESTRICT fill:#ff6b6b
    style DELETE fill:#a5d6a7
```

- 사용 중인 카테고리는 삭제 불가 (ON DELETE RESTRICT)
- 카테고리 삭제 전 해당 카테고리의 질문을 다른 카테고리로 이동 필요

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

/**
 * 꼬리질문 생성 실패 (500 Internal Server Error)
 */
public class FollowUpGenerationFailedException extends BusinessException {

    public FollowUpGenerationFailedException(String reason) {
        super(ErrorCode.FOLLOW_UP_GENERATION_FAILED,
              String.format("꼬리질문 생성에 실패했습니다: %s", reason));
    }
}
```

## 카테고리 관련 Exception

```java
/**
 * 카테고리를 찾을 수 없는 경우 (404 Not Found)
 */
public class CategoryNotFoundException extends BusinessException {

    public CategoryNotFoundException(String categoryCode) {
        super(ErrorCode.CATEGORY_NOT_FOUND,
              String.format("카테고리를 찾을 수 없습니다: %s", categoryCode));
    }
}

/**
 * 카테고리가 사용 중이어서 삭제할 수 없는 경우 (409 Conflict)
 */
public class CategoryInUseException extends BusinessException {

    public CategoryInUseException(String categoryCode, Long questionCount) {
        super(ErrorCode.CATEGORY_IN_USE,
              String.format("카테고리가 사용 중입니다: %s (%d개의 질문이 참조 중)", categoryCode, questionCount));
    }
}
```

## 계층 구조 관련 Exception

```java
/**
 * 계층 구조 노드를 찾을 수 없는 경우 (404 Not Found)
 */
public class QuestionHierNotFoundException extends BusinessException {

    public QuestionHierNotFoundException(Long questionId) {
        super(ErrorCode.QUESTION_HIER_NOT_FOUND,
              String.format("질문의 계층 구조를 찾을 수 없습니다: %d", questionId));
    }
}

/**
 * Nested Sets 값이 유효하지 않은 경우 (500 Internal Server Error)
 */
public class InvalidNestedSetsException extends BusinessException {

    public InvalidNestedSetsException(Long nodeId, int left, int right) {
        super(ErrorCode.INVALID_NESTED_SETS,
              String.format("Nested Sets 값이 유효하지 않습니다: nodeId=%d, left=%d, right=%d", nodeId, left, right));
    }
}
```

## ErrorCode Enum 정의

```java
/**
 * Question 도메인 에러 코드 정의
 */
@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    // ==================== 질문 관련 (QUESTION) ====================
    QUESTION_NOT_FOUND(404, "Q001", "질문을 찾을 수 없습니다"),
    QUESTION_DISABLED(400, "Q002", "비활성화된 질문입니다"),
    MAX_DEPTH_EXCEEDED(400, "Q003", "최대 질문 depth를 초과했습니다"),
    FOLLOW_UP_GENERATION_FAILED(500, "Q004", "꼬리질문 생성에 실패했습니다"),

    // ==================== 카테고리 관련 (CATEGORY) ====================
    CATEGORY_NOT_FOUND(404, "C001", "카테고리를 찾을 수 없습니다"),
    CATEGORY_IN_USE(409, "C002", "카테고리가 사용 중입니다"),

    // ==================== 계층 구조 관련 (HIERARCHY) ====================
    QUESTION_HIER_NOT_FOUND(404, "H001", "질문 계층 구조를 찾을 수 없습니다"),
    INVALID_NESTED_SETS(500, "H002", "Nested Sets 값이 유효하지 않습니다"),

    // ==================== 검색 관련 (SEARCH) ====================
    SEARCH_KEYWORD_TOO_SHORT(400, "S001", "검색어가 너무 짧습니다"),
    SEARCH_FAILED(500, "S002", "검색에 실패했습니다"),

    // ==================== 공통 (COMMON) ====================
    INVALID_INPUT(400, "COM001", "입력값이 올바르지 않습니다"),
    INTERNAL_SERVER_ERROR(500, "COM002", "서버 내부 오류가 발생했습니다");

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
    String code,          // 에러 코드 (예: "Q001")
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
  "code": "Q001",
  "message": "질문을 찾을 수 없습니다",
  "detail": "질문을 찾을 수 없습니다: 12345",
  "timestamp": "2026-01-18T10:30:00Z",
  "path": "/api/v1/questions/12345"
}
```

## HTTP 상태 코드 매핑

| HTTP Status | ErrorCode | 설명 |
|-------------|-----------|------|
| **400 Bad Request** | `QUESTION_DISABLED` | 비활성화된 질문 접근 |
| | `MAX_DEPTH_EXCEEDED` | 꼬리질문 최대 depth 초과 (>3) |
| | `SEARCH_KEYWORD_TOO_SHORT` | 검색어 최소 길이 미달 |
| | `INVALID_INPUT` | Bean Validation 실패 |
| **404 Not Found** | `QUESTION_NOT_FOUND` | 질문 미존재 |
| | `CATEGORY_NOT_FOUND` | 카테고리 미존재 |
| | `QUESTION_HIER_NOT_FOUND` | 계층 구조 미존재 |
| **409 Conflict** | `CATEGORY_IN_USE` | 사용 중인 카테고리 삭제 시도 |
| **500 Internal Server Error** | `FOLLOW_UP_GENERATION_FAILED` | LLM 호출 실패 |
| | `INVALID_NESTED_SETS` | 계층 구조 데이터 오류 |
| | `SEARCH_FAILED` | Full-Text Search 실패 |
| | `INTERNAL_SERVER_ERROR` | 예상치 못한 서버 오류 |

---

## **API 명세 (API Specifications)**

- **목차:**
1. [질문 목록 조회 API](#1-질문-목록-조회-api)
2. [질문 상세 조회 API](#2-질문-상세-조회-api)
3. [질문 검색 API](#3-질문-검색-api)
4. [카테고리 목록 조회 API](#4-카테고리-목록-조회-api)
5. [꼬리질문 계층 조회 API](#5-꼬리질문-계층-조회-api)

---

## 1. 질문 목록 조회 API

### API

- `GET /api/v1/questions`

### Request

- Header: `Authorization: Bearer {access_token}` (Optional - 비로그인도 조회 가능)
- Query:
    - `category`: `OS | NETWORK | DB | DATA_STRUCTURE | ALGORITHM` (선택)
    - `type`: `CS | SYSTEM_DESIGN` (선택)
    - `tags`: `tag1,tag2` (선택, 쉼표 구분)
    - `page`: 페이지 번호 (기본 1)
    - `size`: 페이지 크기 (기본 20, 최대 100)
    - `expand`: `hashtags, category` (선택)

```java
public record QuestionListRequest(
    String category,
    QuestionType type,
    List<String> tags,
    @Min(1) Integer page,
    @Min(1) @Max(100) Integer size,
    List<String> expand
) {}
```

### Response (200)

```json
{
  "message": "questions_retrieval_success",
  "data": {
    "questions": [
      {
        "question_id": 1,
        "content": "프로세스와 스레드의 차이를 설명해주세요",
        "type": "CS",
        "category": "OS",
        "hashtags": ["프로세스", "스레드", "운영체제"]
      }
    ],
    "pagination": {
      "current_page": 1,
      "total_pages": 10,
      "total_items": 200,
      "page_size": 20
    }
  }
}
```

```java
public record QuestionListResponse(
    List<QuestionSummaryResponse> questions,
    PaginationResponse pagination
) {}

public record QuestionSummaryResponse(
    Long questionId,
    String content,
    QuestionType type,
    String category,
    List<String> hashtags  // expand=hashtags일 때만 포함
) {}
```

### 구현 상세

- **권한**: Public (비로그인 가능) 또는 IsAuthenticatedUser
- **캐싱**: 카테고리별 질문 목록 Redis 캐시 (TTL 10분)
- **처리 흐름**:
    1. 필터 조건 파싱 (category, type, tags)
    2. 페이지네이션 적용
    3. expand 파라미터에 따라 연관 데이터 조회
    4. 응답 반환

---

## 2. 질문 상세 조회 API

### API

- `GET /api/v1/questions/{question_id}`

### Request

- Path: `question_id` (필수)
- Query: `expand=hashtags, category, follow_ups`

### Response (200)

```json
{
  "message": "question_retrieval_success",
  "data": {
    "question_id": 1,
    "content": "프로세스와 스레드의 차이를 설명해주세요",
    "type": "CS",
    "category": {
      "code": "OS",
      "description": "운영체제"
    },
    "hashtags": ["프로세스", "스레드", "운영체제"],
    "follow_up_count": 5,
    "created_at": "2026-01-01T10:00:00Z"
  }
}
```

```java
public record QuestionDetailResponse(
    Long questionId,
    String content,
    QuestionType type,
    CategoryResponse category,
    List<String> hashtags,
    Integer followUpCount,
    Instant createdAt
) {}
```

### 구현 상세

- **권한**: Public (비로그인 가능)
- **검증**: `use_yn=false`인 경우도 조회 가능 (과거 답변 참조용)
- **처리 흐름**:
    1. 질문 존재 여부 확인
    2. expand 파라미터에 따라 연관 데이터 조회
    3. 응답 반환

---

## 3. 질문 검색 API

### API

- `GET /api/v1/questions/search`

### Request

- Query:
    - `q`: 검색 키워드 (필수, 최소 2자)
    - `category`: 카테고리 필터 (선택)
    - `type`: 질문 유형 필터 (선택)
    - `page`, `size`: 페이지네이션

### Response (200)

```json
{
  "message": "search_success",
  "data": {
    "questions": [
      {
        "question_id": 1,
        "content": "프로세스와 스레드의 차이를 설명해주세요",
        "type": "CS",
        "category": "OS",
        "relevance_score": 0.95
      }
    ],
    "total_count": 15,
    "pagination": {
      "current_page": 1,
      "total_pages": 2,
      "page_size": 10
    }
  }
}
```

### Validation

- `q` 최소 2자 이상
- Full-Text Search 사용 (PostgreSQL: `to_tsvector`, `to_tsquery`)

### 구현 상세

- **처리 흐름**:
    1. 검색어 유효성 검증 (최소 길이)
    2. Full-Text Search 쿼리 실행
    3. 관련도순 정렬
    4. 페이지네이션 적용
    5. 응답 반환

---

## 4. 카테고리 목록 조회 API

### API

- `GET /api/v1/questions/categories`

### Response (200)

```json
{
  "message": "categories_retrieval_success",
  "data": {
    "categories": [
      {
        "code": "OS",
        "description": "운영체제",
        "question_count": 50
      },
      {
        "code": "NETWORK",
        "description": "네트워크",
        "question_count": 45
      }
    ]
  }
}
```

```java
public record CategoryListResponse(
    List<CategoryResponse> categories
) {}

public record CategoryResponse(
    String code,
    String description,
    Integer questionCount
) {}
```

### 구현 상세

- **권한**: Public
- **캐싱**: Redis 캐시 (TTL 1시간) - 카테고리는 거의 변경되지 않음
- **처리 흐름**:
    1. 캐시 확인
    2. 캐시 미스 시 DB 조회
    3. 카테고리별 질문 수 집계
    4. 캐시 저장 및 응답 반환

---

## 5. 꼬리질문 계층 조회 API

### API

- `GET /api/v1/questions/{question_id}/follow-ups`

### Request

- Path: `question_id` (루트 질문 ID)
- Query:
    - `depth`: 조회할 최대 깊이 (기본 전체, 최대 3)
    - `flat`: `true`면 평탄화된 목록, `false`면 트리 구조 (기본 false)

### Response (200) - 트리 구조

```json
{
  "message": "follow_ups_retrieval_success",
  "data": {
    "root_question_id": 1,
    "tree": {
      "question_id": 1,
      "content": "프로세스와 스레드의 차이는?",
      "depth": 1,
      "children": [
        {
          "question_id": 101,
          "content": "컨텍스트 스위칭 비용은?",
          "depth": 2,
          "children": [
            {
              "question_id": 1001,
              "content": "스레드 풀의 장점은?",
              "depth": 3,
              "children": []
            }
          ]
        }
      ]
    }
  }
}
```

### Response (200) - 평탄화된 목록 (flat=true)

```json
{
  "message": "follow_ups_retrieval_success",
  "data": {
    "root_question_id": 1,
    "follow_ups": [
      {"question_id": 1, "content": "프로세스와 스레드의 차이는?", "depth": 1},
      {"question_id": 101, "content": "컨텍스트 스위칭 비용은?", "depth": 2},
      {"question_id": 1001, "content": "스레드 풀의 장점은?", "depth": 3}
    ]
  }
}
```

### 구현 상세

- **Nested Sets 조회**:
    ```sql
    SELECT q.*, h.question_hier_depth_no
    FROM QUESTION q
    JOIN QUESTION_HIER h ON q.question_id = h.question_id
    WHERE h.question_hier_lft_no >= :parent_lft
      AND h.question_hier_rgt_no <= :parent_rgt
    ORDER BY h.question_hier_lft_no;
    ```
- **처리 흐름**:
    1. 루트 질문의 계층 정보 조회
    2. Nested Sets 기반 서브트리 조회
    3. depth 필터 적용
    4. flat 파라미터에 따라 트리 구조화 또는 평탄화
    5. 응답 반환

---

# **사용 기술**

- **Backend**: Java / Spring Boot
- **Database**: PostgreSQL
- **Cache**: Redis (카테고리, 자주 조회되는 질문)
- **Search**: PostgreSQL Full-Text Search (to_tsvector, to_tsquery)
- **LLM**: OpenAI API (꼬리질문 생성)
- **TTS**: 음성 합성 (질문 TTS 생성)

---

# **이외 고려사항들 (Other Considerations)**

## 성능 (Performance)

### 목표 SLA

```
질문 목록 조회: 평균 100ms 이하
질문 상세 조회: 평균 50ms 이하
질문 검색: 평균 200ms 이하
카테고리 목록: 평균 20ms 이하 (캐시 히트 시)
꼬리질문 계층 조회: 평균 150ms 이하
```

### 최적화 전략

1. **인덱스**
    - `idx_question_type_ctg_use`: 유형+카테고리+사용여부 복합 인덱스
    - `idx_hier_lft_rgt`: Nested Sets 조회 최적화
    - Full-Text Index: 질문 내용 검색
2. **캐싱**
    - 카테고리 목록: Redis TTL 1시간
    - 자주 조회되는 질문: Redis TTL 10분
    - 질문 수 통계: Redis TTL 5분
3. **쿼리 최적화**
    - expand 패턴으로 불필요한 조인 방지
    - Batch 조회로 N+1 문제 해결

---

## 보안 (Security)

- **접근 제어**: 질문 조회는 Public, 관리 기능은 Admin 권한 필요
- **Rate Limiting**:
    - 검색 API: IP당 분당 30회
    - 목록 조회: IP당 분당 60회
- **입력 검증**:
    - 검색어 XSS 방지 (HTML 이스케이프)
    - SQL Injection 방지 (Parameterized Query)

---

## 운영 안정성 (Reliability)

### 질문 비활성화 정책

- 질문 삭제 대신 `use_yn=false`로 비활성화
- 비활성화된 질문도 기존 답변에서는 조회 가능
- 새 세션에서는 비활성화된 질문 제외

### Nested Sets 무결성

- Left/Right 값 갱신 시 트랜잭션 필수
- 정기적인 무결성 검사 배치 (Left < Right, 부모-자식 관계)
- 오류 발생 시 트리 재구축 기능 제공

---

## 데이터 정합성 (Data Consistency)

### 카테고리 삭제 보호

- RESTRICT 정책으로 사용 중인 카테고리 삭제 방지
- 삭제 전 해당 카테고리의 질문 수 확인 API 제공

### 꼬리질문 계층 관리

- 부모 질문 삭제 시 자식 질문도 함께 삭제 (CASCADE)
- 최대 depth 제한 (3) 적용

---

# **함께 논의하고 싶은 내용 (Open Questions)**

### 1. 질문 난이도 시스템

**질문**: 질문에 난이도(초급/중급/고급)를 추가할 것인가?

**현재 생각**:
- 사용자 수준에 맞는 질문 제공 가능
- 하지만 난이도 기준이 주관적

**논의 포인트**:
- 난이도 결정 기준 (답변 정확도 기반? 전문가 평가?)
- 적응형 난이도 조절 여부

### 2. 사용자 생성 질문

**질문**: 사용자가 직접 질문을 등록할 수 있도록 할 것인가?

**현재 생각**:
- 커뮤니티 활성화에 도움
- 하지만 품질 관리 필요

**논의 포인트**:
- 질문 검수 프로세스 (관리자 승인? AI 검수?)
- 중복 질문 탐지 방법

### 3. 질문 추천 시스템

**질문**: 사용자별 맞춤 질문 추천을 제공할 것인가?

**제안안**:
```
- 이전 답변 분석 → 취약 분야 파악
- 취약 분야 질문 우선 추천
- 시간 간격을 두고 복습 질문 제공 (Spaced Repetition)
```

---

# **용어 정의 (Glossary)**

### 질문 유형 (Question Type)

- **CS**: 컴퓨터 과학 기초 (운영체제, 네트워크, 데이터베이스 등)
- **SYSTEM_DESIGN**: 시스템 설계 (마이크로서비스, 스케일링, 캐싱 등)
- **ALGORITHM**: 알고리즘/자료구조 문제

### 질문 카테고리 (Question Category)

- **OS**: 운영체제 (프로세스, 스레드, 메모리 관리)
- **NETWORK**: 네트워크 (TCP/IP, HTTP, DNS)
- **DB**: 데이터베이스 (인덱스, 트랜잭션, 정규화)
- **DATA_STRUCTURE**: 자료구조 (배열, 트리, 그래프)
- **ALGORITHM**: 알고리즘 (정렬, 탐색, 동적 프로그래밍)

### 계층 구조 (Hierarchy)

- **depth 1**: 메인 질문 (ex: "프로세스와 스레드의 차이는?")
- **depth 2**: 1차 꼬리질문 (ex: "컨텍스트 스위칭 비용은?")
- **depth 3**: 2차 꼬리질문 (ex: "스레드 풀의 장점은?") - 최대 깊이

### Nested Sets 모델

- **Left (lft_no)**: 노드의 왼쪽 경계값
- **Right (rgt_no)**: 노드의 오른쪽 경계값
- **Depth (depth_no)**: 노드의 계층 깊이
- 서브트리 조회: `WHERE lft > parent.lft AND rgt < parent.rgt`

### 기술 용어

- **Full-Text Search**: 질문 내용 전문 검색 (PostgreSQL tsvector/tsquery)
- **expand 패턴**: 기본 응답 최소화 + 필요 시 연관 데이터 포함
- **LLM (Large Language Model)**: 꼬리질문 생성에 사용

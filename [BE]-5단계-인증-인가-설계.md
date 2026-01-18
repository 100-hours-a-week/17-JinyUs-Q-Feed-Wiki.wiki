# **배경 (Background)**

- **프로젝트 목표(Objective) : 서비스 전반에 적용되는 인증/인가 시스템을 구축하며, 인가된 사용자만 접근 가능한 환경을 제공하고, 토큰 기반 인증을 안전하게 운영하며, 보안 이벤트를 탐지, 추적, 대응할 수 있는 기반을 마련한다.**
    - **핵심 결과 (Key Result) 1** : 인증/인가 적용 및 권한 정책 표준화(보호 API 100% 적용)
    - **핵심 결과 (Key Result) 2** : ****JWT 기반 Access/Refresh Token 발급,검증,재발급 체계 구축
    - **핵심 결과 (Key Result) 3** : 인증/인가 관련 보안 이벤트 수집 및 대응 체계 구축
- **문제 정의(Problem)** :
    
    현재 서비스는 인증/인가 시스템이 표준화되어 있지 않아, 서비스 접근 통제와 사용자 식별, 보안 운영 전반에 구조적인 한계가 있습니다.
    
    **비즈니스 문제**
    
    - **보안 사고 리스크:** 인증/인가 체계 부재로 인해, 계정 탈취, 권한 오남용 발생 시 서비스 신뢰도에 치명적인 영향을 줄 수 있음
    - **운영 불가 구조:** 사용자 식별, 접속 통제, 사고 대응이 불가능하여 운영자가 보안 이슈에 대응할 수 없는 상태
    - **서비스 확장 리스크:** 사용자 증가 및 기능 확장 시 보안 구조 재설계 비용 급증 위험
    
    **기술적 문제**
    
    - **접근 통제 부재:** 인증된 사용자 판별 및 권한 검증 체계가 없어 API 단위 접근 제어 불가
    - **토큰 운영 정책 부재:** 토큰 발급·만료·재발급·폐기 정책이 정의되지 않아 토큰 탈취, 재사용, 중복 로그인 제어 불가
    - **다중 디바이스 미지원:** 사용자·디바이스 식별 기준 부재로 세션 관리 및 영향 범위 추적 불가
    - **탐지/대응 구조 부재:** 인증 실패, 비정상 요청, 토큰 오류 이벤트 수집 체계 부재
- **가설(Hypothesis)** : 인증/인가 시스템을 표준화하고 토큰 기반 인증 체계를 구축하며, 보안 이벤트 탐지 및 대응 환경을 마련하면,
    - 서비스 접근 통제가 일관되게 적용되고
    - 토큰 탈취, 오남용 위험이 감소하며
    - 인증 관련 보안 사고에 대한 탐지, 대응, 추적이 가능해져
    
    서비스의 전반적인 보안 수준과 운영 안정성이 향상되고, 인증 도메인의 기술 부채와 운영 부담이 감소할 것이다.

---

# **목표가 아닌 것 (Non-goals) (Optional)**

**이번 프로젝트에서 다루지 않는 내용:**

### 1. 보안 과제/공격 탐지 시스템 고도화

- 이유 : 인증 시스템 구축에 집중, 보안 과제 영역은 별도 시스템 필요
- 현재 범위 : 인증 이벤트 수집 구조까지만 구축
- 향후 계획 : DDos, XSS, CSRF 등 공격 시도 탐지 시스템 연동

### 2. 고급 계정 보호 기능

- 이유 : 초기 단계에서는 기본 인증, 인가 안정성 확보가 우선
- 현재 범위 : 토큰 폐기, 재발급, 디바이스 단위 통제
- 향후 계획 : MFA, 위험 로그인 탐지, 자동 차단 정책

### 3. 보안 조직/운영 프로세스

- 이유 : 이번 범위는 시스템 설계 범위로 한정
- 현재 범위 : 로그, 이벤트 수집 구조
- 향후 계획 : 보안 사고 대응 매뉴얼, 감사 로그 외부 이관 체계

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **데이터베이스 스키마 (ERD)**

- 주문 관련 주요 테이블 및 관계를 정의합니다. (실제 ERD 이미지나 링크 첨부)
- **주요 테이블 예시:**
- `USER_ACCOUNT`: 계정 정보 (계정 ID, 이메일, 닉네임, 마지막 로그인 시간 등)
- `USER_DEVICE` : 디바이스 정보(디바이스 ID, 계정 ID, 디바이스 토큰, 플랫폼 코드 등)
- `USER_OAUTH`: OAuth 연동 정보 (OAuth ID, 계정 ID, OAuth Provider, 마지막 로그인 시간 등)
- `USER_OAUTH_REFRESH`: Refresh Token 정보(Refresh Token ID, 계정 ID, 토큰 패밀리 ID, 사용가능 여부 등)
- `USER_OAUTH_RTR_FAMILY`: Refresh Token Family 정보 (Family ID, 계정 ID, 디바이스 정보, 패밀리 사용 여부 등)
    
    
    | 테이블명 | 역할 | 주요 컬럼 |
    | --- | --- | --- |
    | USER_ACCOUNT | 계정 정보 | account_id, account_email, account_nick_nm, account_last_login_at |
    | USER_DEVICE | 디바이스 정보 | device_id, account_id, device_push_token, device_platform_cd |
    | USER_OAUTH | OAuth 연동 정보 | oauth_id, account_id, oauth_provider_nm, oauth_last_login_at |
    | USER_OAUTH_REFRESH | Refresh Token 정보 | refresh_id, account_id, refresh_family_id, refresh_used |
    | USER_OAUTH_RTR_FAMILY | Refresh Token Family 정보 | family_id, account_id, family_device_info, family_revoked |
- **DDL (Data Definition Language):**

---

## Service 계층 상세 시그니처

### OAuthApplicationService

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class OAuthApplicationService {

    /**
     * OAuth 인증 URL 생성
     * @param provider OAuth 제공자 (kakao)
     * @return 인증 URL 및 state
     * @throws UnsupportedProviderException 지원하지 않는 provider인 경우 (400)
     */
    public AuthorizationUrlResult getAuthorizationUrl(String provider)
            throws UnsupportedProviderException;

    /**
     * OAuth 콜백 처리 (로그인/회원가입)
     * @throws InvalidStateException state 검증 실패 (401)
     * @throws InvalidAuthorizationCodeException authorization code 검증 실패 (401)
     * @throws OAuthProviderException OAuth 제공자 통신 실패 (502)
     */
    @Transactional
    public OAuthLoginResult handleCallback(String provider, String code, String state)
            throws InvalidStateException, InvalidAuthorizationCodeException, OAuthProviderException;

    /**
     * 토큰 갱신 (RTR)
     * @throws InvalidRefreshTokenException Refresh Token 검증 실패 (401)
     * @throws TokenReuseDetectedException 토큰 재사용 탐지 (403)
     * @throws FamilyRevokedException Family가 이미 폐기됨 (401)
     */
    @Transactional
    public TokenRefreshResult refreshTokens(String refreshToken)
            throws InvalidRefreshTokenException, TokenReuseDetectedException, FamilyRevokedException;

    /**
     * 로그아웃 (단일 기기)
     * @throws InvalidRefreshTokenException Refresh Token 검증 실패 (401)
     * @throws FamilyOwnershipException Family 소유권 불일치 (403)
     */
    @Transactional
    public void logout(Long accountId, String refreshToken)
            throws InvalidRefreshTokenException, FamilyOwnershipException;

    /**
     * 전체 기기 로그아웃
     * @return 폐기된 세션 수
     */
    @Transactional
    public int logoutAll(Long accountId);
}
```

### OAuthDomainService

```java
@Service
@RequiredArgsConstructor
public class OAuthDomainService {

    /**
     * State 생성 및 저장 (CSRF 방지)
     * @return 생성된 state 값
     */
    public String generateAndStoreState(String provider);

    /**
     * State 검증 및 소비
     * @throws InvalidStateException state가 존재하지 않거나 만료된 경우
     */
    public void validateAndConsumeState(String state)
            throws InvalidStateException;

    /**
     * OAuth 사용자 조회 또는 생성
     * @return 계정 정보
     */
    @Transactional
    public Account findOrCreateAccount(String provider, String providerUserId, OAuthUserInfo userInfo);

    /**
     * OAuth 연동 정보 갱신
     */
    @Transactional
    public void updateOAuthLoginInfo(Long oauthId);
}
```

### TokenService

```java
@Service
@RequiredArgsConstructor
public class TokenService {

    /**
     * Access Token 발급
     * @return JWT Access Token
     */
    public String issueAccessToken(Long accountId, List<String> roles);

    /**
     * Refresh Token 발급 및 저장
     * @return Refresh Token
     */
    @Transactional
    public String issueRefreshToken(Long accountId, Long familyId);

    /**
     * Access Token 검증
     * @throws InvalidAccessTokenException 토큰이 유효하지 않은 경우
     */
    public TokenClaims validateAccessToken(String accessToken)
            throws InvalidAccessTokenException;

    /**
     * Refresh Token 검증 (서명/만료/issuer)
     * @throws InvalidRefreshTokenException 토큰이 유효하지 않은 경우
     */
    public RefreshTokenClaims validateRefreshToken(String refreshToken)
            throws InvalidRefreshTokenException;

    /**
     * Refresh Token Hash로 DB 조회
     * @throws InvalidRefreshTokenException 토큰이 존재하지 않는 경우
     */
    public RefreshTokenEntity findByTokenHash(String tokenHash)
            throws InvalidRefreshTokenException;
}
```

### RTRService (Refresh Token Rotation)

```java
@Service
@RequiredArgsConstructor
public class RTRService {

    /**
     * 토큰 재사용 탐지
     * @throws TokenReuseDetectedException 재사용이 탐지된 경우
     */
    public void detectReuse(RefreshTokenEntity tokenEntity)
            throws TokenReuseDetectedException;

    /**
     * Family 폐기 (재사용 탐지 시)
     * @param familyId 폐기할 Family ID
     * @param reason 폐기 사유
     */
    @Transactional
    public void revokeFamily(Long familyId, String reason);

    /**
     * 토큰 사용 처리
     */
    @Transactional
    public void markAsUsed(Long refreshTokenId);

    /**
     * Family 생성 (새 세션 시작)
     * @return 생성된 Family
     */
    @Transactional
    public RTRFamily createFamily(Long accountId, String deviceInfo, String clientIp);

    /**
     * Family 활성 상태 확인
     * @throws FamilyRevokedException Family가 폐기된 경우
     */
    public void validateFamilyActive(Long familyId)
            throws FamilyRevokedException;
}
```

### AccountService

```java
@Service
@RequiredArgsConstructor
public class AccountService {

    /**
     * 계정 조회
     * @throws AccountNotFoundException 계정이 존재하지 않는 경우
     */
    public Account findById(Long accountId)
            throws AccountNotFoundException;

    /**
     * 계정 생성 (OAuth 회원가입)
     */
    @Transactional
    public Account createAccount(String email, String nickname);

    /**
     * 마지막 로그인 시간 갱신
     */
    @Transactional
    public void updateLastLoginAt(Long accountId);

    /**
     * 계정 비활성화
     */
    @Transactional
    public void deactivateAccount(Long accountId);
}
```

---

## **Exception 및 에러 코드 정의**

### Exception 계층 구조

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

### OAuth 관련 Exception

```java
/**
 * 지원하지 않는 OAuth Provider (400 Bad Request)
 */
public class UnsupportedProviderException extends BusinessException {

    public UnsupportedProviderException(String provider) {
        super(ErrorCode.UNSUPPORTED_PROVIDER,
              String.format("지원하지 않는 OAuth 제공자입니다: %s", provider));
    }
}

/**
 * State 검증 실패 (401 Unauthorized)
 */
public class InvalidStateException extends BusinessException {

    public InvalidStateException() {
        super(ErrorCode.INVALID_STATE, "state 검증에 실패했습니다");
    }
}

/**
 * Authorization Code 검증 실패 (401 Unauthorized)
 */
public class InvalidAuthorizationCodeException extends BusinessException {

    public InvalidAuthorizationCodeException() {
        super(ErrorCode.INVALID_AUTHORIZATION_CODE, "authorization code가 유효하지 않습니다");
    }
}

/**
 * OAuth 제공자 통신 실패 (502 Bad Gateway)
 */
public class OAuthProviderException extends BusinessException {

    public OAuthProviderException(String provider, String reason) {
        super(ErrorCode.OAUTH_PROVIDER_ERROR,
              String.format("OAuth 제공자 통신에 실패했습니다: provider=%s, reason=%s", provider, reason));
    }
}
```

### Token 관련 Exception

```java
/**
 * Access Token 검증 실패 (401 Unauthorized)
 */
public class InvalidAccessTokenException extends BusinessException {

    public InvalidAccessTokenException(String reason) {
        super(ErrorCode.INVALID_ACCESS_TOKEN,
              String.format("Access Token이 유효하지 않습니다: %s", reason));
    }
}

/**
 * Refresh Token 검증 실패 (401 Unauthorized)
 */
public class InvalidRefreshTokenException extends BusinessException {

    public InvalidRefreshTokenException(String reason) {
        super(ErrorCode.INVALID_REFRESH_TOKEN,
              String.format("Refresh Token이 유효하지 않습니다: %s", reason));
    }
}

/**
 * Refresh Token 누락 (400 Bad Request)
 */
public class MissingRefreshTokenException extends BusinessException {

    public MissingRefreshTokenException() {
        super(ErrorCode.MISSING_REFRESH_TOKEN, "Refresh Token이 누락되었습니다");
    }
}

/**
 * 토큰 재사용 탐지 (403 Forbidden)
 */
public class TokenReuseDetectedException extends BusinessException {

    public TokenReuseDetectedException(Long familyId) {
        super(ErrorCode.TOKEN_REUSE_DETECTED,
              String.format("토큰 재사용이 탐지되었습니다. Family 폐기됨: %d", familyId));
    }
}
```

### Family/Session 관련 Exception

```java
/**
 * Family가 이미 폐기됨 (401 Unauthorized)
 */
public class FamilyRevokedException extends BusinessException {

    public FamilyRevokedException(Long familyId) {
        super(ErrorCode.FAMILY_REVOKED,
              String.format("세션이 이미 종료되었습니다: familyId=%d", familyId));
    }
}

/**
 * Family 소유권 불일치 (403 Forbidden)
 */
public class FamilyOwnershipException extends BusinessException {

    public FamilyOwnershipException(Long familyId, Long accountId) {
        super(ErrorCode.FAMILY_OWNERSHIP_MISMATCH,
              String.format("세션 소유권이 일치하지 않습니다: familyId=%d, accountId=%d", familyId, accountId));
    }
}
```

### Account 관련 Exception

```java
/**
 * 계정을 찾을 수 없음 (404 Not Found)
 */
public class AccountNotFoundException extends BusinessException {

    public AccountNotFoundException(Long accountId) {
        super(ErrorCode.ACCOUNT_NOT_FOUND,
              String.format("계정을 찾을 수 없습니다: %d", accountId));
    }
}
```

### ErrorCode Enum 정의

```java
/**
 * Auth 도메인 에러 코드 정의
 */
@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    // ==================== OAuth 관련 ====================
    UNSUPPORTED_PROVIDER(400, "AUTH001", "지원하지 않는 OAuth 제공자입니다"),
    INVALID_STATE(401, "AUTH002", "state 검증에 실패했습니다"),
    INVALID_AUTHORIZATION_CODE(401, "AUTH003", "authorization code가 유효하지 않습니다"),
    OAUTH_PROVIDER_ERROR(502, "AUTH004", "OAuth 제공자 통신에 실패했습니다"),

    // ==================== Token 관련 ====================
    INVALID_ACCESS_TOKEN(401, "AUTH011", "Access Token이 유효하지 않습니다"),
    INVALID_REFRESH_TOKEN(401, "AUTH012", "Refresh Token이 유효하지 않습니다"),
    MISSING_REFRESH_TOKEN(400, "AUTH013", "Refresh Token이 누락되었습니다"),
    TOKEN_REUSE_DETECTED(403, "AUTH014", "토큰 재사용이 탐지되었습니다"),

    // ==================== Family/Session 관련 ====================
    FAMILY_REVOKED(401, "AUTH021", "세션이 이미 종료되었습니다"),
    FAMILY_OWNERSHIP_MISMATCH(403, "AUTH022", "세션 소유권이 일치하지 않습니다"),

    // ==================== Account 관련 ====================
    ACCOUNT_NOT_FOUND(404, "AUTH031", "계정을 찾을 수 없습니다"),

    // ==================== 공통 ====================
    UNAUTHORIZED(401, "AUTH901", "인증이 필요합니다"),
    FORBIDDEN(403, "AUTH902", "접근 권한이 없습니다"),
    TOO_MANY_REQUESTS(429, "AUTH903", "요청이 너무 많습니다"),
    INTERNAL_SERVER_ERROR(500, "AUTH999", "서버 내부 오류가 발생했습니다");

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
    String code,          // 에러 코드 (예: "AUTH001")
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
  "code": "AUTH014",
  "message": "토큰 재사용이 탐지되었습니다",
  "detail": "토큰 재사용이 탐지되었습니다. Family 폐기됨: 12345",
  "timestamp": "2026-01-18T10:30:00Z",
  "path": "/api/v1/auth/tokens"
}
```

### HTTP 상태 코드 매핑

| HTTP Status | ErrorCode | 설명 |
|-------------|-----------|------|
| **400 Bad Request** | `UNSUPPORTED_PROVIDER` | 지원하지 않는 OAuth 제공자 |
| | `MISSING_REFRESH_TOKEN` | Refresh Token 누락 |
| **401 Unauthorized** | `INVALID_STATE` | OAuth state 검증 실패 |
| | `INVALID_AUTHORIZATION_CODE` | Authorization code 검증 실패 |
| | `INVALID_ACCESS_TOKEN` | Access Token 검증 실패 (만료/서명/issuer) |
| | `INVALID_REFRESH_TOKEN` | Refresh Token 검증 실패 |
| | `FAMILY_REVOKED` | 세션이 이미 종료됨 |
| | `UNAUTHORIZED` | 인증 필요 |
| **403 Forbidden** | `TOKEN_REUSE_DETECTED` | 토큰 재사용 탐지 (보안 위협) |
| | `FAMILY_OWNERSHIP_MISMATCH` | 세션 소유권 불일치 |
| | `FORBIDDEN` | 접근 권한 없음 |
| **404 Not Found** | `ACCOUNT_NOT_FOUND` | 계정 미존재 |
| **429 Too Many Requests** | `TOO_MANY_REQUESTS` | Rate Limit 초과 |
| **500 Internal Server Error** | `INTERNAL_SERVER_ERROR` | 예상치 못한 서버 오류 |
| **502 Bad Gateway** | `OAUTH_PROVIDER_ERROR` | OAuth 제공자 통신 실패 |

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

    @ExceptionHandler(TokenReuseDetectedException.class)
    public ResponseEntity<ErrorResponse> handleTokenReuseDetected(
            TokenReuseDetectedException e, HttpServletRequest request) {

        // 보안 이벤트 로깅 (심각도 높음)
        log.error("SECURITY_EVENT: Token reuse detected - {}", e.getMessage());

        ErrorResponse response = ErrorResponse.of(
            e.getErrorCode(),
            e.getMessage(),
            request.getRequestURI()
        );

        return ResponseEntity
            .status(e.getStatus())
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
    - OAuth 로그인 API
    - OAuth 콜백 API
    - 토큰 갱신(RTR) API
    - 로그아웃 API
    - 전체 기기 로그아웃 API

---

### **OAuth 로그인 API**

- **API 명세:**
    - `GET /api/v1/auth/oauth/authorization-url`
    - **Query String**
        - provider : String(필수) - `kakao`
    - 설계 이유
        - GET 사용 : 리소스 생성/변경 없이 “OAuth 인증 URL 조회”만 수행
        - 서버에서 302 Redirect를 직접 내리지 않고 200 OK + redirect_url을 반환 :
            - 브라우저 CORS/리다이렉트 제약 및 프로트 라우팅/상태 관리를 클라이언트에서 통제하기 위함
            - 모바일 웹/PWA에서도 동일한 플로우로 처리 가능
- **권한 :**
    - 인증 불필요
        - 로그인 “시작”단계이므로 비로그인 사용자도 호출 가능
    - RateLimit
        - 동일 IP/provider 과도 호출 방지
- **구현 상세 :**
    - provider 파라미터 검증
        - 미입력/허용값 외 → 400 Unsupported_provider
    - Provider 설정 조회
        - Provider별 OAuth 설정 조회
    - State 생성 및 저장(CSRF 방지)
        - 난수 state 생성 후 저장소(Redis)에 TTL(5~10분)로 저장
        - Callback 단계에서 State 검증

### **OAuth 콜백 API**

- **API 명세:**
    - `GET /api/v1/auth/oauth/{provider}/callback`
    - Path Variable
        - provider : String(필수) - `kakao`
    - Query String
        - code : String(필수) - OAuth Authorization Code(1회성)
        - state : String(필수) - CSRF 방지용 state, 랜덤 문자열
- **권한:**
    - 인증 불필요
        - OAuth 로그인 완료 전 단계이므로, 비로그인 사용자도 접근 가능해야한다.
    - 접근 제어
        - state 검증 필요(서버 저장 state와 일치/만료 확인)
        - code 재사용 방지(1회성 처리)
    - RateLimit
        - 동일 IP/Provider 과도 호출 방지
- **구현 상세:**
    - provider 파라미터 검증
        - 허용 Provider : `kakao`
        - 미입력/허용값 외 → `400 Unsupproted_provider`
    - 요청 파라미터 검증
        - code → `400 invalid_authorization_code`
        - state → `400 invalid_state`
    - Rate Limit 체크
        - 1분당 10회 요청 여부 확인
        - 초과 시 → `429 too_many_requests`
    - state 체크
        - 서버 저장소(Redis)에 저장된 state 조회
        - 검증 항목
            - 존재 여부
            - 만료 여부
        - 실패 시 → `401 invalid_state`
        - 성공 시 → State 즉시 폐기
    - Authorization Token → Provider Token 교환
        - provider token endpoint 호출
        - `provide_user_id` 확보
    - 회원 조회/생성 및 OAuth 연결
        - `USER_OAUTH`에서 `(provider, provider_user_id)`로 조회
            - 존재 → 해당 `account_id`로 로그인 처리
            - 미존재 → 신규 가입
                - `USER_ACCOUNT` 생성
                - `USER_OAUTH` 연결 생성

### **토큰 갱신(RTR) API**

- **API 명세:**
    - `POST /api/v1/auth/tokens`
    - 설계 이유 :
        - POST 사용 : 새로운 토큰(Access/Refresh)을 발급(상태 변경) 하는 행위
        - RTR(Refresh Token Rotation):
            - Refresh Token 탈취 시 “재사용”을 즉시 탐지하고 **Family 단위 폐기**로 blast radius 최소화
- **권한:**
    - AccessToken 불필요
        - 만료된 AT 상태에서도 RT로 갱신 필요하기 때문
    - Refresh Token 필요
        - Cookie로 전달(HttpOnly, Secure, SameSite=Lax이상)
- **구현 상세:**
    - 요청 파라미터 검증
        - refresh Token 누락 → `400 missing_refresh_token`
    - Refresh Token 검증
        - 서명/만료/issuer 확인
        - 실패 → `401 invalid_refresh_token`
    - DB 조회
        - `USER_OAUTH_REFRESH`에서 `refresh_token_hash`로 조회
        - 없으면 → `401 invalid_refresh_token`
    - **RTR 재사용 탐지**
        - 조회된 토큰이 `refresh_used=true` 이면 “재사용”으로 판단
        - 처리:
            - 해당 토큰이 속한 `family_id` 기준으로
                - `USER_OAUTH_RTR_FAMILY.family_revoked = true`
                - `family_revoked_at`, `family_revoked_reason='TOKEN_REUSE_DETECTED'`
            - (선택) 동일 family의 refresh token row 모두 무효화
        - 응답 → `403 token_reuse_detected`
    - 정상 갱신 플로우
        - 기존 refresh row 업데이트 :
            - `refresh_used=true, refresh user_at=now()`
            - 새 refresh Token 발급 + 저장 :
                - 새 토큰의 Hash 저장(`USER_OAUTH_REFRESH`)
                - `refresh_expired_at` 설정
            - 새 AccessToken 발급
            - USER_OAUTH_RTR_FAMILY.family_last_used_at 갱신
    - 쿠키 재발급
        - `Set-Cookie: refresh_token…; HttpOnly; Secure; SameSite=Lax(or Strict); Path=/api/v1/auth;`
    - RateLimit
        - IP 기준 : 1분당 10회
        - 초과 시 → `429 too_many_requests (+retry_after)`

### **로그아웃 API**

- **API 명세:**
    - `POST /api/v1/auth/logout`
    - 설계 이유 :
        - `POST` 사용: 세션/토큰을 **폐기(상태 변경)** 하는 행위
        - 멱등성: 동일 요청을 여러 번 호출해도 최종 상태는 동일(이미 폐기된 family면 그대로 성공 처리 가능)
        - **Family 폐기**: 해당 디바이스(세션)만 종료하는 기본 로그아웃
- **권한:**
    - AccessToken 필수
        - “인가된 사용자만 로그아웃 가능” + 계정 식별 확정
    - Refresh Token 필수
        - 기기/세션 단위로 정확히 종료하기 위함
- **구현 상세:**
    - AccessToken 인증/인가
        - 유효하지 않으면 → `401 unauthorized_request`
    - Refresh Token 추출 및 검증
        - 미존재 → `400 missing_refresh_token`
        - 서명/만료/issuer 검증 실패 → `401 invalid_refresh_token`
    - DB 조회
        - `USER_OAUTH_REFRESH`에서 refresh_token_hash로 조회
        - 없으면 → `401 invalid_refresh_token`
    - Family 소유권 검증
        - refresh row의 `account_id`가 AT의 account_id와 다르면 → `403 forbidden`
    - Family 폐기
        - `USER_OAUTH_RTR_FAMILY.family_revoked = true`
        - `family_revoked_at=now()`
        - `family_revoked_reason='USER_LOGOUT'`
    - 쿠키 삭제
        - `Set-Cookie: refresh_token=; Max-Age=0; ...`
    - RateLimit
        - 계정 기준 : 1분당 10회
        - 초과 시 → `429 too_many_requests`

### **전체 기기 로그아웃 API**

- **API 명세:**
    - `GET /api/v1/auth/logout/all`
    - 설계 이유 :
        - POST 사용 : 다수의 세션을 폐기(상태 변경)
        - “단일 기기 로그아웃”과 구분하여
            - 세션 단위(기기 1개) vs 계정 단위(전체)를 분리
        - 비밀번호 변경, 계정 탈취 의심 등 보안 상황에서 즉시 대응 가능
- **권한:**
    - AccessToken 필수
        - 계정 단위 강제 로그아웃이므로 반드시 사용자 식별이 필요
- **구현 상세:**
    - Access Token 인증/인가
        - 실패 → `401 unauthorized_request`
    - 계정의 모든 Family 조회
        - `USER_OAUTH_RTR_FAMILY`에서 `account_id`로 조회
        - `family_revoked=false` 인 항목 대상
    - 전체 Family 폐기
        - `family_revoked=true`
        - `family_revoked_at=now()`
        - `family_revoked_reason='USER_LOGOUT_ALL'`
    - revoked_sessions_count 반환
- RateLimit
    - 계정 기준 : 1분당 5회
    - 초과 시 → 429 too_many_requests

## **기술 스택 (Technology Stack)**

- **Backend:** Java / Spring Boot
- **Database:** PostgreSQL
- **Cache:** Redis
- **Asynchronous Task Queue:** Kafka
- **Infrastructure:** AWS (EC2, S3)
- **OAuth 연동:** Kakao OAuth

---

# **이외 고려사항들 (Other Considerations) (Optional)**

- **성능:**
    - 로그인/토큰 갱신 API는 트래픽이 집중될 수 있으므로 **P95 응답 목표(예: 200~300ms)** 를 설정하고 부하 테스트를 계획한다.
    - 인증 필터/인터셉터는 모든 보호 API에서 실행되므로, JWT 검증(서명/클레임 파싱) 비용을 고려해 **경량화**한다.
    - Redis(State 저장, RateLimit, 토큰 재사용 탐지 보조 캐시)가 병목이 될 수 있으므로 커넥션/타임아웃 정책을 정의한다.
- **토큰 보안 정책**
    - Refresh Token은 원문 저장 금지: `refresh_token_hash(SHA-256 등)`만 저장한다.
    - Access Token TTL은 짧게(예: 10~15분), Refresh Token TTL은 길게(예: 14~30일) 설정한다.
    - 쿠키 정책:
        - `HttpOnly`, `Secure`, `SameSite=Lax(or Strict)`, `Path=/api/v1/auth`
        - 배포 환경에서 HTTPS 강제
    - 토큰 클레임 표준화:
        - `sub(account_id)`, `roles`, `iat`, `exp`, `iss`
- **세션/디바이스 추적**
    - `USER_DEVICE`와 `USER_OAUTH_RTR_FAMILY`를 연결해 “어떤 디바이스에서 어떤 세션이 발급됐는지” 추적 가능하게 한다.
    - device_info(User-Agent) / client_ip / fingerprint(선택)을 수집하되, 개인정보/보관 정책에 맞춰 **마스킹 및 보관 기간**을 설정한다.
    - 계정 탈취 의심 시나리오를 위해 “전체 기기 로그아웃”을 보안 기능으로 제공한다.
- **탐지/대응(보안 이벤트)**
    - 아래 이벤트를 최소 수집 대상으로 정의하고, 로그/DB/메시징(Kafka) 중 어떤 경로로 적재할지 결정한다.
        - 로그인 실패(비밀번호 불일치)
        - OAuth state 검증 실패
        - RateLimit 차단 발생
        - AccessToken 검증 실패(만료/서명 오류/issuer 오류)
        - RefreshToken 재사용 탐지(RTR)
        - 로그아웃/전체 로그아웃(세션 폐기)
    - 이벤트 기반 대응:
        - RTR 재사용 탐지 시 해당 Family를 즉시 폐기 + 사용자 알림(푸시/이메일) 연동 가능
- **장애 대응**
    - 외부 OAuth Provider 통신 실패 시:
        - 타임아웃/재시도 정책(짧게) 설정
        - 실패 원인(HTTP status, error_code)을 보안 이벤트로 남긴다.

---

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **Access Token 저장 위치**
    - SPA/PWA 환경에서 Access Token을 메모리에 둘지, 스토리지(LocalStorage 등)를 허용할지 논의 필요.
    - XSS 리스크/개발 편의/토큰 갱신 UX 관점에서 트레이드오프 정리 필요.
- **RateLimit 정책의 기준**
    - IP 기준 vs 계정 기준 vs 디바이스 기준 중 어떤 조합이 적절한지
    - OAuth Callback과 토큰 갱신은 특히 공격 표면이므로 제한치를 어떻게 가져갈지 논의 필요.
- **RTR 재사용 탐지 시 대응 범위**
    - 현재 설계: Family 단위 폐기(기기 단위 강제 로그아웃)
    - 선택지:
        - 계정 전체 폐기(모든 세션 로그아웃)
    - 초기 단계에서 어느 수준까지 강제할지 결정 필요.

---

# **용어 정의 (Glossary) (Optional)**

- **AT (Access Token)**
    - API 접근 시 인증/인가에 사용되는 짧은 수명의 JWT 토큰
- **RT (Refresh Token)**
    - AT 재발급을 위해 사용하는 상대적으로 긴 수명의 토큰
    - 서버에는 원문이 아닌 `refresh_token_hash` 형태로 저장
- **RTR (Refresh Token Rotation)**
    - 토큰 갱신 시 Refresh Token을 매번 새로 발급하고, 이전 토큰을 사용 처리하여
        
        재사용이 감지되면 탈취로 판단하는 전략
        
- **Refresh Token Family (RTR Family)**
    - 동일 디바이스/세션 흐름을 묶는 단위
    - 재사용 탐지 시 Family 단위 폐기로 blast radius를 제한
- **Token Reuse Detected**
    - 이미 사용 처리된 Refresh Token이 다시 제출된 상황
    - 토큰 탈취 가능성이 높아 보안 조치(세션 폐기)가 수행됨
- **Protected API**
    - 인증(AT)과 인가(권한 검증)가 반드시 적용되는 API
    - KR1 범위: 보호 API 100% 적용
- **Security Event**
    - 인증/인가 과정에서 발생한 주요 사건(로그인 실패, 토큰 검증 실패, RTR 재사용 탐지 등)
    - 탐지/추적/대응을 위한 로그·이벤트 수집 대상
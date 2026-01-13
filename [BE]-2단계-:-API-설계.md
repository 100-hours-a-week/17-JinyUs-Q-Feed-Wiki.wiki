[구글 시트 링크](https://docs.google.com/spreadsheets/d/1ev3pdieautB52dQabn5-13lrD-kcCa-5EJPUDPBiUzY/edit?gid=1878554884#gid=1878554884)

# API 명세

> 컬럼: 기능 | Method | URL | Request Body | 설명 | Status | Response Message/Body

---

## OAuth

### OAuth 로그인 시작
- **Method**: GET  
- **URL**: `/api/v1/auth/oauth/authorization-url`  
- **Request**
  - Query String
    - `provider: String` (google, kakao, naver)
- **설명**
  - OAuth 인증 페이지로 리다이렉트
  - `OAUTH_CLIENT` 테이블에서 provider 설정 조회
  - 설계 이유
    - GET 사용: 리다이렉트 URL 조회만 수행
    - 200 OK: CORS로 인하여 OAuth 페이지로 리다이렉트는 Client에서 진행
- **Responses**
  - **200**
    ```json
    {
      "message": "redirect_to_oauth_provider",
      "data": {
        "redirect_url": "https://accounts.google.com/o/oauth2/v2/auth?client_id=..."
      }
    }
    ```
  - **400**
    ```json
    {
      "message": "unsupported_provider",
      "data": null
    }
    ```

---

### OAuth 콜백
- **Method**: GET  
- **URL**: `/api/v1/auth/oauth/{provider}/callback`
- **Request**
  - Path Variable
    - `provider: String`
  - Query Parameter
    - `code: String` (OAuth authorization code)
    - `state: String` (CSRF 방지)
- **처리 흐름**
  1. Authorization code로 access token 요청
  2. 사용자 정보 조회 (email, name, picture)
  3. USER_OAUTH 테이블 조회/생성
  4. USER_ACCTOUNT 연동 (신규 가입 or 기존 계정)
  5. Refresh Token Family 생성
  6. Access Token + Refresh Token 발급
  7. Refresh Token은 http-only 쿠키로 발급
- **설계 이유**
  - GET 사용: OAuth provider에서 리다이렉트
  - callback 단어 사유: 프로토콜 제약
  - state: CSRF 공격 방지
- **Responses**
  - **200**
    ```json
    {
      "message": "oauth_login_success",
      "data": {
        "access_token": "eyJhbGci...",
        "user": {
          "nickname": "구글유저",
          "is_new_user": false
        }
      }
    }
    ```
  - **400**
    ```json
    {
      "message": "invalid_authorization_code",
      "data": null
    }
    ```
  - **429**
    ```json
    {
      "message": "too_many_requests",
      "data": {
        "retry_after": 60
      }
    }
    ```

---

## Auth

### 로그인
- **Method**: POST  
- **URL**: `/api/v1/auth/login`
- **Request Body**
  ```json
  {
    "email": "test@example.com",
    "password": "test1234",
    "device_info": "Mozilla/5.0...",
    "device_fingerprint": "abc123"
  }
  ```
- **설명**
  - 필수: `email`, `password`, `device_info`
  - 선택: `device_fingerprint`
  - 로그인 성공 시:
    - Access Token + Refresh Token 발급
    - Refresh Token Family 생성 (`USER_OAUTH_RTR_FAMILY`)
  - 설계 이유
    - POST 사용: 서버 상태 변경 (세션 생성, 토큰 발급)
    - RTR 적용: 토큰 탈취 시 재사용 즉시 감지
    - device_info: 기기별 세션 관리
    - 비멱등: 매번 새로운 토큰 생성
- **Responses**
  - **200**
    ```json
    {
      "message": "login_success",
      "data": {
        "access_token": "eyJhbGci...",
        "refresh_token": "eyJhbGci...",
        "token_type": "Bearer",
        "expires_in": 3600,
        "user": {
          "user_id": 1,
          "email": "test@example.com",
          "nickname": "면접왕"
        }
      }
    }
    ```
  - **400**
    ```json
    {
      "message": "invalid_request",
      "data": null
    }
    ```
  - **401**
    ```json
    {
      "message": "invalid_credentials",
      "data": null
    }
    ```
  - **429**
    ```json
    {
      "message": "too_many_requests",
      "data": {
        "retry_after": 60
      }
    }
    ```

---

### 회원가입
- **Method**: POST  
- **URL**: `/api/v1/auth/signup`
- **Request Body**
  ```json
  {
    "email": "test@example.com",
    "password": "test1234",
    "nickname": "startup",
    "profile_image": "https://image.kr/img.jpg"
  }
  ```
- **설명**
  - 필수: `email`, `password`, `nickname`
  - 선택: `profile_image`
  - `USER_ACCTOUNT` 테이블에 저장
  - 회원가입 성공 시 자동 로그인
  - 설계 이유
    - POST 사용: 새 리소스(사용자) 생성
    - 자동 로그인: UX 개선 (재로그인 불필요)
    - 201 Created: 리소스 생성 성공
- **Responses**
  - **201**
    ```json
    {
      "message": "user_register_success",
      "data": {
        "user_id": 1,
        "email": "test@example.com",
        "nickname": "startup",
        "access_token": "eyJhbGci...",
        "refresh_token": "eyJhbGci..."
      }
    }
    ```
  - **400**
    ```json
    {
      "message": "email_already_exists",
      "data": null
    }
    ```
  - **429**
    ```json
    {
      "message": "too_many_requests",
      "data": {
        "retry_after": 60
      }
    }
    ```

---

### 토큰 갱신 (RTR)
- **Method**: POST  
- **URL**: `/api/v1/auth/tokens`
- **Request Body**
  ```json
  {
    "refresh_token": "eyJhbGci..."
  }
  ```
- **설명**
  - 필수: `refresh_token`
  - RTR 적용
    1. 기존 Refresh Token 검증 (`USER_OAUTH_REFRESH`)
    2. 새로운 Access Token + Refresh Token 발급
    3. 기존 Refresh Token을 `used=true`로 표시
    4. 새 Refresh Token 생성 및 저장 (http-only cookie)
  - 재사용 감지 시:
    - 해당 Family의 모든 토큰 폐기 (`revoked=true`)
  - 설계 이유
    - POST 사용: 새 토큰 생성 (상태 변경)
    - 별도 엔드포인트: 인증 갱신 독립 use-case
    - RTR: 토큰 탈취 시 blast radius 제한
    - 403 Forbidden: 재사용 감지 시 보안 조치
- **Responses**
  - **200**
    ```json
    {
      "message": "token_refresh_success",
      "data": {
        "access_token": "eyJhbGci...",
        "expires_in": 900
      }
    }
    ```
  - **401**
    ```json
    {
      "message": "invalid_refresh_token",
      "data": null
    }
    ```
  - **403**
    ```json
    {
      "message": "token_reuse_detected",
      "data": {
        "message": "보안을 위해 모든 세션이 로그아웃되었습니다. 다시 로그인해주세요."
      }
    }
    ```

---

### 로그아웃
- **Method**: POST  
- **URL**: `/api/v1/auth/logout`
- **Request Body**
  ```json
  {
    "refresh_token": "eyJhbGci..."
  }
  ```
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - 필수: `refresh_token`
  - 해당 Refresh Token Family 폐기:
    - `USER_OAUTH_RTR_FAMILY.revoked = true`
    - `revoked_reason = 'USER_LOGOUT'`
  - 설계 이유
    - POST 사용: 상태 변경 (세션 종료)
    - 멱등성: 여러 번 호출해도 결과 동일
    - Family 폐기: 해당 기기 세션만 종료
- **Responses**
  - **200**
    ```json
    {
      "message": "logout_success",
      "data": null
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

### 전체 기기 로그아웃
- **Method**: POST  
- **URL**: `/api/v1/auth/logout/all`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - 사용자의 모든 Refresh Token Family 폐기
  - revoked_reason = `USER_LOGOUT_ALL`
  - 설계 이유
    - POST 사용: 상태 변경 (전체 세션 종료)
    - logout과 분리: 세션 단위 vs 계정 단위 명확화
    - 보안 기능: 비밀번호 변경 시 활용
- **Responses**
  - **200**
    ```json
    {
      "message": "all_sessions_logged_out",
      "data": {
        "revoked_sessions_count": 3
      }
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

## Users

### 사용자 정보 조회
- **Method**: GET  
- **URL**: `/api/v1/users/me`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - `USER_ACCTOUNT` 테이블 조회
  - 설계 이유
    - GET 사용: 읽기 전용
    - /me: 현재 로그인 사용자 (JWT에서 추출)
    - RESTful: /users/{id} 대신 /me 사용
- **Responses**
  - **200**
    ```json
    {
      "message": "user_retrieval_success",
      "data": {
        "email": "test@example.com",
        "nickname": "면접왕",
        "profile_image": "https://image.kr/img.jpg",
        "created_at": "2026-01-01T00:00:00Z"
      }
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

### 사용자 정보 수정
- **Method**: PATCH  
- **URL**: `/api/v1/users/me`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Request Body**
  ```json
  {
    "nickname": "신입왕",
    "profile_image": "https://image.kr/new.jpg"
  }
  ```
- **설명**
  - 선택: `nickname`, `profile_image`
  - 설계 이유
    - PATCH 사용: 일부 리소스 업데이트
    - 부분 수정: nickname, profile_image만 지원
    - PATCH 대신 PUT: 수정 가능 필드 제한적
- **Responses**
  - **200**
    ```json
    {
      "message": "user_update_success",
      "data": {
        "nickname": "신입왕",
        "profile_image": "https://image.kr/new.jpg"
      }
    }
    ```
  - **400**
    ```json
    {
      "message": "invalid_request",
      "data": null
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

## Questions

### 질문 목록
- **Method**: GET  
- **URL**: `/api/v1/questions`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Query Parameter (선택)**
  - `type: String` (CS, SYSTEM_DESIGN)
  - `category: String` (OS, 네트워크, DB, 자료구조, 알고리즘, 알림, 채팅, 결제, 검색, 스트리밍)
  - `page: Integer` (기본값 1)
  - `size: Integer` (기본값 20)
- **설명**
  - QUESTION 테이블 조회
  - 설계 이유
    - GET 사용: 읽기 전용
    - 필터링: 카테고리, 난이도별 검색
    - 페이징: 데이터 증가 대응
- **Responses**
  - **200**
    ```json
    {
      "message": "questions_retrieval_success",
      "data": {
        "questions": [
          {
            "question_id": 1,
            "type": "CS",
            "category": "OS",
            "title": "프로세스와 스레드의 차이는?"
          }
        ],
        "pagination": {
          "current_page": 1,
          "total_pages": 10,
          "total_items": 200
        }
      }
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

### 질문 상세 조회
- **Method**: GET  
- **URL**: `/api/v1/questions/{question_id}`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Path Variable**
  - `question_id: Integer`
- **설명**
  - QUESTION 테이블 조회
  - 설계 이유
    - GET 사용: 읽기 전용
    - RESTful: {question_id}로 리소스 식별
    - 캐싱 적용: TTL 1시간
- **Responses**
  - **200**
    ```json
    {
      "message": "question_retrieval_success",
      "data": {
        "question_id": 1,
        "type": "CS",
        "category": "OS",
        "title": "프로세스와 스레드의 차이는?"
      }
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

### 질문 검색
- **Method**: GET  
- **URL**: `/api/v1/questions/search`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Query String**
  - 필수: `query: String` (Search Keyword)
  - 선택: `type: String` (CS/System-design)
  - 선택: `category: String` (OS/Network/Algorithm/알림)
- **설명**
  - QUESTION 테이블 조회
  - 설계 이유
    - /search: 검색 기능 명확화
    - 키워드 검색: 제목, 키워드 대상
    - 쿼리스트링: 리소스 조회의 Filter 목적
- **Responses**
  - **200**
    ```json
    {
      "message": "search_success",
      "data": {
        "results": [
          {
            "question_id": 1,
            "type": "CS",
            "title": "프로세스와 스레드의 차이는?",
            "matched_keywords": ["프로세스"]
          }
        ]
      }
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

### 시스템 디자인 질문 목록
- **Method**: GET  
- **URL**: `/api/v1/questions/system-design`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Query Parameter (선택)**
  - `type: String` (CS, SYSTEM_DESIGN)
  - `category: String` (알림, 채팅, 결제, 검색, 스트리밍)
  - `difficulty: String` (EASY, MEDIUM, HARD)
  - `page: Integer`
  - `size: Integer`
- **Responses**
  - **200**
    ```json
    {
      "message": "questions_retrieval_success",
      "data": {
        "questions": [
          {
            "question_id": 101,
            "category": "알림",
            "title": "100만 유저에게 동시에 푸시 알림을 보내는 시스템을 설계하세요",
            "difficulty": "HARD"
          }
        ],
        "pagination": {
          "current_page": 1,
          "total_pages": 5
        }
      }
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

## Answers

### 답변 조회
- **Method**: GET  
- **URL**: `/api/v1/answers`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Query Parameters (모두 선택)**
  - `type: PRACTICE_INTERVIEW | REAL_INTERVIEW | PORTFOLIO_INTERVIEW`
  - `category: OS | NETWORK | DB | DATA_STRUCTURE | ALGORITHM`
  - `date_from: YYYY-MM-DD`
  - `date_to: YYYY-MM-DD`
  - `page: Integer (기본 1, 1 이상)`
  - `size: Integer (기본 20, 최대 100)`
  - `expand: question, feedback`
- **설명**
  - 사용자의 답변(Answer) 목록 조회
  - Answer 기준 학습 이력 조회 + 필터/기간/페이지네이션
  - expand로 Question/Feedback 선택적 포함
  - 정렬: `created_at DESC`
- **Responses**
  - **200**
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
  - **400**
    ```json
    {
      "message": "invalid_request",
      "data": {
        "errors": [
          {
            "field": "page",
            "message": "페이지는 1 이상이어야 합니다"
          }
        ]
      }
    }
    ```
  - **401**
    ```json
    {
      "message": "unauthorized_request",
      "data": null
    }
    ```

---

### 답변 상세 조회
- **Method**: GET  
- **URL**: `/api/v1/answers/{answer_id}`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Path Variable**
  - `answer_id: Integer`
- **Query Parameters (모두 선택)**
  - `expand: question, feedback, immediate_feedback`
- **Responses**
  - **200**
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
          "audio_url": "https://cdn.qfeed.com/audio/answer123.mp3",
          "answered_at": "2026-01-10T14:30:00Z"
        },
        "immediate_feedback": {
          "keywords": [
            { "keyword": "프로세스", "included": true },
            { "keyword": "스레드", "included": true }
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
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": { "message": "본인의 학습 기록만 조회할 수 있습니다" } }
    ```
  - **404**
    ```json
    { "message": "record_not_found", "data": null }
    ```

---

### 답변 제출(음성, 텍스트)
- **Method**: POST  
- **URL**: `/api/v1/interview/answers`
- **Request Header**
  - `Authorization: Bearer {access_token}`
  - `Content-Type: multipart/form-data`
- **Request (예시)**
  ```json
  {
    "question_id": 1,
    "audio_file": "file_name.mp4",
    "answer_text": "프로세스는 실행 중인 프로그램..."
  }
  ```
- **설명**
  - 필수: `question_id`
  - 선택: `audio_file`, `answer_text`
  - 처리 흐름(음성)
    1. 오디오 파일 저장 (FILE)
    2. STT → 텍스트 변환
    3. ANSWER 저장
    4. 즉각 피드백(키워드 체크)
    5. AI 피드백 백그라운드 시작
  - 처리 흐름(텍스트)
    1. ANSWER 저장
    2. 즉각 피드백
    3. AI 피드백 백그라운드 시작
- **Responses**
  - **201**
    ```json
    {
      "message": "answer_submitted_success",
      "data": {
        "answer_id": 1,
        "transcribed_text": "프로세스는 실행 중인 프로그램...",
        "audio_url": "https://cdn.qfeed.com/audio/answer1.mp3",
        "immediate_feedback": {
          "keywords": [
            { "keyword": "프로세스", "included": true },
            { "keyword": "스레드", "included": true },
            { "keyword": "메모리", "included": true },
            { "keyword": "컨텍스트 스위칭", "included": true }
          ]
        },
        "ai_feedback_status": "processing"
      }
    }
    ```
  - **400**
    ```json
    { "message": "invalid_audio_format", "data": null }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **404**
    ```json
    { "message": "question_not_found", "data": null }
    ```
  - **429**
    ```json
    { "message": "rate_limit_exceeded", "data": { "retry_after": 10 } }
    ```

---

## Interview (Real Session)

### 실전 모드 시작
- **Method**: POST  
- **URL**: `/api/v1/interview/sessions`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Request Body**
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
- **설명**
  - 필수: `mode`
  - 선택: `question_types`, `enable_follow_up`, `settings`
  - 세션 생성 시 상태는 CREATED 고정
- **Responses**
  - **201**
    ```json
    {
      "message": "real_session_created",
      "data": {
        "session_id": "uuid-12345",
        "session_status": "CREATED",
        "mode": "REAL_INTERVIEW",
        "accumlate_questions": 3,
        "current_question_index": 1,
        "first_question": {
          "question_id": 1,
          "tts_audio_url": "https://cdn.qfeed.com/audio/q1.mp3",
          "text": "프로세스와 스레드의 차이를 설명해주세요"
        }
      }
    }
    ```
  - **400**
    ```json
    { "message": "invalid_request", "data": null }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **429**
    ```json
    { "message": "rate_limit_exceeded", "data": { "retry_after": 60 } }
    ```

---

### 실전 모드 답변 제출 (비디오 포함)
- **Method**: POST  
- **URL**: `/api/v1/interview/sessions/{session_id}/answers`
- **Request Header**
  - `Authorization: Bearer {access_token}`
  - `Content-Type: multipart/form-data`
- **Request (예시)**
  ```json
  {
    "question_id": 1,
    "video_file": "{file_name}.webm",
    "answer_text": "프로세스는 실행 중인..."
  }
  ```
- **설명**
  - Path Variable: `session_id`
  - 필수: `question_id`, `video_file`, `answer_text`
  - 처리 흐름
    1. 비디오 파일 저장 (FILE)
    2. SESSION_ANSWER 저장 (session_id, question_id, answer_text, video_url)
    3. 즉각 피드백(키워드 체크)
    4. AI 피드백 백그라운드 처리
  - 중요: 질문마다 개별 비디오 녹화
- **Responses**
  - **201**
    ```json
    {
      "message": "real_answer_submitted",
      "data": {
        "answer_id": 101,
        "video_url": "https://cdn.qfeed.com/videos/session-uuid/q1-answer.mp4",
        "video_thumbnail": "https://cdn.qfeed.com/thumbnails/q1.jpg",
        "immediate_feedback": {
          "keywords": [
            { "keyword": "프로세스", "included": true },
            { "keyword": "스레드", "included": true }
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
  - **400**
    ```json
    { "message": "invalid_video_format", "data": null }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": { "message": "본인의 세션만 접근할 수 있습니다" } }
    ```
  - **404**
    ```json
    { "message": "session_not_found", "data": null }
    ```
  - **429**
    ```json
    { "message": "rate_limit_exceeded", "data": { "retry_after": 30 } }
    ```

---

### 실전 모드 꼬리질문 조회
- **Method**: GET  
- **URL**: `/api/v1/interview/sessions/{session_id}/questions`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Query String**
  - `answer_id: Integer`
  - `depth: Integer`
- **설명**
  - LLM으로 답변 기반 꼬리질문 조회 + TTS 생성
  - 설계 이유
    - GET 사용: 꼬리질문 조회
    - depth 명시: depth에 따라 알고리즘 변경 가능성
    - LLM 사용: 컨텍스트 기반 질문
- **Responses**
  - **200**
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
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": { "message": "본인의 세션만 조회할 수 있습니다" } }
    ```
  - **404**
    ```json
    { "message": "session_not_found", "data": null }
    ```
  - **429**
    ```json
    { "message": "rate_limit_exceeded", "data": { "retry_after": 30 } }
    ```

---

### 실전 모드 상태 변경
- **Method**: PATCH  
- **URL**: `/api/v1/interview/sessions/{session_id}/status`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Request Body**
  ```json
  { "status": "COMPLETED" }
  ```
- **설명**
  - Path Variable: `session_id`
  - 필수: `status: String(IN_PROGRESS/COMPLETED/CANCELED)`
  - 세션 종료 처리: `ANSWER_SESSION.status = 'COMPLETED'`
- **Responses**
  - **200**
    ```json
    {
      "message": "session_completed",
      "data": {
        "session_id": "uuid-12345",
        "stats": "CREATED"
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": { "message": "본인의 세션만 종료할 수 있습니다" } }
    ```
  - **404**
    ```json
    { "message": "session_not_found", "data": null }
    ```

---

### 실전 모드 세션 상세 조회
- **Method**: GET  
- **URL**: `/api/v1/real/sessions/{session_id}`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - ANSWER_SESSION + ANSWER 조회
  - 모든 답변 비디오 URL 포함
  - 복습용
- **Responses**
  - **200**
    ```json
    {
      "message": "session_retrieval_success",
      "data": {
        "session_id": "uuid-12345",
        "status": "completed",
        "mode": "REAL_INTERVIEW",
        "total_questions": 3,
        "answers": [
          {
            "answer_id": 101,
            "question": {
              "question_id": 1,
              "title": "프로세스와 스레드의 차이는?"
            },
            "video_url": "https://cdn.qfeed.com/videos/session-uuid/q1-answer.mp4",
            "video_thumbnail": "https://cdn.qfeed.com/thumbnails/q1.jpg",
            "created_at": "2026-01-10T10:05:00Z"
          }
        ],
        "created_at": "2026-01-10T10:00:00Z",
        "completed_at": "2026-01-10T10:15:00Z"
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": { "message": "본인의 세션만 조회할 수 있습니다" } }
    ```
  - **404**
    ```json
    { "message": "session_not_found", "data": null }
    ```

---

### AI 피드백 조회
- **Method**: GET  
- **URL**: `/api/v1/interviews/answers/{answer_id}/feedback`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Path Variable**
  - `answer_id: Integer`
- **설명**
  - ANSWER + ANSWER_METRIC 테이블 조회
  - 레이더 차트 + 종합 판정
  - 202: 처리 중(백그라운드)
- **Responses**
  - **200**
    ```json
    {
      "message": "feedback_retrieval_success",
      "data": {
        "answer_id": 1,
        "feedback": {
          "status": "completed",
          "radar_chart": {
            "logic_structure": { "label": "논리 구조", "score": 60 },
            "concept_accuracy": { "label": "개념 정확도", "score": 100 },
            "example_usage": { "label": "예시 활용", "score": 40 },
            "completeness": { "label": "답변 완성도", "score": 80 }
          },
          "overall_comment": "논리 구조와 예시 활용을 보강하면 더 좋은 답변이 될 수 있습니다",
          "strengths": ["개념 정확도가 우수합니다"],
          "improvements": ["논리적 흐름 보완", "구체적 예시 추가"]
        }
      }
    }
    ```
  - **202**
    ```json
    {
      "message": "feedback_processing",
      "data": {
        "status": "processing",
        "estimated_time": 30
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": { "message": "본인의 답변만 조회할 수 있습니다" } }
    ```
  - **404**
    ```json
    { "message": "answer_not_found", "data": null }
    ```

---

## Stats

### 주간 통계 조회
- **Method**: GET  
- **URL**: `/api/v1/users/me/stats/weekly`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - 최근 7일 Daily 연습 횟수
  - ANSWER 테이블 집계
  - 막대 그래프 최대값
    - Daily 중 가장 많이 푼 문제 개수
    - 전부 0일 경우 최대값: 3
- **Responses**
  - **200**
    ```json
    {
      "message": "weekly_stats_retrieval_success",
      "data": {
        "week_summary": "이번주 연습 15회",
        "daily_stats": [
          { "date": "2026-01-04", "day_of_week": "토", "real_count": 3 },
          { "date": "2026-01-05", "day_of_week": "일", "real_count": 2 },
          { "date": "2026-01-06", "day_of_week": "월", "real_count": 0 },
          { "date": "2026-01-07", "day_of_week": "화", "real_count": 4 },
          { "date": "2026-01-08", "day_of_week": "수", "real_count": 1 },
          { "date": "2026-01-09", "day_of_week": "목", "real_count": 5 },
          { "date": "2026-01-10", "day_of_week": "금", "real_count": 0 }
        ],
        "max_value_for_chart": 5,
        "total_this_week": 15
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```

---

## Files

### 파일 업로드
- **Method**: POST  
- **URL**: `/api/v1/files`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Request Body**
  ```json
  {
    "file": "base64_encoded_file_data",
    "file_name": "profile.jpg",
    "file_type": "image/jpeg",
    "category": "PROFILE_IMAGE"
  }
  ```
- **설명**
  - 필수: file(Base64), file_name, file_type(MIME), category
  - category: PROFILE_IMAGE, AUDIO, VIDEO, DOCUMENT
  - FILE 테이블 저장 → S3 업로드 후 URL 반환
  - 설계 이유
    - POST 사용: 새 파일 생성
    - Base64: 웹/모바일 호환
    - category: 파일 용도 분류
- **Responses**
  - **201**
    ```json
    {
      "message": "file_upload_success",
      "data": {
        "file_id": 1,
        "file_url": "https://cdn.qfeed.com/files/profile123.jpg",
        "file_name": "profile.jpg",
        "file_size": 102400,
        "mime_type": "image/jpeg"
      }
    }
    ```
  - **400**
    ```json
    { "message": "invalid_file_type", "data": null }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **429**
    ```json
    { "message": "rate_limit_exceeded", "data": { "retry_after": 10 } }
    ```

---

## Notifications

### 알림 읽음 처리
- **Method**: PATCH  
- **URL**: `/api/v1/notifications/{notification_id}`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Path Variable**
  - `notification_id: Integer`
- **설명**
  - 특정 알림을 읽음 상태로 변경
  - USER_NOTIFICATION 업데이트
    - is_read = true
    - read_at = 현재 시각
  - 설계 이유
    - PATCH 사용: 일부 상태(읽음)만 변경
    - 일괄 처리: 사용자 편의성
    - 보안: 본인의 알림만 변경 가능(403)
- **Responses**
  - **200**
    ```json
    {
      "success": true,
      "data": {
        "id": "notif-001",
        "isRead": true,
        "deepLink": "/answers/answer-001/feedback",
        "updatedAt": "2026-01-12T10:45:00Z"
      },
      "timestamp": "2026-01-12T10:45:00Z"
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```
  - **403**
    ```json
    {
      "message": "forbidden",
      "data": { "message": "본인의 알림만 처리할 수 있습니다" }
    }
    ```
  - **404**
    ```json
    { "message": "notification_not_found", "data": null }
    ```

---

### 전체 알림 읽음 처리
- **Method**: PATCH  
- **URL**: `/api/v1/notifications`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Request Body**
  ```json
  {
    "mark_as_read": true,
    "filter": {
      "unread_only": true
    }
  }
  ```
- **설명**
  - 필수: `mark_as_read=true`
  - 선택: filter.unread_only(기본 true)
  - 미읽음 알림 일괄 업데이트
    - WHERE user_id = current_user AND is_read = false
    - SET is_read = true, read_at = now
  - 반환: updated_count
  - 설계 이유
    - PATCH 사용: 일부 상태(읽음)만 변경
    - 멱등성: 여러 번 호출해도 동일
- **Responses**
  - **200**
    ```json
    {
      "message": "all_notifications_read_success",
      "data": {
        "updated_count": 5,
        "read_at": "2026-01-10T15:35:00Z"
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```

---

### 알림 목록 조회
- **Method**: GET  
- **URL**: `/api/v1/notifications`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Query Parameter (선택)**
  - `unread_only: Boolean`
  - `page: Integer`
  - `size: Integer`
- **Responses**
  - **200**
    ```json
    {
      "success": true,
      "data": {
        "notifications": [
          {
            "id": "notif-001",
            "type": "FEEDBACK_READY",
            "title": "피드백이 준비되었습니다",
            "message": "프로세스와 스레드 질문에 대한 AI 피드백이 준비되었습니다",
            "relatedId": "answer-001",
            "relatedType": "ANSWER",
            "deepLink": "/answers/answer-001/feedback",
            "isRead": false,
            "createdAt": "2026-01-12T10:36:00Z"
          }
        ],
        "unreadCount": 2,
        "pagination": {
          "total": 15,
          "limit": 20,
          "offset": 0,
          "hasMore": false
        }
      },
      "timestamp": "2026-01-12T10:40:00Z"
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```

---

## User Stats & Records

### 학습 통계 요약
- **Method**: GET  
- **URL**: `/api/v1/users/me/stats`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - ANSWER, PRACTICE_SESSION 집계
  - 캐싱: Redis TTL 5분
- **Responses**
  - **200**
    ```json
    {
      "message": "stats_retrieval_success",
      "data": {
        "practice_mode_count": 45,
        "real_interview_count": 8,
        "total_study_time_minutes": 320,
        "category_distribution": {
          "OS": 15,
          "네트워크": 12,
          "DB": 10,
          "시스템디자인": 8
        },
        "streak_days": 7,
        "total_questions_answered": 53
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```

---

### 최근 학습 기록 조회
- **Method**: GET  
- **URL**: `/api/v1/users/me/learning/records/recent`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - 최근 학습 기록 3개 고정 반환
  - ORDER BY created_at DESC, LIMIT 3
  - 캐싱: Redis TTL 1분
- **Responses**
  - **200**
    ```json
    {
      "message": "recent_records_retrieval_success",
      "data": {
        "records": [
          {
            "record_id": 123,
            "type": "PRACTICE_INTERVIEW",
            "question_title": "프로세스와 스레드의 차이는?",
            "category": "OS",
            "answered_at": "2026-01-10T14:30:00Z"
          }
        ]
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```

---

## Portfolio & Projects

### 포트폴리오 조회
- **Method**: GET  
- **URL**: `/api/v1/portfolio`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Responses**
  - **200**
    ```json
    {
      "message": "portfolio_retrieval_success",
      "data": {
        "tech_stack": ["Java", "Spring Boot"],
        "projects": [{ "project_id": 1, "name": "이커머스" }],
        "project_count": 1,
        "max_projects": 3
      }
    }
    ```
  - **404**
    ```json
    { "message": "portfolio_not_found", "data": null }
    ```

---

### 프로젝트 생성
- **Method**: POST  
- **URL**: `/api/v1/projects`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Request Body**
  ```json
  {
    "name": "이커머스",
    "role": "백엔드",
    "description": "대용량 트래픽 처리",
    "tech_stack": ["Spring Boot"],
    "achievements": "TPS 1000"
  }
  ```
- **설명**
  - 최대 3개 제한
  - PROJECT 생성 + 개인화 질문 생성(LLM 트리거)
- **Responses**
  - **201**
    ```json
    {
      "message": "project_created_success",
      "data": {
        "project_id": 1,
        "personalized_questions_generated": 3
      }
    }
    ```
  - **400**
    ```json
    { "message": "project_limit_exceeded", "data": null }
    ```

---

### 프로젝트 목록 조회
- **Method**: GET  
- **URL**: `/api/v1/projects`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Responses**
  - **200**
    ```json
    {
      "message": "projects_retrieval_success",
      "data": {
        "projects": [{ "project_id": 1, "name": "이커머스" }],
        "total_projects": 1,
        "max_projects": 3
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```

---

### 프로젝트 상세 조회
- **Method**: GET  
- **URL**: `/api/v1/projects/{project_id}`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Responses**
  - **200**
    ```json
    {
      "message": "project_retrieval_success",
      "data": {
        "project_id": 1,
        "name": "이커머스",
        "personalized_questions_count": 5
      }
    }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": null }
    ```
  - **404**
    ```json
    { "message": "project_not_found", "data": null }
    ```

---

### 프로젝트 수정
- **Method**: PATCH  
- **URL**: `/api/v1/projects/{project_id}`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **Request Body**
  ```json
  {
    "name": "이커머스 v2",
    "description": "확장된 시스템"
  }
  ```
- **Responses**
  - **200**
    ```json
    {
      "message": "project_updated_success",
      "data": {
        "project_id": 1,
        "personalized_questions_regenerated": true
      }
    }
    ```
  - **400**
    ```json
    { "message": "invalid_request", "data": null }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": null }
    ```

---

### 프로젝트 삭제
- **Method**: DELETE  
- **URL**: `/api/v1/projects/{project_id}`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - Soft Delete: is_deleted = true
  - 개인화 질문 비활성화
- **Responses**
  - **200**
    ```json
    {
      "message": "project_deleted_success",
      "data": {
        "project_id": 1
      }
    }
    ```
  - **403**
    ```json
    { "message": "forbidden", "data": null }
    ```
  - **404**
    ```json
    { "message": "project_not_found", "data": null }
    ```

---

## Tags

### 태그 목록 조회 (고정)
- **Method**: GET  
- **URL**: `/api/v1/tags`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - 서버 고정 제공, 유저 생성 불가
  - HASHTAG 조회
- **Responses**
  - **200**
    ```json
    {
      "message": "tags_retrieval_success",
      "data": {
        "tags": [
          {
            "tag_id": 1,
            "tag_name": "동시성",
            "category": "OS",
            "usage_count": 45
          }
        ]
      }
    }
    ```
  - **401**
    ```json
    { "message": "unauthorized_request", "data": null }
    ```

---

### 질문 태그 목록 조회
- **Method**: GET  
- **URL**: `/api/v1/questions/{question_id}/tags`
- **Request Header**
  - `Authorization: Bearer {access_token}`
- **설명**
  - QUESTION_HASHTAG 조인
  - RESTful 계층: /questions/{id}/tags
- **Responses**
  - **200**
    ```json
    {
      "message": "question_tags_retrieval_success",
      "data": {
        "tags": [
          { "tag_id": 1, "tag_name": "동시성" }
        ]
      }
    }
    ```
  - **404**
    ```json
    { "message": "question_not_found", "data": null }
    ```

---

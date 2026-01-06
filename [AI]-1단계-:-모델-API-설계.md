# 모델 API 설계

## 1. API 엔드포인트 목록 및 기능 설명

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **POST** | `/v1/stt` | 음성 파일을 텍스트로 변환 (STT) |
| **POST** | `/v2/tts` | 텍스트를 음성 파일로 변환 (TTS) |
| **POST** | `/v2/portfolio/sync` | 사용자 포트폴리오 데이터를 AI 서버 동기화 (RAG DB) |
| **POST** | `/v2/interview/follow-up` | 사용자 답변을 분석하여 꼬리질문 생성 |
| **POST** | `/v2/interview/feedback/generate` | 피드백 생성 결과 전송 (Callback API) |

---

## 2. API 상세 명세

### 2.1. STT 변환
음성 파일을 업로드하여 텍스트로 변환

- **URL:** `/v1/stt`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`

**Request Body**

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `file` | string | Y | 변환할 텍스트 파일 |

API 호출 및 응답 예시

Success (200 OK)

```json
{
  "status": "success",
  "data": {
    "text": "변환된 텍스트 내용입니다. 저희 프로젝트에서는...",
    "char_count": 1845
  }
}
```

파일 형식 오류 - (400 Bad Request) 
```json
{
  "status": "error",
  "error_code": "INVALID_FILE_FORMAT",
  "message": "지원하지 않는 파일 형식입니다. m4a 또는 mp3 파일만 업로드 가능합니다.",
  "details": {
    "allowed_formats": ["m4a", "mp3"]
  }
}
```

텍스트 길이 부족 - (400 Bad Request) 
```json
{
  "status": "error",
  "error_code": "TEXT_TOO_SHORT",
  "message": "변환된 텍스트가 최소 길이(10자)보다 짧습니다.",
  "details": {
    "char_count": 5
  }
}
```

텍스트 길이 초과 - (400 Bad Request) 
```json
{
  "status": "error",
  "error_code": "TEXT_TOO_SHORT",
  "message": "변환된 텍스트가 최대 길이(2000자)보다 짧습니다.",
  "details": {
    "char_count": 2345
  }
}
```

파일 크기 초과 - (413 Payload Too Large)
```json
{
  "status": "error",
  "error_code": "FILE_TOO_LARGE",
  "message": "파일 크기가 최대 허용 크기(10MB)를 초과했습니다.",
  "details": {
    "file_size_mb": 12.5,
  }
}
```

STT 처리 실패 - (500 Internal Server Error)
```json
{
  "status": "error",
  "error_code": "STT_PROCESSING_FAILED",
  "message": "음성 변환 중 오류가 발생했습니다.",
  "details": {
      "reason": "음성을 인식할 수 없습니다. 명확한 음성으로 다시 시도해주세요."
  }
}
```


### 2.2. TTS 변환(Text-to-Speech)
텍스트 데이터를 입력받아 면접관의 음성 파일로 변환

- **URL:** `/v1/tts`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `text` | String | Y | 변환할 텍스트 내용 |

API 호출 및 응답 예시

Success (200 OK)

```json
{
  "status": "success",
  "data": {
    "audio_url": "[https://storage.example.com/generated/tts_12345.mp3](https://storage.example.com/generated/tts_12345.mp3)",
    "format": "mp3",
    "duration_seconds": 4.2
  }
}
```

### 2.3. 포트폴리오 동기화 (RAG DB Update)
사용자의 포트폴리오 데이터(3개의 프로젝트)를 AI 서버로 전송합니다. AI 서버는 이 데이터를 임베딩(Embedding)하여 벡터 DB(Vector DB)를 최신 상태로 동기화합니다.

- **URL:** `/v2/portfolio/sync`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | Integer | Y | 사용자 고유 식별자 (Vector DB 네임스페이스 분리용) |
| `projects` | Array | N | 프로젝트 경험 목록 |
| `projects[].title` | String | Y | 프로젝트 명 |
| `projects[].tech_stack` | Array | N | 사용 기술 스택 목록 (예: ["Java", "Spring"]) |
| `projects[].description` | String | Y | 프로젝트 상세 설명 (AI 질문 생성의 핵심 소스) |

API 호출 및 응답 예시

Success (200 OK)

```json
{
  "status": "success",
  "data": {
    "synced_at": "2025-01-06T15:30:00Z",
    "vector_count": 15,
    "message": "포트폴리오 데이터가 성공적으로 임베딩되었습니다."
  }
}
```

### 2.4. 면접 꼬리질문 생성 (Follow-up Question) - v2
사용자의 직전 답변(`answer_text`)을 분석하고, 이전에 동기화된 포트폴리오(RAG)를 참조하여 심층 꼬리질문을 생성합니다. 답변이 충분치 않다면 재질문을, 충분하다면 다음 주제로 넘어가는 판단을 수행합니다.

- **URL:** `/v2/interview/follow-up`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `interview_id` | String | Y | 면접 세션 ID (대화 맥락 유지용) |
| `question_text` | String | Y | 직전에 AI가 했던 질문 내용 |
| `answer_text` | String | Y | 사용자가 답변한 내용 (STT 변환 결과) |

API 호출 및 응답 예시

Success (200 OK)

```json
{
  "status": "success",
  "data": {
    "interview_id" : interview_1,
    "action": "N", // 피드백을 진행중인지 아닌지
    "next_question": "단순히 속도 향상 목적이라면 로컬 캐시(Local Cache)도 있었을 텐데, 굳이 Redis(Global Cache)를 선택하신 구체적인 이유가 있을까요?",
    "analysis": "Redis 사용 이유는 답변했으나, 다른 대안 기술과의 비교/선택 근거가 부족하여 추가 검증이 필요함."
  }
}
```

### 2.6. 피드백 생성 완료 (Callback) - v2
AI 서버(Worker)에서 면접 세션(연습모드, 실전모드)에 대한 종합 피드백 생성이 완료되면, 백엔드 서버로 결과를 전송(Callback)합니다.

- **URL:** `/v2/interview/feedback/generate`
- **Method:** `POST`
- **Type:** Server-to-Server (Internal API)
- **Content-Type:** `application/json`


**Request Body**
Name | Type | Required | Description
-- | -- | -- | --
user_id | Long | Y | 사용자 ID (요청 원본 유지)
problem_id | Long | Y | 문제 ID (요청 원본 유지)
metrics | Array | Y | 정량 지표 리스트
metrics[].name | String | Y | 지표 명 (예: "개념 정확도", "논리성")
metrics[].score | Integer | Y | 지표 점수 (0~100)
bad_case_id | Integer | N | Bad Case 번호 (정상일 경우 null 또는 0)
feedback | Object | Y | 텍스트 피드백 객체
feedback.strengths | String | N | 잘한 점 (Bad Case일 경우 null)
feedback.improvements | String | Y | 개선해야 할 점

API 호출 및 응답 예시

Success (200 OK)

```json
{
  "status": "success",
  "message": "피드백 데이터가 성공적으로 저장되었습니다."
}
```


### 2.6. 피드백 생성 요청 (Trigger) - v2
백엔드 서버가 AI 서버에게 특정 면접 세션에 대한 피드백 생성을 요청합니다. AI 서버는 요청을 수신하면 즉시 응답(202 Accepted)을 보내고, 백그라운드에서 분석 작업을 시작합니다.

- **URL:** `/v2/interview/feedback/request`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**
| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | Long | Y | 사용자 ID (식별자) |
| `problem_id` | Long | Y | 문제 ID (식별자) |
| `category` | String | Y | 문제 카테고리 명 (예: "Network", "DB") |
| `question` | String | Y | 문제 질문 텍스트 |
| `answer` | String | Y | 사용자의 답변 텍스트 |

API 호출 및 응답 예시

Success (200 OK)

```json
{
  "status": "success",
  "http_code": 202,
  "message": "분석 요청이 접수되었습니다."
}
```




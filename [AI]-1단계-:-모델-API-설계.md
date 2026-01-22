## 1. **API 엔드포인트 목록 및 기능 설명**

| Method | Endpoint | Description |
| --- | --- | --- |
| **POST** | `/ai/stt` | 음성 파일을 텍스트로 변환 (STT) |
| **POST** | `/ai/interview/feedback/request` | AI 피드백 생성 요청 |
| **POST** | `/ai/portfolio/sync` | 사용자 포트폴리오 데이터를 AI 서버 동기화 (RAG DB) |
| **POST** | `/ai/interview/follow-up` | 사용자 답변을 분석하여 꼬리질문 생성 |
| **POST** | `/ai/interview/feedback/callback` | 피드백 생성 결과 전송 (Callback API) |
| **POST**  | `/ai/tts` | 텍스트를 음성파일로 변환(TTS) |

---

## 2. API 상세 명세

### 2.1. STT (음성파일 → 텍스트)

> 음성 파일을 업로드하여 텍스트로 변환합니다.
> 
- **URL:** `/ai/stt`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Constraint | Description |
| --- | --- | --- | --- | --- |
| `user_id` | Long | Y |  | 사용자 ID |
| `session_id` | Long | Y |  | 면접 세션 식별자 |
| `audio_url` | String | Y | - 지원 파일 확장자: `.mp3`,`.m4a`
- 최대 파일 크기: 10MB | S3에 저장된 음성 파일 주소 |

**Request Example**

```json
{
    "user_id": 1,
    "session_id": 123,
    "audio_url" : "/Users/kimyoon/Documents/yoon/project/qfeed/audio_data/ckmk_a_ict_f_n_66943.mp3"
}
```

**Response data**
| **Name** | **Type** | **Required** | **Constraint** | **Description** |
| --- | --- | --- | --- | --- |
| **message** | String | Y | `speech_to_text_success` | 200 응답 상태 메시지 |
| **user_id** | Long | Y | - | 사용자 고유 ID (식별자) |
| **session_id** | Long | Y | - | 면접 연습 세션 ID (식별자) |
| **text** | String | Y | - | 음성 인식(STT)을 통해 변환된 텍스트 |

**Response Example (200 OK)**

```json
{
    "message": "speech_to_text_success",
    "data": {
        "user_id": 1,
        "session_id": 123,
        "text": " 글로벌 인재가 되면 전세계의 다양한 사람들을 만나게 됩니다. 서로 간에 문화의 차이가 많기 때문에 이것을 받아들이고 같이 일을 하기 위해서는 수용력이 만나고 그렇게 해서 다양한 생각과 의견, 가치관, 다양한 업무 스타일 등 이런 것들을 많이 경험을 해보면서 선입견이나 편견을 가지지 않고 서로의 다른 점을 이해하고 있습니다. 그래서 저는 이것을 위해서 다양한 사람들을 만나기 위해 어느 여행을 가도 새로운 사람을 만나 이야기하려고 게스트하우스에 가는 편이고 그 외에도 여러가지 다양한 모임을 하면서 새로운 사람을 만나 이야기하는 것을 많이 해보려고 노력하고 있습니다."
    }
}
```

**status code**

| HTTP Status | message | Description | 발생 상황 |
| --- | --- | --- | --- |
| 200 | `speach_to_text_success` | 텍스트 변환 성공 | 음성파일을 텍스트로 변환 성공 시 |
| 400 | `AUDIO_TOO_LONG` | 오디오 길이 초과 | 최대 허용 길이(예: 5분) 초과 |
| 400 | `AUDIO_TOO_LARGE` | 오디오 파일 크기 초과 | 최대 허용 크기(예: 25MB) 초과 |
| 404 | `AUDIO_NOT_FOUND` | 오디오 파일 없음 | S3에서 파일을 찾을 수 없음 |
| 404 | `SESSION_NOT_FOUND` | 세션 없음 | 존재하지 않는 session_id |
| 408 | `STT_TIMEOUT` | 변환 시간 초과 | STT 처리 시간 초과 |
| 422 | `AUDIO_UNPROCESSABLE` | 오디오 처리 불가 | 손상된 파일, 무음 파일, 인식 불가 |
| 429 | `RATE_LIMIT_EXCEEDED` | 요청 한도 초과 | 분당/시간당 요청 제한 초과 |
| 500 | `STT_CONVERSION_FAILED` | STT 변환 실패 | faster whisper 내부 오류 |
| 502 | `STT_SERVICE_UNAVAILABLE` | STT 서비스 연결 실패 | Runpod 서버 연결 불가 |
| 503 | `SERVICE_TEMPORARILY_UNAVAILABLE` | 일시적 서비스 중단 | 서버 점검, 과부하 |

### 2.2. 피드백 생성 요청 (Trigger)

> 백엔드 서버가 AI 서버에게 특정 면접 세션에 대한 피드백 생성을 요청합니다. AI서버 백그라운드에서 분석 작업을 시작합니다.
> 
- **URL:** `/ai/interview/feedback/request`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Constraint | Description |
| --- | --- | --- | --- | --- |
| `user_id` | Long | Y |  | 사용자 ID (식별자) |
| `question_id` | Long | Y |  | 문제 ID (식별자) |
| `interview_type` | string | Y |  | `PRACTICE_INTERVIEW | REAL_INTERVIEW`  |
| `question_type` | string | Y |  | `CS | SYSTEM_DESIGN | PORTFOLIO` |
| `category` | String | N |  | category: OS | NETWORK | DB | DATA_STRUCTURE | ALGORITHM |
| `question` | string | Y |  | 문제 질문 텍스트 |
| `answer_text` | string | Y |  | 사용자의 답변 텍스트 |

**Request Example**

```json
{
  "user_id": 101,
  "question_id": 505,
  "interview_type": "PRACTICE_INTERVIEW",
  "question_type": "CS",
  "category": "DATABASE",
  "question": "RDBMS와 NoSQL의 차이점에 대해 설명해주세요.",
  "answer_text": "RDBMS는 엄격한 스키마가 존재하고 SQL을 사용해 데이터를 관리하는 반면, NoSQL은 스키마가 유연하고 수평적 확장이 용이하며 Document나 Key-Value 형태로 데이터를 저장합니다."
}
```

| **Name** | sub | **Type** | **Required** | **Constraint** | **Description** |
| --- | --- | --- | --- | --- | --- |
| `user_id` |  | Long | Y |  | 사용자 ID |
| `interview_type` |  | string | Y | `PRACTICE_INTERVIEW`, `REAL_INTERVIEW` | 인터뷰 모드 |
| **`question_type`** |  | string | Y | `CS`
`SYSTEM_DESIGN`
`PORTFOLIO` | 질문 유형 |
| **`question_id`** |  | Long | Y | - | 문제 ID (식별자) |
| `metrics` | `name`
`score` 
`comment` | list | Y | nullabe | name : 루브릭 척도명
score : 척도 점수
comment : 평가 근거 |
| `weakness` |  | boolean | Y | nullable | 답변의 취약함 여부(true/false) |
| `feedback` |  | string | Y | nullable | strength, improvement로 나눠서 피드백 제공 |
| `bad_case_feedback` | `type
message
guidance` | string | N |  | type 
`REFUSE_TO_ANSWER` : *답변 거부* 
`TOO_SHORT` : *너무 짧은 답변* 
`INAPPROPRIATE :` *부적절한 내용
message*
`REFUSE_TO_ANSWER` : 답변이 감지되지 않았습니다
`TOO_SHORT` : 답변이 너무 짧습니다
`INAPPROPRIATE :` **부적절한 답변이 감지되었습니다.
guidance
REFUSE_TO_ANSWER 
`REFUSE_TO_ANSWER` : 문에 대한 답변을 입력해주세요. 음성이 제대로 녹음되지 않았다면 다시 시도해주세요.
`TOO_SHORT` : 면접관이 이해할 수 있도록 더 자세하게 설명해주세요. 구체적인 예시나 근거를 포함하면 좋습니다.
`INAPPROPRIATE :` **질문과 관련된 기술적인 내용으로 답변해주세요. |

**Response Example**

**V1: 연습 모드 (동기 처리 - Synchronous) 200**
즉시 분석 결과를 반환합니다.

```json

{
    "message": "success",
    "data": {
        "user_id": 101,
        "interview_type": "PRACTICE_INTERVIEW",
        "question_type": "CS",
        "category" : "DATABASE"
        "question_id": 505,
        "metrics": [
            {
                "name": "정확도",
                "score": 4,
                "comment": "RDBMS와 NoSQL의 핵심적인 차이점(스키마, 확장성, 데이터 모델)을 기술적 오류 없이 정확하게 설명했습니다. 하지만 ACID vs BASE와 같은 심층적인 트레이드오프나 동작 원리에 대한 통찰이 포함되지 않아 5점이 아닌 4점을 부여했습니다."
            },
            {
                "name": "논리력",
                "score": 3,
                "comment": "RDBMS와 NoSQL을 병렬적으로 비교하는 구조로 이해하기 쉽습니다. 하지만 각 특징이 '왜' 중요한지, 어떤 결과를 낳는지에 대한 인과관계 설명 없이 사실을 나열하는 데 그쳐 '단순 나열' 기준에 따라 3점을 부여했습니다."
            },
            {
                "name": "구체성",
                "score": 3,
                "comment": "'Document', 'Key-Value' 등 데이터 모델을 언급했지만, 이는 교과서적인 수준의 설명에 해당합니다. MySQL, MongoDB와 같은 구체적인 DB 제품 예시나, 어떤 서비스에 어떤 DB를 선택할지에 대한 실제 사례가 없어 '일반적 수준' 기준에 따라 3점을 부여했습니다."
            },
            {
                "name": "완성도",
                "score": 3,
                "comment": "스키마, 확장성 등 주요 차이점은 언급했으나, RDBMS의 강점인 트랜잭션(ACID)과 NoSQL의 특징인 최종 일관성(BASE)이라는 핵심적인 비교 포인트를 누락했습니다. 이처럼 중요한 하위 개념이 빠져있어 '일부 누락' 기준에 따라 3점을 부여했습니다."
            },
            {
                "name": "전달력",
                "score": 5,
                "comment": "한 문장 안에 핵심 내용을 군더더기 없이 명확하게 전달했습니다. 불필요한 서론이나 사족 없이 질문의 요지에 바로 답하는 전달력이 돋보여 5점을 부여했습니다."
            }
        ],
        "bad_case": null,
        "weakness": true,
        "feedback": {
            "strengths": "• RDBMS와 NoSQL의 핵심적인 차이점인 스키마 유연성, 확장성, 데이터 모델을 기술적 오류 없이 정확하게 이해하고 설명해주셨습니다.\n• 질문의 핵심을 파악하고, 군더더기 없이 한 문장으로 명료하게 답변하는 전달력이 매우 인상적입니다. 두괄식으로 답변하는 좋은 습관을 가지고 계십니다.",
            "improvements": "• 각 데이터베이스의 특징을 나열하는 것을 넘어, '왜' 그런 특징이 중요한지 인과관계를 함께 설명하면 논리력이 한층 강화될 것입니다. 예를 들어, 'RDBMS는 엄격한 스키마를 통해 데이터의 정합성을 보장하는 데 유리하다'와 같이 설명하는 방식입니다. 여기에 RDBMS의 강점인 트랜잭션(ACID)과 NoSQL의 특징인 최종 일관성(BASE) 개념을 추가하여 비교한다면, 기술에 대한 깊이 있는 이해를 보여줄 수 있습니다.\n• 답변에 구체적인 제품 예시와 실제 사용 사례를 더하면 훨씬 설득력 있는 답변이 될 것입니다. 'RDBMS에는 MySQL이, NoSQL에는 MongoDB가 있다'와 같이 실제 기술 스택을 언급하고, '금융 결제처럼 정합성이 중요한 곳에는 RDBMS를, 소셜 미디어 피드처럼 빠른 확장과 유연성이 필요할 땐 NoSQL을 사용한다'는 식으로 적용 사례를 제시하는 연습을 해보시길 추천합니다."
        }
    }
}

//bad case일 경우
{
    "message": "bad_case_detected",
    "data": {
        "user_id": 101,
        "interview_type": "PRACTICE_INTERVIEW",
        "question_type": "CS",
        "question_id": 505,
        "bad_case_feedback": {
            "type": "REFUSE_TO_ANSWER",
            "message": "답변이 감지되지 않았습니다.",
            "guidance": "질문에 대한 답변을 입력해주세요. 음성이 제대로 녹음되지 않았다면 다시 시도해주세요."
        },
        "metrics": null,
        "weakness": null,
        "feedback": null
    }
}
```

**V2: 실전 모드, 연습모드 모두 비동기 처리(비동기 처리 - Asynchronous)**
분석 요청을 접수하고 즉시 응답하며, 분석은 백그라운드에서 진행됩니다.

```json
bad case filter -> weakness(LLM) -> tail_question(LLM) 순으로 필터링

// Case 1: Bad Case1 - 답변 거부
{
  "message": "BADCASE_REFUSE",
  "data": {
    "bad_case": "REFUSE_TO_ANSWER",
    "weakness": null,
    "tail_question": null,
    "short_advice": "질문에 대한 답변을 해주세요"
  }
}

// Case 2: Bad Case2 - 너무 짧은 답변
{
  "message": "BADCASE_TOO_SHORT",
  "data": {
    "bad_case": "TOO_SHORT",
    "weakness": null, 
    "tail_question": null,
    "short_advice": "더 구체적으로 설명해주세요"
  }
}

// Case 3: 정상 답변 - 꼬리질문 필요 (실전모드만)
{
  "message": "NORMAL_ANSWER",
  "data": {
    "bad_case": null,
    "weakness": true,
    "tail_question": true,
    "short_advice": "구체적인 구현 경험을 추가하면 더 좋습니다" -> 
  }
}

// Case 4: 정상 답변 - 다음 질문으로 넘어가기 위한 꼬리질문 필요 
{
  "message": "NORMAL_ANSWER",
  "data": {
    "bad_case": null,
    "weakness": false,
    "tail_question": true,
    "short_advice": "잘 답변하셨습니다"
  }
}

// Case 5: 연습모드 - 분석 없이 즉시 피드백 생성
{
  "message": "practice_mode_feedback_generate",
  "data": null
}
```

| **422** | `ANSWER_QUALITY_TOO_LOW` | 답변 품질 부족 | 답변이 너무 모호하거나 의미 없어서 분석 불가 |
| --- | --- | --- | --- |
| 422 | `CONTEXT_INSUFFICIENT` | 맥락 정보 부족 | 꼬리질문 생성에 필요한 이전 대화 맥락 부족 |

**Status Code**

| HTTP Status | message | Description | 발생 상황 |
| --- | --- | --- | --- |
| 200(V1) | `ai_feedback_success` | AI 피드백 즉시 생성 완료 |  |
| 202(V2) | `practice_mode_feedback_generate` | AI 피드백 생성 중(생성 완료시 콜백) |  |
| 400 | `EMPTY_QUESTION` | 질문 텍스트 비어있음 | question이 빈 문자열 |
| 400 | `EMPTY_ANSWER` | 답변 텍스트 비어있음 | answer가 빈 문자열 |
| 400 | `ANSWER_TOO_SHORT` | 답변 길이 부족 | 최소 답변 길이(예: 10자) 미만 |
| 400 | `ANSWER_TOO_LONG` | 답변 길이 초과 | 최대 답변 길이(예: 5000자) 초과 |
| 409 | `FEEDBACK_ALREADY_IN_PROGRESS` | 이미 처리 중 | 동일 요청에 대해 이미 분석 진행 중 |
| 429 | `RATE_LIMIT_EXCEEDED` | 요청 한도 초과 | 사용자별 요청 제한 초과 |
| 500 | `INTERNAL_SERVER_ERROR` | 내부 서버 오류 | AI 서버 내부 오류 |
| 502 | `LLM_SERVICE_UNAVAILABLE` | LLM 서비스 연결 실패 | LLM API 연결 불가 |
| 503 | `SERVICE_TEMPORARILY_UNAVAILABLE` | 일시적 서비스 중단 | 서버 점검, 과부하 |

### 2.3. 포트폴리오 동기화 (RAG DB Update)

> 사용자의 포트폴리오 데이터(3개의 프로젝트)를 AI 서버로 전송합니다. AI 서버는 이 데이터를 임베딩(Embedding)하여 벡터 DB(Vector DB)에 저장하고 유사 포토폴리오를 검사 시에 사용합니다
> 
- **URL:** `/v2/portfolio/sync`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Constraint | Description |
| --- | --- | --- | --- | --- |
| `user_id` | Long | Y |  | 사용자 고유 식별자 (Vector DB 네임스페이스 분리용) |
| `projects` | Array |  |  | 프로젝트 경험 목록 |
| `projects[].title` | String | Y |  | 프로젝트 명 |
| `projects[].tech_stack` | String | Y |  | 사용 기술 스택 목록 (예: ["Java", "Spring"]) |
| `projects[].description` | String | Y |  | 프로젝트 상세 설명 (AI 질문 생성의 핵심 소스) |
| `projects[].arch_image`  | string | N |  | 프로젝트 시스템 아키텍처 이미지 → v3 |

**Request Example**

```json
	{
  "user_id": 12345
  "projects": [
    {
      "title": "실시간 채팅 서비스",
      "tech_stack": ["Java", "Spring Boot", "WebSocket", "Redis", "MySQL"],
      "description": "WebSocket을 활용한 실시간 채팅 서비스입니다. Spring Boot로 백엔드를 구축했고, Redis를 이용해 채팅방 세션을 관리했습니다. 동시 접속자 1000명 이상을 처리할 수 있도록 최적화했으며, MySQL을 사용해 채팅 기록을 영구 저장했습니다. 메시지 전송 지연시간을 100ms 이하로 유지하는 것이 주요 과제였습니다."   
    },
    {
      "title": "전자상거래 플랫폼",
      "tech_stack": ["Python", "Django", "PostgreSQL", "Docker", "AWS"],
      "description": "Django REST Framework를 사용한 전자상거래 API 서버를 개발했습니다. 결제 시스템 연동(PG사 API), 재고 관리, 주문 처리 로직을 구현했습니다. Docker로 컨테이너화하여 AWS EC2에 배포했으며, RDS PostgreSQL을 데이터베이스로 사용했습니다. 일 평균 거래량 5000건 이상을 안정적으로 처리했습니다."
    },
    {
      "title": "데이터 분석 대시보드",
      "tech_stack": ["React", "TypeScript", "Node.js", "MongoDB", "D3.js"],
      "description": "기업 내부 데이터를 시각화하는 대시보드를 개발했습니다. React와 TypeScript로 프론트엔드를 구축했고, Node.js로 백엔드 API를 만들었습니다. MongoDB를 사용해 대용량 로그 데이터를 저장하고, D3.js로 다양한 차트를 구현했습니다. 실시간 데이터 업데이트를 위해 WebSocket을 활용했습니다."
    }
  ]
}
```

**Response Example**

```json
{
  "message": "EMBEDDING_SUCCESS",
  "data": null
}
```

Error code

| HTTP Status | Error Code | Description | 발생 상황 |
| --- | --- | --- | --- |
| 400 | `DESCRIPTION_TOO_SHORT` | 프로젝트 설명 길이 부족 | 최소 설명 길이(예: 50자) 미만 |
| 400 | `DESCRIPTION_TOO_LONG` | 프로젝트 설명 길이 초과 | 최대 설명 길이(예: 3000자) 초과 |
| 409 | `SYNC_ALREADY_IN_PROGRESS` | 이미 동기화 진행 중 | 동일 사용자에 대해 동기화 작업 진행 중 |
| 422 | `EMBEDDING_FAILED` | 임베딩 생성 실패 | 텍스트 임베딩 변환 중 오류 |
| 429 | `RATE_LIMIT_EXCEEDED` | 요청 한도 초과 | 동기화 요청 빈도 제한 초과 |
| 500 | `INTERNAL_SERVER_ERROR` | 내부 서버 오류 | AI 서버 내부 오류 |
| 502 | `EMBEDDING_SERVICE_UNAVAILABLE` | 임베딩 서비스 연결 실패 | Embedding API 연결 불가 |
| 502 | `VECTOR_DB_CONNECTION_FAILED` | 벡터 DB 연결 실패 |  연결 불가 |
| 503 | `VECTOR_DB_WRITE_FAILED` | 벡터 DB 저장 실패 | 벡터 데이터 저장 중 오류 |
| 503 | `SERVICE_TEMPORARILY_UNAVAILABLE` | 일시적 서비스 중단 | 서버 점검, 과부하 |

### 2.4. 면접 꼬리질문 생성 (Follow-up Question) - v2

> 개인화 질문의 경우 사용자의 직전 답변(`answer_text`)을 분석하고, 이전에 동기화된 포트폴리오(RAG)를 참조하여 심층 꼬리질문을 생성합니다. 답변이 충분치 않다면 재질문을, 충분하다면 다음 주제로 넘어가는 판단을 수행합니다.
> 
- **URL:** `/v2/interview/follow-up`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Constraint | Description |
| --- | --- | --- | --- | --- |
| `user_id` | Long | Y |  | 사용자 ID |
| `session_id` | Long | Y |  | 면접 세션 ID (대화 맥락 유지용) |
| `question_text` | String | Y |  | 직전에 AI가 했던 질문 내용 |
| `answer_text` | String | Y |  | 사용자가 답변한 내용 (STT 변환 결과) |

**Request Example**

```json
{
  "user_id" : "user_2",
  "interview_id": "interview_20260106_abc123",
  "question": "Spring Boot를 사용한 프로젝트에서 어떤 문제를 겪었고 어떻게 해결했나요?",
  "answer_text": "성능 문제가 있었는데 Redis를 사용해서 해결했습니다."
}
```

**Response Example**

```json
{
  "message": "tail_question_success",
  "data": {
    "session_id" : interview_1,
    "action": false, // 꼬리질문 생성
    "audio_file" : "s3 음성 파일 주소"
    "next_question": "단순히 속도 향상 목적이라면 로컬 캐시(Local Cache)도 있었을 텐데, 굳이 Redis(Global Cache)를 선택하신 구체적인 이유가 있을까요?",
  }
}

{
  "message": "tail_question_finish",
  "data": {
    "interview_id" : interview_1,
    "action": true, // 피드백 생성중
    "audio_file" : "s3 음성 파일 주소"
    "next_question": "단순히 속도 향상 목적이라면 로컬 캐시(Local Cache)도 있었을 텐데, 굳이 Redis(Global Cache)를 선택하신 구체적인 이유가 있을까요?",
  }
}

```

Error Code

| HTTP Status | Error Code | Description | 상세 설명 |
| --- | --- | --- | --- |
| 400 | `ANSWER_TOO_SHORT` | 답변이 너무 짧음 | 답변이 최소 길이(예: 10자) 미만 |
| 400 | `ANSWER_TOO_LONG` | 답변이 너무 김 | 답변이 최대 길이(예: 5000자) 초과 |
| 404 | `CONVERSATION_HISTORY_NOT_FOUND` | 대화 이력 없음 | 해당 면접의 대화 히스토리를 찾을 수 없음 |
| 409 | `QUESTION_ANSWER_MISMATCH` | 질문-답변 불일치 | question_text가 직전에 생성된 질문과 일치하지 않음 |
| 409 | `CONVERSATION_STATE_ERROR` | 대화 상태 오류 | 대화 흐름 상태가 꼬리질문을 생성할 수 없는 상태 |
| 409 | `MAX_QUESTIONS_REACHED` | 최대 질문 수 도달 | 해당 면접에서 생성 가능한 최대 질문 수 초과 |
| 422 | `CONTEXT_INSUFFICIENT` | 맥락 정보 부족 | 꼬리질문 생성에 필요한 이전 대화 맥락 부족 |
| **429** | `RATE_LIMIT_EXCEEDED` | 요청 한도 초과 | 동일 사용자의 분당 요청 수 초과 (예: 10회/분) |
| 429 | `CONCURRENT_REQUEST_LIMIT` | 동시 요청 한도 초과 | 동일 면접 세션에서 동시 처리 중인 요청이 있음 |
| **500** | `INTERNAL_SERVER_ERROR` | 서버 내부 오류 | 예상치 못한 서버 오류 발생 |
| 500 | `LLM_SERVICE_ERROR` | LLM 서비스 오류 | GPT-4o 호출 중 오류 발생 |
| 500 | `RAG_SERVICE_ERROR` | RAG 검색 오류 | 포트폴리오 벡터 검색 실패 |
| 500 | `TTS_GENERATION_ERROR` | TTS 생성 실패 | 음성 파일 생성 중 오류 발생 |
| 500 | `LANGGRAPH_STATE_ERROR` | 대화 흐름 관리 오류 | LangGraph 상태 관리 중 오류 발생 |
| 500 | `REDIS_CONNECTION_ERROR` | Redis 연결 오류 | 세션 히스토리 저장/조회 실패 |
| **503** | `SERVICE_UNAVAILABLE` | 서비스 이용 불가 | 서비스 점검 또는 과부하 |
| 503 | `AI_SERVICE_TIMEOUT` | AI 서비스 타임아웃 | LLM 또는 TTS 서비스 응답 시간 초과 |
| 503 | `VECTOR_DB_UNAVAILABLE` | 벡터 DB 이용 불가 | vector DB 연결 실패 |

### 2.5. 피드백 생성 완료 (Callback) - v2

> AI 서버(Worker)에서 면접 세션(연습모드, 실전모드)에 대한 종합 피드백 생성이 완료되면, 백엔드 서버로 결과를 전송(Callback)합니다.
> 
- **URL:** `/v2/interview/feedback/generate`
- **Method:** `POST`
- **Type: Fast API → JAVA Spring**
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `user_id` | Long | Y | 사용자 ID (요청 원본 유지) |
| `problem_id` | Long | Y | 문제 ID (요청 원본 유지) |
| `metrics` | Array | Y | 정량 지표 리스트 |
| `metrics[].name` | String | Y | 지표 명 (예: "개념 정확도", "논리성") |
| `metrics[].score` | Integer | Y | 지표 점수 (0~100) |
| `bad_case_id` | Integer | N | Bad Case 번호 (정상일 경우 null 또는 0) |
| `feedback` | Object | Y | 텍스트 피드백 객체 |
| `feedback.strengths` | String | N | 잘한 점 (Bad Case일 경우 null) |
| `feedback.improvements` | String | Y | 개선해야 할 점 (Bad Case일 경우 null) |

**Request Example**

```json
{
  "user_id": 12345,
  "problem_id": 789,
  "is_generated": true,
  "metrics": [
    {
      "name": "정확도",
      "score": 85
    },
    {
      "name": "논리력",
      "score": 78
    },
    {
      "name": "구체성",
      "score": 70
    },
    {
      "name": "간결성",
      "score": 82
    }
    {
      "name": "전달력",
      "score": 82
    }
    
  ],
  "bad_case": 0,
  "feedback": {
    "strengths": "TCP와 UDP의 핵심 차이점인 연결 지향성과 신뢰성을 정확하게 설명하셨습니다. 3-way handshake를 언급하여 TCP의 연결 수립 과정에 대한 이해도가 높다는 것을 보여주셨고, 각 프로토콜의 사용 사례를 적절히 구분하여 설명하셨습니다.",
    "improvements": "TCP의 흐름제어와 혼잡제어 메커니즘에 대한 설명이 부족했습니다. 또한 UDP를 사용하는 구체적인 예시(DNS, 스트리밍 등)를 추가하면 더 좋았을 것입니다. 각 프로토콜의 헤더 구조나 오버헤드 차이에 대해서도 언급하면 답변의 깊이가 더해질 수 있습니다."
  }
```

**Response Example**

```json
{
  "status": "success",
  "message": "SAVE_FEEDBACK"
}

```

### 2.6. TTS (텍스트→음성파일) - V2

> AI 서버(Worker)에서 면접 세션(연습모드, 실전모드)에 대한 종합 피드백 생성이 완료되면, 백엔드 서버로 결과를 전송(Callback)합니다.
> 
- **URL:** `/v2/tts`
- **Method:** `POST`
- **Content-Type:** `multipart/form-data`

**Request Body**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `user_id` | Long | Y | 사용자 ID (요청 원본 유지) |
| `session_id` | Long | Y | 면접 세션 ID (요청 원본 유지) |
| `text` | String | Y | 음성으로 변환해야 할 텍스트 |

**Request Example**

```json
{
	"user_id" : "user_1",
	"session_id" : "session_1",
	"text" : "스레드와 프로세스의 차이는..."
}
```

**Response Example**

```json
{
	"message": "get_audio_file_success",
	"data": {
		"audio_file" : 
	}
}

```

### Status Codes

| Status Code | Error Message | 설명 | 발생 상황 |
| --- | --- | --- | --- |
| **422** | `TEXT_TOO_LONG` | 텍스트 길이 초과 | - 5,000자를 초과하는 텍스트 |
| **422** | `UNSUPPORTED_CHARACTERS` | 처리 불가능한 문자 포함 | - TTS가 지원하지 않는 특수문자/기호 포함 |
| **429** | `TOO_MANY_REQUESTS` | 요청 과다 | - 동일 사용자의 TTS 요청 과다 (1분당 10회 제한) |
| **500** | `TTS_PROCESSING_ERROR` | TTS 처리 중 오류 | - TTS 모델 처리 실패- 알 수 없는 서버 오류 |
| **502** | `TTS_SERVICE_ERROR` | TTS 서비스 연동 실패 | - 외부 TTS API 응답 없음- TTS 서비스 다운 |
| **503** | `SERVICE_UNAVAILABLE` | 서비스 일시 불가 | - TTS 서비스 점검 중- 큐 적체로 인한 일시적 처리 불가 |

## 3. API가 서비스 전체 구조에서 차지하는 역할과 연동 관계에 대한 설명

| **Name** | **Type** | **Required** | **Constraint** | **Description** |
| --- | --- | --- | --- | --- |
| **metrics** | Long | Y | - | 루브릭 평가 결과 및 평가 근거(comment) |
| **question_id** | Long | Y | - | 문제 ID (식별자) |
| **type** | string | N | type: `PRACTICE_INTERVIEW` | 인터뷰 타입 |
| **category** | String | Y | category: `OS` | 문제 카테고리 (예: CS, OS) |
| **question** | string | Y | - | 문제 질문 텍스트 |
| **answer_text** | string | Y | - | 사용자의 답변 텍스트 |
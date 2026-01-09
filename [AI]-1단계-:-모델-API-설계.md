# 모델 API 설계

## 1. API 엔드포인트 목록 및 기능 설명

| Method | Endpoint | Description |
| --- | --- | --- |
| **POST** | `/api/v1/stt` | 음성 파일을 텍스트로 변환 (STT) |
| POST | `/api/v1/interview/feedback/request` | AI 피드백 생성 요청 |
| **POST** | `/api/v2/portfolio/sync` | 사용자 포트폴리오 데이터를 AI 서버 동기화 (RAG DB) |
| **POST** | `/api/v2/interview/follow-up` | 사용자 답변을 분석하여 꼬리질문 생성 |
| **POST** | `/api/v2/interview/feedback/generate` | 피드백 생성 결과 전송 (Callback API) |

---

## 2. API 상세 명세

### 2.1. STT 변환

> 음성 파일을 업로드하여 텍스트로 변환
> 
- **URL:** `/api/v1/stt`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `audio_url` | string | Y | 변환할 음성파일 s3 주소 |
| `user_id` | string | Y | 사용자 ID |
| `session_id` | string | Y | 면접 세션 식별자 |

**Request Example**

```json
{
	"user_id" : "user_1"
	"session_id" : "session_1"
	"aduio_url" : "[<https://storage.example.com/generated/tts_12345.mp3>](<https://storage.example.com/generated/tts_12345.mp3>)"
}
```

**Response Example (200 OK)**

```json
{
  "status": "success",
  "data": {
    "text": "변환된 텍스트 내용입니다. 저희 프로젝트에서는...",
    "char_count": 1845
  }
}
```

### 2.2. 피드백 생성 요청 (Trigger)

> 백엔드 서버가 AI 서버에게 특정 면접 세션에 대한 피드백 생성을 요청합니다. AI서버 백그라운드에서 분석 작업을 시작합니다.
> 
- **URL:** `/api/v2/interview/feedback/request`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `user_id` | Long | Y | 사용자 ID (식별자) |
| `problem_id` | Long | Y | 문제 ID (식별자) |
| `category` | String | Y | 문제 카테고리 명 (예: "CS기초", "시스템디자인") |
| `question` | String | Y | 문제 질문 텍스트 |
| `answer` | String | Y | 사용자의 답변 텍스트 |

**Request Example**

```json
{
  "user_id": 12345,
  "problem_id": 789,
  "category": "CS기초",
  "question": "TCP와 UDP의 차이점에 대해 설명해주세요.",
  "answer": "TCP는 연결 지향적이고 신뢰성이 있습니다. UDP는 비연결형이고 빠르지만 신뢰성이 낮습니다. TCP는 3-way handshake를 사용하고, UDP는 그렇지 않습니다."
}
```

**Response Example**

```json
{
  "status": "success",
  "http_code": 202,
  "message": "ANALYZE_IN_PROGRESS."
}

```

### 2.3. 포트폴리오 동기화 (RAG DB Update)

> 사용자의 포트폴리오 데이터(3개의 프로젝트)를 AI 서버로 전송합니다. AI 서버는 이 데이터를 임베딩(Embedding)하여 벡터 DB(Vector DB)에 저장하고 유사 포토폴리오를 검사 시에 사용합니다
> 
- **URL:** `/api/v2/portfolio/sync`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `user_id` | Integer | Y | 사용자 고유 식별자 (Vector DB 네임스페이스 분리용) |
| `projects` | Array |  | 프로젝트 경험 목록 |
| `projects[].title` | String | Y | 프로젝트 명 |
| `projects[].tech_stack` | String | Y | 사용 기술 스택 목록 (예: ["Java", "Spring"]) |
| `projects[].description` | String | Y | 프로젝트 상세 설명 (AI 질문 생성의 핵심 소스) |
| `projects[].arch_image` | string | N | 프로젝트 시스템 아키텍처 이미지 |

**Request Example**

```json
	{
  "user_id": 12345,
  "projects": [
    {
      "title": "실시간 채팅 서비스",
      "tech_stack": ["Java", "Spring Boot", "WebSocket", "Redis", "MySQL"],
      "description": "WebSocket을 활용한 실시간 채팅 서비스입니다. Spring Boot로 백엔드를 구축했고, Redis를 이용해 채팅방 세션을 관리했습니다. 동시 접속자 1000명 이상을 처리할 수 있도록 최적화했으며, MySQL을 사용해 채팅 기록을 영구 저장했습니다. 메시지 전송 지연시간을 100ms 이하로 유지하는 것이 주요 과제였습니다."
			"arch_image" : "s3 img 주소"    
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
  "status": "success",
  "data": {
    "synced_at": "2025-01-06T15:30:00Z",
    "vector_count": 15,
    "message": "EMBEDDING_SUCCESS"
  }
}
```

### 2.4. 면접 꼬리질문 생성 (Follow-up Question) - v2

> 사용자의 직전 답변(`answer_text`)을 분석하고, 이전에 동기화된 포트폴리오(RAG)를 참조하여 심층 꼬리질문을 생성합니다. 답변이 충분치 않다면 재질문을, 충분하다면 다음 주제로 넘어가는 판단을 수행합니다.
> 
- **URL:** `/api/v2/interview/follow-up`
- **Method:** `POST`
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `user_id` | String | Y | 사용자 ID |
| `interview_id` | String | Y | 면접 세션 ID (대화 맥락 유지용) |
| `question_text` | String | Y | 직전에 AI가 했던 질문 내용 |
| `answer_text` | String | Y | 사용자가 답변한 내용 (STT 변환 결과) |

**Request Example**

```json
{
  "user_id" : "user_2",
  "interview_id": "interview_20260106_abc123",
  "question_text": "Spring Boot를 사용한 프로젝트에서 어떤 문제를 겪었고 어떻게 해결했나요?",
  "answer_text": "성능 문제가 있었는데 Redis를 사용해서 해결했습니다."
}
```

**Response Example**

```json
{
  "status": "success",
  "data": {
    "interview_id" : interview_1,
    "action": "N", // 피드백을 진행중인지 아닌지
    "audio_url" : "s3 음성 파일 주소"
    "next_question": "단순히 속도 향상 목적이라면 로컬 캐시(Local Cache)도 있었을 텐데, 굳이 Redis(Global Cache)를 선택하신 구체적인 이유가 있을까요?",
    "analysis": "Redis 사용 이유는 답변했으나, 다른 대안 기술과의 비교/선택 근거가 부족하여 추가 검증이 필요함."
  }
}

```

### 2.5. 피드백 생성 완료 (Callback) - v2

> AI 서버(Worker)에서 면접 세션(연습모드, 실전모드)에 대한 종합 피드백 생성이 완료되면, 백엔드 서버로 결과를 전송(Callback)합니다.
> 
- **URL:** `/api/v2/interview/feedback/generate`
- **Method:** `POST`
- **Type:** Server-to-Server (Internal API)
- **Content-Type:** `application/json`

**Request Body**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| user_id | Long | Y | 사용자 ID (요청 원본 유지) |
| problem_id | Long | Y | 문제 ID (요청 원본 유지) |
| metrics | Array | Y | 정량 지표 리스트 |
| metrics[].name | String | Y | 지표 명 (예: "개념 정확도", "논리성") |
| metrics[].score | Integer | Y | 지표 점수 (0~100) |
| bad_case_id | Integer | N | Bad Case 번호 (정상일 경우 null 또는 0) |
| feedback | Object | Y | 텍스트 피드백 객체 |
| feedback.strengths | String | N | 잘한 점 (Bad Case일 경우 null) |
| feedback.improvements | String | Y | 개선해야 할 점 (Bad Case일 경우 null) |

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
  "bad_case_id": 0,
  "feedback": {
    "strengths": "TCP와 UDP의 핵심 차이점인 연결 지향성과 신뢰성을 정확하게 설명하셨습니다. 3-way handshake를 언급하여 TCP의 연결 수립 과정에 대한 이해도가 높다는 것을 보여주셨고, 각 프로토콜의 사용 사례를 적절히 구분하여 설명하셨습니다.",
    "improvements": "TCP의 흐름제어와 혼잡제어 메커니즘에 대한 설명이 부족했습니다. 또한 UDP를 사용하는 구체적인 예시(DNS, 스트리밍 등)를 추가하면 더 좋았을 것입니다. 각 프로토콜의 헤더 구조나 오버헤드 차이에 대해서도 언급하면 답변의 깊이가 더해질 수 있습니다."
  }
  
  
  //BadCASE
  {
  "user_id": 12345,
  "problem_id": 790,
  "is_generated": true,
  "metrics": [
    {
      "name": "개념 정확도",
      "score": 25
    },
    {
      "name": "논리성",
      "score": 30
    },
    {
      "name": "깊이",
      "score": 15
    },
    {
      "name": "명확성",
      "score": 40
    }
  ],
  "bad_case_id": 1,
  "feedback": {
    "strengths": null,
    "improvements": "트랜잭션 격리 수준은 데이터베이스에서 중요한 개념입니다. Read Uncommitted, Read Committed, Repeatable Read, Serializable 네 가지 수준과 각각이 해결하는 문제(Dirty Read, Non-Repeatable Read, Phantom Read)를 학습해보세요."
  }
}
```

**Response Example**

```json
{
  "status": "success",
  "message": "SAVE_FEEDBACK"
}

```
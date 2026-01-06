1. API 엔드포인트 목록 및 기능 설명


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

**Response Example**

```json
{
  "status": "success",
  "data": {
    "text": "변환된 텍스트 내용입니다. 저희 프로젝트에서는...",
    "char_count": 1845,
    "duration_seconds": 45.2
  }
}
```



2. API 호출/응답 예시

2.1. POST /v1/stt
- 음성 파일을 텍스트로 변환

```json
{  "status": "success",  
   "data": {    "text": "변환된 텍스트 내용입니다. 저희 프로젝트에서는...",    "char_count": 1845,    "duration_seconds": 45.2  }
}
```

2.2 POST /v1/tts
- 텍스트를 음성 파일로 변환

2.3 POST /v1/portfolio/sync
- 사용자의 포트폴리오 데이터를 AI 서버에 동기화하여 RAG DB 업데이트

2.4 PUT/v1/portfolio/sync.. 고민쓰..

2.5 POST /v1/interview/follow-up
- 사용자의 답변을 분석하여 꼬리질문을 생성하거나 피드백 단계로 전환

2.6 POST /api/v1/interview/feedback/generate
- AI 서버가 피드백 생성 완료 후 BE에 결과를 전송하는 Callback API




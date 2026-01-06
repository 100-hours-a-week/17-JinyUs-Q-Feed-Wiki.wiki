1. API 엔드포인트 목록 및 기능 설명



2. API 호출/응답 예시

2.1. POST /api/v1/stt
- Content-Type: multipart/form-data
- 음성 파일을 텍스트로 변환
- headers
`Content-Type: multipart/form-data`

Response
1) Success (200 OK)
`{`
  `"status": "success",`
  `"data": {`
    `"text": "변환된 텍스트 내용",`
    `"char_count": 1234,`
    `"duration_seconds": 45.2`
  `}`
`}`
2) 



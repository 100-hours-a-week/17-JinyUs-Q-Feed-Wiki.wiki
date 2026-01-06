<h1>모델 API 설계</h1>
<h2>1. API 엔드포인트 목록 및 기능 설명</h2>

Method | Endpoint | Description
-- | -- | --
POST | /v1/stt | 음성 파일을 텍스트로 변환 (STT)
POST | /v1/interview/feedback/request | AI 피드백 생성 요청
POST | /v2/portfolio/sync | 사용자 포트폴리오 데이터를 AI 서버 동기화 (RAG DB)
POST | /v2/interview/follow-up | 사용자 답변을 분석하여 꼬리질문 생성
POST | /v2/interview/feedback/generate | 피드백 생성 결과 전송 (Callback API)


<p><strong>Request Example</strong></p>
<pre><code class="language-json">{
  &quot;user_id&quot;: 12345,
  &quot;problem_id&quot;: 789,
  &quot;is_generated&quot;: true,
  &quot;metrics&quot;: [
    {
      &quot;name&quot;: &quot;정확도&quot;,
      &quot;score&quot;: 85
    },
    {
      &quot;name&quot;: &quot;논리력&quot;,
      &quot;score&quot;: 78
    },
    {
      &quot;name&quot;: &quot;구체성&quot;,
      &quot;score&quot;: 70
    },
    {
      &quot;name&quot;: &quot;간결성&quot;,
      &quot;score&quot;: 82
    }
    {
      &quot;name&quot;: &quot;전달력&quot;,
      &quot;score&quot;: 82
    }
    
  ],
  &quot;bad_case_id&quot;: 0,
  &quot;feedback&quot;: {
    &quot;strengths&quot;: &quot;TCP와 UDP의 핵심 차이점인 연결 지향성과 신뢰성을 정확하게 설명하셨습니다. 3-way handshake를 언급하여 TCP의 연결 수립 과정에 대한 이해도가 높다는 것을 보여주셨고, 각 프로토콜의 사용 사례를 적절히 구분하여 설명하셨습니다.&quot;,
    &quot;improvements&quot;: &quot;TCP의 흐름제어와 혼잡제어 메커니즘에 대한 설명이 부족했습니다. 또한 UDP를 사용하는 구체적인 예시(DNS, 스트리밍 등)를 추가하면 더 좋았을 것입니다. 각 프로토콜의 헤더 구조나 오버헤드 차이에 대해서도 언급하면 답변의 깊이가 더해질 수 있습니다.&quot;
  }
  
  
  //BadCASE
  {
  &quot;user_id&quot;: 12345,
  &quot;problem_id&quot;: 790,
  &quot;is_generated&quot;: true,
  &quot;metrics&quot;: [
    {
      &quot;name&quot;: &quot;개념 정확도&quot;,
      &quot;score&quot;: 25
    },
    {
      &quot;name&quot;: &quot;논리성&quot;,
      &quot;score&quot;: 30
    },
    {
      &quot;name&quot;: &quot;깊이&quot;,
      &quot;score&quot;: 15
    },
    {
      &quot;name&quot;: &quot;명확성&quot;,
      &quot;score&quot;: 40
    }
  ],
  &quot;bad_case_id&quot;: 1,
  &quot;feedback&quot;: {
    &quot;strengths&quot;: null,
    &quot;improvements&quot;: &quot;트랜잭션 격리 수준은 데이터베이스에서 중요한 개념입니다. Read Uncommitted, Read Committed, Repeatable Read, Serializable 네 가지 수준과 각각이 해결하는 문제(Dirty Read, Non-Repeatable Read, Phantom Read)를 학습해보세요.&quot;
  }
}
</code></pre>
<p><strong>Response Example</strong></p>
<pre><code class="language-json">{
  &quot;status&quot;: &quot;success&quot;,
  &quot;message&quot;: &quot;SAVE_FEEDBACK&quot;
}

</code></pre>
<!-- notionvc: f9e288e6-acbc-4ec8-a6ab-ffcc710ab7bd --><h1>모델 API 설계</h1>
<h2>1. API 엔드포인트 목록 및 기능 설명</h2>

Method | Endpoint | Description
-- | -- | --
POST | /v1/stt | 음성 파일을 텍스트로 변환 (STT)
POST | /v1/interview/feedback/request | AI 피드백 생성 요청
POST | /v2/portfolio/sync | 사용자 포트폴리오 데이터를 AI 서버 동기화 (RAG DB)
POST | /v2/interview/follow-up | 사용자 답변을 분석하여 꼬리질문 생성
POST | /v2/interview/feedback/generate | 피드백 생성 결과 전송 (Callback API)


<p><strong>Request Example</strong></p>
<pre><code class="language-json">{
  &quot;user_id&quot;: 12345,
  &quot;problem_id&quot;: 789,
  &quot;is_generated&quot;: true,
  &quot;metrics&quot;: [
    {
      &quot;name&quot;: &quot;정확도&quot;,
      &quot;score&quot;: 85
    },
    {
      &quot;name&quot;: &quot;논리력&quot;,
      &quot;score&quot;: 78
    },
    {
      &quot;name&quot;: &quot;구체성&quot;,
      &quot;score&quot;: 70
    },
    {
      &quot;name&quot;: &quot;간결성&quot;,
      &quot;score&quot;: 82
    }
    {
      &quot;name&quot;: &quot;전달력&quot;,
      &quot;score&quot;: 82
    }
    
  ],
  &quot;bad_case_id&quot;: 0,
  &quot;feedback&quot;: {
    &quot;strengths&quot;: &quot;TCP와 UDP의 핵심 차이점인 연결 지향성과 신뢰성을 정확하게 설명하셨습니다. 3-way handshake를 언급하여 TCP의 연결 수립 과정에 대한 이해도가 높다는 것을 보여주셨고, 각 프로토콜의 사용 사례를 적절히 구분하여 설명하셨습니다.&quot;,
    &quot;improvements&quot;: &quot;TCP의 흐름제어와 혼잡제어 메커니즘에 대한 설명이 부족했습니다. 또한 UDP를 사용하는 구체적인 예시(DNS, 스트리밍 등)를 추가하면 더 좋았을 것입니다. 각 프로토콜의 헤더 구조나 오버헤드 차이에 대해서도 언급하면 답변의 깊이가 더해질 수 있습니다.&quot;
  }
  
  
  //BadCASE
  {
  &quot;user_id&quot;: 12345,
  &quot;problem_id&quot;: 790,
  &quot;is_generated&quot;: true,
  &quot;metrics&quot;: [
    {
      &quot;name&quot;: &quot;개념 정확도&quot;,
      &quot;score&quot;: 25
    },
    {
      &quot;name&quot;: &quot;논리성&quot;,
      &quot;score&quot;: 30
    },
    {
      &quot;name&quot;: &quot;깊이&quot;,
      &quot;score&quot;: 15
    },
    {
      &quot;name&quot;: &quot;명확성&quot;,
      &quot;score&quot;: 40
    }
  ],
  &quot;bad_case_id&quot;: 1,
  &quot;feedback&quot;: {
    &quot;strengths&quot;: null,
    &quot;improvements&quot;: &quot;트랜잭션 격리 수준은 데이터베이스에서 중요한 개념입니다. Read Uncommitted, Read Committed, Repeatable Read, Serializable 네 가지 수준과 각각이 해결하는 문제(Dirty Read, Non-Repeatable Read, Phantom Read)를 학습해보세요.&quot;
  }
}
</code></pre>
<p><strong>Response Example</strong></p>
<pre><code class="language-json">{
  &quot;status&quot;: &quot;success&quot;,
  &quot;message&quot;: &quot;SAVE_FEEDBACK&quot;
}

</code></pre>
<!-- notionvc: f9e288e6-acbc-4ec8-a6ab-ffcc710ab7bd -->
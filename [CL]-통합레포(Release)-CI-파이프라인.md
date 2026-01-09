<h1>통합 레포(Release) CI 파이프라인 상세</h1>
<h2>1. 개요</h2>
<h3>1.1 문서 목적</h3>
<p>FE/BE/AI 개별 CI에서 생성된 아티팩트를 통합하여 서비스 전체 연동성을 검증</p>
<p>개별 서비스 단위 테스트를 넘어 실제 배포 환경에서의 스모크 테스트와 최소 연동 검증을 수행하여 프로덕션 배포 가능성을 확인</p>
<h3>1.2 기술 스택 요약</h3>

항목 | 내용
-- | --
아티팩트 소스 | FE/BE/AI GitHub Artifacts
OS | ubuntu-latest


<h2>2. 파이프라인 구성</h2>
<h3>2.1 파이프라인 흐름도</h3>
<img width="359" height="763" alt="image" src="https://github.com/user-attachments/assets/ea0df0d8-ab0f-42dd-9154-7502ad228447" />
<h3>2.2 단계별 상세</h3>

단계 | 작업 | 입력 | 출력 | 성공조건 | 예상시간
-- | -- | -- | -- | -- | --
1 | 저장소 체크아웃 | Cloud 레포 | 소스코드 + release.yaml | 클론 완료 | 30초
2 | MySQL 서비스 시작 | mysql:8 이미지 | MySQL 컨테이너 | 헬스체크 통과 | 1분
3 | release.yaml 파싱 | release.yaml | 서비스 버전 참조 | 버전 정보 획득 | 10초
4 | 아티팩트 다운로드 | FE/BE/AI refs | 빌드 아티팩트 | 모든 아티팩트 확보 | 1분
5 | 스모크 테스트 | 아티팩트 + MySQL | 테스트 보고서 | 모든 연동 성공 | 2분


<h2>4. 품질 기준</h2>
<h3>4.1 테스트 기준</h3>
<ul>
<li>BE → MySQL 연결 성공</li>
<li>BE ↔ AI 컨트랙트 테스트 (최소 1회 요청/응답)</li>
<li>선택적: DB 마이그레이션 → BE 부팅 성공</li>
<li>모든 연동 테스트 100% 통과 필수</li>
</ul>
<h2>5. 워크플로우 파일 전문</h2>
<pre><code class="language-yaml">textname: Release Integration CI
on:
  pull_request:
    branches: [&quot;main&quot;]
  push:
    branches: [&quot;main&quot;]
  tags: [&quot;v*&quot;]
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: qfeed_test
        ports:
          - 3306:3306
        options: &gt;-
          --health-cmd=&quot;mysqladmin ping -h 127.0.0.1 -uroot -proot&quot;
          --health-interval=10s
          --health-timeout=5s
          --health-retries=10
    steps:
      - uses: actions/checkout@v4
      
      - name: Read release.yaml
        run: |
          echo &quot;Parse release.yaml and fetch refs from FE/BE/AI/DB repos&quot;
          echo &quot;Option A: checkout by refs&quot;
          echo &quot;Option B: download artifacts uploaded by each repo CI&quot;
      
      - name: Run integration tests
        run: |
          echo &quot;Minimal checks:&quot;
          echo &quot;1) BE connects to MySQL&quot;
          echo &quot;2) BE &lt;-&gt; AI contract smoke (one request/response)&quot;
          echo &quot;3) optional: run migrations then boot BE&quot;
</code></pre>
<h3>주요 설정 설명</h3>
<ul>
<li><strong>MySQL 헬스체크</strong>: 테스트 안정성 확보 (10초마다 ping)</li>
<li><strong>release.yaml 파싱</strong>: FE/BE/AI 최신 커밋 해시 또는 아티팩트 참조 획득</li>
<li><strong>스모크 테스트</strong>: 최소 연동 검증 (BE-DB, BE-AI 컨트랙트)</li>
<li><strong>아티팩트 연동</strong>: 개별 CI에서 업로드된 빌드 결과 자동 수집</li>
</ul>
<h1>Backend CI 파이프라인 상세</h1>
<h2>1. 개요</h2>
<h3>1.1 문서 목적</h3>
<p>Spring Boot 기반 Backend CI 파이프라인을 정의하여 PR 품질 검증과 main 브랜치 배포 아티팩트 자동 생성을 지원</p>
<p>MySQL 통합 테스트와 JaCoCo 테스트 커버리지 80% 기준을 통해 코드 품질을 확보하고 배포 가능한 JAR 파일을 생성</p>
<h3>1.2 기술 스택 요약</h3>

항목 | 내용
-- | --
런타임 | Java 17 (Temurin)
빌드 도구 | Gradle
OS | ubuntu-latest


<h2>2. 파이프라인 구성</h2>
<h3>2.1 파이프라인 흐름도</h3>
<img width="408" height="1102" alt="image" src="https://github.com/user-attachments/assets/c67f0543-fe3e-4ed3-992e-635f4974b2ce" />
<h2>2.2 단계별 상세</h2>

단계 | 작업 | 입력 | 출력 | 성공조건 | 예상시간
-- | -- | -- | -- | -- | --
1 | 저장소 체크아웃 | GitHub repo | 소스코드 전체 | 클론 완료 | 30초
2 | Java 환경 설정 | Java 17 | JDK + Gradle 캐시 | 버전 확인 | 1분
3 | Checkstyle 분석 | 소스코드 | build/reports/checkstyle/ | 위반 0개 | 40초
4 | 테스트 + 커버리지 | 소스코드 + MySQL | 테스트 보고서build/reports/jacoco/ | 커버리지 80% 이상 | 3분
5 | 실행 JAR 빌드 | 소스코드 | build/libs/*.jar | JAR 생성 | 2분
6 | JAR 수집 | 빌드 결과 | backend_sha.jar | 파일 복사 | 10초
7 | 아티팩트 업로드 | JAR + 보고서 | GitHub Artifacts | 업로드 완료 | 25초


<h2>4. 품질 기준</h2>
<h3>4.1 테스트 기준</h3>
<ul>
<li>모든 단위 테스트 100% 통과</li>
<li>테스트 커버리지 80% 이상
<ul>
<li>80% 미만 → <strong>파이프라인 자동 실패</strong> (PR 병합 차단)</li>
<li>기준 선정 근거
<ul>
<li>Atlassian, Microsoft 연구, Google 권장 커버리지 값 참고</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>4.2 정적 분석 기준</h3>
<p>Checkstyle로 메인 소스와 테스트 소스 모두 분석. 위반 사항 0개 필수. build/reports/checkstyle/main.html에서 상세 확인.</p>
<h2>5. 워크플로우 파일 전문</h2>
<pre><code class="language-yaml">name: BE CI

on:
  pull_request:
    branches: [&quot;main&quot;]    # PR 트리거
  push:
    branches: [&quot;main&quot;]    # 푸시 트리거
  tags: [&quot;v*&quot;]           # 태그 트리거

jobs:
  test-build:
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
          --health-cmd=&quot;mysqladmin ping -h127.0.0.1 -uroot -proot&quot;
          --health-interval=10s
          --health-timeout=5s
          --health-retries=10
    
    steps:
      # 코드 체크아웃
      - uses: actions/checkout@v4
      
      # Java 17 + Gradle 캐시 설정
      - uses: actions/setup-java@v4
        with:
          distribution: &quot;temurin&quot;
          java-version: &quot;17&quot;
          cache: &quot;gradle&quot;
      
      # Checkstyle 코드 스타일 검사
      - name: Checkstyle Code Style
        run: |
          ./gradlew checkstyleMain checkstyleTest
      
      # 테스트 + JaCoCo 커버리지
      - run: ./gradlew test jacocoTestReport
      
      # 실행 가능한 JAR 빌드
      - run: ./gradlew bootJar -x test
      
      # JAR 파일 수집 (PR 제외)
      - name: Collect jar
        if: github.event_name != 'pull_request'
        run: |
          mkdir -p dist
          cp build/libs/*.jar dist/backend_${{ github.sha }}.jar
      
      # 아티팩트 업로드 (PR 제외)
      - uses: actions/upload-artifact@v4
        if: github.event_name != 'pull_request'
        with:
          name: backend-${{ github.sha }}
          path: |
            backend/dist/backend_${{ github.sha }}.jar
            build/reports/jacoco/test/html/
            build/reports/checkstyle/

</code></pre>
<!-- notionvc: 519c9d0f-9ce0-4c56-b162-1e8ea8f85e82 -->
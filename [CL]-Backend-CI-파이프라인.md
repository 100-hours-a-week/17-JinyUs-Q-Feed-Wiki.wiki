# Backend CI 파이프라인 상세

## 1. 개요

### 1.1 문서 목적

Spring Boot 기반 Backend CI 파이프라인을 정의하여 PR 품질 검증과 main 브랜치 배포 아티팩트 자동 생성을 지원
MySQL 통합 테스트와 핵심 비즈니스 로직 테스트를 통해 코드 품질을 확보하고 배포 가능한 JAR 파일을 생성

---

### 1.2 기술 스택 요약

| **항목**  | **내용**          |
| --------- | ----------------- |
| 런타임    | Java 21 (Temurin) |
| 빌드 도구 | Gradle            |
| OS        | ubuntu-latest     |

## 2. 파이프라인 구성

### 2.1 파이프라인 흐름도

```mermaid
flowchart TD
    A[PR / push / tags 트리거] --> B[Checkout v4]
    B --> C[Gitleaks 스캔]
    C -->|실패| X
    C -->|성공| D[Setup Java 21 + Gradle cache]
    D --> E[Checkstyle 분석]
    E -->|실패| X
    E -->|성공| F[테스트]
    F -->|실패| X
    F -->|성공| G[bootJar 빌드]
    G -->|실패| X
    G -->|성공| H{트리거 타입}
    H -->|pull_request| I[품질 검증 완료]
    H -->|push / tags| J[JAR 수집]
    J --> K[Artifact 업로드]
    K --> L[배포 준비 완료]

    X[CI 실패] --> Y[Discord 알림]

    style I fill:#c8e6c9
    style L fill:#c8e6c9
    style X fill:#ffcdd2
    style Y fill:#ffcdd2

```

---

### 2.2 단계별 상세

| 단계 | 작업            | 입력             | 출력                      | 성공조건          | 예상시간 |
| ---- | --------------- | ---------------- | ------------------------- | ----------------- | -------- |
| 1    | 저장소 체크아웃 | GitHub repo      | 소스코드 전체             | 클론 완료         | 30초     |
| 2    | Gitleaks 스캔   | 소스코드         | 스캔 결과                 | credential 미탐지 | 20초     |
| 3    | Java 환경 설정  | Java 21          | JDK + Gradle 캐시         | 버전 확인         | 1분      |
| 4    | Checkstyle 분석 | 소스코드         | build/reports/checkstyle/ | 위반 0개          | 40초     |
| 5    | 테스트 실행     | 소스코드 + MySQL | 테스트 결과               | 모든 테스트 통과  | 3분      |
| 6    | 실행 JAR 빌드   | 소스코드         | build/libs/\*.jar         | JAR 생성          | 2분      |
| 7    | JAR 수집        | 빌드 결과        | backend_sha.jar           | 파일 복사         | 10초     |
| 8    | 아티팩트 업로드 | JAR              | GitHub Artifacts          | 업로드 완료       | 25초     |

## 3. 트리거 조건

> 트리거 정책은 [CI 설계 문서 8.2절 CI 트리거 정책](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84#82-ci-%ED%8A%B8%EB%A6%AC%EA%B1%B0-%EC%A0%95%EC%B1%85) 참조

## 4. 품질 기준

> 테스트 기준, Discord 알림은 [CI 설계 문서 8.4절 공통 품질 기준](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84#84-%EA%B3%B5%ED%86%B5-%ED%92%88%EC%A7%88-%EA%B8%B0%EC%A4%80) 참조

### 4.1 정적 분석 기준

Checkstyle로 메인 소스와 테스트 소스 모두 분석. 위반 사항 0개 필수. build/reports/checkstyle/main.html에서 상세 확인.

---

### 4.2 보안 분석 기준

| 도구     | 검사 대상              | 성공 조건 | 근거                                                        |
| -------- | ---------------------- | --------- | ----------------------------------------------------------- |
| Gitleaks | credential/secret 노출 | 탐지 0건  | credential 노출은 복구 불가능. 설정 비용 5분 대비 효과 높음 |

**V2 확장 예정:**

- OWASP Dependency-Check: Gradle 플러그인 + NVD 다운로드로 설정 비용 높아 MVP에서 제외. 나중에 추가해도 CI 단계 추가만으로 마이그레이션 비용 낮음

## 5. 워크플로우 파일 전문

```yaml
name: BE CI

on:
  pull_request:
    branches: ["main"] # PR 트리거
  push:
    branches: ["main"] # 푸시 트리거
    tags: ["v*"] # 태그 트리거

jobs:
  test-build:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8
        env:
          MYSQL_ROOT_PASSWORD: ${{ secrets.MYSQL_TEST_PASSWORD }}
          MYSQL_DATABASE: ${{ secrets.MYSQL_TEST_DATABASE }}
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h127.0.0.1 -uroot -p${{ secrets.MYSQL_TEST_PASSWORD }}"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=10

    steps:
      # 코드 체크아웃
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Gitleaks 전체 히스토리 스캔용

      # Gitleaks - credential/secret 노출 검사
      - name: Gitleaks
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      # Java 21 + Gradle 캐시 설정
      - uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: "21"
          cache: "gradle"

      # Checkstyle 코드 스타일 검사
      - name: Checkstyle Code Style
        run: |
          ./gradlew checkstyleMain checkstyleTest

      # 테스트 실행
      - run: ./gradlew test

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
            dist/backend_${{ github.sha }}.jar
            build/reports/checkstyle/

      # CI 실패 시 Discord 알림
      - name: Discord Notification
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          status: ${{ job.status }}
```

# Frontend CI 파이프라인 상세

## 1. 개요

### **1.1 문서 목적**

React 기반 Frontend CI 파이프라인을 정의하여 PR 품질 검증과 main 브랜치 배포 아티팩트 자동 생성을 지원

lint/test/build를 통한 코드 품질 확보와 재현 가능한 배포 산출물 제공이 핵심

---

### **1.2 기술 스택 요약**

| 항목      | 내용          |
| --------- | ------------- |
| 런타임    | Node.js 20.x  |
| 빌드 도구 | npm           |
| OS        | ubuntu-latest |

## 2. 파이프라인 구성

### **2.1 파이프라인 흐름도**

```mermaid
flowchart TD
    A[PR / push / tags 트리거] --> B[Checkout v4]
    B --> C[Gitleaks 스캔]
    C -->|실패| X
    C -->|성공| D[Setup Node 20 + npm cache]
    D --> E[npm ci]
    E --> F[npm audit]
    F -->|실패| X
    F -->|성공| G[npm run lint]
    G -->|실패| X
    G -->|성공| H[테스트 실행]
    H -->|실패| X
    H -->|성공| I[npm run build]
    I -->|실패| X
    I -->|성공| J{트리거 타입}
    J -->|pull_request| K[품질 검증 완료]
    J -->|push / tags| L[tar.gz 패키징]
    L --> M[Artifact 업로드]
    M --> N[배포 준비 완료]

    X[CI 실패] --> Y[Discord 알림]

    style K fill:#c8e6c9
    style N fill:#c8e6c9
    style X fill:#ffcdd2
    style Y fill:#ffcdd2

```

---

### **2.2 단계별 상세**

| 단계 | 작업             | 입력              | 출력                | 성공조건              | 예상시간 |
| ---- | ---------------- | ----------------- | ------------------- | --------------------- | -------- |
| 1    | 저장소 체크아웃  | GitHub repo       | 소스코드 전체       | 클론 완료             | 30초     |
| 2    | Gitleaks 스캔    | 소스코드          | 스캔 결과           | credential 미탐지     | 20초     |
| 3    | Node 환경 설정   | Node 20           | Node/npm + 캐시     | 버전 확인             | 1분      |
| 4    | 의존성 설치      | package-lock.json | node_modules/       | Lockfile 일치         | 1-2분    |
| 5    | 의존성 보안 검사 | package-lock.json | audit 결과          | high 이상 취약점 없음 | 10초     |
| 6    | 정적 분석        | 소스코드          | Lint 보고서         | 0 violations          | 30초     |
| 7    | 테스트 실행      | 소스코드          | 테스트 결과         | 모든 테스트 통과      | 1.5분    |
| 8    | 프로덕션 빌드    | 소스코드          | build/ 폴더         | 빌드 성공             | 2분      |
| 9    | 아티팩트 패키징  | 빌드 결과         | frontend_sha.tar.gz | tar.gz 생성           | 30초     |
| 10   | 아티팩트 업로드  | tar.gz            | GitHub Artifacts    | 업로드 완료           | 15초     |

## 3. 트리거 조건

> 트리거 정책은 [CI 설계 문서 8.2절 CI 트리거 정책](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84#82-ci-%ED%8A%B8%EB%A6%AC%EA%B1%B0-%EC%A0%95%EC%B1%85) 참조

## 4. 품질 기준

> 테스트 기준, Discord 알림은 [CI 설계 문서 8.4절 공통 품질 기준](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84#84-%EA%B3%B5%ED%86%B5-%ED%92%88%EC%A7%88-%EA%B8%B0%EC%A4%80) 참조

### 4.1 정적 분석 기준

- **`npm run lint`**: ESLint 등 모든 규칙 위반 **0개**
- **게이트 역할**: lint 실패 시 즉시 파이프라인 중단
- PR 병합 전 자동 코드 품질 강제

---

### 4.2 보안 분석 기준

| 도구      | 검사 대상              | 성공 조건     | 근거                                                        |
| --------- | ---------------------- | ------------- | ----------------------------------------------------------- |
| Gitleaks  | credential/secret 노출 | 탐지 0건      | credential 노출은 복구 불가능. 설정 비용 5분 대비 효과 높음 |
| npm audit | npm 의존성 CVE         | high 이상 0건 | npm 내장 기능으로 설정 비용 0                               |

## 5. 워크플로우 파일 전문

```yaml
name: FE CI

on:
  pull_request:
    branches: ["main"] # PR 트리거
  push:
    branches: ["main"] # 푸시 트리거
    tags: ["v*"] # 태그 트리거

jobs:
  build-test:
    runs-on: ubuntu-latest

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

      # Node.js 20 환경 설정 + npm 캐시
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      # 의존성 설치
      - run: npm ci

      # 의존성 보안 검사
      - name: npm audit
        run: npm audit --audit-level=high

      # 린트 검사
      - run: npm run lint

      # 테스트 실행
      - name: Run Tests
        run: npm test

      # 프로덕션 빌드
      - run: npm run build

      # 배포 아티팩트 생성 (PR 제외)
      - name: Package artifact
        if: github.event_name != 'pull_request'
        run: |
          tar -czf frontend_${{ github.sha }}.tar.gz \
            build public package.json

      # 아티팩트 업로드 (PR 제외)
      - uses: actions/upload-artifact@v4
        if: github.event_name != 'pull_request'
        with:
          name: frontend-${{ github.sha }}
          path: frontend_${{ github.sha }}.tar.gz

      # CI 실패 시 Discord 알림
      - name: Discord Notification
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          status: ${{ job.status }}
```

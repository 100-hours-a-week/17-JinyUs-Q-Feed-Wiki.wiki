# AI Server CI 파이프라인 상세

## 1. 개요

### 1.1 문서 목적

FastAPI 기반 AI 서비스 CI 파이프라인을 정의하여 PR 품질 검증과 main 브랜치 배포 아티팩트 자동 생성을 지원
Ruff 정적 분석과 핵심 로직 단위 테스트를 통해 코드 품질을 확보하고 배포 가능한 소스 패키지를 생성

---

### 1.2 기술 스택 요약

| **항목**    | **내용**      |
| ----------- | ------------- |
| 런타임      | Python 3.12   |
| 패키지 관리 | uv            |
| 린터        | Ruff          |
| OS          | ubuntu-latest |

## 2. 파이프라인 구성

### 2.1 파이프라인 흐름도

```mermaid
flowchart TD
    A[PR / push / tags 트리거] --> B[Checkout v4]
    B --> C[Gitleaks 스캔]
    C -->|실패| X
    C -->|성공| D[Setup Python 3.12 + uv]
    D --> E[uv pip install]
    E --> F["ruff check (S 룰셋 포함)"]
    F -->|실패| X
    F -->|성공| G[pytest 실행]
    G -->|실패| X
    G -->|성공| H{트리거 타입}
    H -->|pull_request| I[품질 검증 완료]
    H -->|push / tags| J[tar.gz 패키징]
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

| **단계** | **작업**         | **입력**         | **출력**         | **성공조건**          | **예상시간** |
| -------- | ---------------- | ---------------- | ---------------- | --------------------- | ------------ |
| 1        | 저장소 체크아웃  | GitHub repo      | 소스코드 전체    | 클론 완료             | 30초         |
| 2        | Gitleaks 스캔    | 소스코드         | 스캔 결과        | credential 미탐지     | 20초         |
| 3        | Python 환경 설정 | Python 3.12      | Python + uv 캐시 | 버전 확인             | 1분          |
| 4        | uv 설치          | -                | uv CLI           | 설치 완료             | 20초         |
| 5        | 의존성 설치      | requirements.txt | 시스템 환경      | 설치 완료             | 1분          |
| 6        | 정적+보안 분석   | 소스코드         | 린트 보고서      | 0 violations (S 포함) | 30초         |
| 7        | 테스트 실행      | 소스코드 + MySQL | 테스트 보고서    | 모든 테스트 통과      | 1분          |
| 8        | 아티팩트 패키징  | 소스코드         | ai_sha.tar.gz    | tar.gz 생성           | 20초         |
| 9        | 아티팩트 업로드  | tar.gz           | GitHub Artifacts | 업로드 완료           | 15초         |

## 3. 트리거 조건

> 트리거 정책은 [CI 설계 문서 8.2절 CI 트리거 정책](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84#82-ci-%ED%8A%B8%EB%A6%AC%EA%B1%B0-%EC%A0%95%EC%B1%85) 참조

## 4. 품질 기준

> 테스트 기준, Discord 알림은 [CI 설계 문서 8.4절 공통 품질 기준](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84#84-%EA%B3%B5%ED%86%B5-%ED%92%88%EC%A7%88-%EA%B8%B0%EC%A4%80) 참조

### 4.1 정적 분석 기준

Ruff check로 violations 0개. S 룰셋을 포함하여 보안 검사도 함께 수행.

---

### 4.2 보안 분석 기준

| 도구        | 검사 대상                | 성공 조건 | 근거                                                        |
| ----------- | ------------------------ | --------- | ----------------------------------------------------------- |
| Gitleaks    | credential/secret 노출   | 탐지 0건  | credential 노출은 복구 불가능. 설정 비용 5분 대비 효과 높음 |
| Ruff S 룰셋 | eval, hardcoded pw, SQLi | 탐지 0건  | 기존 Ruff에 "S" 추가만으로 활성화 (1분). Bandit 규칙 통합   |

**Ruff S 룰셋 설정:**

```toml
# pyproject.toml
[tool.ruff.lint]
select = ["E", "F", "S"]  # S = Security (Bandit 규칙)
```

**V2 확장 예정:**

- pip-audit: Python 의존성 CVE 검사. 나중에 추가해도 CI 단계 추가만으로 마이그레이션 비용 낮음

## 5. 워크플로우 파일 전문

```yaml
name: AI CI

on:
  pull_request:
    branches: ["main"] # PR 트리거
  push:
    branches: ["main"] # 푸시 트리거
    tags: ["v*"] # 태그 트리거

jobs:
  lint-test:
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

      # Python 3.12 설정
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      # uv 설치
      - uses: astral-sh/setup-uv@v4

      # 의존성 설치
      - run: uv pip install -r requirements.txt --system

      # Ruff 린트 검사
      - run: ruff check .

      # 테스트 실행
      - run: pytest

      # 배포 아티팩트 생성 (PR 제외)
      - name: Package artifact
        if: github.event_name != 'pull_request'
        run: |
          tar -czf ai_${{ github.sha }}.tar.gz \
            . requirements.txt

      # 아티팩트 업로드 (PR 제외)
      - uses: actions/upload-artifact@v4
        if: github.event_name != 'pull_request'
        with:
          name: ai-${{ github.sha }}
          path: ai_${{ github.sha }}.tar.gz

      # CI 실패 시 Discord 알림
      - name: Discord Notification
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          status: ${{ job.status }}
```

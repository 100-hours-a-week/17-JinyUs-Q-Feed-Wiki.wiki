# 통합 CI 파이프라인 상세

## 1. 개요

### 1.1 문서 목적

FE/BE/AI 개별 CI에서 생성된 아티팩트를 통합하여 서비스 전체 연동성을 검증
개별 서비스 단위 테스트를 넘어 실제 배포 환경에서의 스모크 테스트와 최소 연동 검증을 수행하여 프로덕션 배포 가능성을 확인

---

### 1.2 기술 스택 요약

| **항목**      | **내용**                  |
| ------------- | ------------------------- |
| 아티팩트 소스 | FE/BE/AI GitHub Artifacts |
| OS            | ubuntu-latest             |

## 2. 파이프라인 구성

### 2.1 파이프라인 흐름도

```mermaid
flowchart TD
    A[수동 실행 workflow_dispatch] --> B[Checkout + MySQL 시작]
    B --> B2[Gitleaks 스캔]
    B2 -->|실패| X
    B2 -->|성공| C[release.yaml 파싱]
    C --> D[FE/BE/AI 아티팩트 수집]
    D --> E[스모크 테스트]
    E --> F{성공?}
    F -->|yes| G[연동 검증 완료]
    F -->|no| X

    X[CI 실패] --> Y[Discord 알림]

    style G fill:#c8e6c9
    style X fill:#ffcdd2
    style Y fill:#ffcdd2

```

---

### 2.2 단계별 상세

| **단계** | **작업**          | **입력**         | **출력**                | **성공조건**       | **예상시간** |
| -------- | ----------------- | ---------------- | ----------------------- | ------------------ | ------------ |
| 1        | 저장소 체크아웃   | Cloud 레포       | 소스코드 + release.yaml | 클론 완료          | 30초         |
| 2        | Gitleaks 스캔     | 소스코드         | 스캔 결과               | credential 미탐지  | 20초         |
| 3        | MySQL 서비스 시작 | mysql:8 이미지   | MySQL 컨테이너          | 헬스체크 통과      | 1분          |
| 4        | release.yaml 파싱 | release.yaml     | 서비스 버전 참조        | 버전 정보 획득     | 10초         |
| 5        | 아티팩트 다운로드 | FE/BE/AI refs    | 빌드 아티팩트           | 모든 아티팩트 확보 | 1분          |
| 6        | 스모크 테스트     | 아티팩트 + MySQL | 테스트 보고서           | 모든 연동 성공     | 2분          |

## 3. 트리거 조건

### 3.1 트리거 정책

| **이벤트**        | **대상**  | **실행 내용**    | **용도**                               |
| ----------------- | --------- | ---------------- | -------------------------------------- |
| workflow_dispatch | 수동 버튼 | 전체 통합 테스트 | 배포 전 연동 검증 (팀원이 필요시 실행) |

**트리거 방식 선정 근거:**

- MVP 단계에서 6명이 소통하며 개발 → 배포 전 수동 1회 실행으로 충분
- 불필요한 CI 실행 최소화
- 개별 CI (FE/BE/AI)에서 이미 품질 검증 완료 → 통합 CI는 최종 연동 확인 목적

**실행 방법:** GitHub Actions 탭 → "Run workflow" 버튼 클릭

> 배포(CD) 관련 트리거는 CD 파이프라인 문서 참조

## 4. 품질 기준

### 4.1 테스트 기준

- BE → MySQL 연결 성공
- BE ↔ AI 컨트랙트 테스트 (최소 1회 요청/응답)
- 선택적: DB 마이그레이션 → BE 부팅 성공
- 모든 연동 테스트 100% 통과 필수

---

### 4.2 보안 분석 기준

| 도구     | 검사 대상              | 성공 조건 | 근거                                                                                 |
| -------- | ---------------------- | --------- | ------------------------------------------------------------------------------------ |
| Gitleaks | credential/secret 노출 | 탐지 0건  | Cloud 레포도 설정 파일/스크립트에 credential 노출 가능. 설정 비용 5분 대비 효과 높음 |

## 5. 워크플로우 파일 전문

```yaml
name: Release Integration CI
on:
  workflow_dispatch: # 수동 실행 (GitHub Actions 탭에서 "Run workflow" 버튼)

jobs:
  integration:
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
          --health-cmd="mysqladmin ping -h 127.0.0.1 -uroot -p${{ secrets.MYSQL_TEST_PASSWORD }}"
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

      # ⚠️ 아래 스텝들은 구현 예정 (현재 샘플 코드)
      # 실제 구현 시: release.yaml 파싱 → 아티팩트 다운로드 → 스모크 테스트
      - name: Read release.yaml
        run: |
          echo "TODO: Parse release.yaml and fetch refs from FE/BE/AI/DB repos"
          echo "Option A: checkout by refs"
          echo "Option B: download artifacts uploaded by each repo CI"

      - name: Run integration tests
        run: |
          echo "TODO: Minimal checks:"
          echo "1) BE connects to MySQL"
          echo "2) BE <-> AI contract smoke (one request/response)"
          echo "3) optional: run migrations then boot BE"

      # CI 실패 시 Discord 알림
      - name: Discord Notification
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK_URL }}
          status: ${{ job.status }}
```

### 주요 설정 설명

- **MySQL 헬스체크**: 테스트 안정성 확보 (10초마다 ping)
- **release.yaml 파싱**: FE/BE/AI 최신 커밋 해시 또는 아티팩트 참조 획득
- **스모크 테스트**: 최소 연동 검증 (BE-DB, BE-AI 컨트랙트)
- **아티팩트 연동**: 개별 CI에서 업로드된 빌드 결과 자동 수집

<h1>Frontend CI 파이프라인 상세</h1>
<h2>1. 개요</h2>
<h3><strong>1.1 문서 목적</strong></h3>
<p>Next.js 기반 Frontend CI 파이프라인을 정의하여 PR 품질 검증과 main 브랜치 배포 아티팩트 자동 생성을 지원</p>
<p>lint/test/build를 통한 코드 품질 확보와 재현 가능한 배포 산출물 제공이 핵심</p>
<h3><strong>1.2 기술 스택 요약</strong></h3>

항목 | 내용
-- | --
런타임 | Node.js 20.x
빌드 도구 | npm / Next.js
OS | ubuntu-latest


<h2>2. 파이프라인 구성</h2>
<h3><strong>2.1 파이프라인 흐름도</strong></h3>
<img width="444" height="1441" alt="image" src="https://github.com/user-attachments/assets/39827369-ca57-449b-8e48-111349c9053c" />

<h3><strong>2.2 단계별 상세</strong></h3>

단계 | 작업 | 입력 | 출력 | 성공조건 | 예상시간
-- | -- | -- | -- | -- | --
1 | 저장소 체크아웃 | GitHub repo | 소스코드 전체 | 클론 완료 | 30초
2 | Node 환경 설정 | Node 20 | Node/npm + 캐시 | 버전 확인 | 1분
3 | 의존성 설치 | package-lock.json | node_modules/ | Lockfile 일치 | 1-2분
4 | 정적 분석 | 소스코드 | Lint 보고서 | 0 violations | 30초
5 | 테스트 + 커버리지 | 소스코드 | 테스트 보고서coverage/ | 커버리지 80% 이상 | 1.5분
6 | 프로덕션 빌드 | 소스코드 | .next/ 폴더 | 빌드 성공 | 2분
7 | 아티팩트 패키징 | 빌드 결과 | frontend_sha.tar.gz | tar.gz 생성 | 30초
8 | 아티팩트 업로드 | tar.gz + coverage/ | GitHub Artifacts | 업로드 완료 | 15초


<h2>3. 트리거 조건</h2>
<h3><strong>3.1 트리거 정책</strong></h3>

이벤트 | 대상 | 실행 내용 | 용도
-- | -- | -- | --
pull_request | main 브랜치 | lint → test(80%) → build | 코드 리뷰 품질 검증
push | main 브랜치 | 전체 (아티팩트 포함) | 개발 배포 준비
tags | v* (v1.0.0 등) | 전체 (아티팩트 포함) | 프로덕션 릴리스


<h2>4. 품질 기준</h2>
<h3><strong>4.1 테스트 기준</strong></h3>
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
<h3><strong>4.2 정적 분석 기준</strong></h3>
<ul>
<li><strong><code>npm run lint</code></strong>: ESLint 등 모든 규칙 위반 <strong>0개</strong></li>
<li><strong>게이트 역할</strong>: lint 실패 시 즉시 파이프라인 중단</li>
<li>PR 병합 전 자동 코드 품질 강제</li>
</ul>
<h2>5. 워크플로우 파일 전문</h2>

```yaml
name: FE CI

on:
  pull_request:
    branches: ["main"]    # PR 트리거
  push:
    branches: ["main"]    # 푸시 트리거
    tags: ["v*"]          # 태그 트리거

jobs:
  build-test:
    runs-on: ubuntu-latest
    
    steps:
      # 코드 체크아웃
      - uses: actions/checkout@v4
      
      # Node.js 20 환경 설정 + npm 캐시
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      
      # 의존성 설치
      - run: npm ci
      
      # 린트 검사
      - run: npm run lint
      
      # 테스트 + 커버리지 검사
      - name: Test with Coverage
        run: npm test --coverage
  
      # 프로덕션 빌드
      - run: npm run build
      
      # 배포 아티팩트 생성 (PR 제외)
      - name: Package artifact
        if: github.event_name != 'pull_request'
        run: |
          tar -czf frontend_${{ github.sha }}.tar.gz \
            .next public package.json next.config.* \
            coverage/ || true
      
      # 아티팩트 업로드 (PR 제외)
      - uses: actions/upload-artifact@v4
        if: github.event_name != 'pull_request'
        with:
          name: frontend-${{ github.sha }}
          path: |
            frontend_${{ github.sha }}.tar.gz
            coverage/

```
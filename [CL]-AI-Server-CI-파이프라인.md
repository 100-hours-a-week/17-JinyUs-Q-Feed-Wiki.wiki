<h1>AI Server CI 파이프라인 상세</h1>
<h2>1. 개요</h2>
<h3>1.1 문서 목적</h3>
<p>FastAPI 기반 AI 서비스 CI 파이프라인을 정의하여 PR 품질 검증과 main 브랜치 배포 아티팩트 자동 생성을 지원</p>
<p>Ruff 정적 분석과 pytest 테스트 커버리지 80% 기준을 통해 코드 품질을 확보하고 배포 가능한 소스 패키지를 생성</p>
<h3>1.2 기술 스택 요약</h3>

항목 | 내용
-- | --
런타임 | Python 3.11
린터 | Ruff
OS | ubuntu-latest


<h2>2. 파이프라인 구성</h2>
<h3>2.1 파이프라인 흐름도</h3>
<img width="360" height="1280" alt="image" src="https://github.com/user-attachments/assets/66248eda-07ff-4bf1-b6a7-bb39de1948ea" />
<h3>2.2 단계별 상세</h3>

단계 | 작업 | 입력 | 출력 | 성공조건 | 예상시간
-- | -- | -- | -- | -- | --
1 | 저장소 체크아웃 | GitHub repo | 소스코드 전체 | 클론 완료 | 30초
2 | Python 환경 설정 | Python 3.11 | Python + pip 캐시 | 버전 확인 | 1분
3 | pip 업그레이드 | pip | 최신 pip | 업그레이드 완료 | 20초
4 | 의존성 설치 | requirements.txt | 가상환경 | 설치 완료 | 1분
5 | 정적 분석 | 소스코드 | 린트 보고서 | 0 critical violations | 30초
6 | 테스트 + 커버리지 | 소스코드 + MySQL | 테스트 보고서htmlcov/ | 커버리지 80% 이상 | 1분
7 | 아티팩트 패키징 | 소스코드 | ai_sha.tar.gz | tar.gz 생성 | 20초
8 | 아티팩트 업로드 | tar.gz + htmlcov/ | GitHub Artifacts | 업로드 완료 | 15초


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
<p>Ruff check로 critical violations 0개. 경고는 허용되나 PR 리뷰에서 수정 권장.</p>
<h2>5. 워크플로우 파일 전문</h2>
```yaml
name: AI CI

on:
  pull_request:
    branches: ["main"]    # PR 트리거
  push:
    branches: ["main"]    # 푸시 트리거
  tags: ["v*"]           # 태그 트리거

jobs:
  lint-test:
    runs-on: ubuntu-latest
    
    services:
      mysql:
        image: mysql:8
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: qfeed_test
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h127.0.0.1 -uroot -proot"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=10
    
    steps:
      # 코드 체크아웃
      - uses: actions/checkout@v4
      
      # Python 3.11 + pip 캐시 설정
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"
      
      # pip 업그레이드
      - run: python -m pip install --upgrade pip
      
      # 의존성 설치
      - run: pip install -r requirements.txt
      
      # Ruff 린트 검사
      - run: ruff check .
      
      # 테스트 + 커버리지 검사
      - run: pytest
      
      # 배포 아티팩트 생성 (PR 제외)
      - name: Package artifact
        if: github.event_name != 'pull_request'
        run: |
          tar -czf ai_${{ github.sha }}.tar.gz \
            . requirements.txt htmlcov/ || true
      
      # 아티팩트 업로드 (PR 제외)
      - uses: actions/upload-artifact@v4
        if: github.event_name != 'pull_request'
        with:
          name: ai-${{ github.sha }}
          path: |
            ai_${{ github.sha }}.tar.gz
            htmlcov/

```
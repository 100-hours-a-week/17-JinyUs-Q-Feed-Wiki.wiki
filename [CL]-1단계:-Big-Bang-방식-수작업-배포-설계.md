## 목차
- [1. 서비스 개요](#1-서비스-개요)
  - [1.1 서비스 소개](#11-서비스-소개)
  - [1.2 서비스 목적](#12-서비스-목적)

- [2. 시스템 구성 명세](#2-시스템-구성-명세)
  - [2.1 전체 서비스 서버 구성도](#21-전체-서비스-서버-구성도)
  - [2.2 설계 이유](#22-설계-이유)

- [3. 도입 배경 및 한계 분석](#3-도입-배경-및-한계-분석)
  - [3.1 목표 MAU / DAU](#31-목표-mau--dau)
  - [3.2 산정 근거](#32-산정-근거)
    - [3.2.1 시장 규모 추정](#321-시장-규모-추정)
    - [3.2.2 SOM (획득 목표)](#322-som-획득-목표)
    - [3.2.3 인프라 비용 산정 (MVP 기준, 월 단위)](#323-인프라-비용-산정-mvp-기준-월-단위)
    - [3.2.4 손익분기점 (BEP) 역산](#324-손익분기점-bep-역산)
  - [3.3 Big Bang 수작업 배포 선택 이유](#33-big-bang-수작업-배포-선택-이유)
  - [3.4 Big Bang 수작업 배포의 한계 및 리스크](#34-big-bang-수작업-배포의-한계-및-리스크)

- [4. 배포 프로세스 설계](#4-배포-프로세스-설계)
  - [4.1 타겟 유저 트래픽 분석](#41-타겟-유저-트래픽-분석)
  - [4.2 배포 일정](#42-배포-일정)
    - [4.2.1 배포 요일 선정](#421-배포-요일-선정)
    - [4.2.2 배포 시간대 선정](#422-배포-시간대-선정)
  - [4.3 다운타임 정책](#43-다운타임-정책)
  - [4.4 배포 담당 및 역할 분담](#44-배포-담당-및-역할-분담)
  - [4.5 배포 절차](#45-배포-절차)
    - [4.5.1 사용 도구](#451-사용-도구)
    - [4.5.2 배포 전 준비 단계](#452-배포-전-준비-단계)
    - [4.5.3 배포 수행 단계 (다운타임 구간)](#453-배포-수행-단계-다운타임-구간)
    - [4.5.4 배포 후 확인 단계](#454-배포-후-확인-단계)
    - [4.5.5 배포 자동화 스크립트](#455-배포-자동화-스크립트)
    - [4.5.7 배포 체크리스트](#457-배포-체크리스트)

- [5. 롤백 전략](#5-롤백-전략)
  - [5.1 롤백 목적](#51-롤백-목적)
  - [5.2 롤백 전제 (구조)](#52-롤백-전제-구조)
  - [5.3 롤백 트리거](#53-롤백-트리거)
    - [A. 기술적 트리거(즉시)](#a-기술적-트리거즉시)
    - [B. 기능 트리거(즉시)](#b-기능-트리거즉시)
    - [C. 서비스 품질 트리거(상황 판단)](#c-서비스-품질-트리거상황-판단)
  - [5.4 롤백 원칙](#54-롤백-원칙)
  - [5.5 롤백 절차](#55-롤백-절차)

- [6. 수작업 배포 아키텍처 다이어그램](#6-수작업-배포-아키텍처-다이어그램)
  - [6.1 전체 시스템 구성도](#61-전체-시스템-구성도)
  - [6.2 배포 프로세스 다이어그램](#62-배포-프로세스-다이어그램)
    - [6.2.1 3단계 배포 단계별 작업](#621-3단계-배포-단계별-작업)
    - [6.2.2 컴포넌트 상태 다이어그램](#622-컴포넌트-상태-다이어그램)


# 1. 서비스 개요

## 1.1 서비스 소개

항목 | 내용
-- | --
서비스명 | 큐피드 (Q-Feed: Question & Feedback)
플랫폼 | 모바일 웹앱 (PWA)
타겟 유저 | 개발 직군 면접 준비생
핵심 기능 | 음성 답변 → AI 피드백
기술 스택(V1 기준) | React, Spring Boot, FastAPI, LLM API

## 1.2 서비스 목적

개발 직군 면접 준비생이 **혼자서도 객관적인 피드백**을 받을 수 있는 환경을 제공한다.

- **실전 경험 부족** → 음성으로 답변하는 모의 면접 환경 제공
- **객관적 피드백 부재** → AI가 논리 구조, 키워드, 전달력 평가
- **지속성 부족** → 매일 새로운 질문 + 다른 사람 답변 비교로 동기 부여

# 2. 시스템 구성 명세

## 2.1 전체 서비스 서버 구성도
<img width="600" alt="image" src="https://github.com/user-attachments/assets/205efe69-e6ee-4b20-8003-1d56d37b9331" />

## 2.2 설계 이유
👉 [클라우드 인프라 설계 근거](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%A4%EA%B3%84-%EA%B7%BC%EA%B1%B0)

# 3. 도입 배경 및 한계 분석

<h2>3.1 목표 MAU / DAU</h2>

버전 | SAM 점유율 | MAU | DAU
-- | -- | -- | --
V1 (MVP) | 1% | 380명 | 60~90명
V2 | 5% | 1,900명 | 280~480명
V3 | 15% | 5,700명 | 860~1,400명

<blockquote>
<p>환율 1,444원 기준</p>
</blockquote>
<h3>3.2.4 손익분기점 (BEP) 역산</h3>
<ul>
<li>BEP = 월 인프라 비용 ÷ 월 구독료 (인프라 비용만 기준)
<ul>
<li>최소 인프라: 약 27,000원/월</li>
<li>구독료: 9,900원/월</li>
</ul>
</li>
<li>BEP = 27,000 ÷ 9,900 ≈ 3명 (유료 결제 기준)</li>
</ul>
<blockquote>
<p>V1 목표 MAU 380명 대비 BEP 3명은 충분히 달성 가능함.</p>
</blockquote>

<h2>3.2 산정 근거</h2>
<h3>3.2.1 시장 규모 추정</h3>

구분 | 필터 | 비율 | 인원
-- | -- | -- | --
TAM | 국내 연간 개발 직군 취준생 | 100% | 30만명
↓ | 온라인 학습 선호 | 70% | 21만명
↓ | 기술 면접 준비 관심 | 60% | 12.6만명
SAM | 유료 결제 의향 | 30% | 3.8만명


<p><strong>구독료 책정 결과:</strong></p>
<ul>
<li>경쟁 서비스 대비 진입장벽 낮게 설정</li>
<li>AI 피드백 특화 서비스로 차별화</li>
<li><strong>월 9,900원</strong> (심리적 가격 저항선 1만원 이하)</li>
</ul>

<h3><strong>시장 규모 산정</strong></h3>
<pre><code>TAM: 30만명 x 9,900 = 약 **30억원규모 시장**
 └─▶ 온라인 학습 선호 70%: 21만명
      └─▶ 기술 면접 준비 관심 60%: 12.6만명
           └─▶ 유료 결제 의향 30%: 3.8만명
                = SAM: 3.8만명 x 9,900 =3.8억원
</code></pre>
<blockquote>
<p>금액 = 인원 × 월 구독료 9,900원 × 12개월</p>
</blockquote>

<h3>3.2.2 SOM (획득 목표)</h3>

버전 | SAM 점유율 | MAU | 연 매출
-- | -- | -- | --
V1 (MVP) | 1% | 380명 | 약 4,500만원
V2 | 5% | 1,900명 | 약 2.3억원
V3 | 15% | 5,700명 | 약 6.8억원

<blockquote>
<p>연 매출 = MAU × 9,900원 × 12개월</p>
</blockquote>

<h3>3.2.3 인프라 비용 산정 (MVP 기준, 월 단위)</h3>

항목 | 스펙 | 산정 | 월 비용
-- | -- | -- | --
EC2 인스턴스 | t4g.small (서울, 온디맨드) | $0.0208 × 730시간 | $15.18
EBS 스토리지 | gp3 30GB | 30GB × $0.091 | $2.73
Route 53 | 도메인 호스팅 | 호스팅 영역 | $0.50
데이터 전송 | 아웃바운드 | 100GB 이내 무료 | $0
월 합계 |   |   | 약 $18.4 (약 2.7만원)

<blockquote>
<p>환율 1,444원 기준</p>
</blockquote>

### 3.2.4 손익분기점 (BEP) 역산

- BEP = 월 인프라 비용 ÷ 월 구독료 (인프라 비용만 기준)
    - 최소 인프라: 약 27,000원/월
    - 구독료: 9,900원/월
- BEP = 27,000 ÷ 9,900 ≈ 3명 (유료 결제 기준)

> V1 목표 MAU 380명 대비 BEP 3명은 충분히 달성 가능함.

## 3.3 Big Bang 수작업 배포 선택 이유

- 초기 운영 비용 최소화
    - MVP 단계에서는 빠르게 배포 후 검증하는 데에 목적이 있음
    - 소규모 팀인만큼, 복잡도를 낮춰 운영에 필요한 시간, 지출 비용을 최소화
- 낮은 배포 빈도 예상
    - 주 1~2회
- 작은 서비스 초기 사용자 규모
    - 최대 DAU 90명
    - 짧은 다운타임을 감수할 수 있다고 판단
        - 배포 동안 점검 페이지로 라우팅하는 방식을 적용

## 3.4 Big Bang 수작업 배포의 한계 및 리스크

- **인적 오류(Human error) 가능성:** 직접 환경변수를 설정하고 명령어를 실행해야 하는데, 그 과정에서 실수할 가능성이 있음
- **다운타임 발생:** 배포 중 서비스가 중단되어 사용자 경험에 좋지 않음
- **롤백의 어려움:** 장애가 발생할 시 수동으로 롤백해야 하므로 그 동안에 긴 다운타임이 발생
- **확장성 부재:** 배포 빈도 증가 시 수동 배포 과정에서 병목 발생

# 4. 배포 프로세스 설계 

## 4.1 타겟 유저 트래픽 분석

큐피드의 주요 사용자는 `면접 연습을 말로 해보는` 행동이 핵심이기 때문에, 집/개인 공간 + 여유 시간에 사용량이 집중된다.

- **풀타임 취준생**
    - 평일 낮에도 학습 가능하지만, 실제로는 **루틴화된 저녁 시간대**(집/스터디 종료 후)에 집중되는 경향
    - “매일 문제”를 수행하는 사용자가 생기면 **밤 시간대 재방문**이 발생하기 쉬움
- **파트타임 취준생(재직자/수업 병행자 포함)**
    - 평일 낮에는 사용량이 낮고, **점심시간(12~13시)** 또는 **퇴근 이후(20~24시)**에 몰릴 가능성이 높음
    - 짧게 연습하고 결과를 확인하는 흐름(“1문제만”)이 많아 트래픽이 “짧고 급하게” 튀는 형태가 가능

### → 결론적으로, 배포는 “서비스 중단”이 발생하므로 **유저가 덜 사용하는 시간**을 고정하는 것이 안전하다.

## 4.2 배포 일정

### 4.2.1 배포 요일 선정

수작업 Big Bang 배포는 실패 시 “전면 장애”로 이어질 수 있으므로, **복구 인력이 즉시 투입 가능한 요일**이 유리하다.

- **월요일**: 주간 시작, 이슈가 쌓여 있을 가능성 ↑ / 업무 집중도 분산 → 부적합
- **화~목요일**: 팀 가용성 높고, 장애 대응/롤백이 비교적 수월 → 적합
- **금요일**: 장애가 주말로 넘어갈 리스크 ↑ → 부적합
- **주말**: 팀 인력 가용성 낮고, 장애 대응 지연 가능 → 부적합

선정 결과 및 근거

- **선정 요일: 화요일 > 수요일 > 목요일**
- **근거**
    1. 장애 발생 시 팀 대응이 가장 빠른 구간
    2. 주말 리스크(금/토/일)를 피함

### 4.2.2 배포 시간대 선정

수작업 배포는 다운타임이 무조건 발생하므로, **유저 피크를 피하는 것**이 1순위다.

- **야간(03:00~05:00)**
    - 장점: 트래픽 최저 → 다운타임 체감 최소
    - 단점: 팀원이 피곤할 수 있음(따라서 절차/체크리스트가 필수)
- **점심(12:00~13:00)**
    - 장점: 팀원이 깨어있고 대응 가능
    - 단점: 점심타임 자투리 시간을 이용하는 유저 피크 가능성

선정 결과 및 근거

- **선정 시간대: KST 03:00~05:00**
- **근거**
    1. 예상 트래픽 최저 구간
    2. 다운타임(3~7분)이 있어도 영향 최소
    3. 배포 후 검증(스모크 테스트)을 해도 사용자 영향이 작음

## 4.3 다운타임 정책

- 허용 여부 → Yes (v1)
    
    이유: 단일 서버 + Big Bang 수작업 배포는 구조적으로 무중단이 어려움.
    
- 최대 허용 시간
    - 목표 다운타임: 3~7분
    - 최대 허용: 15분
        - 15분 초과 시 원칙: **즉시 롤백** 또는 **점검 공지 연장** + 원인 파악
- 다운타임 구간 정의
    
    BigBang에서 다운타임은 보통 프로세스 중지 ~ 재기동(헬스체크 통과) 구간이다.
    
    - 시작:  `systemctl stop api worker` 실행 시점
    - 종료: API `/health` 200 OK + 핵심 기능 최소 1개 성공(질문 조회 등)

## 4.4 배포 담당 및 역할 분담

- **배포 담당자 (클라우드 1명)**
    - SSH 접속, 점검 페이지 ON/OFF, 프로세스 stop/start, 배포 실행
    - 배포 중 “계속 진행 vs 롤백” 1차 결정
- **모니터링 담당자 (클라우드 2명)**
    - 배포 중 서버 리소스/로그/에러율 확인, 장애 시 즉시 대응
        - 예: 포트 충돌, 메모리 부족, 외부 API 장애, 권한 문제 등
- **QA 담당자**
    - **풀스택 2명**: 스모크 테스트 진행
    - **AI 1명**: LLM/RAG 프롬프트·룰 변경사항 점검, 피드백 샘플 검수(1~2개)

> [!IMPORTANT]
> ### **운영 룰 (실수 방지)**
> - 배포 채널에 단계별 체크("지금 3단계 진행 중")를 남긴다.
> - 배포자는 배포만 한다(동시에 QA 하지 않음).
> - 롤백 트리거를 정책으로 고정
>   - 예) 헬스체크 3분 실패 지속 또는 스모크 테스트 1개라도 실패 → 롤백

## 4.5 배포 절차

### 4.5.1 사용 도구

- 접속 도구(SSH)
    - `ssh ubuntu@<PROD_EC2_IP>`
    - 운영 접근: 특정 IP만 허용(보안그룹)
- 빌드/실행 도구
    - Frontend: `npm ci` / `npm run build` (정적 파일 생성)
    - Backend:
        - Node/Nest: `npm ci` / `npm run build`
        - Python(FastAPI 등): `pip install -r requirements.txt`
        - Java(Spring): `./gradlew build`
    - 프로세스 관리: systemd

### 4.5.2 배포 전 준비 단계

- 코드 상태 기준 (main / tag / commit)
    - 배포 기준 브랜치: `main`
    - 배포 단위: `tag` 권장 (예: `v1.2.0`)
    - 배포 규칙
        - 배포 시작 시점부터 배포 종료까지 `main`은 머지 동결(추가 커밋/머지 금지)
        - 배포 대상(tag 또는 commit hash)을 배포 시작 전에 확정하고 기록
        - 릴리즈 노트(변경사항 3줄 요약) 작성
- 빌드 방식 (다운타임 전에 빌드/준비)
    - 원칙
        - “실행 중인 경로(`/srv/qfeed/current`)는 건드리지 않고”, 새 릴리즈 경로에서 준비 작업을 끝낸다.
    - 릴리즈 디렉터리 방식
        - 저장소 작업 디렉터리: `/srv/qfeed/repo`
        - 릴리즈 디렉터리: `/srv/qfeed/releases/<timestamp>`
        - 실행 대상 링크: `/srv/qfeed/current` (심볼릭 링크)
    - 장점
        - 빌드 실패/의존성 설치 실패가 발생해도 서비스는 계속 운영(점검 페이지 ON 이전)
        - 다운타임 구간 축소 가능
        - 롤백 시 이전 릴리즈로 링크만 되돌리면 되어 단순함
    - 단점
        - 서버 CPU/RAM 사용(빌드 중 부하)로 일시적 응답 지연 가능
        - 저트래픽 시간대(새벽) 배포로 완화
- 배포 전 확인 항목
    - [4.5.7 배포 체크리스트](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84#457-%EB%B0%B0%ED%8F%AC-%EC%B2%B4%ED%81%AC%EB%A6%AC%EC%8A%A4%ED%8A%B8)

<h3>4.5.3 배포 수행 단계 (다운타임 구간)</h3>
<ul>
<li>
<p><strong>Big Bang 핵심</strong></p>
<p>준비/빌드(서비스 ON) → 점검 ON → 프로세스 중지(다운타임 시작) → 링크 스위치 → 재기동 → 헬스체크(다운타임 종료) → 점검 OFF(서비스 오픈)</p>
</li>
<li>
<p><strong>디렉토리 위치/변수 정해두기</strong></p>
<ul>
<li>앱 코드 위치: <code>/srv/qfeed/repo</code></li>
<li>릴리즈 폴더: <code>/srv/qfeed/releases</code></li>
<li>현재 실행 링크: <code>/srv/qfeed/current</code></li>
<li>systemd 서비스: <code>qfeed-api</code>, <code>qfeed-worker</code></li>
<li>헬스체크 URL: <code>https://api.qfeed.io/health</code></li>
<li>Nginx 설정 파일:
<ul>
<li>점검용: <code>/etc/nginx/sites-available/qfeed_maintenance.conf</code></li>
<li>운영용: <code>/etc/nginx/sites-available/qfeed_prod.conf</code></li>
<li>활성 링크: <code>/etc/nginx/sites-enabled/qfeed.conf</code></li>
</ul>
</li>
</ul>
</li>
</ul>
<ol>
<li>(서비스 ON) 릴리즈 준비 및 빌드</li>
</ol>
<ul>
<li>
<p>다운타임 전에 새 버전을 “완성된 상태”로 준비한다.</p>
</li>
<li>
<p>(스택별) 릴리즈 디렉터리에서 의존성 설치/빌드 수행</p>
<p><em>(프로젝트 미정이므로 명령은 “빌드 단계가 존재한다”만 규정하고, 실제 명령은 향후 확정)</em></p>
</li>
<li>
<p>성공 기준: 릴리즈 디렉터리에 실행에 필요한 산출물/파일이 준비됨</p>
<pre><code class="language-bash">cd /srv/qfeed/repo
git fetch --all --prune
git fetch --tags
git checkout v1.2.0
git pull

TS=$(date +%Y%m%d_%H%M%S)
mkdir -p /srv/qfeed/releases/$TS
rsync -a --delete /srv/qfeed/repo/ /srv/qfeed/releases/$TS/
</code></pre>
</li>
</ul>
<ol start="2">
<li>점검 페이지 ON</li>
</ol>
<ul>
<li>
<p>사용자가 배포 중 요청했을 때 오류 대신 “점검 안내”를 보게 한다.</p>
<pre><code class="language-bash">sudo ln -sf /etc/nginx/sites-available/qfeed_maintenance.conf /etc/nginx/sites-enabled/qfeed.conf
sudo nginx -t
sudo systemctl reload nginx
</code></pre>
</li>
</ul>
<ol start="3">
<li>서비스 중지 (다운타임 시작)</li>
</ol>
<ul>
<li>
<p>API/Worker를 멈춰서 파일 교체/재기동을 안전하게 진행한다.</p>
<pre><code class="language-bash">sudo systemctl stop qfeed-api
sudo systemctl stop qfeed-worker
</code></pre>
</li>
</ul>
<ol start="4">
<li>실행 버전 교체(원자적 스위치)</li>
</ol>
<ul>
<li>
<p><code>current</code> 링크만 바꿔서 “실행 대상”을 새 릴리즈로 즉시 전환한다.</p>
<pre><code class="language-bash">ln -sfn /srv/qfeed/releases/$TS /srv/qfeed/current
</code></pre>
</li>
</ul>
<ol start="5">
<li>서비스 재시작</li>
</ol>
<ul>
<li>
<p>새 버전을 기준으로 API/Worker를 다시 올린다.</p>
<pre><code class="language-bash">sudo systemctl start qfeed-api
sudo systemctl start qfeed-worker
</code></pre>
</li>
</ul>
<ol start="6">
<li>헬스체크 (다운타임 종료)</li>
</ol>
<ul>
<li>
<p>최소한 API가 정상 응답하는지 확인해서 배포 성공 여부를 판단한다.</p>
<pre><code class="language-bash">curl -fsS &lt;https://api.example.com/health&gt;
</code></pre>
</li>
</ul>
<h3>4.5.4 배포 후 확인 단계</h3>
<ul>
<li>“서버가 켜짐”을 넘어 <strong>핵심 사용자 플로우가 정상</strong>인지, <strong>치명 오류가 없는지</strong>를 확인한다.</li>
</ul>
<ol>
<li>프로세스 상태 확인</li>
</ol>
<ul>
<li>
<p>API/Worker가 실제로 실행 중인지 확인한다. (기동 실패면 이후 검증은 의미 없음)</p>
<ul>
<li>성공 기준: <code>active (running)</code> 상태</li>
</ul>
<pre><code class="language-bash">sudo systemctl status qfeed-api --no-pager
sudo systemctl status qfeed-worker --no-pager
</code></pre>
</li>
</ul>
<ol start="2">
<li>최근 로그에서 즉시 치명 오류 확인</li>
</ol>
<ul>
<li>
<p>배포 직후에만 발생하는 설정/권한/포트/환경변수 오류가 로그에 가장 먼저 찍힌다.</p>
<ul>
<li>확인 포인트
<ul>
<li>환경변수 누락, DB 연결 실패, 포트 바인딩 실패, 권한 오류</li>
</ul>
</li>
</ul>
<pre><code class="language-bash">sudo journalctl -u qfeed-api -n 200 --no-pager
sudo journalctl -u qfeed-worker -n 200 --no-pager
</code></pre>
</li>
</ul>
<ol start="3">
<li>헬스체크 재확인 (외부 관점)</li>
</ol>
<ul>
<li>
<p>서버 내부에서 켜진 것과, 실제 외부 요청이 성공하는 것은 다를 수 있다(Nginx/방화벽/도메인 등).</p>
<ul>
<li>성공 기준: 200 OK</li>
</ul>
<pre><code class="language-bash">curl -fsS &lt;https://api.qfeed.io/health&gt;
</code></pre>
</li>
</ul>
<ol start="4">
<li>기본 리소스 상태 확인</li>
</ol>
<ul>
<li>
<p>배포 직후 빌드/재시작으로 CPU/RAM이 급상승하면 곧 장애로 이어질 수 있다.</p>
<ul>
<li>성공 기준: 메모리/디스크가 임계치(예: 80~90%)를 넘지 않음</li>
</ul>
<pre><code class="language-bash">uptime
free -h
df -h
</code></pre>
</li>
</ul>
<ol start="5">
<li>스모크 테스트 (풀스택 2명)</li>
</ol>
<ul>
<li>
<p>사용자 관점 핵심 플로우가 최소 1회씩 성공해야 배포 완료로 본다.</p>
</li>
<li>
<p>스모크 테스트 항목</p>
<ul>
<li>
<p><strong>A 담당 (사용자 입력 플로우)</strong></p>
<ol>
<li>로그인/인증(또는 게스트 진입)</li>
<li>질문 리스트/상세 조회</li>
<li>답변 제출(텍스트/음성 중 1개)</li>
</ol>
</li>
<li>
<p><strong>B 담당 (결과 확인 플로우)</strong></p>
<ol start="4">
<li>
<p>답변 제출 직후 “키워드 리스트” 노출 확인</p>
</li>
<li>
<p>히스토리에서 제출 기록 확인</p>
</li>
</ol>
</li>
</ul>
</li>
<li>
<p>성공 기준: 위 항목 5개는 모두 핵심 기능이기 때문에 100% 성공해야함</p>
</li>
</ul>
<ol start="6">
<li>AI 결과 샘플 확인 (AI 1명)</li>
</ol>
<ul>
<li>
<p>큐피드는 “피드백 품질”이 핵심이므로 기능이 켜져도 결과가 망가지면 장애로 간주될 수 있다.</p>
</li>
<li>
<p>확인 항목(샘플 1~2개로 빠르게)</p>
<ul>
<li>피드백이 빈 값/에러가 아닌지</li>
<li>키워드/지표가 이상하게 고정(0%만 나오거나 100%만 나오는 등)되지 않는지</li>
<li>최근 변경한 프롬프트/룰이 의도대로 반영되는지</li>
</ul>
</li>
<li>
<p>(필요 시) 워커 로그만 한 번 더 확인</p>
<pre><code class="language-bash">sudo journalctl -u qfeed-worker -n 200 --no-pager
</code></pre>
</li>
</ul>
<ol start="7">
<li>점검 페이지 OFF</li>
</ol>
<ul>
<li>
<p>모든 검증이 끝난 뒤 정상 서비스 화면으로 트래픽을 되돌린다.</p>
<pre><code class="language-bash">sudoln -sf /etc/nginx/sites-available/qfeed_prod.conf /etc/nginx/sites-enabled/qfeed.conf
sudo nginx -t
sudo systemctl reload nginx
</code></pre>
</li>
</ul>
<ol start="8">
<li>배포 완료 공지</li>
</ol>
<ul>
<li>메인 화면이나 공지사항에 업데이트 완료 또는 패치 완료 내용 고지</li>
<li>팀 내 기록
<ul>
<li>배포 버전(또는 커밋 해시)</li>
<li>실제 다운타임(시작~종료)</li>
<li>스모크 테스트 결과(OK/이슈)</li>
<li>롤백 여부(있다면 사유)</li>
</ul>
</li>
</ul>
<h3>4.5.5 배포 자동화 스크립트</h3>
<ul>
<li>
<p>배포 스크립트 (deploy.sh)</p>
<pre><code class="language-bash">set -o pipefail   #명령어의 실행 결과를 체크할 수 있도록 도와주는 옵션

REPO_DIR=&quot;/srv/qfeed/repo&quot;
RELEASES_DIR=&quot;/srv/qfeed/releases&quot;
CURRENT_LINK=&quot;/srv/qfeed/current&quot;

API_SERVICE=&quot;qfeed-api&quot;
WORKER_SERVICE=&quot;qfeed-worker&quot;

HEALTH_URL=&quot;&lt;https://api.qfeed.io/health&gt;&quot;

NGINX_MAINT=&quot;/etc/nginx/sites-available/qfeed_maintenance.conf&quot;
NGINX_PROD=&quot;/etc/nginx/sites-available/qfeed_prod.conf&quot;
NGINX_ENABLED=&quot;/etc/nginx/sites-enabled/qfeed.conf&quot;

sudo ln -sf &quot;$NGINX_MAINT&quot; &quot;$NGINX_ENABLED&quot;
sudo nginx -t
sudo systemctl reload nginx

sudo systemctl stop &quot;$API_SERVICE&quot;
sudo systemctl stop &quot;$WORKER_SERVICE&quot;

cd &quot;$REPO_DIR&quot;
git fetch --all --prune
git checkout main
git pull origin main

TS=$(date +%Y%m%d_%H%M%S)
mkdir -p &quot;$RELEASES_DIR/$TS&quot;
rsync -a --delete &quot;$REPO_DIR/&quot; &quot;$RELEASES_DIR/$TS/&quot;
ln -sfn &quot;$RELEASES_DIR/$TS&quot; &quot;$CURRENT_LINK&quot;

sudo systemctl start &quot;$API_SERVICE&quot;
sudo systemctl start &quot;$WORKER_SERVICE&quot;

curl -fsS &quot;$HEALTH_URL&quot; &gt;/dev/null

sudo ln -sf &quot;$NGINX_PROD&quot; &quot;$NGINX_ENABLED&quot;
sudo nginx -t
sudo systemctl reload nginx
</code></pre>
</li>
</ul>
<h3>4.5.7 배포 체크리스트</h3>

단계 | 작업 | 간략 설명 | 담당 | 예상 시간 | 다운타임
-- | -- | -- | -- | -- | --
사전 | 배포 대상 확정 | tag/commit 확정, main 머지 동결 시작, 릴리즈 노트 3줄 | 배포 담당자 | 2m | X
사전 | 현재 상태 확인 | /health 200, 최근 에러/알림 여부 확인 | 모니터링 담당자 | 2m | X
배포 전 | 코드 갱신 | 서버에서 git fetch/checkout(tag)/pull | 배포 담당자 | 1~2m | X
배포 전 | 릴리즈 생성 | releases/TS 생성 후 rsync 반영 | 배포 담당자 | 1~3m | X
배포 전 | 빌드/설치 | 릴리즈 디렉터리에서 의존성/빌드 수행 | 배포 담당자 | 2~8m | X
배포 | 점검 페이지 ON | 사용자 차단 시작(점검 안내 노출) | 배포 담당자 | 1m | X
배포 | 서비스 중지 | API/Worker stop, 다운타임 시작 | 배포 담당자 | 1m | O
배포 | 실행 버전 스위치 | current 링크를 새 릴리즈로 교체 | 배포 담당자 | 10s | O
배포 | 서비스 재시작 | API/Worker start | 배포 담당자 | 1m | O
배포 | 헬스체크 | /health 200 OK면 다운타임 종료 | 모니터링 담당자 | 30s | O(종료)
검증(점검 유지) | 프로세스/로그 확인 | running 상태, 치명 오류(ENV/DB/PORT) 확인 | 모니터링 담당자 | 2~3m | X
검증(점검 유지) | 스모크 테스트(5개) | 로그인/질문/제출/키워드/히스토리 100% 성공 | QA(풀스택2) | 5~8m | X
검증(점검 유지) | AI 샘플 확인 | 피드백 결과 샘플 1~2개 품질/정합성 확인 | QA(AI) | 3~5m | X
오픈 | 점검 페이지 OFF | 사용자 접근 재개(서비스 오픈) | 배포 담당자 | 1m | X
사후 | 배포 완료 공지/기록 | 버전, 다운타임, 점검윈도우, 결과, 롤백 여부 기록 | 배포 담당자 | 1~2m | X

# 5. 롤백 전략

## 5.1 롤백 목적

- 배포 후 장애가 발생했을 때, 원인 분석보다 먼저 **서비스를 빠르게 정상화**하기 위해 “이전 정상 버전으로 되돌리는 절차”를 표준화한다.
- Big Bang 배포는 영향 범위가 크므로, **롤백이 신속하고 단순**해야 한다.

## 5.2 롤백 전제 (구조)

- 배포는 매번 **릴리즈 디렉터리**를 만든다.
    - `/srv/qfeed/releases/<timestamp>/`
- 실제 실행 대상은 `current` 심볼릭 링크가 가리킨다.
    - `/srv/qfeed/current -> /srv/qfeed/releases/<timestamp>`
- 서비스는 systemd로 관리한다.
    - `qfeed-api`, `qfeed-worker`

이 구조에서는 롤백이 “코드 되돌리기”가 아니라

**`current` 링크를 이전 릴리즈로 되돌리고 재기동**하는 방식으로 빠르게 가능하다.

## 5.3 롤백 트리거

A, B 케이스는 하위 항목 중 하나라도 충족되면 **롤백을 즉시 고려**한다.

### A. 기술적 트리거(즉시)

- `/health`가 **3분 이상** 200 OK를 반환하지 못함
- `systemctl status`에서 `qfeed-api` 또는 `qfeed-worker`가 `active (running)`이 아님
- 치명 로그 발생:
    - 환경변수 누락, DB 연결 실패, 포트 바인딩 실패, 권한 오류 등

### B. 기능 트리거(즉시)

- 스모크 테스트 5개 중 **1개라도 실패**
    1. 로그인/인증
    2. 질문 조회
    3. 답변 제출
    4. 키워드 표시
    5. 히스토리 기록 확인

### C. 서비스 품질 트리거(상황 판단)

- AI 피드백이 “빈 값/에러”로 다수 생성되거나, 결과가 심각하게 비정상(지표 고정 등)
- 사용자 영향이 커질 것이 명확하면, 원인 분석 전 롤백 우선

## 5.4 롤백 원칙

- **원인 분석보다 서비스 복구가 우선**
- 롤백은 “단순한 동작”이어야 하며, 운영자가 실수할 여지가 없어야 한다.
- 점검(maintenance) 윈도우를 유지한 상태에서 롤백을 수행한다.
    - 이미 점검 페이지 OFF를 했다면, 롤백 시작 전에 점검 페이지 ON을 다시 건다.
- 컴포넌트별 롤백 방법
- 이전 버전 보관 정책

## 5.5 롤백 절차

1) 점검 페이지 ON

- 사용자 혼란을 줄이고, 롤백 중 요청을 차단한다.

```bash
sudoln -sf /etc/nginx/sites-available/qfeed_maintenance.conf /etc/nginx/sites-enabled/qfeed.conf
sudo nginx -t
sudo systemctl reload nginx
```

2) 이전 정상 릴리즈 확인

- 릴리즈 목록을 보고 “마지막으로 정상 동작했던 timestamp”를 선택한다.

```bash
ls -lt /srv/qfeed/releases |head
```

3) 서비스 중지
```bash
sudo systemctl stop qfeed-api
sudo systemctl stop qfeed-worker
```  

4) `current` 링크를 이전 릴리즈로 되돌리기
```bash
ln -sfn /srv/qfeed/releases/<PREV_TS> /srv/qfeed/current
```

5) 서비스 재시작
```bash
sudo systemctl start qfeed-api
sudo systemctl start qfeed-worker
```

6) 헬스체크
```bash
curl -fsS https://api.example.com/health
```

7) 스모크 테스트(최소)
- 로그인/질문조회/답변제출 3개만이라도 우선 확인(1~3분 내)
- 통과하면 전체 5개 테스트로 확장

8) 점검 페이지 OFF(서비스 오픈)
```bash
sudoln -sf /etc/nginx/sites-available/qfeed_prod.conf /etc/nginx/sites-enabled/qfeed.conf
sudo nginx -t
sudo systemctl reload nginx
```

# 6. 수작업 배포 아키텍처 다이어그램

## 6.1 전체 시스템 구성도
<img width="600" alt="image" src="https://github.com/user-attachments/assets/03336018-fad8-4c94-ade4-3f34c93e8268" />

## 6.2 배포 프로세스 다이어그램
서버 배포 전/중/후의 각 컴포넌트 상태와 단계별 작업을 시간 순서로 표현한 다이어그램

### 6.2.1 3단계 배포 단계별 작업
구분 | 단계 | 주요 작업 | 상태
-- | -- | -- | --
배포 전 | 4.5.2 | 코드 기준 확정, 릴리즈 준비/빌드, 체크리스트 | 서비스 ON
배포 수행 | 4.5.3 | 점검ON → 중지 → 링크스위치 → 재시작 → 헬스체크 | 다운타임
배포 후 | 4.5.4 | 프로세스/로그/리소스 확인, 스모크테스트, AI확인, 점검OFF, 공지 | 서비스 ON

```mermaid
flowchart LR
    subgraph BEFORE["4.5.2 배포 전"]
        direction TB
        B1["코드 기준 확정"]
        B2["릴리즈 준비/빌드"]
        B3["배포 체크리스트"]
        B1 --> B2 --> B3
    end
    
    subgraph DEPLOY["4.5.3 배포 수행"]
        direction TB
        D1["1. 점검 페이지 ON"]
        D2["2. 서비스 중지"]
        D3["3. 링크 스위치"]
        D4["4. 서비스 재시작"]
        D5["5. 헬스체크"]
        D1 --> D2 --> D3 --> D4 --> D5
    end
    
    subgraph AFTER["4.5.4 배포 후"]
        direction TB
        A1["1. 프로세스 확인"]
        A2["2. 로그 확인"]
        A3["3. 헬스체크 재확인"]
        A4["4. 리소스 확인"]
        A5["5. 스모크 테스트"]
        A6["6. AI 결과 확인"]
        A7["7. 점검 페이지 OFF"]
        A8["8. 배포 완료 공지"]
        A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> A8
    end
    
    BEFORE -->|"서비스 ON 상태"| DEPLOY
    DEPLOY -->|"헬스체크 통과"| AFTER
```

### 6.2.2 컴포넌트 상태 다이어그램
각 컴포넌트별 상태 변화를 보여주는 다이어그램

```mermaid
flowchart LR
    subgraph BEFORE["배포 전 - 서비스 ON"]
        direction TB
        B_N["Nginx: 운영"]
        B_A["API: 실행"]
        B_W["Worker: 실행"]
        B_D["DB: 유지"]
        B_V["current -> v1.0"]
    end
    
    subgraph DURING["배포 중 - 다운타임"]
        direction TB
        D_N["Nginx: 점검모드"]
        D_A["API: 중지 -> 시작"]
        D_W["Worker: 중지 -> 시작"]
        D_D["DB: 유지"]
        D_V["current -> v1.1"]
    end
    
    subgraph AFTER["배포 후 - 서비스 ON"]
        direction TB
        A_N["Nginx: 운영"]
        A_A["API: 실행"]
        A_W["Worker: 실행"]
        A_D["DB: 유지"]
        A_V["current -> v1.1"]
    end
    
    BEFORE -->|"점검ON / 중지 / 링크스위치"| DURING
    DURING -->|"재시작 / 헬스체크 / 점검OFF"| AFTER
```

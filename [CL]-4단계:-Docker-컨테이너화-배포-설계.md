# [2차-통과] 4단계 : Docker 컨테이너화 배포 설계

# 1. 서비스 맥락과 핵심 가치

## **1.1 Q-Feed 서비스 개요**

| 구분 | 내용 |
| --- | --- |
| 서비스 | AI 기반 모의 면접 서비스 |
| 핵심 기능 | 연습모드 (피드백 리포트) + 실전모드 (피드백 리포트 + 꼬리질문) |
| 수익 모델 | 구독 기반 과금 |

## **1.2 핵심 가치: 면접 경험 신뢰성**

Q-Feed의 기술 선택 기준:

> "면접 시작부터 종료까지 실제 면접과 유사한 경험을 제공하는가?“
> 
- 실전모드 평균 세션 시간: 26분
- 세션 중 흐름 단절 시 서비스 신뢰도 하락

### **신뢰성이 깨지는 순간**

| 상황 | 서비스 영향 | 인프라 책임 |
| --- | --- | --- |
| 피드백 일관성 저하 | 면접관 페르소나 신뢰 손상 | 환경 일관성, 버전 관리 |
| AI 응답 지연 | 면접 흐름 단절, 몰입도 저하 | 응답 시간 관리 |
| 할루시네이션 | 면접 맥락 이탈, 서비스 신뢰도 하락 | AI 품질 모니터링 |
| 면접 중단 | 세션 강제 종료, 서비스 이탈 | 가용성, 환경 안정성 |

### **인프라의 역할**

| 담당 | 책임 |
| --- | --- |
| AI 서비스 | 면접 경험 신뢰성 생성 |
| 인프라 | 신뢰성 유지를 위한 환경 보호 |

## **1.3 팀 제약**

| 구분 | 현재 상태 | 기술 선택 영향 |
| --- | --- | --- |
| 팀 규모 | 6명 (클라우드 3, 풀스택 2, AI 1) | 운영 복잡도 낮은 선택 우선 |
| 전담 DevOps | 없음 | Managed Service 선호, 자동화 필수 |

## **1.4 기술 선택 원칙**

기술 선택 시 다음 순서로 판단한다:

1. **면접 경험 신뢰성**에 직접 영향을 주는가?
2. 서비스 **가용성**에 영향을 주는가?
3. **팀이 운영 가능한** 복잡도인가?

## **1.5 본 문서의 범위**

| 구분 | 내용 |
| --- | --- |
| 현재 | 빅뱅 배포 (다운타임, 수동 작업 반복) |
| 목표 | Docker 컨테이너화로 환경 표준화 및 배포 안정성 확보 |

---

# 2. 컨테이너화 전환 근거

## 2.1 현재 배포 환경

- github actions CI/CD에서 생성된 FE(React), BE(Spring Boot), AI(FastAPI) 아티팩트를 직접 서버로 전송하여 단일 EC2에 배포.
- 모든 컴포넌트(DB 포함)가 하나의 인스턴스에서 실행.

## 2.2 현재 배포 방식의 한계

직접 아티팩트 전송은 Java/Node/Python 버전 drift(18.17 vs 18.19), OS 패치 차이로 BE 전처리(공백/맞춤법 정규화, 음성 파일 처리, 세션 컨텍스트)가 인스턴스마다 달라집니다. 이는 LLM 입력 토큰 변동 → 사용자 "AI 품질 랜덤함" 인식으로 이어져 핵심 가치를 침해.

| **한계 영역** | **구체적 문제** | **AI 품질 영향** |
| --- | --- | --- |
| **환경 불일치** | CI/CD → 서버 의존성 차이 ("로컬 OK, 서버 NG") | BE 전처리 출력 변동 → LLM 입력 달라짐 |
| **버전 스큐** | AI:v2.1 배포 후 BE:v1.9 잔존 → 프롬프트 스키마 불일치 | 파싱 실패, 꼬리질문 이벤트 오류 |
| **다운타임 필수** | 아티팩트 교체 → 재시작 5분 → maintenance 페이지 | 세션 끊김 → "AI 멈춤" 오인 |
| **리소스 경쟁** | 단일 EC2 내 FE+BE+AI+DB 공존 → CPU 90% 시 SSE 지연 | 전달 경로 불안정 → 전체 AI 품질 저하 |
| **확장 불가** | 컴포넌트별 독립 스케일링 불가능 | 공채 시즌 CCU 750명 시 P95 2초 초과 |

배포 시 서비스 전체 재시작으로 실시간 면접 세션 드롭이 발생하고, 새 EC2 인스턴스 생성 시 수동 세팅(의존성 설치, 설정 복사)으로 또 다른 불일치가 발생. 이러한 체계적 불확실성이 AI 서버 밖에서 품질을 무너뜨림.

## 2.3 컨테이너 도입 이유

컨테이너는 Q-Feed의 핵심 가치인 "**엔드투엔드 AI 면접 경험 신뢰성**"을 근본적으로 보장하는 유일한 기술이다. 단순 VM 이미지(AMI)나 스크립트 자동화로는 해결 불가능한 입력 생성(BE 전처리), 버전 동기화, 전달 경로(SSE) 문제를 컨테이너의 “환경 불변성+격리” 특성으로 해결하기 때문이다.

### 입력 생성 불일치 해결 (BE 전처리 표준화)

BE에서 음성 파일 처리, 텍스트 정규화(공백/맞춤법/문장 분리), 타임스탬프/세션 컨텍스트 구성이 인스턴스마다 달라져 LLM 입력이 변동될 가능성이 존재. 
이로 인해, 사용자는 "AI가 랜덤하다"고 느낄 수 있다.

**컨테이너만의 해결:**

```
기존: SCP → 수동 install → runtime drift (예시: Node 18.17 vs 18.19)
Docker: Dockerfile → FROM node:18.19 → COPY preprocessor.js → 동일 출력 100%
```

- **불변 이미지**: Java/Node/Python 버전 + 의존성 고정. 빌드 시점에 모든 환경 "동결"
- **재현성**: **`docker run same-image`** → 동일 인스턴스 100만개라도 전처리 출력 bit-by-bit 동일
- **AMI로는 불가**: OS 패치/라이브러리 업데이트로 런타임 drift 발생

**Q-Feed 적용**: BE 컨테이너가 공백정규화 **`str.strip()`**만 달라도 LLM 프롬프트 토큰 변동 → 컨테이너로 0% 보장.

### 버전 스큐 제거 (AI/BE 동시성)

AI 새버전 배포 시 BE 구버전이 프롬프트 스키마 불일치 → 파싱 실패 → 꼬리질문 이벤트 오류 발생.

**컨테이너만의 해결:**

```
v1: AI:v2.1 + BE:v1.9 → {"feedback": {...}} 파싱 실패
v2: docker-compose up --scale ai=2 be=2 (동일 태그) → 스키마 100% 일치
```

- **태그 기반 동기화**: **`docker-compose.yml`**에서 **`image: qfeed-ai:v2.1, qfeed-be:v2.1`** 명시적 선언
- **롤링 업데이트**: **`docker-compose up -d`** 시 HEALTHCHECK 대기 후 전환 (AI→BE 순서 보장)
- **스크립트/AMI 한계**: 배포 순서 수동 관리, 동시성 체크 불가

**Q-Feed 적용**: 실시간 면접 세션 중 버전 불일치 → 사용자 "AI 멈춤" 불만 → 컨테이너로 빠른 동기화.

### 전달 경로 격리 (SSE 안정성)

FE→BE→AI SSE 체인에서 어느 한 곳 지연/실패 시 전체 AI 품질로 오인. 현재 단일 EC2 내 프로세스 경쟁.

**컨테이너만의 해결:**

```
기존: nginx → localhost:8080(BE) → localhost:8000(AI) → 리소스 경쟁
Docker: nginx → be:8080 → ai:8000 (bridge network) → 격리 보장
```

**AMI로는 불가**: 프로세스 격리 없음. systemd/service만으로는 CPU/Memory compete 발생.

### 왜 컨테이너만 가능할까? (대안 비교)

**VM/스크립트**: OS/런타임 변동 → 입력 변동 가능성 → AI 품질 불만

**컨테이너**: **불변성(이미지)+격리(cgroup)+오케스트레이션(compose)** 조합으로 엔드투엔드 체인 보호

## 2.4 컨테이너 도입 후 기대 효과

| 기대 효과 | 핵심 가치 연결 |
| --- | --- |
| 환경 일관성 확보 | 서버별 장애 제거 → 면접 중단 방지 |
| 빠른 롤백 | AI 문제 시 즉시 복구 → 피드백 일관성 유지 |
| 서비스별 독립 배포 | 영향 범위 최소화 → 가용성 향상 |
| 로컬-운영 환경 일치 | 디버깅 효율 → 장애 대응 시간 단축 |

| 항목 | 기존 (빅뱅 배포) | Docker 도입 후 | 개선 |
| --- | --- | --- | --- |
| 배포 시간 | ~10분 (빌드+SCP+재시작) | ~5분 (이미지 pull+실행) | 50% 단축 |
| 롤백 시간 | ~10분 (이전 버전 재빌드/재배포) | ~1분 (이전 이미지 태그로 실행) | 90% 단축 |
| 환경 불일치 이슈 | 발생 가능 | 0회 (이미지로 환경 고정) | 제거 |
| 신규 서버 세팅 | ~30분 (의존성 설치, 환경 설정) | ~5분 (Docker 설치 + pull) | 80% 단축 |

> 수치는 예상치이며, 실제 운영 후 측정하여 업데이트 필요.
> 

---

# 3. 컨테이너화 대상 결정

- 어떤 컴포넌트를 컨테이너화하고, 어떤 컴포넌트를 컨테이너화하지 않을지
- 핵심 가치를 기준으로 설명

## **3.1 컴포넌트 분류**

| 컴포넌트 | 유형 | 컨테이너화 |
| --- | --- | --- |
| AI Service(Python, FastAPI) | 앱 계층 | O |
| Backend(Java, Spring) | 앱 계층 | O |
| Frontend(TypeScript, React) | 앱 계층 | X |
| RDB (PostgreSQL) | 데이터 계층 | X |
| In-memory (Redis) | 데이터 계층 | X |
| Message Queue (Kafka) | 데이터 계층 | X |
| Vector DB (Qdrant) | 데이터 계층 | O (예외) |
| Search (OpenSearch) | 데이터 계층 | X |

## 3.2 앱 계층

- 컨테이너화 선택 여부별 이유와 각 서비스별 설계 방향

## 3.3 데이터 계층

- 선택 이유 (팀 제약, 운영 복잡도)

---

# **4. Docker 이미지 설계**

## **4.1 베이스 이미지 선택**

CI/CD 파이프라인에서 아티팩트가 이미 생성된 상태라면, **Dockerfile의 역할은 단순히 아티팩트를 실행 환경에 주입**.

따라서, 빌드 도구가 포함된 베이스 이미지는 불필요하며, **최소한의 런타임 환경만 선택**.

> 각 런타임 버전은 기술 스팩이 정해지면 추후 변경
> 

**Backend (Spring Boot)**

| **구성 요소** | **설명** | **크기** |
| --- | --- | --- |
| **CI 산출물** | **`app.jar`** (컴파일 완료) | 50-150MB |
| **필요 베이스 이미지** | **`eclipse-temurin:21-jre-alpine`** (JRE만) | ~114MB |
| **빌드 도구 제거** | Maven/Gradle 이미지 불필요 | -500MB |
| **최종 이미지 크기** | JRE + JAR | 150-250MB |
| **축소 비율** | 기존 Dockerfile 대비 | **62-75% 감소** |

**비교:**

- 기본 Dockerfile (빌드 포함): 700MB 이상
- 아티팩트 기반 Dockerfile: JAR 직접 주입 → 114MB

**Frontend (Next.js)**

Next.js 애플리케이션에서 CI는 **`npm run build`** 또는 **`next build`**로 컴파일된 **build/ 디렉토리**를 생성.

| 구성 요소 | 설명 | 크기 |
| --- | --- | --- |
| **CI 산출물** | **build/** + **public/** (빌드 완료) | **100-200MB** |
| **필요 베이스 이미지** | **node:20-alpine** (서버 실행용) | **~200MB** |
| **빌드 도구 제거** | node:20 전체 이미지 불필요 | **-950MB** |
| **최종 이미지 크기 (Node 서버)** | Node.js + 빌드 결과물 | **80-150MB** |
| **축소 비율** | 기존 Dockerfile 대비 | **86-90% 감소** |

**AI Service (Python)**

Python 애플리케이션에서 CI는 **requirements.txt와 소스 코드**를 준비한 상태로 아티팩트를 생성합니다. Docker 단계에서는 **pip install을 다시 실행**하여 최종 환경을 구성합니다.

## **4.2 이미지 레이어 최적화**

변경 빈도에 따른 레이어 순서 조정과 RUN 명령어 통합. 캐시 재사용률을 끌어올려 CI/CD 배포 속도를 극대화.

**레이어 순서 최적화 (변경 빈도 기준)**

변경 빈도가 낮은 명령어(FROM, 사용자 생성)를 위쪽에, 변경 빈도가 높은 명령어(COPY 빌드 결과물)를 아래쪽에 배치.

**이유**: Docker는 명령어가 변경되면 해당 레이어부터 모든 하위 레이어를 재빌드. 빌드 결과물이 가장 자주 변경되므로, 이를 아래쪽에 배치해 기본 설정 레이어의 캐시를 보존.

**RUN 명령어 통합 (레이어 수 최소화)**

여러 RUN 명령어를 하나의 RUN 명령어로 통합. 예를 들어, 사용자 그룹 생성, 사용자 추가, 파일 소유권 변경을 && 연산자로 하나의 RUN 블록으로 만듦.

**이유**: 각 RUN 명령어는 새로운 Docker 레이어를 생성하므로, 레이어 수가 많아지면 이미지 크기가 증가하고 빌드 시간이 길어짐.

**BuildKit 외부 캐시 활용**

Docker BuildKit을 활성화하고, 레지스트리에 캐시를 저장. CI/CD 파이프라인에서 cache-from과 cache-to 옵션을 설정해 이전 빌드의 캐시를 재사용.

**이유**: 전통 Docker는 로컬 캐시만 사용하므로, 다른 CI 에이전트나 서버에서는 캐시를 공유할 수 없음. BuildKit의 외부 캐시는 팀 전체에서 캐시를 공유.

**효과**:

- 첫 빌드: 정상 속도
- 두 번째 이상 빌드: 시간 단축

**.dockerignore를 통한 빌드 컨텍스트 최적화**

.dockerignore 파일에 git, node_modules, venv, 로그 파일 등을 제외.

**이유**: Docker 빌드는 빌드 컨텍스트(전체 소스 디렉토리)를 먼저 업로드하므로, 불필요한 파일이 많을수록 업로드 시간이 증가

## 4.3 이미지 보안

### 취약점 스캔

**핵심 이유**:

1. **공식 이미지도 위험** - 안전해 보이는 이미지도 보안 취약점이 많음
2. **배포 후 발견하면 늦음** - 이미 올라간 서비스는 바꾸기 어려움
3. **자동 차단** - 위험한 이미지는 배포 자체를 막음

**Trivy 선택 이유:**

| **도구** | **속도** | **비용** |
| --- | --- | --- |
| **Trivy** | **1초** | 무료 |
| Clair | **30분** | 무료 |
| Snyk | 5초 | **유료** |
| Grype | 20초 | 무료 |
1. **빠른 속도**: CI/CD 지연을 줄임
2. **정확성**: 거짓 경고 적음 → 불필요한 작업 줄임
3. **비용 절감**: 무료로 사용 가능
4. **편의성**: 한 줄 명령어만 추가하면 됨

**취약점 스캔 예시:**

```yaml
name: Build & Deploy
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Build Docker image
      run: docker build -t myapp .
    
    - name: Scan with Trivy
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: 'myapp'
        severity: 'HIGH,CRITICAL'
        exit-code: '1'
    
    - name: Push image
      run: docker push myregistry/myapp

```

### Non-Root 사용자 적용

모든 서비스는 **non-root 사용자**로 실행해야 함

**예시:**

```docker

RUN addgroup -g 1000 appgroup && \
    adduser -u 1000 -G appgroup -s /sbin/nologin -D appuser && \
    chown -R appuser:appgroup /app

USER appuser
```

**보안 효과:**

- 컨테이너 침해 시에도 호스트 파일 시스템 수정 불가

## **4.4 Dockerfile 설계**

- Backend

```docker
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

COPY app.jar /app/app.jar

RUN addgroup -g 1000 appgroup && \
    adduser -u 1000 -G appgroup -s /sbin/nologin -D appuser && \
    chown -R appuser:appgroup /app

USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

- Frontend

```docker
FROM node:20-alpine

WORKDIR /app

COPY build/ /app/build/
COPY public/ /app/public/

RUN addgroup -g 1000 webgroup && \
    adduser -u 1000 -G webgroup -s /sbin/nologin -D webuser && \
    chown -R webuser:webgroup /app

USER webuser

EXPOSE 3000

CMD ["node", "server.js"]
```

- AI Service

```docker
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ /app/src/

RUN addgroup -g 1000 pygroup && \
    adduser -u 1000 -G pygroup -s /sbin/nologin -D pyuser && \
    chown -R pyuser:pygroup /app

USER pyuser

EXPOSE 8000

CMD ["python", "src/main.py"]
```

## **4.5 레지스트리 및 태깅 전략**

Q-Feed의 도커 레지스트리에는 FE/BE/AI 컨테이너 이미지가 저장되며, 특히 AI 이미지는 사용자 음성 처리와 꼬리 질문 생성의 핵심. **이미지 취약점이 발견되거나 배포 중 pull 실패가 발생하면 1순위(AI 피드백 퀄리티)가 무너지고, 2순위(이탈률 방지)에 큰 영향.**

그런데 레지스트리를 EC2에 Harbor로 직접 운영하면 이미지 스캔, rate limiting, HA 클러스터링, 저장소 GC, 접근 정책까지 팀이 모두 책임져야 하는 운영 부담이 발생.

그래서 Q-Feed는 **레지스트리를 ECR로 넘겨 자동 취약점 스캔, 무제한 pull throughput, 라이프사이클 GC, IAM 정책 관리**를 AWS에 위임하고, 팀은 서비스 가치에 직접 연결되는 핵심 업무에 집중하는 선택.

---

# **5. 클라우드 인프라 설계**

## **5.1 네트워크 아키텍처**

### **VPC 및 서브넷 구성**

초기에는 **전부 Single-AZ (AZ-a)**로 배치한다.

| 서브넷 | AZ 배치 | 배치 서비스 |
| --- | --- | --- |
| Public Subnet | AZ-a | ALB, NAT Gateway |
| Private Subnet (App) | AZ-a | Backend, AI Service, Qdrant |
| Private Subnet (Data) | AZ-a | RDS, ElastiCache, MSK, OpenSearch |

### **Single-AZ 선택 근거**

| 근거 | 설명 |
| --- | --- |
| 일관성 | EC2만 Multi-AZ로 해도 RDS/NAT가 Single이면 AZ 장애 시 무의미 |
| 비용 | AZ 간 데이터 전송 비용 없음 |
| 단순함 | 모든 컴포넌트가 AZ-a에 있어 디버깅 용이 |

### **컴포넌트별 AZ 설계**

| 컴포넌트 | 초기 | 전환 후 | 전환 여부 |
| --- | --- | --- | --- |
| ALB | AZ-a | AZ-a, AZ-c | O (조건부) |
| Backend | AZ-a | AZ-a, AZ-c | O (조건부) |
| AI Service | AZ-a | AZ-a, AZ-c | O (조건부) |
| NAT Gateway | AZ-a | AZ-a, AZ-c | O (조건부) |
| RDS | AZ-a (Single-AZ) | AZ-a, AZ-c (Multi-AZ) | O (조건부) |
| ElastiCache | AZ-a | AZ-a | X (유지) |
| Qdrant | AZ-a | AZ-a | X (유지) |
| OpenSearch | AZ-a | AZ-a | X (유지) |
| MSK | Multi-AZ (기본) | - | - |

### **Single-AZ 유지 컴포넌트 근거**

| 컴포넌트 | 장애 시 영향 | 면접 즉시 중단? |
| --- | --- | --- |
| ElastiCache | 캐시 미스 → DB fallback, 토큰 갱신 실패 | X (성능 저하) |
| Qdrant | RAG 검색 실패 → 꼬리질문 품질 저하 | X (품질 저하) |
| OpenSearch | 문제은행 검색 불가 → 새 면접 연습 시작 어려움 | X (진입 경험 저하) |
| RDS | 데이터 읽기/쓰기 불가 | O (즉시 중단) |

> 면접 즉시 중단이 아닌 컴포넌트는 Single-AZ로 유지하여 비용/복잡도 절감. 
OpenSearch 장애 시 진행 중인 면접은 영향 없음. 새 면접 시작(문제 선택) 단계에서만 영향이 있으며, 이는 RDB fallback 처리 등을 통해 보완 가능.
> 

### **Multi-AZ 전환 기준**

전부 Single-AZ로 시작하고, 아래 조건 중 하나 충족 시 **EC2 + RDS + NAT Gateway 동시 전환**:

| 기준 | 임계값 | 이유 |
| --- | --- | --- |
| 유료 구독자 수 | 70명 이상 | 월 매출이 Multi-AZ 추가 비용 충분히 커버 |
| 피크 동시 접속 | 300명 이상 | 장애 시 영향 범위 확대 |
| 장애 경험 | 1회 발생 | 실제 리스크 체감 후 즉시 전환 |

**동시 전환 이유:** EC2만 Multi-AZ로 분산해도 RDS/NAT가 Single-AZ면 AZ 장애 시 서비스 불가. 일관되게 전환해야 의미 있음.

> 전환은 다운타임 없이 가능:
> 
> - EC2: ASG 서브넷 추가
> - RDS: Multi-AZ 활성화 (백그라운드 동기화)
> - NAT: AZ-c에 NAT Gateway 추가 + 라우팅 테이블 수정

## **5.2 인프라 구성 요소**

### **NAT Gateway**

| 선택지 | 월 비용 (서울 리전) | 장애 시 영향 |
| --- | --- | --- |
| NAT Gateway | ~$43 + 데이터 처리 비용 | AWS 관리, 고가용성 |
| NAT Instance (t3.nano) | ~$4 | 직접 관리, 장애 시 LLM API 호출 불가 → 면접 중단 |

**선택: NAT Gateway**

비용 상세 (서울 리전 ap-northeast-2):

- NAT Gateway: $0.059/시간 × 730시간 = $43.07/월 + $0.059/GB 처리
- NAT Instance: $0.0053/시간 × 730시간 = $3.87/월

비용 논리:

- 차이: ~$39/월 (데이터 처리 비용 제외)
- 구독료: 9,900원 ≈ $7/월
- NAT Instance 장애로 **6명 이상 이탈** 시 NAT Gateway가 더 경제적
- 고객 이탈은 영구적 (LTV 손실), NAT Gateway 비용은 고정

> 1순위(면접 경험 신뢰성)에 직접 영향을 주는 컴포넌트는 비용보다 안정성 우선.
> 

### **로드밸런서**

- ALB 구성 및 타겟 그룹
- 헬스체크 설정
- Connection Draining
- ACM 인증서 연결 (HTTPS)

### **인스턴스 구성**

| 서비스 | AZ 배치 | 인스턴스 수 | ASG 설정 |
| --- | --- | --- | --- |
| Backend | AZ-a | 2 | min=2, max=2, desired=2 |
| AI Service | AZ-a | 2 | min=2, max=2, desired=2 |
| Qdrant | AZ-a | 1 | 고정 (ASG 미적용) |

> Multi-AZ 전환 시 ASG 서브넷에 AZ-c 추가하여 분산 배치.
> 

### **컨테이너 구성**

**배치 전략**

| 인스턴스 그룹 | 컨테이너 | 배치 근거 |
| --- | --- | --- |
| Backend | backend-api | API 부하 독립 대응 |
| AI Service | ai-service | LLM 호출 부하 독립 대응, 스케일 아웃 필요 |
| Qdrant | qdrant | AI Service 인스턴스들이 공유, 데이터 일관성 확보 |

> AI Service는 동시 10세션 한계로 스케일 아웃이 필요하며, 여러 AI Service 인스턴스가 하나의 Qdrant를 공유해야 하므로 분리 배치한다.
> 

**역할 및 통신**

| 컨테이너 | 역할 | 포트 | 통신 대상 |
| --- | --- | --- | --- |
| backend-api |  |  | ai-service, RDS, Redis, Kafka |
| ai-service |  |  | qdrant, LLM API (외부) |
| qdrant |  |  | ai-service (네트워크) |

## **5.3 성능 한계 및 장애 대응**

### **예상 동시 사용자**

| 컨테이너 | 단일 인스턴스 기준 | 병목 요인 |
| --- | --- | --- |
| backend-api | 동시 ~100 요청 | DB 커넥션 풀, 스레드 풀 |
| ai-service | 동시 ~10 세션 | LLM API 응답 대기 (평균 5~15초) |

> 실전모드 기준 피크 160명 동시 접속 시, AI Service가 병목. 단일 인스턴스로는 한계.
> 

### **장애 예상 지점**

| 장애 지점 | 발생 조건 | 사용자 영향 | 대응 방안 |
| --- | --- | --- | --- |
| AI Service 과부하 | 동시 세션 > 10 | 응답 지연 → 면접 흐름 끊김 | 헬스체크 + 재시작 |
| Backend 메모리 누수 | 장시간 운영 | 점진적 성능 저하 | 헬스체크 + 재시작 |
| Qdrant 디스크 부족 | 벡터 데이터 누적 | 검색 실패 | 볼륨 모니터링 (수동) |
| 컨테이너 간 네트워크 단절 | Docker 네트워크 이상 | 서비스 전체 장애 | 컨테이너 재시작 |

### **본 설계 범위 내 대응**

- **헬스체크 설정**: 각 컨테이너의 `/health` 엔드포인트 확인
- **재시작 정책**: `restart: unless-stopped` 또는 `on-failure`
- **로그 수집**: 장애 원인 파악을 위한 컨테이너 로그 유지
- **멀티 인스턴스**: 서비스별 고정 수 인스턴스로 가용성 확보

> Auto Scaling 정책(트래픽 기반 동적 스케일링)은 현재 설계에서 적용하지 않음.
> 

## **5.4 전체 구성도**

![image.png](%5B2%EC%B0%A8-%ED%86%B5%EA%B3%BC%5D%204%EB%8B%A8%EA%B3%84%20Docker%20%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94%20%EB%B0%B0%ED%8F%AC%20%EC%84%A4%EA%B3%84/image.png)

```mermaid
flowchart TB
    subgraph Global["Global / Edge Services"]
        User["사용자"]
        Route53["Route53 (DNS)"]
        CloudFront["CloudFront (CDN)"]
    end

    subgraph VPC["VPC"]
        subgraph AZa["AZ-a (Single-AZ)"]
            subgraph PublicA["Public Subnet"]
                ALB["ALB"]
                NAT["NAT Gateway"]
            end

            subgraph PrivateAppA["Private Subnet - App"]
                BE1["Backend #1\n(Docker)"]
                BE2["Backend #2\n(Docker)"]
                AI1["AI Service #1\n(Docker)"]
                AI2["AI Service #2\n(Docker)"]
                QD["Qdrant\n(Docker)"]
            end

            subgraph PrivateDataA["Private Subnet - Data"]
                RDS["RDS\n(PostgreSQL)"]
                Redis["ElastiCache\n(Redis)"]
                OpenSearch["OpenSearch"]
            end
        end

        subgraph MultiAZ["Multi-AZ"]
            MSK["MSK\n(Kafka)"]
        end
    end

    subgraph External["External Services"]
        LLM["LLM API\n(OpenAI/Claude)"]
    end

    User --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> BE1
    ALB --> BE2

    BE1 --> AI1
    BE2 --> AI2
    BE1 --> RDS
    BE2 --> RDS
    BE1 --> Redis
    BE2 --> Redis
    BE1 --> MSK
    BE2 --> MSK
    BE1 --> OpenSearch
    BE2 --> OpenSearch

    AI1 --> QD
    AI2 --> QD
    AI1 -.-> NAT
    AI2 -.-> NAT
    NAT --> LLM

```

### **구성 요약**

| 계층 | AZ | 컴포넌트 | 비고 |
| --- | --- | --- | --- |
| 글로벌 | - | Route53 | DNS, 도메인 → CloudFront 매핑 |
| 엣지 | - | CloudFront | CDN, Frontend 정적 파일 서빙, ACM 인증서 사용 |
| Public | AZ-a | ALB, NAT Gateway | 외부 트래픽 진입점, ALB는 ACM 인증서 사용 |
| App | AZ-a | Backend ×2, AI Service ×2, Qdrant | 멀티 인스턴스로 가용성 확보 |
| Data | AZ-a | RDS, ElastiCache, OpenSearch | Single-AZ, 조건 충족 시 RDS Multi-AZ 전환 |
| Data | Multi-AZ | MSK | 기본 Multi-AZ 필수 |

> ACM(AWS Certificate Manager)은 CloudFront와 ALB에 SSL/TLS 인증서를 제공한다. 트래픽이 통과하는 서비스가 아니므로 다이어그램에서는 생략.
> 

> 참고: MSK는 AWS 기본 설정상 Multi-AZ로 구성되지만, 초기에는 broker 수를 최소화하여 비용 최적화 가능.
> 

### **트래픽 흐름**

**연습모드**

```mermaid
flowchart LR
    subgraph Practice["연습모드 흐름"]
        direction LR
        U1["사용자"] --> R53a["Route53"] --> CF1["CloudFront"] --> ALB1["ALB"] --> BE1["Backend"]
        BE1 --> OS["OpenSearch\n(문제은행 검색)"]
        BE1 --> AI1["AI Service"]
        AI1 --> LLM1["LLM API"]
    end

```

- 문제은행에서 문제 검색 후 선택
- 단일 질문/답변에 대한 피드백 제공
- 꼬리질문 없음

**실전모드**

```mermaid
flowchart LR
    subgraph Real["실전모드 흐름"]
        direction LR
        U2["사용자"] --> R53b["Route53"] --> CF2["CloudFront"] --> ALB2["ALB"] --> BE2["Backend"]
        BE2 --> AI2["AI Service"]
        AI2 --> QD2["Qdrant\n(RAG)"]
        AI2 --> LLM2["LLM API"]
    end

```

- 평균 26분 연속 면접 세션
- RAG 기반 꼬리질문 생성
- 세션 연속성이 핵심 품질 지표

**데이터 흐름**

```mermaid
flowchart LR
    subgraph Data["데이터 흐름"]
        direction LR
        BE2["Backend"] --> RDS1["RDS"]
        BE2 --> Redis1["Redis"]
        BE2 --> MSK1["Kafka"]
        BE2 --> OS["OpenSearch"]
        BE2 --> AI2["AI Service"]
        AI2 --> QD2["Qdrant"]
    end
```

---

# **6. 배포 전략**

## **6.1 배포 절차**

```
[기존]
GitHub Actions → 빌드 → SCP → deploy.sh → 헬스체크

[Docker 도입 후]
GitHub Actions → 빌드 → 이미지 빌드 → ECR Push → docker pull → 컨테이너 실행 → 헬스체크
```

## **6.2 무중단 배포**

- Rolling Update 기반
- ASG Instance Refresh 활용
- ALB 헬스체크 통과 시 트래픽 유입
- Connection Draining으로 진행 중 요청 보호

## **6.3 롤백 전략**

| 항목 | 내용 |
| --- | --- |
| 롤백 단위 | 컨테이너 이미지 (서비스별 독립 롤백 가능) |
| 롤백 방식 | 이전 이미지 태그로 컨테이너 재실행 |
| 롤백 절차 | docker stop → docker run (이전 태그) → 헬스체크 |
| 롤백 소요 시간 | ~1분 |

---

# **7. 설계 요약**

| 구분 | 선택 | 근거 |
| --- | --- | --- |
| Docker 도입 목적 | 환경 고정 + 신뢰할 수 있는 재시작 | 면접 흐름 유지 |
| 컨테이너화 대상 | 앱 계층 (Backend, AI, Qdrant) |  |
| Managed Service | 데이터 계층 (RDS, Redis, MSK, OpenSearch) | 팀 제약 |
| 이미지 레지스트리 | ECR |  |

---

# **부록**

## **A. 향후 확장 고려사항**

> 본 문서 범위 외 내용.
> 

| 주제 | 내용 |
| --- | --- |
| Auto Scaling | 트래픽 기반 동적 스케일링 정책 |
| 오케스트레이션 | ECS / EKS 전환 검토 |
| 모니터링 | CloudWatch 대시보드, 알림 설정 |
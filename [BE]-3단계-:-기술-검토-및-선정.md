## Java Runtime 선택

### 1. 결정 기준

현재 서비스의 Java 버전 선택은 단순히 “가장 최신”이나 “가장 안정적”인 기준이 아니라, 운영 안정성 + Spring 생태계 정합성 + 향후 비동기/고동시성 확장 가능성을 종합해 결정한다.

- 장기 운영 전제  
  - LTS 기반 장기간 보안 패치 / 버그 수정
- 운영 안정성  
  - JVM / GC 안정성, 운영 레퍼런스, 장애 대응 사례
- 비동기 · 동시성 확장 가능성  
  - 메시지 큐, 알림 fan-out, AI 비동기 처리 구조 대응 가능 여부
- 라이브러리 호환성  
  - Redis, Kafka, RabbitMQ, Observability 스택과의 지속적 정합성

---

### 2. 서비스 기술 성격

본 서비스는 다음 성격을 동시에 가진다.

- 인증/인가 도메인 → 보안 안정성, 요청 컨텍스트 전달  
- 미디어/STT → 비동기, 파일 I/O  
- AI 평가 → 비동기, 병렬 작업  
- 워크플로우 → 상태 모델링, 분기 안정성  
- 알림/푸시 → 고동시성, 이벤트 중심 구조, fan-out 처리  

따라서 Java 런타임은 다음 능력을 가져야 한다.

- 고동시성 I/O 구조로 확장 가능  
- fan-out / 병렬 작업 구조적 제어 가능  
- 상태 / 이벤트 중심 도메인 표현력  
- 장기 운영 안정성  

---

### 3. LTS 후보군 선정

본 서비스는 실험 목적이 아닌 운영 전제 서비스이므로, Java 버전은 LTS만 고려한다.

#### Oracle 공식 LTS 지원 일정

| 버전 | 출시 | 지원 종료 |
|------|------|-------------|
| Java 8  | 2014.03 | 2030.12 |
| Java 11 | 2018.09 | 2032.01 |
| Java 17 | 2021.09 | 2029.09 |
| Java 21 | 2023.09 | 2031.09 |
| Java 25 | 2025.09 | 2033.09 |

#### 후보군

- 후보지 A: Java 8 LTS  
- 후보지 B: Java 11 LTS  
- 후보지 C: Java 17 LTS  
- 후보지 D: Java 21 LTS  
- 후보지 E: Java 25 LTS  

---

## 4. 후보지별 분석

---

### 후보지 A: Java 8 LTS

#### 핵심 기능
- Lambda / Stream / Optional / java.time

#### 장점 (의미 있는 시나리오)

- Java 8 기반 레거시 시스템이 존재하고  
- 기존 JAR, WAS 설정, 라이브러리를 수정 없이 유지 운영해야 하는 경우

#### 단점

- Spring Boot 3 사용 불가 (Jakarta, 최신 Security 구조 사용 불가)  
- 최신 JWT 인증 구조 적용 불가  
- Record 미지원 → AI 피드백 이벤트, 알림 이벤트, 메시지 DTO 증가 시 보일러플레이트 폭증  
- 불변 이벤트 모델링에 구조적 불리함  

#### 결론

- 기존 서비스 유지에는 의미 있음  
- 신규 + 고도화 전제 서비스에는 시작부터 기술 부채

---

### 후보지 B: Java 11 LTS

#### 핵심 기능

- 표준 HTTP Client  
- 컨테이너 인식, GC/런타임 안정성 개선  

#### 장점

- Java 8 → 17 이상으로 가기 위한 중간 단계

#### 단점

- Spring Boot 3 사용 불가  
- Jakarta, 최신 OAuth2/Security 구조 적용 불가  
- 결국 Java 17+ 재마이그레이션 전제  

---

### 후보지 C: Java 17 LTS

#### 핵심 기능

- record / sealed class / pattern matching

#### 장점

- Spring Boot 3 정식 사용  
- OAuth2 Resource Server, 최신 Security 구조 가능  
- Record 기반 불변 이벤트/DTO 모델링 가능  

#### 단점

- SSE 증가 → 플랫폼 스레드 부담 증가  
- AI 워커/알림 워커 증가 → 스레드풀/큐 지속 튜닝 필요  

#### 결론

- 안정적인 최소선  
- 실시간·비동기 고도화 전제 서비스에는 한계 존재

---

### 후보지 D: Java 21 LTS

#### 핵심 기능

- Virtual Threads (Project Loom)  
- Structured Concurrency  
- Scoped Values  

#### 장점

- SSE 고도화: 수천 연결을 스레드 고갈 없이 처리  
- AI 비동기 워커: 병렬 작업 구조적 관리  
- fan-out 구조 안정성: I/O 작업 증가할수록 효과 누적  

#### 단점

- Virtual Thread 적용 가이드 필요  
- 모니터링/장애 분석 방식 정립 필요  

#### 결론

- 현재 시점에서 안정성 + 확장성 균형 최적

---

### 후보지 E: Java 25 LTS

#### 핵심 기능

- Generational Shenandoah GC  
- JVM 워밍업/AOT 개선  
- JVM 전반 성능 개선 누적  

#### 장점

- 가장 긴 LTS 지원 기간  
- 장기 JVM 고정 전략에 유리  

#### 단점

- 운영 도구/APM/플랫폼 호환성 선검증 필수  
- 초기 서비스 단계에서 21 대비 체감 이점 제한적  

---

## 5. 요구사항 정합성 기준 평가

서비스가 JVM에서 실제로 필요한 요소

- LTS 기반 안정성  
- Spring Boot 3 생태계 정합성  
- 메시지 큐/캐시/AI 연계 확장성  
- 동시성 구조 확장 여지  
- 운영 리스크 최소화  

---

## ✅ 6. 최종 선택

### Java 21 LTS

우리 서비스는 실전 모드 세션 기반 서비스, AI 피드백 비동기 처리, 실시간 알림 고도화를 전제로 한다.

따라서 현재 시점에서 안정성과 미래 확장성을 가장 균형 있게 만족하는  
Java 21 LTS를 우리 서비스의 표준 JVM 버전으로 선택한다.

#### 운영 원칙

- Virtual Thread는 실시간·비동기 영역부터 제한 도입  
- JPA/CPU bound 영역은 기존 스레드 모델 유지  
- 병목 지점 중심 점진 확대  


---
## 🌱 Spring Boot 버전 선택 (우리 서비스)

### 1. 결정 기준

Spring Boot 버전 선택은 단순히 “가장 많이 쓰이는 버전”이 아니라, 다음 기준을 종합해 결정한다.

- 장기 운영 가능성  
  - 보안 패치, 생태계 유지, 향후 업그레이드 경로
- Spring 생태계 정합성  
  - Spring Security, Data, Cloud, Observability 스택과의 호환성
- Java Runtime 선택과의 일관성  
  - Java 21 LTS 기반 구조를 온전히 활용 가능한지
- 아키텍처 확장성  
  - 비동기, 고동시성, 이벤트 기반 구조와의 적합성
- 운영 및 관측 가능성  
  - Actuator, Micrometer, OpenTelemetry 연계 성숙도

---

### 2. 우리 서비스의 프레임워크 요구사항

우리 서비스는 다음 특성을 가진다.

- OAuth2/JWT 기반 인증/인가
- SSE 기반 실시간 알림
- AI 평가 비동기 파이프라인
- 메시지 큐 + fan-out 구조
- 상태 중심 워크플로우
- 장기 운영 전제 서비스

따라서 Spring Boot는 다음 능력을 제공해야 한다.

- 최신 Spring Security 아키텍처 지원
- Jakarta EE 기반 최신 표준 스택
- 비동기/동시성 구조 확장에 유리한 기반
- Observability 기본 내장
- Java 21 LTS와 구조적으로 정합

---

## 3. 메이저 버전 후보군

- 후보지 A: Spring Boot 2.x  
- 후보지 B: Spring Boot 3.x  
- 후보지 C: Spring Boot 4.x (차세대)

---

## 4. 메이저 버전 비교

---

### 후보지 A: Spring Boot 2.x

#### 핵심 특징

- Java EE (javax.*) 기반
- Spring Framework 5.x
- 장기간 실무 검증 완료

#### 장점

- 레퍼런스 풍부
- 레거시 시스템과 호환성 우수
- 안정성 검증 충분

#### 한계

- Jakarta EE 미지원
- Spring Framework 6.x 미사용
- Java 21 기반 최신 구조와 불일치
- 최신 Spring Security / Observability 구조와 괴리 발생

#### 우리 서비스 관점

- Java 21 기반 구조 선택과 근본적으로 어긋남
- 향후 Spring 생태계 업그레이드 시 대규모 전환 필수

#### 결론

- 기존 서비스 유지에는 적합  
- 신규 + 고도화 전제 서비스에는 구조적 한계가 명확

---

### 후보지 B: Spring Boot 3.x

#### 핵심 특징

- Jakarta EE 9+ 기반
- Spring Framework 6.x
- Java 17+ 이상 필수
- 최신 Spring Security / Data / Observability 구조

#### 장점

- Java 21 LTS와 구조적으로 완전 정합
- OAuth2 Resource Server, 최신 Security 모델 기본 지원
- Micrometer / OpenTelemetry 내장
- Reactive / Virtual Thread / 비동기 확장 구조 수용
- 향후 Spring Cloud, AI, Observability 스택의 기준 버전

#### 우리 서비스 관점

- JWT 인증/인가 구조와 정합
- SSE, 비동기 워커, fan-out 구조 확장에 적합
- 장기 운영 전제 구조에 가장 부합

#### 결론

- **우리 서비스의 기술 성격과 가장 일치하는 메이저 버전**

---

### 후보지 C: Spring Boot 4.x

#### 포지션

- 차세대 메이저 버전
- 추가적인 Java 버전 상향, 내부 구조 변화 가능성 존재

#### 한계

- 생태계 안정화 전 단계
- 서드파티 라이브러리 호환성 불확실
- 운영 레퍼런스 부족

#### 결론

- 기술 검증 목적에는 의미
- 초기 운영 서비스의 표준 선택지로는 리스크 과다

---

## 5. 메이저 버전 결정

### ✅ Spring Boot 3.x 선택

이유:

- Java 21 LTS 기반 구조와 정합
- 최신 Spring 생태계의 기준선
- 보안, 비동기, 관측, 확장성 측면에서 가장 안정적인 선택
- 향후 업그레이드 경로가 명확

---

## 6. Spring Boot 3.x 내 버전 선택

Spring Boot 3.x는 지속적으로 기능 개선과 안정화가 진행되고 있으며,  
우리 서비스는 그 중 **운영 안정성과 최신 구조가 균형 잡힌 버전**을 선택한다.

### 선택지

- 초기 3.0~3.2 계열 → 전환기, 안정성 보강 단계  
- 중기 3.3~3.4 계열 → Jakarta/Security/Observability 안정화  
- 최신 3.5 계열 → Java 21 친화, 동시성/관측/보안 스택 성숙

---

## 7. Spring Boot 3.5 선택 근거

### 1) Java 21 + 동시성 구조 정합성

- Virtual Thread, Structured Concurrency 사용 시
- 최신 Tomcat/Netty/Servlet 컨테이너 튜닝 반영
- 비동기/SSE/대량 연결 구조에 유리

---

### 2) Spring Security 구조 성숙

- OAuth2 Resource Server 안정화
- JWT 처리 파이프라인 개선
- FilterChain, CORS/CSRF 정책 구성 표준화

→ 인증/인가가 핵심인 우리 서비스와 직접 연관

---

### 3) Observability / 운영 친화성

- Actuator / Micrometer / OpenTelemetry 연계 성숙
- 메트릭, 트레이싱, 헬스체크 기본 내장 구조 강화

→ AI 평가, 워커, 알림 fan-out 구조에서 운영 리스크 감소

---

### 4) 생태계 기준선

- Spring Cloud, Data, Messaging 계열의 기준 버전
- Kafka, Redis, R2DBC, WebSocket, SSE 연계 안정

→ 메시지 기반 구조 확장에 유리

---

## 8. ✅ 최종 결론

우리 서비스는 실시간 알림, AI 비동기 처리, 메시지 기반 fan-out 구조를 전제로 한다.

이는 단순 CRUD 서버가 아니라,  
“장기 운영되는 고동시성·비동기 서비스 프레임워크”를 요구한다.

따라서 Jakarta EE 기반 최신 생태계, Java 21 정합성,  
운영 도구 성숙도가 모두 균형 잡힌

Spring Boot 3.x 중 **Spring Boot 3.5를 표준 프레임워크 버전으로 선택한다.**

---

### 운영 원칙

- Spring Boot 메이저 업그레이드는 서비스 수명 주기 기준 검토
- 마이너/패치 버전은 보안 패치 중심 주기적 반영
- Spring Cloud / Security / Data 스택과 동기화 유지

---

## DB (MySQL vs PostgreSQL)

- DB는 **캐시/메시지 큐의 보조 수단이 아니라, 최종 정합성(Source of Truth)** 역할을 한다.
- 단순 CRUD 성능보다 **격리 수준, 트랜잭션 의미론, 데이터 모델 표현력**이 중요하다.

---

### 1) 공지 발행 시 Repeatable Read 필요

**`요구사항을 실제 상황으로 풀면`**

- 관리자가 “공지 발행” 버튼을 누른다.
- 발행 트랜잭션 안에서 공지 본문 조회, 대상 사용자 범위 계산, 알림 이벤트 생성 이 과정 중 **다른 트랜잭션에서 공지가 수정/삭제되면 안 됨**.

> “이 트랜잭션 안에서는 같은 SELECT 결과가 항상 동일해야 한다”
> 
> 
> → **Repeatable Read가 ‘의도대로’ 동작해야 함**
> 

**`MySQL에서의 실제 의미`**

- MySQL(InnoDB)의 Repeatable Read는 **Next-Key Lock** 기반
- SELECT 범위에 따라 **불필요한 갭 락이 걸릴 수 있고** 공지 테이블에 대한 다른 쓰기 작업이 **예상보다 많이 막힐 수 있음**
- “읽기 일관성”과 “동시성”이 강하게 엮여 있음

**`PostgreSQL에서의 실제 의미`**

- PostgreSQL의 Repeatable Read는 **MVCC 스냅샷 기반**
- 읽기는 쓰기를 거의 막지 않고 같은 트랜잭션 안에서 **논리적으로 안정적인 스냅샷 보장**

**`판단`**

- “공지 발행은 자주 일어나지 않지만, 논리적 안정성은 매우 중요”
- **PostgreSQL의 Repeatable Read가 요구사항에 더 직관적으로 부합**

---

### 2) 계층형 테이블 존재 (Nested Sets), INSERT 많고 UPDATE 없음

**`요구사항을 실제 구조로 풀면`**

- 질문 / 꼬리 질문 / 추가 질문이 **트리 구조**
- Nested Sets 모델 사용
- 특징:
    - INSERT 시 좌우 값 계산 필요
    - UPDATE는 거의 없음
    - SELECT는 매우 많음

**`MySQL에서의 실제 동작`**

- Nested Sets INSERT → 범위 UPDATE가 발생 → InnoDB 특성상 **갭 락 + 범위 락** 발생 가능
- 동시 INSERT가 많아질수록 → 락 경합이 커질 수 있음

**`PostgreSQL에서의 실제 동작`**

- MVCC 기반 UPDATE
- 범위 UPDATE라도:
    - 읽기와의 충돌이 상대적으로 적음
- 트리 조회(서브트리, 경로 조회)에서 **쿼리 플래너가 비교적 예측 가능**

**`판단`**

- “INSERT가 많고 UPDATE는 거의 없음”이라는 조건에서
- **PostgreSQL이 Nested Sets 패턴에 더 안정적**

---

### 3) 꼬리 질문 생성 시 AI 비동기 정책 사용

**`요구사항을 실제 흐름으로 풀면`**

- 사용자 답변 저장
- AI 서버에 비동기 요청
- 결과를 나중에 DB에 반영
- 재시도 / 중복 방지 필요

> 같은 answer_id에 대해 꼬리 질문은 ‘한 번만’ 생성되어야 함
> 

**`MySQL에서의 접근`**

- UNIQUE 제약 + INSERT … ON DUPLICATE KEY UPDATE
- 가능은 하지만:
    - 복합 키가 늘어날수록 쿼리 가독성/의도가 흐려짐
    - “이게 insert였는지 update였는지” 분기 처리가 애매

**`PostgreSQL에서의 접근`**

- INSERT … ON CONFLICT DO NOTHING / DO UPDATE
- RETURNING 절로:
    - “이번 요청이 실제로 반영되었는지” 즉시 판단 가능
- 비동기 워커에서 **멱등성 구현이 매우 직관적**

**`판단`**

- AI 비동기 + 재시도 구조에서는 **PostgreSQL의 upsert 의미론이 더 명확**

---

### 4) 캐시 / MQ에서 정합성의 요소로 DB 사용

**`요구사항을 실제 아키텍처로 풀면`**

- Redis / MQ(Kafka 등)는 **성능과 비동기를 담당**
- 단, “중복 알림 발송 금지”, “AI 작업은 한 번만 실행”
- 최종 판단은 **DB의 제약 조건과 트랜잭션**이 맡음

**`MySQL에서의 현실`**

- 가능은 함, **하지만:** 락 경합이 늘어나면 “정합성은 지켰는데 처리량이 떨어지는” 상황이 자주 발생

**`PostgreSQL에서의 현실`**

- UNIQUE + 트랜잭션 + MVCC 조합이 “정합성 체크용 DB”로 설계하기에 매우 자연스러움
    - 읽기/쓰기 충돌이 상대적으로 덜함

**`판단`**

- “DB를 마지막 방어선으로 사용”하는 구조에서는 **PostgreSQL 쪽이 설계 의도가 덜 왜곡됨**

---

### 5) 기능 요구사항에서 Upsert 존재

**`요구사항을 실제로 풀면`**

- 사용자 알림 설정, 학습 통계 요약, AI 결과 반영
    - 전부: “없으면 생성”, “있으면 갱신”

**`MySQL의 Upsert`**

- `INSERT ... ON DUPLICATE KEY UPDATE`
- 단점:
    - “중복 키”라는 기술적 표현이 쿼리 의미를 지배
    - 비즈니스 의미(충돌 처리)가 SQL에서 잘 드러나지 않음

**`PostgreSQL의 Upsert`**

- `ON CONFLICT (key) DO UPDATE` 충돌 대상이 **명시적** `RETURNING`으로 결과 판단 가능

**`판단`**

- Upsert가 핵심 기능 요구사항이라면 **PostgreSQL이 더 읽기 쉬운 설계**를 제공

---

### 종합 비교 요약

| 기준 | MySQL | PostgreSQL |
| --- | --- | --- |
| Repeatable Read 의미론 | 락 영향 큼 | MVCC 기반, 안정적 |
| Nested Sets (INSERT 중심) | 락 경합 가능 | 비교적 안정 |
| AI 비동기 멱등성 | 가능하지만 번거로움 | 자연스러움 |
| DB를 정합성 기준으로 사용 | 락 튜닝 필요 | 설계 직관적 |
| Upsert 표현력 | 기술 중심 | 비즈니스 의미 중심 |

---

### 최종 결론

> 주어진 요구사항은 모두 **“DB를 단순 저장소가 아니라, 정합성과 비즈니스 규칙을 보장하는 핵심 컴포넌트로 사용”**하는 구조를 전제한다.
> 
> Repeatable Read의 의미적 안정성, Nested Sets 기반 계층 모델, AI 비동기 처리에서의 멱등성, 캐시/MQ 뒤에서의 최종 판단
> 
> 그리고 Upsert 중심의 기능 요구사항을 종합하면 → **PostgreSQL이 설계 의도를 가장 왜곡 없이 표현할 수 있는 선택지**다.

따라서 본 시스템에서는 **PostgreSQL**을 기본 DB로 선택한다.

 - (**MySQL**은 고성능 단순 CRUD 중심 시스템에는 여전히 적합하나, 본 요구사항과는 결이 다름)

---

## Caching (Redis vs Memcached)

QFeed의 “캐시” 요구는 단순 조회 성능 개선을 넘어서 **분산 환경에서의 상태/동시성**까지 일부 포함합니다.

- **Scale-out 환경**: 여러 애플리케이션 인스턴스가 동시에 같은 사용자 요청을 처리
- **TTL 기반 데이터**: 통계/최근 기록/단건 조회 캐시처럼 만료가 필요한 데이터가 많음
- **RTR(Refresh Token Rotation) 동시성 리스크**: refresh 요청이 겹치면 “발급 직후 폐기/재사용 감지” 같은 흐름이 꼬일 수 있음
- **(확장 가능성)**: 대기열/카운터/중복 방지 같은 “캐시 이상의 역할” 요구가 커질 수 있음

그래서 후보지는 다음 두 가지입니다.

- **후보지 A: Memcached**
- **후보지 B: Redis**

---

### 후보지 A: Memcached

Memcached는 “단순 Key-Value 캐시”로 접근하면 설계가 깔끔합니다.

**주 용도**

- 질문 단건 캐시(1시간)
- 태그 목록 캐시
- 통계/최근 기록 캐시(TTL)

**구현 모습**

- 캐시 키: `question:{id}`, `tags:all`, `stats:summary:{accountId}`
- 캐시 미스 → DB 조회 → 캐시 저장
- 만료되면 자연스럽게 재계산

**제약(요구사항 관점)**

- “분산락/원자적 상태 전이/큐 성격”을 캐시 계층에서 다루기 어렵고
- RTR 동시성 완충을 캐시가 직접 해결해주기보단 결국 **DB 락/앱 로직**에 더 의존하게 됩니다.

---

### 후보지 B: Redis

Redis는 캐시를 하면서도 필요하면 “상태/동시성”까지 같은 계층에서 다룰 여지를 줍니다.

**주 용도**

- Memcached가 맡는 캐시 역할은 동일하게 수행 가능
    - 추가로 “분산 상태” 보조 가능

**구현 모습(예시)**

- 캐시: Memcached와 동일 패턴(TTL)
- **동시성 완충(선택)**: refresh 폭주를 짧은 락으로 막는 형태
    - 예: `lock:refresh:{familyId}` 같은 키에 TTL을 주고 짧게 선점
- **카운터/집계 보조(선택)**: 통계 집계의 일부를 Redis에서 빠르게 누적 후 주기적으로 DB 반영(성장 단계)
- **중복 방지 보조(선택)**: 알림/작업의 dedupe 키를 TTL로 관리(성장 단계)

**의미**

- 처음에는 “캐시”로만 쓰고
- 필요해지는 순간에 “동시성/상태/대기열 성격”으로 확장할 수 있습니다.

---

요구사항과의 정합성을 기준으로 보면 이렇게 정리됩니다.

### QFeed가 정말로 필요한 것(지금 기준)

- TTL 캐시(통계/최근/단건/태그)
- Scale-out에서의 중앙 캐시
- RTR 동시성 이슈가 생길 가능성(“가능성”만으로도 운영 리스크가 큼)
- 알림/AI 비동기 확장 시 “중복/재시도/대기열” 고민이 따라옴

### 적합도 판단

- **Memcached**는 “캐시만” 필요하면 훌륭하지만 QFeed는 캐시를 넘어서는 지점(RTR/확장 비동기)에서 별도 장치가 계속 붙습니다.
- **Redis**는 “캐시 + (필요 시) 동시성/상태 보조”까지 같은 선택지 안에서 해결 경로를 제공합니다.

즉, **QFeed의 요구는 ‘단순 캐시 전용’보다는 ‘캐시+분산 상태 여지’에 더 가깝습니다.**

---

### ✅ 최종 선택: Redis

우리는 scale-out 환경에서 TTL 캐시가 필요하고 Auth의 RTR 특성상 동시성 문제가 운영 장애로 번질 수 있습니다. 또한 알림/AI 비동기 영역은 성장하면서 “중복 방지/재시도/대기열” 성격의 요구가 강해질 수 있습니다.

따라서 단순 캐시에 최적화된 Memcached보다 **캐시를 기반으로 출발하되 필요 시 분산 상태까지 확장 가능한 Redis가 요구사항에 더 가깝기 때문에 Redis를 선택합니다.**

## Message Queue (Kafka vs RabbitMQ vs AWS SQS)

QFeed의 비동기는 “작업을 늦게 처리한다” 수준이 아니라 **메시지의 성격이 2종으로 갈립니다.**

- **푸쉬 알림 발송**
    - 추가 요구: **중복 실행 방지**
    - 특성: fan-out(다수 사용자), 재시도, 지연 허용(최대 3분)
- **AI 꼬리질문 생성**
    - 추가 요구: 사용자 답변 기반 비동기 처리
    - 특성: 생성 이벤트가 **추후 DW(데이터 웨어하우스)로 흘러갈 가능성**(재처리/리플레이/분석)

그래서 MQ 후보지는 아래 3개로 정리됩니다.

- **후보 A: Kafka**
- **후보 B: RabbitMQ**
- **후보 C: Amazon SQS**

---

아래 후보군 선정은 “중복 방지(알림)”와 “DW 확장(꼬리질문)”을 가장 중요한 축으로 잡고 정리합니다.

---

### 후보 A: Kafka

### (1) 알림 “중복 실행 금지”

Kafka는 기본적으로 스트리밍 로그이며 **컨슈머가 재처리(재전달)될 수 있는 전제**가 있습니다. 따라서 알림은 **소비자 멱등성**으로 막는 구조가 안전합니다.

- Producer: `notification.dispatch.requested` 토픽에 이벤트 발행
- Consumer(Notifier):
    - DB에 `(account_id, noti_id)` **UNIQUE**로 `USER_NOTIFICATION` upsert
    - “insert 성공한 경우에만” push 발송
    - 이미 존재하면(중복) 발송 스킵 → **중복 실행 방지의 최종 방어는 DB**
- Kafka 자체도 producer 측 중복 방지는 “idempotent/transactional” 옵션으로 강화 가능
    - `enable.idempotence` / `transactional.id` 관련 설정이 Kafka 공식 문서에 명시돼 있습니다.

### (2) AI 꼬리질문 비동기 처리 구현

- Producer: `followup.requested` 이벤트 발행 (answer_id, depth, prompt_key 등)
- Worker: LLM 호출 → 결과 저장 → `followup.generated` 이벤트 발행
- 실패 재시도: 재시도 토픽 또는 DLQ 토픽으로 분기(운영 정책)

### (3) “추후 DW 확장”

Kafka는 **이벤트를 일정 기간 보관하고** 소비자가 필요하면 다시 읽어 **리플레이**하는 아키텍처가 자연스럽습니다.

- DW/ETL 파이프라인은 `followup.generated` 토픽을 그대로 구독(또는 CDC/싱크)
- “꼬리질문 생성 로그/품질 메트릭”을 재처리하기 좋음

> Kafka는 공식 문서에서 “exactly-once processing semantics” 지원을 언급하고, Streams에서 EOS를 명시합니다.
> 

---

### 후보 B: RabbitMQ

### (1) 알림 “중복 실행 금지”

RabbitMQ는 “작업 큐”로서 강력하지만 신뢰성 모델은 기본적으로 **ack 기반 at-least-once**입니다.

- Consumer는 작업 완료 후 ack
- ack 전에 장애가 나면 재전달되어 **중복 실행 가능** → 결국 멱등 처리가 필요

RabbitMQ 공식 문서에서도 ack 사용 시 “at least once” 보장을 설명합니다.

구현은 Kafka와 유사하게:

- `USER_NOTIFICATION` upsert(UNIQUE) 성공 시만 발송
- 중복이면 스킵 → “중복 방지의 최종 방어는 DB” 패턴은 동일
    

### (2) AI 꼬리질문 비동기 처리 구현

- 큐 1개(또는 라우팅 키)로 follow-up 작업 전달
- 워커 스케일링 쉬움
- DLX/DLQ로 실패 메시지 분리

### (3) “추후 DW 확장” 관점

RabbitMQ는 기본적으로 “메시지 전달”에 초점이 있고 Kafka처럼 “장기 보관 + 리플레이”를 자연스럽게 요구사항으로 가져가기엔 맞지 않습니다.

- DW로 확장하려면 별도의 저장/로그 파이프라인을 더 붙이는 쪽이 일반적

---

### 후보 C: Amazon SQS

SQS는 **운영 단순성(Managed)**이 가장 큰 장점이며 선택지는 2가지(표준/ FIFO)입니다.

### (1) 알림 “중복 실행 금지” (핵심)

- **SQS FIFO**를 쓰면 deduplication ID 기반으로 중복 전달을 줄일 수 있습니다.
    - 동일 deduplication ID를 **5분 dedup window** 안에 보내면 중복으로 처리되어 1건만 전달됩니다.
- 다만, “실행이 절대 1번만”은 큐만으로 100% 단정하기 어렵고(소비자/삭제 타이밍 포함) 최종적으로는 **DB 멱등(UNIQUE upsert)**가 안전합니다.
- **SQS Standard**는 at-least-once이며 중복 가능성을 문서에서 명시합니다.

### (2) AI 꼬리질문 비동기 처리 구현

- `followup-request` 큐에 적재 → 워커가 처리
- retry/DLQ 구성은 운영이 매우 쉽고 표준적

### (3) “추후 DW 확장” 관점

SQS는 “큐(작업 전달)”에는 좋지만 Kafka처럼 **이벤트 로그를 축적해 재처리/분석 파이프라인으로 확장**하는 성격은 약합니다.

- DW 확장을 하려면 별도 이벤트 스토어/스트림을 추가로 설계하는 경우가 많습니다.

---

요구사항을 “MQ가 가장 잘 만족시키는 축”으로 정리하면 아래 2개입니다.

1. **알림 중복 실행 금지**
    - SQS FIFO: 큐 레벨에서 dedupe 기능이 명시적(5분 window)
    - Kafka/RabbitMQ: 기본 전제는 재처리 가능 → **소비자 멱등 + DB UNIQUE**로 막는 구조가 핵심
2. **꼬리질문 이벤트의 DW 확장**
- Kafka: 이벤트 로그 + 리플레이/다중 구독자(ETL/DW)로 확장하기 가장 자연스러움
- RabbitMQ/SQS: 작업 큐로는 훌륭하지만, “로그/리플레이/분석”은 추가 설계가 필요

“알림만” 보면 **SQS FIFO**가 가장 직관적으로 맞고 “꼬리질문 → DW 확장”까지 보면 **Kafka**가 가장 요구사항의 방향과 일치합니다.

---

### ✅ 최종 선택: **Kafka**

**선택 이유**

- QFeed의 비동기는 “알림 작업 처리”로 끝나지 않고 **AI 꼬리질문 생성 이벤트가 서비스의 학습/개선/분석 자산이 될 가능성(DW 확장)**이 명확합니다.
- 따라서 단기적으로는 큐가 단순한 것이 편하더라도 장기적으로는 **이벤트를 축적하고 다중 소비자(알림 워커 + DW 파이프라인)가 같은 사실을 공유**할 수 있는 구조가 요구사항에 더 가깝습니다.

그리고 “중복 실행 하면 안됨(알림)”은 MQ만으로 해결하려 하지 않고 **DB의 UNIQUE + 소비자 멱등성**을 최종 방어선으로 둡니다.

- Kafka는 producer 중복에 대해서도 idempotent/transaction 옵션이 공식적으로 제공됩니다.

---

## (부록) 다이어그램

```mermaid
flowchart LR
  subgraph Kafka
    T1[notification.dispatch.requested]
    T2[followup.requested]
    T3[followup.generated]
  end

  BE[Spring BE] --> T1
  BE --> T2

  T2 --> AIW[AI Worker]
  AIW --> DB[(PostgreSQL)]
  AIW --> T3

  T1 --> NW[Notification Worker]
  NW --> DB
  NW --> PUSH[Push Provider]

  T3 --> DW["DW/ETL Consumer (future)"]

```

---

# 마지막 안내(공식 문서 기반 체크)
- Spring Boot Support
    - [**[Spring Boot 버전 지원 공식 문서](https://spring.io/projects/spring-boot#support)**]
- SQS FIFO dedup(5분 window) / exactly-once processing 관련 내용
    - [**[AWS 공식 문서](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html)**]
- SQS Standard at-least-once 및 중복 가능성
    - [**[AWS 공식 문서](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)**]
- RabbitMQ ack 기반 at-least-once 보장
    - [**[RabbitMQ 공식 문서](https://www.rabbitmq.com/docs/reliability)**](
- Kafka의 exactly-once/producer idempotence/transactions 관련 내용
    - [**[Apache Kafka 공식 문서](https://kafka.apache.org/41/getting-started/introduction/)**]
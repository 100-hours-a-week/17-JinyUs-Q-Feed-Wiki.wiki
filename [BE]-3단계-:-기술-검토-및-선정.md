## Java 버전 선정: JDK 8 / 11 / 17 / 21 / 25

### 서비스 특성

- 외부 I/O(푸시/웹훅/AI 호출/MQ publish)에서 **타임아웃, 429/503 같은 일시적 오류**가 발생한다.
- 장애가 “즉시 실패”가 아니라 **재시도 + 지수 백오프 대기** 형태로 흘러가며 이때 대부분의 시간은 **CPU 연산이 아니라 `대기(wait)`**이다.
- 동시에,
    - 알림은 **중복 실행 금지,** AI 비동기는 **멱등/재시도/타임아웃**이 필요, Scale-out 환경에서 **동시성/정합성**을 무너뜨리면 안 된다.

### 따라서 필요한 런타임 성질

- “대기”가 많을 때도 동시성을 크게 가져갈 수 있는 실행 모델
- 재시도/타임아웃 작업이 늘어나도 플랫폼 스레드 풀/큐가 병목이 되지 않는 구조

### 후보지

- 장기 운영(LTS) 관점에서: **JDK 8, 11, 17, 21, 25**

---

아래에서 “구현”은 **가상 스레드 기반 재시도/타임아웃(=대기 처리)**를 기준으로 봅니다.

### A. JDK 8 LTS

- Virtual Thread 자체가 없으므로 재시도/백오프는 결국 **플랫폼 스레드가 대기 시간을 점유**하게 된다.
- 동시 재시도(예: 1000개)가 늘면 → 풀 크기(예: 50) 이상은 **큐 대기** →“대기 중인 스레드”가 많아져도 비용이 그대로 증가

**요약:** “대기 작업이 많은 시스템”에 구조적으로 불리

---

### B. JDK 11 LTS

- JDK 8과 동일하게 Virtual Thread가 없다.
- 재시도/백오프/타임아웃이 많아질수록 스레드 풀/큐 기반 튜닝이 “확장 전략”의 중심이 된다.

**요약:** “경량 재시도/타임아웃”을 런타임 차원에서 해결하지 못함

---

### C. JDK 17 LTS

- 여전히 Virtual Thread가 없다.
- 다만, “현대 Java 생태계 최소선”으로는 장점이 있지만 우리의 핵심 문제(대기 기반 동시성)를 런타임이 해결해 주지는 못한다.

**요약:** “안정적이지만 목표 구현 모델과 불일치”

---

### D. JDK 21 LTS

- Virtual Threads가 **final(정식 기능)**로 제공된다.
- 즉, 우리가 원하는 “대기 시간 동안 캐리어 스레드 반납” 모델을 채택할 수 있다.

하지만 **중요한 제약**이 있다:

- Virtual thread는 `synchronized` 내부에서 블로킹이 발생하면 **pinning**될 수 있다.
- pinning은 “캐리어(플랫폼) 스레드를 놓지 못하는 상태”라서 재시도/타임아웃의 장점(대기 중에도 처리량 유지)을 크게 깎는다.

**Q-Feed에서 pinning이 자연스럽게 생기는 구체 예시**

- “중복 실행 금지(알림)” 같은 요구사항을 안전하게 처리하려고
    - 짧게라도 `synchronized` 기반 임계구역을 두는 순간 그 안에서 네트워크/DB/MQ 호출이 섞이면 pinning 리스크가 현실화된다.

**요약:** Virtual Thread는 가능하지만 pinning 회피를 위해 설계/코딩 규율 비용이 커짐

---

### E. JDK 25 LTS

- `synchronized`로 인한 pinning 문제를 크게 완화하려는 JEP 491의 방향성이 명확하다.

즉,

- “Virtual Thread를 적극 활용하고 중복 방지/멱등을 위해 inevitable하게 등장하는 `synchronized` 패턴이 런타임 스케일을 크게 깎는 상황을 줄이는” 쪽으로 간다.

**요약:** Virtual Thread 전략을 장기 운영에서 더 안전하게 가져갈 수 있는 선택지

---

### 우리 요구사항을 다시 한 문장으로

- **대기(재시도/백오프/타임아웃)**가 병목인 영역에서 동시성을 크게 가져가고 동시에 **중복 실행 금지/멱등성/정합성**을 유지해야 한다.

### 후보지 평가(요약)

- JDK 8/11/17: Virtual Thread가 없어서 “대기 동시성”을 런타임이 해결하지 못함 → 요구사항과 거리 멈
- JDK 21: Virtual Thread는 되지만 pinning 리스크가 서비스 특성상 쉽게 드러남 → 운영/리뷰 비용이 커짐
- JDK 25: Virtual Thread를 쓰면서 `synchronized` pinning을 크게 줄이는 방향(JEP 491)과 LTS가 결합 → 요구사항과 가장 가까움

---

### 결론

- 우리는 **JDK 25 LTS**를 선택합니다.
- 이유는 다음과 같다:
    1. Virtual Threads 기반으로 “대기 중심” 재시도/타임아웃을 대량 동시 처리하는 전략을 채택할 수 있다.
    2. JDK 21에서 문제로 남는 `synchronized` pinning 리스크를, JEP 491의 방향성으로 크게 줄일 수 있다.
    3. 장기 운영(LTS) 정책과 맞는다.

---

## 부록) 한눈에 보는 비교 표

| 항목 | JDK 8 LTS | JDK 11 LTS | JDK 17 LTS | JDK 21 LTS | JDK 25 LTS |
| --- | --- | --- | --- | --- | --- |
| LTS | O | O | O | O | O |
| Virtual Threads | X | X | X | O (final) | O |
| “대기 중심 재시도/타임아웃”에 유리 | 낮음 | 낮음 | 낮음 | 높음(단, pinning 리스크) | 높음(핀 완화 방향) |
| 본 프로젝트 채택 | 제외 | 제외 | 제외 | 배제(핀 리스크) | **선택** |

---

## Ref.

- Oracle Java SE Support Roadmap
    - [JDK 25 LTS 출시/지원 정책 및 LTS 전환 맥락](https://www.oracle.com/kr/java/technologies/java-se-support-roadmap.html)
- OpenJDK JEP 444 (Virtual Threads)
    - [Virtual Threads가 JDK 21에서 “final”로 확정되었음을 명시](https://openjdk.org/jeps/444)
- Oracle JDK 21 Virtual Threads 문서
    - [`jdk.VirtualThreadPinned means pinned carrier thread wasn’t freed` 등 pinning과 JFR 이벤트 설명](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- OpenJDK JEP 491 (Synchronize Virtual Threads without Pinning)
    - [`synchronized`에서 virtual thread가 unmount하지 못해 pinning 되는 문제를 설명하고, 이를 개선하려는 목표를 명시](https://openjdk.org/jeps/491)
- OpenJDK JDK 25 프로젝트 페이지
    - [“JDK 25 will be a long-term support (LTS) release from most vendors” 명시](https://openjdk.org/projects/jdk/25)
- Java.com Releases 페이지
    - [8/11/17/21/25의 LTS 표기 및 GA 일정 표](https://www.java.com/releases)

---

# Spring Boot 2.x / 3.x / 4.x 검토 (Q-Feed 요구사항 관점)

서비스는 “그냥 CRUD API”보다 **플랫폼 성격**이 강합니다.

- **비동기 고도화**: AI 피드백/꼬리질문 생성, 알림 발송 → 재시도/타임아웃/대기 작업이 많음
- **실시간 고도화**: SSE 기반 실시간 알림, 진행 상태(세션/피드백 생성) 전달
- **보안 기본기**: RTR(Refresh Token Rotation), AT/RT, CSRF/CORS, scale-out JWT 운영
- **검색 고도화**: Elasticsearch 연동(자동완성/핫 태그/연관검색)과 주변 서비스 확장
- **JAVA 25 + Virtual Thread 활용 의지**: “대기(블로킹) 중심 작업을 경량화”해 운영 복잡도/스레드 비용을 줄이고 싶음

⇒ 따라서 Spring Boot 후보는 **2.x / 3.x / 4.x**로 자연스럽게 좁혀집니다.

---

## 1) 후보지: Spring Boot 2.x / 3.x / 4.x

### 후보 A. Spring Boot 2.7.x (2.x의 사실상 표준 라인)

- **구현 전제(시스템 요구사항)**
    - Java **8** 이상(문서상 2.7.18은 Java 8 필요)
    - Spring Framework **5.3** 기반
- **의미**
    - 레거시 호환/라이브러리 호환성이 좋고(특히 오래된 javax 기반 라이브러리), 기존 레퍼런스가 많음
    - 다만 “다음 세대(자바 17+/jakarta/최신 서블릿)”로 넘어가기 전 **중간 정거장** 성격이 강해짐

### 후보 B. Spring Boot 3.x (3.0~3.2+를 대표로 봄)

- **구현 전제**
    - Java **17+** 필요
    - Spring Framework **6** 필요
- **의미**
    - `javax.* → jakarta.*` 전환(= Jakarta EE 9+)이 핵심 변곡점이라 마이그레이션/의존성 정리가 필요
    - 3.2.x 문서 기준 Java 17을 요구하고 “최대 Java 21까지 호환” 등 지원 범위를 명확히 관리

### 후보 C. Spring Boot 4.x (4.0.0+)

- **구현 전제**
    - Java **17+** 필요(최신 LTS 사용 권장)
    - Spring Framework **7.x** 필요
    - Jakarta EE **11**, Servlet **6.1** baseline
- **의미**
    - “Java 25를 1급으로 지원(while Java 17 baseline 유지)”을 공식적으로 강조
    - 포트폴리오 단위의 null-safety(JSpecify) 등 “대규모 코드베이스 운영”을 겨냥한 변화가 들어옴

---

## 2) 후보지 별로 “우리 서비스가 어떻게 구현되나”

### A) Spring Boot 2.7.x

- **장점(즉시 체감)**
    - 기존 라이브러리/서드파티 호환성이 넓어서 “막히는 포인트”가 적을 가능성이 큼
    - Java 8 기준으로도 동작하므로 인프라/빌드/런타임 요구사항이 낮음
- **우리 요구사항에서의 구현 리스크**
    - “JAVA 25 + V-Thread 적극 활용”과는 방향이 다름(런타임을 올려도, 기본 생태계/주력 기능 축이 2.x에 있지 않음)
    - 장기적으로 3.x/4.x로 넘어갈 때 **jakarta 전환 비용**을 결국 치르게 됨(“지금 미루는 대신 나중에 한 번에”)

### B) Spring Boot 3.x

- **장점(현실적인 균형)**
    - Java 17+로 올라가면서 Record/현대 JVM 기능 기반의 구현/운영 표준을 맞출 수 있음
    - 3.2.x 기준 문서가 명확하고(요구 JDK/호환 범위) 대다수 운영 레퍼런스가 쌓여 있음
- **우리 요구사항에서의 포인트**
    - `javax → jakarta` 전환이 들어오므로 JPA/Validation/Servlet 관련 의존성(및 내부 코드)이 영향을 받음(특히 오래된 라이브러리)
    - “우리가 원하는 최종 상태(= Java 25 + 생태계 최신)”로 가는 과정에서는 4.x가 다음 단계가 됨

### C) Spring Boot 4.x

- **장점(우리 방향성과 정합)**
    - 공식적으로 “Java 25를 1급 지원”을 내세움 → **JAVA 25 + V-Thread 중심 설계**와 메시지가 정렬
    - Jakarta EE 11 / Servlet 6.1 baseline → 최신 표준(서블릿, JPA, validation) 라인에 올라타서 “다음 큰 마이그레이션” 가능성을 줄임
    - Spring Framework 7.0이 Java 17 baseline을 유지하면서도 Java 25 LTS를 적극 권장하는 포지션
- **우리 요구사항에서의 구현 포인트**
    - 이미 `jakarta.*` 전환이 전제이므로 인증/토큰/RTR/세션/알림 같은 “코어 도메인 로직”을 작성할 때 **레거시 호환**을 고려할 필요가 줄어듦
    - 비동기/대기 작업(알림 재시도, AI 콜백 대기 등)에서 “스레드 비용”을 억제하는 방향(= Java 25 + V-Thread 채택)으로 설계 결정을 일관되게 가져가기 쉬움
    - 단, 4.0은 상대적으로 최신이므로(2025-11 GA) 내부 표준(Starter/빌드 플러그인/운영 가이드) 정리와 PoC가 중요

---

요구사항 핵심을 다시 한 줄로 묶으면:

- **“비동기/대기 작업이 많고(알림/AI), scale-out 보안(RTR/JWT)과 실시간(SSE)까지 가야 하며, 장기적으로도 기술 부채를 최소화하고 싶다.”**
- 그리고 **“JAVA 25 + V-Thread 중심으로 간다”**라는 의사결정이 이미 있음
    - JAVA 21은 pinning 이슈로 배제

이 조건이면 **Boot 2.7은 방향이 다르고**, Boot 3은 “중간 단계”로 훌륭하지만 **최종 상태(= Java 25 중심)와 가장 정합한 건 Boot 4**입니다.

---

### ✅ 결론: Spring Boot 4.x 채택

- **선택 이유**
    1. **Java 25 1급 지원 + Java 17 baseline 유지**라는 공식 포지션이 우리 결정과 정확히 일치
    2. **Spring Framework 7 + Jakarta EE 11(Servlet 6.1)** baseline → 다음 세대 표준으로 바로 정렬
    3. “나중에 또 한 번 큰 전환”을 줄이고 비동기/실시간/검색 고도화를 장기 로드맵으로 가져가기 쉬움

### 운영 원칙

- **Spring Boot 4 채택 = jakarta 기반을 ‘기본값’으로 둔다** (레거시 javax 호환은 예외로 취급)
- **Java 25 + V-Thread는 “대기/재시도/타임아웃” 계열에서 우선 적용** (CPU-bound는 별도 풀/전략)
- “최신 메이저”이므로 **핵심 의존성(보안/서블릿 컨테이너/DB 드라이버/클라우드 SDK) 호환성 체크리스트**를 스프린트 0에 포함

---

# Ref.

1. Spring Boot 2.7.18 Reference – System Requirements
    - [Java 8 필요, Java 21까지 호환, Spring Framework 5.3.31+ 필요](https://docs.spring.io/spring-boot/docs/2.7.18/reference/html/getting-started.html)
2. Spring Boot 3.0 Migration Guide
    - [Spring Boot 3.0은 Java 17+ 필요, Spring Framework 6.0 필요(= jakarta 전환의 전제)](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
3. Spring Framework 6 Baseline 공지(공식 블로그)
    - [Spring Framework 6 / Boot 3는 JDK 17 baseline, Jakarta EE 9 baseline 방향성 설명](https://spring.io/blog/2021/09/02/a-java-17-and-jakarta-ee-9-baseline-for-spring-framework-6)
4. Spring Boot 3.2 Reference – System Requirements
    - [Spring Boot 3.2.x의 Java 요구/호환 범위 및 프레임워크 요구사항 명시](https://docs.spring.io/spring-boot/docs/3.2.3/reference/htmlsingle/)
5. Spring Boot 4.0 Migration Guide
    - [Spring Boot 4.0은 Java 17+, Spring Framework 7.x 필요, Jakarta EE 11 + Servlet 6.1 baseline 명시](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
6. Spring Framework 7.0 GA (공식 블로그)
    - [Java 17 baseline 유지 + Java 25 LTS 권장, Jakarta EE 11 baseline, JSpecify 등 포트폴리오 변화](https://spring.io/blog/2025/11/13/spring-framework-7-0-general-availability)
7. Spring Boot 4.0.0 Available Now (공식 블로그)
    - [Boot 4의 주요 변경(모듈화, JSpecify, Java 25 1급 지원 등) 요약](https://spring.io/blog/2025/11/20/spring-boot-4-0-0-available-now)

---

## DB (MySQL-InnoDB vs PostgreSQL)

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
- 범위 UPDATE라도: 읽기와의 충돌이 상대적으로 적음
- 트리 조회(서브트리, 경로 조회)에서 **쿼리 플래너가 비교적 예측 가능**

**`판단`**

- “INSERT가 많고 UPDATE는 거의 없음”이라는 조건에서 **PostgreSQL이 Nested Sets 패턴에 더 안정적**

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

주어진 요구사항은 모두 **“DB를 단순 저장소가 아니라, 정합성과 비즈니스 규칙을 보장하는 핵심 컴포넌트로 사용”**하는 구조를 전제한다.

Repeatable Read의 의미적 안정성, Nested Sets 기반 계층 모델, AI 비동기 처리에서의 멱등성, 캐시/MQ 뒤에서의 최종 판단

그리고 Upsert 중심의 기능 요구사항을 종합하면 → **PostgreSQL이 설계 의도를 가장 왜곡 없이 표현할 수 있는 선택지**다.

따라서 본 시스템에서는 **PostgreSQL**을 기본 DB로 선택한다.

(**MySQL**은 고성능 단순 CRUD 중심 시스템에는 여전히 적합하나, 본 요구사항과는 결이 다름)

---

## Caching (Redis vs Memcached)

서비스의 “캐시” 요구는 단순 조회 성능 개선을 넘어서 **분산 환경에서의 상태/동시성**까지 일부 포함합니다.

- **Scale-out 환경**: 여러 애플리케이션 인스턴스가 동시에 같은 사용자 요청을 처리
- **TTL 기반 데이터**: 통계/최근 기록/단건 조회 캐시처럼 만료가 필요한 데이터가 많음
- **RTR(Refresh Token Rotation) 동시성 리스크**: refresh 요청이 겹치면 “발급 직후 폐기/재사용 감지” 같은 흐름이 꼬일 수 있음
- **(확장 가능성)**: 대기열/카운터/중복 방지 같은 “캐시 이상의 역할” 요구가 커질 수 있음

그래서 후보지는 다음 두 가지입니다.

- **후보지 A: Memcached**
- **후보지 B: Redis**

---

### Caching: Local vs Remote

**Local Cache란 무엇인가**

- **각 Application 인스턴스 내부 메모리**에 캐시 저장
- 예시
    - `ConcurrentHashMap`
    - Caffeine / Guava Cache

**구현 방식 예시 (개념)**

- 각 인스턴스가 **자기만의 캐시**를 가짐
- TTL, eviction 정책은 인스턴스 단위

**장점**

- 네트워크 비용 없음
- 매우 빠름 (메모리 접근)
- 구현 단순

**단점 (우리 요구사항과의 충돌)**

- **인스턴스 간 캐시 불일치:** A 인스턴스에서 logout → B 인스턴스는 모름
- Scale-out 시 토큰, 세션, 중복 방지 키의 **정합성 보장 불가**
- 알림/비동기 작업에서 “이미 처리됨” 여부를 전역으로 판단 불가

➡️ **결론**

> Local Cache는 “보조 캐시”로는 가능하지만 **인증 / 중복 방지 / 비동기 정합성의 기준 캐시로는 부적합**
> 

---

### 2.2 Remote Cache란 무엇인가

- **Application 외부의 중앙 캐시 스토리지**
- 모든 인스턴스가 동일 캐시를 조회

**구현 방식 예시 (개념)**

```
[App A] ─┐
[App B] ─┼──> Remote Cache (Redis / Memcached)
[App C] ─┘
```

**장점**

- **전역 상태 공유 가능**
- Scale-out 환경에서도 정합성 유지
- 토큰 / 세션 / 중복 실행 제어에 적합

**단점**

- 네트워크 비용 존재
- 외부 인프라 의존

**결론**

> 우리 시스템의 전제(Scale-out, 보안, 비동기)에서는 **Remote Cache는 필수**
> 

---

### 후보지 A: Memcached로 구현하면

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

- “분산락/원자적 상태 전이/큐 성격”을 캐시 계층에서 다루기 어렵습니다.
- RTR 동시성 완충을 캐시가 직접 해결해주기보단 결국 **DB 락/앱 로직**에 더 의존하게 됩니다.

---

### 후보지 B: Redis로 구현하면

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

### 서비스가 정말로 필요한 것(지금 기준)

- TTL 캐시(통계/최근/단건/태그)
- Scale-out에서의 중앙 캐시
- RTR 동시성 이슈가 생길 가능성(“가능성”만으로도 운영 리스크가 큼)
- 알림/AI 비동기 확장 시 “중복/재시도/대기열” 고민이 따라옴

### 적합도 판단

- **Memcached**는 “캐시만” 필요하면 훌륭하지만, 서비스는 캐시를 넘어서는 지점(RTR/확장 비동기)에서 별도 장치가 계속 붙습니다.
- **Redis**는 “캐시 + (필요 시) 동시성/상태 보조”까지 같은 선택지 안에서 해결 경로를 제공합니다.

즉, **서비스의 요구는 ‘단순 캐시 전용’보다는 ‘캐시+분산 상태 여지’에 더 가깝습니다.**

---

### ✅ 최종 선택: Redis

우리는 scale-out 환경에서 TTL 캐시가 필요하고 Auth의 RTR 특성상 동시성 문제가 운영 장애로 번질 수 있습니다. 또한 알림/AI 비동기 영역은 성장하면서 “중복/재시도/대기열” 성격의 요구가 강해질 수 있습니다.

따라서 단순 캐시에 최적화된 Memcached보다 **캐시를 기반으로 출발하되 필요 시 분산 상태까지 확장 가능한 Redis가 요구사항에 더 가깝기 때문에 Redis를 선택합니다.**

---

## Message Queue (Kafka vs RabbitMQ vs AWS SQS)

서비스의 비동기는 “작업을 늦게 처리한다” 수준이 아니라 **메시지의 성격이 2종으로 갈립니다.**

- **푸쉬 알림 발송**
    - 추가 요구: **중복 실행 하면 안됨**
    - 특성: fan-out(다수 사용자), 재시도, 지연 허용(최대 3분)
- **AI 꼬리질문 생성**
    - 추가 요구: 사용자 답변 기반 비동기 처리
    - 특성: 생성 이벤트가 **추후 DW(데이터 웨어하우스)로 흘러갈 가능성**(재처리/리플레이/분석)

그래서 MQ 후보지는 아래 3개로 정리됩니다.

- **후보 A: Kafka**
- **후보 B: RabbitMQ**
- **후보 C: Amazon SQS**

---

아래 구현은 “중복 방지(알림)”와 “DW 확장(꼬리질문)”을 가장 중요한 축으로 잡고 정리합니다.

---

### 후보 A: Kafka

### (1) 알림 “중복 실행 금지” 구현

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

### (3) “추후 DW 확장” 구현

Kafka는 **이벤트를 일정 기간 보관하고** 소비자가 필요하면 다시 읽어 **리플레이**하는 아키텍처가 자연스럽습니다.

- DW/ETL 파이프라인은 `followup.generated` 토픽을 그대로 구독(또는 CDC/싱크)
- “꼬리질문 생성 로그/품질 메트릭”을 재처리하기 좋음

> Kafka는 공식 문서에서 “exactly-once processing semantics” 지원을 언급하고, Streams에서 EOS를 명시합니다.
> 

---

### 후보 B: RabbitMQ

### (1) 알림 “중복 실행 금지” 구현

RabbitMQ는 “작업 큐”로서 강력하지만, 신뢰성 모델은 기본적으로 **ack 기반 at-least-once**입니다.

- Consumer는 작업 완료 후 ack
- ack 전에 장애가 나면 재전달되어 **중복 실행 가능** → 결국 멱등 처리가 필요

RabbitMQ 공식 문서에서도 ack 사용 시 “at least once” 보장을 설명합니다.

구현은 Kafka와 유사하게:

- `USER_NOTIFICATION` upsert(UNIQUE) 성공 시만 발송
- 중복이면 스킵
    
    → “중복 방지의 최종 방어는 DB” 패턴은 동일
    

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

### (1) 알림 “중복 실행 금지” 구현 (핵심)

- **SQS FIFO**를 쓰면, deduplication ID 기반으로 중복 전달을 줄일 수 있습니다.
    - 동일 deduplication ID를 **5분 dedup window** 안에 보내면 중복으로 처리되어 1건만 전달됩니다.
- 다만, “실행이 절대 1번만”은 큐만으로 100% 단정하기 어렵고(소비자/삭제 타이밍 포함),
    
    최종적으로는 **DB 멱등(UNIQUE upsert)**가 안전합니다.
    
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

- 서비스의 비동기는 “알림 작업 처리”로 끝나지 않고 **AI 꼬리질문 생성 이벤트가 서비스의 학습/개선/분석 자산이 될 가능성(DW 확장)**이 명확합니다.
- 따라서 단기적으로는 큐가 단순한 것이 편하더라도 장기적으로는 **이벤트를 축적하고 다중 소비자(알림 워커 + DW 파이프라인)가 같은 사실을 공유**할 수 있는 구조가 요구사항에 더 가깝습니다.

그리고 “중복 실행 하면 안됨(알림)”은 MQ만으로 해결하려 하지 않고 **DB의 UNIQUE + 소비자 멱등성**을 최종 방어선으로 둡니다.

- Kafka는 producer 중복에 대해서도 idempotent/transaction 옵션이 공식적으로 제공됩니다.

---

## (부록) 최종 아키텍처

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

### 참고 자료

- SQS FIFO dedup(5분 window) / exactly-once processing 관련 내용
    - [**AWS 공식 문서**](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html)
- SQS Standard at-least-once 및 중복 가능성
    - [**AWS 공식 문서**](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- RabbitMQ ack 기반 at-least-once 보장
    - [**RabbitMQ 공식 문서**](https://www.rabbitmq.com/docs/reliability)
- Kafka의 exactly-once/producer idempotence/transactions 관련 내용
    - [**Apache Kafka 공식 문서**](https://kafka.apache.org/41/getting-started/introduction/)
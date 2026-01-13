## Java Runtime 선택

QFeed의 Java 버전 선택은 단순히 “가장 최신”이나 “가장 안정적”인 선택이 아니라,
운영 안정성 + Spring 생태계 정합성 + 향후 비동기/고동시성 확장 가능성까지 포함하는 기준으로 결정한다.

- **장기 운영 전제** : LTS 기반 장기간 보안 패치/버그 수정 필요
- **운영 안정성** : JVM/GC 안정성, 운영 레퍼런스, 장애 대응 사례 중요
- **비동기/동시성, 확장 가능성** : ₩메시지 큐, 알림 fan-out, AI 비동기 처리 구조 도입 가능성
- **라이브러리 호환성** : Redis, Kafka, RabbitMQ, 모니터링/Observability 스택과의 지속적인 호환성

그래서 후보지는 다음 네 가지입니다.
- **후보지 A: Java 8 LTS**
- **후보지 B: Java 17 LTS**
- **후보지 C: Java 21 LTS**
- **후보지 D: Java 25 LTS**

3. 후보지 A: Java 8 LTS
성격

레거시 호환성이 매우 넓은 구세대 표준

Spring Boot 2.x 중심 생태계

QFeed 요구와의 정합성

Spring Boot 3.x(Jakarta) 기반 생태계와 구조적으로 부적합

최신 라이브러리 및 MQ/Observability 스택 도입 시 제약 증가

👉 “안정성”은 높으나,
👉 QFeed가 지향하는 기술 방향성과 부합하지 않음

→ 신규 서비스 표준 후보에서 제외

4. 후보지 B: Java 17 LTS
성격

현재 서버 사이드에서 가장 널리 사용되는 LTS

Spring Boot 3.x 최소 요구 버전

현 생태계의 기준점

QFeed 요구와의 정합성

운영 안정성, 레퍼런스, 라이브러리 호환성 매우 우수

장기 운영 관점에서 가장 안전한 선택지

한계

기존 스레드 모델 중심

고동시성 I/O 구조 확장 시 선택지 제한

👉 “안정성 기준점”

5. 후보지 C: Java 21 LTS
성격

Java 17 이후 JVM 최적화 누적

가상 스레드 기반 신규 동시성 모델 제공

Spring Boot 3.x와 완전 호환

QFeed 요구와의 정합성

Java 17 수준의 안정성과 생태계 유지

동시에, 고동시성/비동기 구조 확장 시 선택지 확보

의미

초기에는 기존 스레드 모델 기반 안정 운영

필요해질 경우 가상 스레드 등 신규 모델 단계적 도입 가능

👉 “안정성 + 확장성 여지”

6. 후보지 D: Java 25 LTS
성격

최신 LTS

동시성/표현력/성능 기능 확장

QFeed 요구와의 정합성

장기적으로는 유리할 수 있으나

운영 레퍼런스 및 장애 대응 사례 부족

Preview/Incubator 기능 의존 시 운영 리스크

👉 “기술 선도는 가능하나 서비스 표준으로는 과도”

7. 요구사항 정합성 기준 평가
QFeed가 Java 런타임에서 실제로 필요한 것

LTS 기반 안정성

Spring Boot 3.x 생태계 정합성

캐싱/메시지 큐/비동기 구조 확장 시 호환성

동시성 구조 확장 여지

운영 리스크 최소화

판단

Java 8 → 안정성은 있으나 생태계 단절

Java 17 → 현재 시점 안정 표준

Java 21 → 안정성 + 동시성 확장 여지

Java 25 → 최신이나 운영 리스크 상대적으로 큼

즉, QFeed의 요구는 “안정성 기준점 + 확장 여지”에 가장 가깝다.

✅ 최종 선택: Java 21 LTS

QFeed는 장기 운영을 전제로 하며,
향후 메시지 큐 기반 비동기 처리, 알림 fan-out, AI 분석 파이프라인 등으로 확장될 가능성이 있다.

이에 따라 단순 안정성 기준점인 Java 17 LTS와,
동시성/처리량 확장 여지를 제공하는 Java 21 LTS를 중점 검토하였다.

그 결과, QFeed의 요구는

Spring Boot 3.x와의 정합성

최신 라이브러리 생태계 유지

고동시성 구조로의 단계적 확장 가능성

을 동시에 만족하는 런타임이 필요하다고 판단하였고,
이에 Java 21 LTS를 최종 런타임으로 선정한다.

단, 가상 스레드 등 신규 동시성 기능은 초기부터 전면 적용하지 않고,
실제 병목 지점이 확인될 경우에만 단계적으로 도입한다.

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

- “분산락/원자적 상태 전이/큐 성격”을 캐시 계층에서 다루기 어렵고,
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

### QFeed가 정말로 필요한 것(지금 기준)

- TTL 캐시(통계/최근/단건/태그)
- Scale-out에서의 중앙 캐시
- RTR 동시성 이슈가 생길 가능성(“가능성”만으로도 운영 리스크가 큼)
- 알림/AI 비동기 확장 시 “중복/재시도/대기열” 고민이 따라옴

### 적합도 판단

- **Memcached**는 “캐시만” 필요하면 훌륭하지만, QFeed는 캐시를 넘어서는 지점(RTR/확장 비동기)에서 별도 장치가 계속 붙습니다.
- **Redis**는 “캐시 + (필요 시) 동시성/상태 보조”까지 같은 선택지 안에서 해결 경로를 제공합니다.

즉, **QFeed의 요구는 ‘단순 캐시 전용’보다는 ‘캐시+분산 상태 여지’에 더 가깝습니다.**

---

### ✅ 최종 선택: Redis

우리는 scale-out 환경에서 TTL 캐시가 필요하고 Auth의 RTR 특성상 동시성 문제가 운영 장애로 번질 수 있습니다. 또한 알림/AI 비동기 영역은 성장하면서 “중복/재시도/대기열” 성격의 요구가 강해질 수 있습니다.

따라서 단순 캐시에 최적화된 Memcached보다 **캐시를 기반으로 출발하되 필요 시 분산 상태까지 확장 가능한 Redis가 요구사항에 더 가깝기 때문에 Redis를 선택합니다.**

## Message Queue (Kafka vs RabbitMQ vs AWS SQS)

QFeed의 비동기는 “작업을 늦게 처리한다” 수준이 아니라 **메시지의 성격이 2종으로 갈립니다.**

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

- QFeed의 비동기는 “알림 작업 처리”로 끝나지 않고 **AI 꼬리질문 생성 이벤트가 서비스의 학습/개선/분석 자산이 될 가능성(DW 확장)**이 명확합니다.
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

# 마지막 안내(공식 문서 기반 체크)

- SQS FIFO dedup(5분 window) / exactly-once processing 관련 내용
    - [**[AWS 공식 문서](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html)**](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html)
- SQS Standard at-least-once 및 중복 가능성
    - [**[AWS 공식 문서](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)**](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- RabbitMQ ack 기반 at-least-once 보장
    - [**[RabbitMQ 공식 문서](https://www.rabbitmq.com/docs/reliability)**](https://www.rabbitmq.com/docs/reliability)
- Kafka의 exactly-once/producer idempotence/transactions 관련 내용
    - [**[Apache Kafka 공식 문서](https://kafka.apache.org/41/getting-started/introduction/)**](https://kafka.apache.org/41/getting-started/introduction/)
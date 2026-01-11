## ✅ 한 줄 결론

> 초기 MVP는 간소화 구조(4개 테이블)로 빠르게 구축하고, 운영 품질/통계가 필요해지면 확장 구조(9개 테이블)로 전환
> 

---

## 배경

### 상황

- 알림 시스템 설계
- 웹 푸시 전용 (FCM Web Push), 네이티브 앱 없음
- 공지사항, 재방문 유도, 답변 피드백, 프로젝트 독려 알림 발송
- 초기 사용자 규모: 수십~수백 명 예상
- 개발 리소스 제한: 백엔드 2명, 빠른 출시 필요

### 제약

- 인앱 알림 센터 필수: 사용자가 놓친 알림을 확인할 수 있어야 함
- 수신 설정 관리 필수: 정보통신망법 준수, 사용자 피로도 관리
- 중복 발송 방지: 같은 알림을 여러 번 받으면 안 됨
- 재시도/통계 기능: 초기에는 불필요하지만 향후 필요할 수 있음

### 안 하면

- 알림 시스템 없이는 사용자 리텐션 확보 어려움
- 재방문 유도 불가 → 서비스 이탈 증가
- 중요 공지(시스템 점검, 업데이트) 전달 불가
- 사용자가 답변 피드백을 놓쳐 학습 동기 저하

---

## 선택지

### A: 간소화 구조 (4개 테이블)

- USER_DEVICE (웹 푸시 토큰)
- USER_NOTIFICATION_PREF (수신 설정)
- USER_NOTIFICATION (인앱 알림 이력)
- NOTICE (공지사항 원본)

**구조**

- CAMPAIGN, NOTIFICATION_TEMPLATE, NOTIFICATION, NOTIFICATION_TARGET, NOTIFICATION_DELIVERY_ATTEMPT 제거
- 공지 발행 시 직접 USER_NOTIFICATION 생성 + 웹 푸시 발송
- 메시지 템플릿은 Application Enum으로 관리
- 재시도/통계 기능 없음

**장점**

- **극도로 단순한 구조**: 4개 테이블만, 이해 및 유지보수 용이
- **빠른 구현**: 복잡한 캠페인 관리, 팬아웃 로직 불필요
- **낮은 DB 부하**: 저장 데이터 최소화
- **배포 간단**: 메시지 큐, 워커 불필요
- **필수 기능만 제공**: 인앱 알림 + 웹 푸시 + 수신 설정

**단점**

- **중복 발송 방지 부족**: 같은 공지를 여러 번 발행하면 중복 알림
    - 해결: USER_NOTIFICATION에 UNIQUE(account_id, notice_id) 추가
- **캠페인 이력 부재**: "언제 누구에게 발송했는지" 추적 불가
- **템플릿 수정 시 재배포**: A/B 테스트, 다국어 지원 어려움
- **재시도 없음**: 네트워크 일시 장애 시 푸시 유실
- **통계 부재**: 발송 성공률, 읽음률, 클릭률 파악 불가
- **운영 품질 낮음**: "왜 푸시가 안 갔나요?" 질문에 답변 불가
- **확장성 제약**: 알림 타입 추가 시마다 Application 수정 필요

---

### B: 확장 구조 (9개 테이블)

- USER_DEVICE (웹 푸시 토큰)
- USER_NOTIFICATION_PREF (수신 설정)
- USER_NOTIFICATION (인앱 알림 이력)
- NOTIFICATION_TEMPLATE (메시지 템플릿)
- NOTICE (공지사항 원본)
- CAMPAIGN (발송 캠페인)
- NOTIFICATION (메시지 정의)
- NOTIFICATION_TARGET (푸시 발송 이력)
- NOTIFICATION_DELIVERY_ATTEMPT (전송 시도 이력)

**구조**

- 완전한 알림 인프라
- CAMPAIGN으로 중복 발송 방지 (campaign_key)
- NOTIFICATION_TEMPLATE으로 무배포 메시지 수정
- NOTIFICATION_TARGET으로 발송 이력 추적
- NOTIFICATION_DELIVERY_ATTEMPT로 재시도 및 통계

**장점**

- **완벽한 중복 방지**: campaign_key로 시스템 레벨 보장
- **캠페인 이력 관리**: 언제 무엇을 발송했는지 완벽히 추적
- **무배포 메시지 수정**: 템플릿 DB 관리, A/B 테스트 가능
- **재시도 메커니즘**: 네트워크 장애 시 자동 재시도
- **완전한 통계**: 발송 성공률, 읽음률, 클릭률, 지연 시간 등
- **운영 품질 높음**: 실패 원인 분석, SLA 모니터링 가능
- **확장성 우수**: 새 알림 타입 추가 시 템플릿만 추가
- **다국어 지원 용이**: NOTIFICATION_TEMPLATE_I18N 분리 가능

**단점**

- **복잡도 높음**: 9개 테이블, 이해 및 유지보수 비용 증가
- **구현 시간 오래 걸림**: 캠페인 관리, 팬아웃, 워커 로직 필요
- **인프라 복잡**: 메시지 큐(Kafka/SQS/RabitMQ), 워커 필요
- **오버엔지니어링 위험**: 초기 소규모 서비스에 과도한 구조

---

## 결정

- 선택: **단계적 접근: A(간소화) → B(확장)**
    1. **MVP 1**: 간소화 구조 (4개 테이블)
    2. **MVP 2, MVP3**: 확장 구조로 전환 (9개 테이블)
- 이유: **초기 MVP에서 간소화 구조를 선택하는 이유**
    1. **빠른 시장 검증**: 2주 내 알림 기능 출시 가능
    2. **필수 기능만 제공**: 인앱 알림 + 웹 푸시 + 수신 설정으로 충분
    3. **낮은 리스크**: 사용자 수 적을 때 중복 발송, 통계 부재는 큰 문제 아님
    4. **리소스 절약**: 백엔드 2명으로 핵심 기능에 집중
    5. **학습 기회**: 간단한 구조로 시작하여 실제 요구사항 파악

---

## 트레이드오프

### 얻음 (간소화 구조)

- **2주 내 출시**: 빠른 시장 진입
- **단순한 운영**: 복잡한 인프라 관리 불필요
- **낮은 비용**: DB 사용량 최소화
- **집중**: 핵심 비즈니스 로직에 리소스 투입

### 포기 (간소화 구조)

- **운영 품질**: 상세한 추적, 통계 불가
- **자동 재시도**: 푸시 실패 시 수동 재발송
- **무배포 수정**: 메시지 변경 시 재배포 필요
- **완벽한 중복 방지**: Application 레벨에서만 제어

### 얻음 (확장 구조)

- **운영 품질**: 완벽한 추적 및 통계
- **자동화**: 재시도, 중복 방지 시스템 레벨 보장
- **유연성**: 무배포 템플릿 수정, A/B 테스트
- **확장성**: 대규모 트래픽 대응 가능

### 포기 (확장 구조)

- **구현 속도**: 1~2개월 소요
- **복잡도**: 높은 학습 곡선, 유지보수 비용
- **인프라 비용**: 메시지 큐, 워커, DB 증가

---

## 확장

- 조건:Phase 1 → Phase 2 전환 조건
    1. **사용자 규모**: 10,000명 돌파
    2. **발송 빈도**: 월 100,000건 이상
    3. **비즈니스 리스크**: 중복 발송 사고 발생
    4. **운영 요구**: 발송 성공률 90% 이상 SLA 필요
    5. **기능 요구**: A/B 테스트, 다국어 지원
- 변경:
    - 템플릿 DB 이전
    
    ```sql
    -- NOTIFICATION_TEMPLATE 테이블 추가
    CREATE TABLE NOTIFICATION_TEMPLATE (...);
    
    -- Application Enum → DB 마이그레이션
    INSERT INTO NOTIFICATION_TEMPLATE (template_cd, title_tpl, body_tpl)
    VALUES ('NOTICE_NEW', '📢 새 공지: {title}', '공지사항이 등록되었습니다');
    ```
    
    - CAMPAIGN 추가
        - 공지 발행 로직 변경
            - 기존: NOTICE → USER_NOTIFICATION 직접 생성
            - 변경: NOTICE → CAMPAIGN → NOTIFICATION → USER_NOTIFICATION
        
        ```sql
        -- NOTIFICATION 테이블 추가
        CREATE TABLE NOTIFICATION (...);
        
        -- USER_NOTIFICATION 스키마 변경
        ALTER TABLE USER_NOTIFICATION
        DROP COLUMN title,
        DROP COLUMN body,
        ADD COLUMN noti_id BIGINT
        ```
        
    - TARGET/ATTEMPT 추가
    
    ```sql
    -- NOTIFICATION_TARGET 테이블 추가
    CREATE TABLE NOTIFICATION_TARGET (...);
    
    -- NOTIFICATION_DELIVERY_ATTEMPT 테이블 추가
    CREATE TABLE NOTIFICATION_DELIVERY_ATTEMPT (...);
    ```
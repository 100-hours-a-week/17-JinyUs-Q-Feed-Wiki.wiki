# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자에게 적시에 필요한 알림을 제공하여 **학습 리텐션을 15% 향상**시키고 **재방문 유도를 통한 월간 활성 사용자(MAU) 20% 증가**를 달성한다.
    - **핵심 결과 1**: 3개월 내 재방문 알림(D+3, D+7)을 통한 복귀율 15% 달성
    - **핵심 결과 2**: 답변 피드백 완료 알림의 48시간 내 확인율 70% 달성
    - **핵심 결과 3**: 알림 수신 거부율 5% 이하 유지 (스팸 방지)
    - **핵심 결과 4**: 공지사항 알림의 24시간 내 도달률 95% 달성
- **문제 정의 (Problem):**
    
    **비즈니스 문제**
    
    - **학습 이탈 문제**: 사용자가 면접 연습을 시작한 후 3일 이내 70%가 이탈하며, 재방문 유도 수단이 없음
    - **피드백 확인 지연**: AI 답변 피드백 생성 완료 후 사용자가 확인하기까지 평균 3일 소요 → 학습 효과 감소
    - **중요 공지 누락**: 시스템 점검, 신규 기능 안내 등 중요 공지사항을 사용자가 놓치는 경우 발생
    - **프로젝트 미완성**: 포트폴리오 프로젝트 작성을 시작했으나 완료하지 않은 사용자 60% → 독려 알림 필요
    
    **기술적 문제**
    
    - **알림 시스템 부재**: 현재 알림 인프라가 전혀 구축되지 않음
    - **확장성 요구**: 초기 100명 → 3개월 내 10,000명 성장 예상, 확장 가능한 구조 필요
    - **법적 준수**: 정보통신망법 제50조(영리목적의 광고성 정보 전송 제한) 준수 필수
    - **운영 품질**: 중복 발송 방지, 발송 실패 추적, 통계 제공 등 운영 안정성 확보 필요
- **가설 (Hypothesis):** 중복 발송 방지, 재시도 메커니즘, 완전한 통계를 통해 **운영 품질을 확보**하고 무배포 메시지 수정으로 **빠른 A/B 테스트**가 가능하여 사용자 리텐션과 학습 효과가 극대화될 것이다.

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

### 1. 네이티브 앱 푸시 알림

- **이유**: 현재 웹 전용 서비스 (PWA)로 운영 중
- **향후 계획**: 네이티브 앱 출시 시 USER_DEVICE 테이블에 APNs/FCM 토큰 추가로 확장 가능
- **현재 지원**: FCM Web Push만 지원

### 2. 이메일/SMS 알림

- **이유**: 초기 리소스 집중을 위해 푸시 알림만 구현
- **향후 계획**: CAMPAIGN 확장으로 멀티 채널 지원 가능
- **현재 지원**: 웹 푸시 + 인앱 알림 센터만

### 3. 실시간 채팅/메시지 기능

- **이유**: 알림 시스템의 범위는 "일방향 메시지 발송"으로 제한
- **구분**: 채팅은 필요한 경우 별도 시스템으로 구현 (WebSocket/Socket.io)

### 4. 개인화된 알림 타이밍 최적화

- **이유**: ML/AI 기반 발송 시간 최적화는 데이터 축적 후 진행
- **현재 방식**: 고정된 시간대 (D+3 오전 10시, D+7 오후 2시 등)

### 5. 관리자 대시보드 완전 구축

- **이유**: 초기에는 최소한의 통계 API만 제공
- **현재 제공**: 발송 성공률, 읽음률 API
- **제외**: 실시간 모니터링 대시보드, 상세 필터링 UI

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 추상화 클래스 다이어그램

```mermaid
classDiagram
  class NoticeController {
    +publishNotice(request): ApiResponse~NoticePublishResponse~
  }

  class NoticePublishApplicationService {
    +publish(noticeId, request): NoticePublishResult
  }

  class CampaignDomainService {
    +createCampaignForNotice(noticeId, targetUsers, scheduledAt): Campaign
    +transitionStatus(campaign, nextStatus)
  }

  class TargetUserResolver {
    +resolve(targetUsers): List~AccountId~
  }

  class NoticeRepository
  class CampaignRepository
  class NotificationRepository
  class UserNotificationPrefRepository
  class UserDeviceRepository
  class NotificationTargetRepository

  class Notice
  class Campaign
  class Notification

  NoticeController --> NoticePublishApplicationService
  NoticePublishApplicationService --> CampaignDomainService
  NoticePublishApplicationService --> TargetUserResolver

  NoticePublishApplicationService --> NoticeRepository
  NoticePublishApplicationService --> CampaignRepository
  NoticePublishApplicationService --> NotificationRepository
  NoticePublishApplicationService --> UserNotificationPrefRepository
  NoticePublishApplicationService --> UserDeviceRepository
  NoticePublishApplicationService --> NotificationTargetRepository

```

**구현 상세 :**

- `NoticeController`는 요청을 DTO로 역직렬화하고, **형식 검증(Bean Validation)** 후 Application Service로 위임한다.
- `NoticePublishApplicationService`는 유스케이스 오케스트레이션을 담당하며
    - 공지 상태 검증(DRAFT인지)
    - 캠페인 생성(중복키 방지)
    - 템플릿 조회 및 Notification 생성
    - 대상자 산정(`TargetUserResolver`)
    - 통계값(`total_targets`) 산정
    - 상태 결정(즉시 발송이면 RUNNING, 예약이면 READY) 를 수행한다.
- `CampaignDomainService`는 캠페인 생성 규칙 및 상태 전이 규칙을 캡슐화
    - “READY → RUNNING → COMPLETED / FAILED” 같은 전이의 무결성을 보장한다.

## **데이터베이스 스키마 (ERD)**

- **주요 테이블 예시:**
    
    ```mermaid
    erDiagram
        USER_ACCOUNT ||--|{ USER_DEVICE : "1:N"
        USER_ACCOUNT ||--|{ USER_NOTIFICATION : "1:N"
        USER_ACCOUNT ||--|{ NOTIFICATION_PREFERENCE : "1:N"
        USER_ACCOUNT ||--o{ NOTICE : "작성자"
        
        NOTICE ||--o{ CAMPAIGN : "간접참조"
        CAMPAIGN ||--|{ NOTIFICATION : "1:N"
        NOTIFICATION ||--|{ NOTIFICATION_TARGET : "팬아웃"
        NOTIFICATION ||--|{ USER_NOTIFICATION : "인앱알림"
        
        USER_DEVICE ||--|{ NOTIFICATION_TARGET : "발송대상"
        NOTIFICATION_TARGET ||--o{ NOTIFICATION_DELIVERY_ATTEMPT : "재시도이력"
        
        NOTIFICATION_TEMPLATE ||--|{ CAMPAIGN : "템플릿사용"
        NOTIFICATION_TEMPLATE ||--|{ NOTIFICATION : "렌더링"
    ```
    
    | 테이블명 | 역할 | 주요 컬럼 |
    | --- | --- | --- |
    | **USER_DEVICE** | 푸시 엔드포인트 관리 | device_id, account_id, device_push_token, device_is_active |
    | **USER_NOTIFICATION_PREF** | 수신 설정 관리 | account_id, noti_pref_type_cd, noti_pref_push_enabled |
    | **USER_NOTIFICATION** | 인앱 알림 이력 | account_id, noti_id, user_noti_is_read, user_noti_read_at |
    | **NOTIFICATION_TEMPLATE** | 메시지 템플릿 | noti_template_cd, noti_template_title, noti_template_body |
    | **NOTICE** | 공지사항 원본 | notice_id, notice_title, notice_body, notice_status_cd |
    | **CAMPAIGN** | 발송 캠페인 | campaign_id, campaign_key (중복 방지), campaign_status_cd |
    | **NOTIFICATION** | 메시지 정의 | noti_id, campaign_id, noti_payload_json, noti_deeplink |
    | **NOTIFICATION_TARGET** | 푸시 발송 이력 | noti_target_id, device_id, noti_target_dedupe_key, noti_target_status_cd |
    | **NOTIFICATION_DELIVERY_ATTEMPT** | 전송 시도 이력 | noti_target_id, noti_delivery_attempt_no, noti_delivery_result_cd |
- **DDL (Data Definition Language):**
    - Table DDL
        
        ```sql
        -- ============================================================================
        -- Q-Feed 알림 시스템 DDL
        -- 작성일: 2026-01-15
        -- 작성자: KTB 3기 17팀 JinyUs
        -- 버전: 1.0
        -- DBMS: PostgreSQL 15+
        -- ============================================================================
        
        -- ============================================================================
        -- 1. USER_DEVICE: 푸시 엔드포인트 관리
        -- ============================================================================
        CREATE TABLE USER_DEVICE (
            -- PK
            device_id BIGSERIAL PRIMARY KEY,
            
            -- FK
            account_id BIGINT NOT NULL,
            
            -- 비즈니스 컬럼
            device_platform_cd VARCHAR(20) NOT NULL,
            device_push_type_cd VARCHAR(20) NOT NULL,
            device_push_token VARCHAR(500),
            device_push_endpoint VARCHAR(2000),
            device_push_p256dh VARCHAR(256),
            device_push_auth VARCHAR(256),
            device_push_expired_at TIMESTAMP,
            device_is_active BOOLEAN NOT NULL DEFAULT TRUE,
            device_token_updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            device_last_seen_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            
            -- 메타데이터
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            
            -- 제약조건
            CONSTRAINT chk_device_platform CHECK (device_platform_cd IN ('IOS', 'ANDROID', 'WEB')),
            CONSTRAINT chk_device_push_type CHECK (device_push_type_cd IN ('APNS_TOKEN', 'FCM_TOKEN', 'WEBPUSH')),
            CONSTRAINT chk_device_token_required CHECK (
                (device_push_type_cd IN ('APNS_TOKEN', 'FCM_TOKEN') AND device_push_token IS NOT NULL) OR
                (device_push_type_cd = 'WEBPUSH' AND device_push_endpoint IS NOT NULL 
                 AND device_push_p256dh IS NOT NULL AND device_push_auth IS NOT NULL)
            )
        );
        
        COMMENT ON TABLE USER_DEVICE IS '사용자 디바이스 및 푸시 엔드포인트 관리';
        COMMENT ON COLUMN USER_DEVICE.device_id IS '디바이스 식별자 (PK)';
        COMMENT ON COLUMN USER_DEVICE.account_id IS '사용자 식별자 (FK: USER_ACCOUNT)';
        COMMENT ON COLUMN USER_DEVICE.device_platform_cd IS '플랫폼 코드: IOS/ANDROID/WEB';
        COMMENT ON COLUMN USER_DEVICE.device_push_type_cd IS '푸시 방식: APNS_TOKEN/FCM_TOKEN/WEBPUSH';
        COMMENT ON COLUMN USER_DEVICE.device_push_token IS 'APNs/FCM 토큰 (네이티브 전용)';
        COMMENT ON COLUMN USER_DEVICE.device_push_endpoint IS 'Web Push endpoint URL';
        COMMENT ON COLUMN USER_DEVICE.device_push_p256dh IS 'Web Push 공개키';
        COMMENT ON COLUMN USER_DEVICE.device_push_auth IS 'Web Push auth secret';
        COMMENT ON COLUMN USER_DEVICE.device_push_expired_at IS 'Web Push 구독 만료 시각';
        COMMENT ON COLUMN USER_DEVICE.device_is_active IS '발송 가능 여부 (비활성 시 FALSE)';
        COMMENT ON COLUMN USER_DEVICE.device_token_updated_at IS '토큰/구독 마지막 갱신 일시';
        COMMENT ON COLUMN USER_DEVICE.device_last_seen_at IS '마지막 활동 일시 (TTL 기준)';
        
        -- ============================================================================
        -- 2. USER_NOTIFICATION_PREF: 알림 수신 설정
        -- ============================================================================
        CREATE TABLE USER_NOTIFICATION_PREF (
            -- PK
            noti_pref_id BIGSERIAL PRIMARY KEY,
            
            -- FK
            noti_pref_account_id BIGINT NOT NULL,
            
            -- 비즈니스 컬럼
            noti_pref_type_cd VARCHAR(50) NOT NULL,
            noti_pref_push_enabled BOOLEAN NOT NULL DEFAULT TRUE,
            
            -- 메타데이터
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            
            -- 제약조건
            CONSTRAINT chk_noti_pref_type CHECK (noti_pref_type_cd IN (
                'NOTICE', 'REVISIT', 'ANSWER_FEEDBACK', 'PROJECT_REMINDER'
            ))
        );
        
        COMMENT ON TABLE USER_NOTIFICATION_PREF IS '사용자별 알림 수신 설정';
        COMMENT ON COLUMN USER_NOTIFICATION_PREF.noti_pref_id IS '설정 식별자 (PK)';
        COMMENT ON COLUMN USER_NOTIFICATION_PREF.noti_pref_account_id IS '사용자 식별자 (FK: USER_ACCOUNT)';
        COMMENT ON COLUMN USER_NOTIFICATION_PREF.noti_pref_type_cd IS '알림 타입: NOTICE/REVISIT/ANSWER_FEEDBACK/PROJECT_REMINDER';
        COMMENT ON COLUMN USER_NOTIFICATION_PREF.noti_pref_push_enabled IS '푸시 수신 여부';
        
        -- ============================================================================
        -- 3. USER_NOTIFICATION: 인앱 알림 이력
        -- ============================================================================
        CREATE TABLE USER_NOTIFICATION (
            -- PK
            user_noti_id BIGSERIAL PRIMARY KEY,
            
            -- FK
            user_noti_account_id BIGINT NOT NULL,
            user_noti_noti_id BIGINT NOT NULL,
            
            -- 비즈니스 컬럼
            user_noti_is_read BOOLEAN NOT NULL DEFAULT FALSE,
            user_noti_read_at TIMESTAMP,
            
            -- 메타데이터
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        );
        
        COMMENT ON TABLE USER_NOTIFICATION IS '사용자별 인앱 알림 이력 (알림 센터)';
        COMMENT ON COLUMN USER_NOTIFICATION.user_noti_id IS '인앱 알림 식별자 (PK)';
        COMMENT ON COLUMN USER_NOTIFICATION.user_noti_account_id IS '사용자 식별자 (FK: USER_ACCOUNT)';
        COMMENT ON COLUMN USER_NOTIFICATION.user_noti_noti_id IS '알림 식별자 (FK: NOTIFICATION)';
        COMMENT ON COLUMN USER_NOTIFICATION.user_noti_is_read IS '읽음 여부';
        COMMENT ON COLUMN USER_NOTIFICATION.user_noti_read_at IS '읽은 일시';
        
        -- ============================================================================
        -- 4. NOTIFICATION_TEMPLATE: 메시지 템플릿
        -- ============================================================================
        CREATE TABLE NOTIFICATION_TEMPLATE (
            -- PK
            noti_template_id BIGSERIAL PRIMARY KEY,
            
            -- 비즈니스 컬럼
            noti_template_cd VARCHAR(50) NOT NULL UNIQUE,
            noti_template_title VARCHAR(200) NOT NULL,
            noti_template_body VARCHAR(500) NOT NULL,
            noti_template_data_json_schema JSONB,
            noti_template_is_active BOOLEAN NOT NULL DEFAULT TRUE,
            
            -- 메타데이터
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        );
        
        COMMENT ON TABLE NOTIFICATION_TEMPLATE IS '알림 메시지 템플릿';
        COMMENT ON COLUMN NOTIFICATION_TEMPLATE.noti_template_id IS '템플릿 식별자 (PK)';
        COMMENT ON COLUMN NOTIFICATION_TEMPLATE.noti_template_cd IS '템플릿 코드 (UNIQUE, 예: NOTICE_NEW)';
        COMMENT ON COLUMN NOTIFICATION_TEMPLATE.noti_template_title IS '제목 템플릿 (변수 치환 가능)';
        COMMENT ON COLUMN NOTIFICATION_TEMPLATE.noti_template_body IS '본문 템플릿 (변수 치환 가능)';
        COMMENT ON COLUMN NOTIFICATION_TEMPLATE.noti_template_data_json_schema IS '데이터 페이로드 스키마 (JSON Schema)';
        COMMENT ON COLUMN NOTIFICATION_TEMPLATE.noti_template_is_active IS '활성 여부';
        
        -- ============================================================================
        -- 5. NOTICE: 공지사항 원본
        -- ============================================================================
        CREATE TABLE NOTICE (
            -- PK
            notice_id BIGSERIAL PRIMARY KEY,
            
            -- FK
            notice_created_by BIGINT,
            
            -- 비즈니스 컬럼
            notice_title VARCHAR(200) NOT NULL,
            notice_body TEXT NOT NULL,
            notice_status_cd VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
            notice_published_at TIMESTAMP,
            
            -- 메타데이터
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            deleted_at TIMESTAMP,
            
            -- 제약조건
            CONSTRAINT chk_notice_status CHECK (notice_status_cd IN (
                'DRAFT', 'PUBLISHED', 'COMPLETED', 'CANCELLED'
            ))
        );
        
        COMMENT ON TABLE NOTICE IS '공지사항 원본 데이터';
        COMMENT ON COLUMN NOTICE.notice_id IS '공지 식별자 (PK)';
        COMMENT ON COLUMN NOTICE.notice_created_by IS '작성자 (FK: USER_ACCOUNT, NULL 허용: 시스템 공지)';
        COMMENT ON COLUMN NOTICE.notice_title IS '공지 제목';
        COMMENT ON COLUMN NOTICE.notice_body IS '공지 본문';
        COMMENT ON COLUMN NOTICE.notice_status_cd IS '공지 상태: DRAFT/PUBLISHED/COMPLETED/CANCELLED';
        COMMENT ON COLUMN NOTICE.notice_published_at IS '발행 일시';
        COMMENT ON COLUMN NOTICE.deleted_at IS '삭제 일시 (Soft Delete)';
        
        -- ============================================================================
        -- 6. CAMPAIGN: 발송 캠페인 관리
        -- ============================================================================
        CREATE TABLE CAMPAIGN (
            -- PK
            campaign_id BIGSERIAL PRIMARY KEY,
            
            -- FK
            campaign_noti_template_id BIGINT NOT NULL,
            
            -- 비즈니스 컬럼
            campaign_type_cd VARCHAR(50) NOT NULL,
            campaign_key VARCHAR(200) NOT NULL UNIQUE,
            campaign_status_cd VARCHAR(20) NOT NULL DEFAULT 'READY',
            campaign_scheduled_at TIMESTAMP NOT NULL,
            campaign_started_at TIMESTAMP,
            campaign_completed_at TIMESTAMP,
            
            -- 메타데이터
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            
            -- 제약조건
            CONSTRAINT chk_campaign_type CHECK (campaign_type_cd IN (
                'NOTICE', 'REVISIT', 'ANSWER_FEEDBACK', 'PROJECT_REMINDER'
            )),
            CONSTRAINT chk_campaign_status CHECK (campaign_status_cd IN (
                'READY', 'RUNNING', 'COMPLETED', 'FAILED', 'CANCELLED'
            ))
        );
        
        COMMENT ON TABLE CAMPAIGN IS '발송 캠페인 (작업 단위)';
        COMMENT ON COLUMN CAMPAIGN.campaign_id IS '캠페인 식별자 (PK)';
        COMMENT ON COLUMN CAMPAIGN.campaign_noti_template_id IS '템플릿 식별자 (FK: NOTIFICATION_TEMPLATE)';
        COMMENT ON COLUMN CAMPAIGN.campaign_type_cd IS '캠페인 타입: NOTICE/REVISIT/ANSWER_FEEDBACK/PROJECT_REMINDER';
        COMMENT ON COLUMN CAMPAIGN.campaign_key IS '캠페인 중복 방지 키 (UNIQUE, 예: NOTICE:123)';
        COMMENT ON COLUMN CAMPAIGN.campaign_status_cd IS '캠페인 상태: READY/RUNNING/COMPLETED/FAILED/CANCELLED';
        COMMENT ON COLUMN CAMPAIGN.campaign_scheduled_at IS '실행 예정 일시';
        COMMENT ON COLUMN CAMPAIGN.campaign_started_at IS '실행 시작 일시';
        COMMENT ON COLUMN CAMPAIGN.campaign_completed_at IS '완료 일시';
        
        -- ============================================================================
        -- 7. NOTIFICATION: 메시지 정의
        -- ============================================================================
        CREATE TABLE NOTIFICATION (
            -- PK
            noti_id BIGSERIAL PRIMARY KEY,
            
            -- FK
            noti_campaign_id BIGINT NOT NULL,
            noti_template_id BIGINT NOT NULL,
            
            -- 비즈니스 컬럼
            noti_deeplink VARCHAR(500),
            noti_channel_cd VARCHAR(20) NOT NULL DEFAULT 'PUSH',
            noti_payload_json JSONB NOT NULL,
            
            -- 메타데이터
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            
            -- 제약조건
            CONSTRAINT chk_noti_channel CHECK (noti_channel_cd IN (
                'PUSH', 'EMAIL', 'SMS', 'IN_APP'
            ))
        );
        
        COMMENT ON TABLE NOTIFICATION IS '알림 메시지 정의';
        COMMENT ON COLUMN NOTIFICATION.noti_id IS '알림 식별자 (PK)';
        COMMENT ON COLUMN NOTIFICATION.noti_campaign_id IS '캠페인 식별자 (FK: CAMPAIGN)';
        COMMENT ON COLUMN NOTIFICATION.noti_template_id IS '템플릿 식별자 (FK: NOTIFICATION_TEMPLATE)';
        COMMENT ON COLUMN NOTIFICATION.noti_deeplink IS '딥링크 URL';
        COMMENT ON COLUMN NOTIFICATION.noti_channel_cd IS '채널: PUSH/EMAIL/SMS/IN_APP';
        COMMENT ON COLUMN NOTIFICATION.noti_payload_json IS '페이로드 JSON (title, body, data)';
        
        -- ============================================================================
        -- 8. NOTIFICATION_TARGET: 푸시 발송 이력
        -- ============================================================================
        CREATE TABLE NOTIFICATION_TARGET (
            -- PK
            noti_target_id BIGSERIAL PRIMARY KEY,
            
            -- FK
            noti_target_noti_id BIGINT NOT NULL,
            noti_target_account_id BIGINT NOT NULL,
            noti_target_device_id BIGINT NOT NULL,
            
            -- 비즈니스 컬럼
            noti_target_provider_cd VARCHAR(20) NOT NULL,
            noti_target_status_cd VARCHAR(20) NOT NULL DEFAULT 'PENDING',
            noti_target_dedupe_key VARCHAR(200) NOT NULL UNIQUE,
            noti_target_queued_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            noti_target_sent_at TIMESTAMP,
            
            -- 메타데이터
            created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            
            -- 제약조건
            CONSTRAINT chk_noti_target_provider CHECK (noti_target_provider_cd IN ('APNS', 'FCM')),
            CONSTRAINT chk_noti_target_status CHECK (noti_target_status_cd IN (
                'PENDING', 'RUNNING', 'SENT', 'FAILED', 'SKIPPED'
            ))
        );
        
        COMMENT ON TABLE NOTIFICATION_TARGET IS '푸시 발송 대상 (팬아웃 결과)';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_id IS '발송 대상 식별자 (PK)';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_noti_id IS '알림 식별자 (FK: NOTIFICATION)';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_account_id IS '사용자 식별자 (FK: USER_ACCOUNT)';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_device_id IS '디바이스 식별자 (FK: USER_DEVICE)';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_provider_cd IS '제공자: APNS/FCM';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_status_cd IS '상태: PENDING/RUNNING/SENT/FAILED/SKIPPED';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_dedupe_key IS '중복 방지 키 (UNIQUE)';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_queued_at IS '큐 등록 일시';
        COMMENT ON COLUMN NOTIFICATION_TARGET.noti_target_sent_at IS '발송 완료 일시';
        
        -- ============================================================================
        -- 9. NOTIFICATION_DELIVERY_ATTEMPT: 전송 시도 이력
        -- ============================================================================
        CREATE TABLE NOTIFICATION_DELIVERY_ATTEMPT (
            -- PK
            noti_delivery_attempt_id BIGSERIAL PRIMARY KEY,
            
            -- FK
            noti_delivery_target_id BIGINT NOT NULL,
            
            -- 비즈니스 컬럼
            noti_delivery_attempt_no INT NOT NULL,
            noti_delivery_result_cd VARCHAR(20) NOT NULL,
            noti_delivery_provider_error_cd VARCHAR(50),
            noti_delivery_provider_error_msg VARCHAR(500),
            noti_delivery_latency_ms INT,
            
            -- 메타데이터
            noti_delivery_attempted_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
            
            -- 제약조건
            CONSTRAINT chk_noti_delivery_result CHECK (noti_delivery_result_cd IN (
                'SUCCESS', 'RETRYABLE', 'PERMANENT'
            )),
            CONSTRAINT chk_noti_delivery_attempt_no CHECK (noti_delivery_attempt_no > 0)
        );
        
        COMMENT ON TABLE NOTIFICATION_DELIVERY_ATTEMPT IS '푸시 전송 시도 이력 (재시도, 통계)';
        COMMENT ON COLUMN NOTIFICATION_DELIVERY_ATTEMPT.noti_delivery_attempt_id IS '시도 식별자 (PK)';
        COMMENT ON COLUMN NOTIFICATION_DELIVERY_ATTEMPT.noti_delivery_target_id IS '발송 대상 식별자 (FK: NOTIFICATION_TARGET)';
        COMMENT ON COLUMN NOTIFICATION_DELIVERY_ATTEMPT.noti_delivery_attempt_no IS '시도 번호 (1부터 시작)';
        COMMENT ON COLUMN NOTIFICATION_DELIVERY_ATTEMPT.noti_delivery_result_cd IS '결과: SUCCESS/RETRYABLE/PERMANENT';
        COMMENT ON COLUMN NOTIFICATION_DELIVERY_ATTEMPT.noti_delivery_provider_error_cd IS '제공자 에러 코드';
        COMMENT ON COLUMN NOTIFICATION_DELIVERY_ATTEMPT.noti_delivery_provider_error_msg IS '에러 메시지';
        COMMENT ON COLUMN NOTIFICATION_DELIVERY_ATTEMPT.noti_delivery_latency_ms IS '응답 지연 시간(ms)';
        COMMENT ON COLUMN NOTIFICATION_DELIVERY_ATTEMPT.noti_delivery_attempted_at IS '시도 일시';
        ```
        
    - Index DDL
        
        ```sql
        -- ============================================================================
        -- Q-Feed 알림 시스템 인덱스
        -- ============================================================================
        
        -- ============================================================================
        -- USER_DEVICE 인덱스
        -- ============================================================================
        CREATE INDEX idx_device_account_active 
        ON USER_DEVICE (account_id, device_is_active, device_push_type_cd);
        
        CREATE INDEX idx_device_last_seen 
        ON USER_DEVICE (device_last_seen_at);
        
        CREATE INDEX idx_device_platform_active 
        ON USER_DEVICE (device_platform_cd, device_is_active);
        
        -- ============================================================================
        -- USER_NOTIFICATION_PREF 인덱스
        -- ============================================================================
        CREATE UNIQUE INDEX uk_noti_pref_account_type 
        ON USER_NOTIFICATION_PREF (noti_pref_account_id, noti_pref_type_cd);
        
        CREATE INDEX idx_noti_pref_type_enabled 
        ON USER_NOTIFICATION_PREF (noti_pref_type_cd, noti_pref_push_enabled);
        
        -- ============================================================================
        -- USER_NOTIFICATION 인덱스
        -- ============================================================================
        CREATE UNIQUE INDEX uk_user_noti_account_noti 
        ON USER_NOTIFICATION (user_noti_account_id, user_noti_noti_id);
        
        CREATE INDEX idx_user_noti_account_read 
        ON USER_NOTIFICATION (user_noti_account_id, user_noti_is_read, created_at);
        
        CREATE INDEX idx_user_noti_noti 
        ON USER_NOTIFICATION (user_noti_noti_id);
        
        CREATE INDEX idx_user_noti_created 
        ON USER_NOTIFICATION (created_at);
        
        -- ============================================================================
        -- NOTIFICATION_TEMPLATE 인덱스
        -- ============================================================================
        CREATE INDEX idx_noti_template_active 
        ON NOTIFICATION_TEMPLATE (noti_template_is_active);
        
        CREATE INDEX idx_noti_template_created 
        ON NOTIFICATION_TEMPLATE (created_at);
        
        -- ============================================================================
        -- NOTICE 인덱스
        -- ============================================================================
        CREATE INDEX idx_notice_status_published 
        ON NOTICE (notice_status_cd, notice_published_at);
        
        CREATE INDEX idx_notice_created 
        ON NOTICE (created_at);
        
        CREATE INDEX idx_notice_deleted 
        ON NOTICE (deleted_at);
        
        CREATE INDEX idx_notice_created_by 
        ON NOTICE (notice_created_by);
        
        -- ============================================================================
        -- CAMPAIGN 인덱스
        -- ============================================================================
        CREATE INDEX idx_campaign_status_scheduled 
        ON CAMPAIGN (campaign_status_cd, campaign_scheduled_at);
        
        CREATE INDEX idx_campaign_type 
        ON CAMPAIGN (campaign_type_cd);
        
        CREATE INDEX idx_campaign_template 
        ON CAMPAIGN (campaign_noti_template_id);
        
        CREATE INDEX idx_campaign_created 
        ON CAMPAIGN (created_at);
        
        CREATE INDEX idx_campaign_completed 
        ON CAMPAIGN (campaign_completed_at);
        
        -- ============================================================================
        -- NOTIFICATION 인덱스
        -- ============================================================================
        CREATE INDEX idx_noti_campaign 
        ON NOTIFICATION (noti_campaign_id);
        
        CREATE INDEX idx_noti_template 
        ON NOTIFICATION (noti_template_id);
        
        CREATE INDEX idx_noti_channel 
        ON NOTIFICATION (noti_channel_cd);
        
        CREATE INDEX idx_noti_created 
        ON NOTIFICATION (created_at);
        
        -- ============================================================================
        -- NOTIFICATION_TARGET 인덱스 (핵심 성능)
        -- ============================================================================
        -- 워커 조회용 (가장 중요!)
        CREATE INDEX idx_noti_target_status_queued 
        ON NOTIFICATION_TARGET (noti_target_status_cd, noti_target_queued_at);
        
        CREATE INDEX idx_noti_target_noti 
        ON NOTIFICATION_TARGET (noti_target_noti_id);
        
        CREATE INDEX idx_noti_target_account 
        ON NOTIFICATION_TARGET (noti_target_account_id);
        
        CREATE INDEX idx_noti_target_device 
        ON NOTIFICATION_TARGET (noti_target_device_id);
        
        CREATE INDEX idx_noti_target_provider 
        ON NOTIFICATION_TARGET (noti_target_provider_cd);
        
        CREATE INDEX idx_noti_target_sent 
        ON NOTIFICATION_TARGET (noti_target_sent_at);
        
        -- ============================================================================
        -- NOTIFICATION_DELIVERY_ATTEMPT 인덱스
        -- ============================================================================
        CREATE UNIQUE INDEX uk_delivery_target_attempt 
        ON NOTIFICATION_DELIVERY_ATTEMPT (noti_delivery_target_id, noti_delivery_attempt_no);
        
        CREATE INDEX idx_delivery_result 
        ON NOTIFICATION_DELIVERY_ATTEMPT (noti_delivery_result_cd);
        
        CREATE INDEX idx_delivery_attempted 
        ON NOTIFICATION_DELIVERY_ATTEMPT (noti_delivery_attempted_at);
        
        CREATE INDEX idx_delivery_error_cd 
        ON NOTIFICATION_DELIVERY_ATTEMPT (noti_delivery_provider_error_cd);
        
        CREATE INDEX idx_delivery_latency 
        ON NOTIFICATION_DELIVERY_ATTEMPT (noti_delivery_latency_ms);
        ```
        

## CASCADE 구현 요약

### 1. 유저 중심 알림 CASCADE

```mermaid
graph TD
    UA[USER_ACCOUNT 삭제<br/>Application 처리]
    
    subgraph "알림 시스템"
        UD[USER_DEVICE<br/>간접 CASCADE]
        UN[USER_NOTIFICATION<br/>간접 CASCADE]
        UNP[USER_NOTIFICATION_PREF<br/>간접 CASCADE]
        NJ[NOTIFICATION_JOB<br/>간접 CASCADE<br/>간소화 버전만]
        NT[NOTIFICATION_TARGET<br/>간접 CASCADE]
        NDA[NOTIFICATION_DELIVERY_ATTEMPT<br/>간접 CASCADE]
    end
    
    UA -.->|account_id 조회| UD
    UA -.->|account_id 조회| UN
    UA -.->|account_id 조회| UNP
    UA -.->|account_id 조회| NJ
    
    UD -.->|device_id 조회| NT
    NT -.->|noti_target_id 조회| NDA
    
    style UA fill:#ff6b6b,stroke:#c92a2a,stroke-width:3px
    style UD fill:#ffa8a8
    style UN fill:#ffa8a8
    style UNP fill:#ffa8a8
    style NJ fill:#ffd8a8
```

### 2. 공지 중심 CASCADE

```mermaid
graph TD
    NO[NOTICE 삭제]
    
    CK[campaign_key로<br/>CAMPAIGN 조회]
    
    subgraph "캠페인 CASCADE"
        CA[CAMPAIGN 삭제<br/>Application 처리]
        NF[NOTIFICATION<br/>CASCADE]
        NT[NOTIFICATION_TARGET<br/>CASCADE]
        UN[USER_NOTIFICATION<br/>CASCADE]
        NDA[NOTIFICATION_DELIVERY_ATTEMPT<br/>CASCADE]
    end
    
    NO --> CK
    CK -->|Application| CA
    CA --> NF
    NF --> NT
    NF --> UN
    NT --> NDA
    
    style NO fill:#ffe66d,stroke:#fab005,stroke-width:3px
    style CK fill:#fff3bf
    style CA fill:#ffec99
    style NF fill:#ffe066
    style NT fill:#ffd43b
    style UN fill:#ffd43b
    style NDA fill:#ffd43b
```

### 3. 캠페인 중심 CASCADE

```mermaid
graph TD
    CA[CAMPAIGN 삭제]
    
    subgraph "메시지 정의"
        NF[NOTIFICATION<br/>CASCADE<br/>1개 또는 N개]
    end
    
    subgraph "발송 이력"
        NT[NOTIFICATION_TARGET<br/>CASCADE<br/>디바이스별 발송]
        UN[USER_NOTIFICATION<br/>CASCADE<br/>사용자별 인앱 알림]
    end
    
    subgraph "전송 시도"
        NDA[NOTIFICATION_DELIVERY_ATTEMPT<br/>CASCADE<br/>재시도 이력]
    end
    
    CA --> NF
    NF --> NT
    NF --> UN
    NT --> NDA
    
    style CA fill:#a8e6cf,stroke:#2b8a3e,stroke-width:3px
    style NF fill:#c3fae8
    style NT fill:#96f2d7
    style UN fill:#96f2d7
    style NDA fill:#63e6be
```

### 영향 분석

| 삭제 대상 | 예상 건수 (공지 1개 기준) | 영향도 |
| --- | --- | --- |
| CAMPAIGN | 1개 | 저 |
| NOTIFICATION | 1개 (공통 메시지) | 중 |
| NOTIFICATION_TARGET | 1,000개 (1,000명 발송) | **매우 고** |
| NOTIFICATION_DELIVERY_ATTEMPT | 1,200개 (재시도 포함) | **매우 고** |
| USER_NOTIFICATION | 1,000개 | 고 |

**⚠️ 주의사항**:

- NOTICE와 CAMPAIGN은 `campaign_key`로 간접 참조
- NOTICE 삭제 시 Application에서 CAMPAIGN 조회 후 삭제 필요
- FK 제약 없음 (의도적 설계)

---

### 3. CAMPAIGN 삭제 체인 (알림 시스템)

```
CAMPAIGN 삭제 (campaign_id)
└─ NOTIFICATION (CASCADE)
   ├─ NOTIFICATION_TARGET (CASCADE)
   │  └─ NOTIFICATION_DELIVERY_ATTEMPT (CASCADE)
   └─ USER_NOTIFICATION (CASCADE)

```

### 영향 분석

| 삭제 대상 | 예상 건수 (캠페인 1개 기준) | 영향도 |
| --- | --- | --- |
| NOTIFICATION | 1~N개 (개인화 정도에 따라) | 중 |
| NOTIFICATION_TARGET | 1,000개 | **매우 고** |
| USER_NOTIFICATION | 1,000개 | 고 |

**⚠️ 주의사항**:

- 캠페인 삭제는 모든 발송 이력 삭제
- 운영 정책: 캠페인은 CANCELLED 상태로 변경 권장 (물리적 삭제 X)

---

### 4. NOTIFICATION_TEMPLATE 삭제 체인

```
NOTIFICATION_TEMPLATE 삭제 (noti_template_id)
├─ CAMPAIGN.noti_template_id (RESTRICT) ※ 사용 중이면 삭제 불가
└─ NOTIFICATION.noti_template_id (RESTRICT) ※ 사용 중이면 삭제 불가
```

## **API 명세 (API Specifications)**

- **목차:**
1. [공지사항 발행 API](#공지사항-발행-API)
2. [알림 목록 조회 API](#알림-목록-조회-API)
3. [알림 읽음 처리 API](#알림-읽음-처리-API)
4. [알림 수신 설정 조회 및 변경 API](#알림-수신-설정-조회-및-변경-API)

---

### 공지사항 발행 API

- **API 명세:** `POST /api/v1/notices/{noticeId}/publication`
    - Request Body
        
        ```json
        {
          "scheduled_at": "2026-02-01T10:00:00Z",  // Optional, 즉시 발송 시 생략
          "target_users": "ALL"  // "ALL" | "ACTIVE" | "INACTIVE_D3"
        }
        ```
        
        - **구현 상세 :**
            - **요청 (Request Body):**
                - `scheduled_at`: `OffsetDateTime` (Optional)
                    - 즉시 발송이면 미전달(Null)
                    - **JSON 예시가 `"2026-02-01T10:00:00Z"`(UTC Zulu)** 이므로, `LocalDateTime`보다 `OffsetDateTime`이 안전
                - `target_users`: `TargetUsersType` (Enum, Required)
                    - 허용 값: `ALL`, `ACTIVE`, `INACTIVE_D3`
            - **설계 이유:**
                - `LocalDateTime`은 타임존 정보가 없어 `"Z"` 입력을 받는 순간 의미가 손실될 수 있다.
                - API 계약이 ISO-8601 + timezone(‘Z’)를 포함하므로 `OffsetDateTime`이 계약과 1:1 매핑된다.
        
        ```java
        public record NoticePublishRequest(
            OffsetDateTime scheduledAt,          // Optional
            TargetUsersType targetUsers          // Required
        ) {}
        
        ```
        
        > 만약 내부 저장/스케줄러가 “서버 로컬 시간(KST)” 기준이라면, DTO는 OffsetDateTime, 서비스에서 scheduledAt.toInstant() 또는 ZonedDateTime으로 변환 후 저장하는 방식을 권장.
        > 
    - Response
        
        ```json
        {
          "message": "notice_publish_success",
          "data": {
            "campaign_id": 123,
            "total_targets": 450,
            "status": "RUNNING"
          }
        }
        ```
        
        - **구현 상세 :**
            - **응답 (Response Body):**
                - `campaign_id`: `Long`
                - `total_targets`: `Long`
                - `status`: `CampaignStatus` (Enum)
        
        ```java
        public record NoticePublishResponse(
        long campaignId,
        long totalTargets,
            CampaignStatus status
        ) {}
        ```
        
        ---
        
    - Enum 정의
        
        ```java
        public enum TargetUsersType {
            ALL,
            ACTIVE,
            INACTIVE_D3
        }
        
        public enum CampaignStatus {
            SCHEDULED,
            READY,
            RUNNING,
            COMPLETED,
            FAILED
        }
        ```
        
    - Validation 정의
        - **구현 상세 :**
            - **DTO(Bean Validation):** “요청 형식/범위” 검증
                - `target_users` 필수
            - **Service:** “유스케이스 규칙” 검증 + 분기
                - `scheduled_at` 과거 불가
                - `scheduled_at`이 null이면 즉시 발송 → `RUNNING`
                - `scheduled_at`이 존재하면 예약 발송 → `READY` (또는 `SCHEDULED`를 상태로 분리할지 결정)
                - target_users에 따라 대상자 산정 로직 호출
            - **Domain(Entity/VO):** “불변 조건(invariant)” 강제
                - Campaign 생성 시 key 규칙/상태 전이 규칙 등
- **권한 :**
    - 관리자 권한(`isAdminUser`)
- **구현 상세 :**
    - 공지 발행 요청 (`notice_id`)
    - 운영자에 의해 공지 발행(Publish) 액션 수행
    - 처리 로직:
        1. `notice_id`로 NOTICE 조회.
        2. **상태 검증:** 공지 상태가 `DRAFT` 인지 확인.
            - `PUBLISHED`, `DELETED` 상태인 경우 처리 중단.
        3. 공지 상태를 `PUBLISHED`로 변경하고 발행 시각 기록
        4. `CAMPAIGN` 생성.
            - `campaign_key = "NOTICE:{noticeId}"` 규칙 적용.
            - UNIQUE 제약으로 동일 공지의 중복 발송을 시스템 레벨에서 차단.
            - 초기 상태: `READY`.
        5. `NOTIFICATION_TEMPLATE` 조회.
            - `template_cd = "NOTICE_NEW"` 기준.
        6. 공지 + 템플릿 기반으로 `NOTIFICATION`(알림 원본) 생성.
        7. `USER_NOTIFICATION_PREF`를 기준으로 발송 대상 사용자 필터링.
            - 조건:
                - `noti_pref_type_cd = 'NOTICE'`
                - `noti_pref_push_enabled = TRUE`
        8. 대상 사용자 각각에 대해 `USER_NOTIFICATION` 생성.
            - UNIQUE(account_id, noti_id) 제약으로 중복 생성 방지.
            - 초기 상태: `is_read = FALSE`.
        9. 캠페인 상태를 `RUNNING`으로 변경.
    - **트랜잭션 관리:**
        - **원자적 처리 범위 (ACID 보장):**
            - NOTICE, CAMPAIGN, NOTIFICATION, USER_NOTIFICATION
        - **비원자 처리 범위 (비동기):**
            - NOTIFICATION_TARGET 생성 → CAMPAIGN 기반 Kafka 이벤트 발행 → 실제 푸시 전송
                - 이벤트 발행 시간은 `scheduled_at` 시간으로 진행
        - 상세 설명
            - 다음 작업은 **단일 트랜잭션**으로 처리:
                - NOTICE 상태 변경 / CAMPAIGN, NOTIFICATION, USER_NOTIFICATION 생성
            - 중간 실패 시 전체 롤백.
            - 트랜잭션 커밋 이후에만 발송 단계 진행.

### **알림 목록 조회 API**

- **API 명세:** `GET /api/v1/notifications`
    - Request Query String (선택)
        - **구현 상세 :**
            - **요청 (Query String):**
                - `is_read`: `Boolean` (Optional)
                    - 미전달 시 전체 조회
                    - 전달 시 읽음/안읽음 필터링
                - `limit`: `Integer` (Optional)
                    - 기본값 20
                    - 최대값 100 (초과 시 400 또는 서버에서 100으로 clamp 중 택1)
                - `offset`: `Integer` (Optional)
                    - 기본값 0
    - Response
        
        ```json
        {
          "message": "all_notifications_retrievie_success",
          "data": {
            "timestamp": "2026-01-12T10:40:00Z",
            "notifications": [
              {
                "id": "1",
                "type": "FEEDBACK_READY",
                "title": "피드백이 준비되었습니다",
                "message": "프로세스와 스레드 질문에 대한 AI 피드백이 준비되었습니다",
                "relatedId": "answer-001",
                "relatedType": "ANSWER",
                "deepLink": "/answers/answer-001/feedback",
                "isRead": false,
                "createdAt": "2026-01-12T10:36:00Z"
              },
              {
                "id": "2",
                "type": "DAILY_CHALLENGE",
                "title": "오늘의 문제를 풀어보세요",
                "message": "새로운 CS 기초 문제가 추가되었습니다",
                "relatedId": "q-123",
                "relatedType": "QUESTION",
                "deepLink": "/questions/q-123",
                "isRead": false,
                "createdAt": "2026-01-12T09:00:00Z"
              },
              {
                "id": "3",
                "type": "SESSION_COMPLETED",
                "title": "면접 세션이 완료되었습니다",
                "message": "시스템 디자인 답변에 대한 분석이 완료되었습니다",
                "relatedId": "session-550e8400",
                "relatedType": "SESSION",
                "deepLink": "/sessions/session-550e8400",
                "isRead": true,
                "createdAt": "2026-01-11T15:20:00Z"
              }
            ],
            "unreadCount": 2,
            "pagination": {
              "total": 15,
              "limit": 20,
              "offset": 0,
              "hasMore": false
            }
          }
        }
        ```
        
        **구현 상세 :**
        
        - **응답 (Response Body):**
            - `message`: `String`
            - `data.timestamp`: `OffsetDateTime`
                - `"2026-01-12T10:40:00Z"` 형태(UTC Offset 포함)이므로 `LocalDateTime` 대신 `OffsetDateTime` 사용
            - `data.notifications`: `List<NotificationItemDto>`
            - `data.unreadCount`: `int`
            - `data.pagination.total`: `int`
            - `data.pagination.limit`: `int`
            - `data.pagination.offset`: `int`
            - `data.pagination.has_more`: `boolean`
            
            ```java
            public record NotificationListResponse(
                OffsetDateTime timestamp,
                List<NotificationItemDto> notifications,
                int unreadCount,
                PaginationDto pagination
            ) {}
            
            public record NotificationItemDto(
                Long id,
                NotificationType type,
                String title,
                String message,
                String relatedId,
                RelatedType relatedType,
                String deepLink,
                boolean isRead,
                OffsetDateTime createdAt
            ) {}
            
            public record PaginationDto(
                int total,
                int limit,
                int offset,
                boolean hasMore
            ) {}
            
            ```
            
    - Enum 정의
        
        ```java
        public enum NotificationType {
            FEEDBACK_READY,
            DAILY_CHALLENGE,
            SESSION_COMPLETED
        }
        
        public enum RelatedType {
            ANSWER,
            QUESTION,
            SESSION
        }
        ```
        
    - Validation 정의
        
        **구현 상세 :**
        
        - **DTO(Bean Validation):** “요청 형식/범위” 검증
            - `limit`: 1 이상, 100 이하
            - `offset`: 0 이상
            - `is_read`: Boolean만 허용(문자/기타 값이면 400)
        - **Service:** “유스케이스 규칙” 검증 + 기본값 보정
            - `limit` 미전달 시 기본값 20 적용
            - `offset` 미전달 시 기본값 0 적용
            - (운영 정책) 과도한 `offset` 요청 제한이 필요하면 서비스에서 차단
        - **Domain(Entity/VO):** “불변 조건(invariant)” 강제
            - Notification 도메인의 `type`, `relatedType`, `deepLink` 규칙은 생성/저장 시점에 도메인에서 보장
            - 본 API는 조회 전용이므로 도메인 상태 변경 검증은 최소화
- **권한 :**
    - 로그인 사용자 (`IsAuthenticatedUser`) : 자신의 알림 목록만 조회
- **구현 상세 :**
    - 인증 토큰에서 `account_id`(현재 사용자) 추출.
    - 요청 파라미터 유효성 검증:
        - `size`는 최대값 제한(예: 100) 적용
        - `page`는 1 이상
        - `is_read`는 Boolean만 허용(그 외 값은 400)
    - `USER_NOTIFICATION`을 기준으로 사용자의 알림 목록을 최신순으로 조회한다.
        - 기본 정렬: `un.created_at DESC`
        - 필터 옵션:
            - `is_read` 미지정: 전체
            - `is_read` 지정: `un.user_noti_is_read = :isRead` 조건 적용
    - 알림 원본 정보는 `NOTIFICATION`과 조인하여 조회한다.
        - 제목/본문은 `noti_payload_json`에서 추출
        - 딥링크는 `n.noti_deeplink`로 제공
    - 조회 결과를 응답 DTO로 변환하여 반환한다.
        - `user_noti_id`, `is_read`, `created_at`
        - `title`, `body`, `deeplink`
        - (권장) `unread_count`는 별도 쿼리 또는 캐시로 제공

### **알림 읽음 처리 API**

- **API 명세:** `PATCH /api/v1/notifications/{notification_id}`
    - Path Variable
        - **구현 상세 :**
            - **요청 (Path Variable):**
                - `notification_id`: `Long`
                    - `USER_NOTIFICATION.user_noti_id` 식별자
    - Response
        
        ```json
        {
          "success": true,
          "data": {
            "id": "1",
            "isRead": true,
            "deepLink": "/answers/answer-001/feedback",
            "updatedAt": "2026-01-12T10:45:00Z"
          },
          "timestamp": "2026-01-12T10:45:00Z"
        }
        ```
        
        **구현 상세 :**
        
        - **응답 (Response Body):**
            - `success`: `boolean`
            - `data.id`: Long
                - `USER_NOTIFICATION.user_noti_id` 식별자
            - `data.isRead`: `boolean`
            - `data.deepLink`: `String`
            - `data.updatedAt`: `OffsetDateTime`
                - `"2026-01-12T10:45:00Z"` 형태이므로 `OffsetDateTime` 사용
            - `timestamp`: `OffsetDateTime`
    - Validation 정의
        - **구현 상세 :**
            - **DTO(Bean Validation):** “요청 형식/범위” 검증
                - `notification_id`는 양수(>0)만 허용
            - **Service:** “유스케이스 규칙” 검증 + 결과 해석
                - 업데이트 결과 row count로 “정상 처리 / 이미 처리됨 / 권한 없음 / 존재하지 않음”을 구분
            - **Domain(Entity/VO):** “불변 조건(invariant)” 강제
                - 읽음 처리 자체는 도메인 불변조건 위반 가능성이 낮으며 본 API는 단일 상태 플래그 변경이므로 도메인 검증은 최소화
- **권한 :**
    - 로그인 사용자 (`IsAuthenticatedUser`) : 자신의 알림만 읽음 처리
- **구현 상세 :**
    - 인증 토큰에서 `account_id`(현재 사용자) 추출.
    - 요청 파라미터 유효성 검증: `notificationId`가 숫자형인지 확인.
    - 사용자 알림 읽음 처리 수행.
        - 조건:
            - `user_noti_id = :notificationId`
            - `account_id = :accountId`
            - `user_noti_is_read = FALSE`
        - 업데이트 내용:
            - `user_noti_is_read = TRUE`
            - `user_noti_read_at = NOW()`
    - 영향받은 row 수를 기준으로 처리 결과 판단.
        - 1건 업데이트: 정상적으로 읽음 처리됨.
        - 0건 업데이트: 이미 읽음 처리된 알림이거나 존재하지 않거나 본인 소유가 아닌 알림
            - **정책:** 존재하지 않음은 404, 소유권 위반은 403, 이미 읽음은 200
    - 읽음 처리 완료 시 갱신된 알림 상태를 응답으로 반환
    - **동시성 제어**
        - Optimistic Lock 불필요 (읽음 처리는 멱등성 보장)
        - 여러 디바이스에서 동시 읽음 처리 시에도 안전
    - **설계 특이점**
        - **애플리케이션 로직 단순화:** 사전 SELECT 없이 UPDATE 한 번으로 처리 가능.

### **알림 수신 설정 조회 및 변경 API**

- **API 명세:**
    - GET /api/v1/notifications/preferences
        - Response
            
            ```json
            {
                "message": "notifications_preferences_retrieval_success",
                "data": {
                    "preferences": [
                        {
                            "type": "NOTICE",
                            "enabled": true
                        },
                        {
                            "type": "REVISIT",
                            "enabled": false
                        },
                        {
                            "type": "ANSWER_FEEDBACK",
                            "enabled": true
                        }
                    ]
                }
            }
            ```
            
            **구현 상세 :**
            
            - **응답 (Response Body):**
                - `message`: `String`
                - `data.preferences`: `List<NotificationPreferenceDto>`
                    - `type`: `NotificationPreferenceType` (Enum)
                    - `enabled`: `boolean`
                
                ```java
                public record NotificationPreferencesResponse(
                    List<NotificationPreferenceDto> preferences
                ) {}
                
                public record NotificationPreferenceDto(
                    NotificationPreferenceType type,
                    boolean enabled
                ) {}
                
                ```
                
    - PUT /api/v1/notifications/preferences
        - Request Body
            
            ```json
            {
              "preferences": {
                  "type": "REVISIT",
                  "enabled": true
              }
            }
            ```
            
            **구현 상세 :**
            
            - **요청 (Request Body):**
                - `preferences.type`: `NotificationPreferenceType` (Enum, Required)
                    - 허용 값: `NOTICE`, `REVISIT`, `ANSWER_FEEDBACK`
                - `preferences.enabled`: `Boolean` (Required)
            - **설계 이유:**
                - 수신 설정은 “특정 타입 1건을 토글”하는 유스케이스가 명확하므로, 단건 갱신 payload로 단순화한다.
                - 타입은 문자열이지만 계약 안정성을 위해 Enum으로 고정한다.
        - Response
            
            ```json
            {
                "message": "notifications_preferences_update_success",
                "data": null
            }
            ```
            
        - Enum 정의
            
            ```java
            public enum NotificationPreferenceType {
                NOTICE,
                REVISIT,
                ANSWER_FEEDBACK
            }
            ```
            
        - Validation 정의
            
            **구현 상세 :**
            
            - **DTO(Bean Validation):** “요청 형식/필수값” 검증
                - `preferences` 객체 필수
                - `preferences.type` 필수(Enum)
                - `preferences.enabled` 필수(Boolean)
            - **Service:** “유스케이스 규칙” 검증 + 영속화
                - 인증된 사용자(`account_id`) 기준으로만 갱신 수행
                - (정책) 미정의 타입 요청은 400 처리
            - **Domain(Entity/VO):** “불변 조건(invariant)” 강제
                - `USER_NOTIFICATION_PREF`는 `(account_id, noti_pref_type_cd)` 조합이 유일해야 함(UNIQUE)
                - enabled 값은 마지막 요청이 최종 상태가 되도록 도메인 모델은 “현재 상태”만 유지
- **권한 :** 로그인 사용자 (`IsAuthenticatedUser`): 자신의 알림 설정만 조회/변경 가능
- **구현 상세 :**
    - **처리 로직:**
        1. 인증 토큰에서 `account_id`(현재 사용자) 추출.
        2. 요청 바디 유효성 검증:
            - `noti_pref_type_cd`가 허용된 타입 코드인지 확인(화이트리스트/Enum).
            - `noti_pref_push_enabled`가 Boolean인지 확인.
        3. 사용자 알림 수신 설정을 **Upsert(Insert or Update)** 방식으로 저장한다.
            - 최초 설정이 없는 경우: 신규 row INSERT
            - 이미 설정이 존재하는 경우: `noti_pref_push_enabled`만 UPDATE
        4. 업데이트 시각을 기록한다.
            - 신규 생성 시: `created_at` / `updated_at` 설정
            - 기존 갱신 시: `updated_at = NOW()`
        5. 저장 결과(최종 enabled 상태)를 응답으로 반환한다.
    - **Upsert 설계 이유:**
        - 사용자 설정은 “현재 상태”만 중요하므로 **마지막 값으로 덮어쓰기**가 자연스럽다.
        - Upsert를 사용하면 “조회 후 분기(SELECT → INSERT/UPDATE)” 대비
            - 쿼리 수 감소, 경쟁 조건(race condition) 감소, 구현 단순화
        - UNIQUE 키 기반으로 동시 요청에도 최종 상태를 일관되게 유지할 수 있다.

## **사용 기술**

- **Backend:** JAVA / Spring Boot
- **Database:** PostgreSQL
- **Cache:** Redis
- **Asynchronous Task Queue:** Kafka
- **Push Provider:** FCM

# **이외 고려사항들**

### 성능 (Performance)

### 목표 SLA

```
공지 발행 API: 평균 응답 시간 500ms 이하 (3000명 대상)
알림 조회 API: 평균 응답 시간 100ms 이하
읽음 처리 API: 평균 응답 시간 50ms 이하
푸시 발송 지연: 평균 3초 이내 (큐 등록 → FCM 전송 완료)
```

### 최적화 전략

1. **DB 인덱스**
    - 워커 조회: `idx_status_queued (noti_target_status_cd, noti_target_queued_at)`
    - 알림 센터: `idx_account_read (account_id, user_noti_is_read, created_at)`
    - 중복 방지: `uk_dedupe_key (noti_target_dedupe_key)`
2. **배치 처리**
    - Kafka 메시지 배치 발행 (100건씩)
    - JDBC Batch Insert (1000건씩)
3. **파티셔닝**
    - NOTIFICATION_DELIVERY_ATTEMPT: 월별 파티셔닝 (attempted_at 기준)
4. **캐싱**
    - NOTIFICATION_TEMPLATE: Redis 캐시 (TTL 1시간)
    - 발송 통계: Redis 캐시 (TTL 5분)

### 보안 (Security)

### 1. 데이터 보호

- **개인정보**: USER_DEVICE의 push_token/endpoint는 암호화 저장 검토
- **접근 제어**: 관리자 API는 별도 인증 (Admin JWT)
- **Rate Limiting**: 토큰 등록 API는 IP당 시간당 100회 제한

### 2. FCM 인증

- **Private Key**: 환경 변수로 관리, Git 저장 금지
- **Key Rotation**: 6개월 주기 갱신 정책

### 3. 웹훅 검증

- **Signature Validation**: FCM 웹훅 수신 시 서명 검증
- **IP Whitelist**: FCM 서버 IP만 허용

### 확장성 (Scalability)

### 수평 확장 전략

```
현재: API 서버 1대, Worker 1대
Phase 1 (1,000명): API 2대, Worker 2대
Phase 2 (10,000명): API 4대, Worker 5대, Kafka 3-broker 클러스터
Phase 3 (100,000명): API Auto-scaling, Worker 10대+, RDS Read Replica
```

### 병목 지점 및 대응

| 구간 | 예상 병목 | 대응 방안 |
| --- | --- | --- |
| **팬아웃** | 대량 INSERT | JDBC Batch, 비동기 처리 |
| **Kafka** | 메시지 누적 | 파티션 증설, Consumer 증설 |
| **FCM 호출** | Rate Limit | Worker 증설, Exponential Backoff |
| **DB 조회** | 알림 센터 | 인덱스 최적화, Redis 캐시 |

### 운영 안정성 (Reliability)

### 1. 재시도 메커니즘

```
FCM 응답별 처리:
- 200 OK → SUCCESS, 재시도 중단
- 503 Service Unavailable → RETRYABLE, 재시도 큐 등록
- 400 Invalid Token → PERMANENT, USER_DEVICE.is_active = FALSE

재시도 정책:
- 최대 3회 재시도
- Exponential Backoff: 1분, 5분, 30분
- DLQ 이동 후 수동 처리
```

### 2. 모니터링 알림

```
알림 조건:
- 발송 성공률 < 90% (최소 5분 간격 체크)
- FCM 연속 실패 10회 이상
- Kafka Consumer Lag > 1000건
- DB Connection Pool 사용률 > 80%
```

### 3. 장애 대응

| 장애 유형 | 대응 방안 |
| --- | --- |
| **FCM 장애** | 재시도 큐 대기, 복구 후 자동 처리 |
| **DB 장애** | Read Replica로 Failover, 읽기 전용 모드 |
| **Kafka 장애** | 발송 일시 중단, 복구 후 큐 재처리 |
| **Worker 장애** | Auto-restart, Health Check 실패 시 알림 |

### 데이터 정합성 (Data Consistency)

### 1. 중복 발송 방지 (3단계 방어)

```
1단계: CAMPAIGN.campaign_key UNIQUE 제약
2단계: USER_NOTIFICATION UNIQUE (account_id, noti_id)
3단계: NOTIFICATION_TARGET.dedupe_key UNIQUE
```

### 2. 트랜잭션 격리 수준

```
공지 발행: REPEATABLE READ (재고 차감과 유사)
알림 조회: READ COMMITTED (일반 조회)
읽음 처리: READ COMMITTED (멱등성 보장)
```

### 3. 멱등성 보장

- 모든 쓰기 API는 UPSERT 패턴 또는 UNIQUE 제약 활용
- Kafka Consumer는 offset commit 전략 (at-least-once)

# **함께 논의하고 싶은 내용 (Open Questions)**

### 1. 메시지 큐 선택

**질문**: Kafka vs AWS SQS vs RabbitMQ 중 어떤 것이 Q-Feed 규모에 적합한가?

**현재 생각**:

- Kafka 선택 이유: AI 꼬리질문 이벤트를 DW로 확장 가능성
- 우려사항: 초기 100명 규모에서 Kafka 운영 부담이 크지 않을까?

**논의 포인트**:

- 개발 6주 내에 Kafka 클러스터 안정화 가능한지
- 대안으로 SQS FIFO로 시작 후 Kafka 전환 고려 여부

### 2. 푸시 발송 실패율 허용 범위

**질문**: 초기 MVP에서 몇 %의 발송 실패율까지 허용 가능한가?

**비즈니스 관점**:

- 공지사항: 95% 이상 도달 필수 (법적 공지 포함 가능)
- 재방문 유도: 85% 정도도 충분? (리텐션 효과 측정 필요)
- 답변 피드백: 90% 이상 (학습 동기 직결)

**논의 포인트**:

- 타입별 SLA 차등 적용 여부
- 실패 시 재발송 정책 (자동 vs 수동)

### 3. 알림 보관 정책

**질문**: USER_NOTIFICATION 데이터를 얼마나 보관할 것인가?

**제안안**:

```
읽은 알림: 30일 후 자동 삭제
안읽은 알림: 90일 후 자동 삭제
```

**논의 포인트**:

- 통계 목적으로 장기 보관 필요 여부
- 아카이빙 전략 (S3로 이동)

# **용어 정의 (Glossary)**

### 알림 타입 (Notification Type)

- **NOTICE**: 공지사항 알림 (시스템 점검, 업데이트 안내)
- **REVISIT**: 재방문 유도 알림 (D+3, D+7 리텐션 푸시)
- **ANSWER_FEEDBACK**: 답변 AI 피드백 완료 알림
- **PROJECT_REMINDER**: 프로젝트 작성 독려 알림

### 발송 상태 (Delivery Status)

**NOTICE:**

- **DRAFT**: 작성 중 (임시 저장)
- **PUBLISHED**: 발행됨 (푸시 발송 대기/진행 중)
- **COMPLETED**: 발송 완료
- **CANCELLED**: 발행 취소

**CAMPAIGN**:

- **SCHEDULED**: 발송 스케줄 예약
- **READY**: 실행 대기 중
- **RUNNING**: 팬아웃 진행 중
- **COMPLETED**: 발송 완료
- **FAILED**: 발송 실패
- **CANCELLED**: 발송 취소

**NOTIFICATION_TARGET**:

- **PENDING**: 발송 대기 (큐 등록됨)
- **RUNNING**: 워커 처리 중
- **SENT**: 발송 성공
- **FAILED**: 영구 실패
- **SKIPPED**: 발송 건너뜀 (비활성 디바이스)

**NOTIFICATION_DELIVERY_ATTEMPT**:

- **SUCCESS**: 발송 성공
- **RETRYABLE**: 재시도 가능한 실패
- **PERMANENT**: 영구 실패 (토큰 무효화)

### 기술 용어

- **팬아웃 (Fan-out)**: 1개 알림을 N명 사용자/디바이스로 확산하는 과정
- **Dedupe Key**: 중복 발송 방지를 위한 고유 키 (예: `NOTICE:123:account_456`)
- **Campaign Key**: 캠페인 중복 실행 방지 키 (예: `REVISIT:D3:20260115`)
- **FCM (Firebase Cloud Messaging)**: 구글의 푸시 알림 서비스
- **Web Push**: 브라우저 기반 푸시 알림 (Service Worker 사용)
- **Endpoint**: 웹 푸시를 수신하는 고유 URL (FCM이 생성)

### 약어

- **TTL**: Time To Live (데이터 보관 기간)
- **SLA**: Service Level Agreement (서비스 수준 협약)
- **DLQ**: Dead Letter Queue (처리 실패 메시지 보관)
- **MAU**: Monthly Active Users (월간 활성 사용자)
- **PWA**: Progressive Web App (프로그레시브 웹 앱)
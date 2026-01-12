# ERD Cloud Link
 - [ERD Cloud Link](https://www.erdcloud.com/d/bXiZqs7FNFkdGngFD)
## ERD Image
![image](https://github.com/user-attachments/assets/864b8997-a37d-478a-9e69-0dcec5738a80)

- Identifier(ID)
    - BIGINT
    - 서비스 확장성 고려
    - INT에서 BIGINT 변경 시 비용 높음
        - INT : 최대 값 약 42억(Unsigned)/21억(signed)
        - BIGINT : 최대 값 약 1844경/922경
    - 초기 BIGINT 지정

# 전체 CASCADE 체인
```
USER_ACCOUNT 삭제
├─ USER_DEVICE (CASCADE)
│  └─ NOTIFICATION_TARGET (CASCADE)
│     └─ NOTIFICATION_DELIVERY_ATTEMPT (CASCADE)
├─ USER_NOTIFICATION (CASCADE)
├─ USER_NOTIFICATION_PREF (CASCADE)
├─ USER_PTF (CASCADE)
│  └─ USER_PRJ (CASCADE)
│     └─ PRJ_HASHTAG (CASCADE)
├─ ANSWER (CASCADE)
│  ├─ ANSWER_METRIC (CASCADE)
│  └─ ANSWER_HASHTAG (CASCADE)
├─ FILE.account_id (SET NULL)
└─ NOTIFICATION_JOB (CASCADE) # 간소화 버젼에서만 적용

ANSWER_SESSION 삭제
└─ ANSWER (CASCADE)
    ├─ ANSWER_METRIC (CASCADE)
    ├─ ANSWER_HASHTAG (CASCADE)
    └─ FILE.answer_video_file_id (SET NULL)

QUESTION 삭제
├─ QUESTION_HIER (CASCADE)
├─ ANSWER (CASCADE)
│   ├─ ANSWER_METRIC (CASCADE)
│   ├─ ANSWER_HASHTAG (CASCADE)
│   └─ FILE.answer_video_file_id (SET NULL)
└─ HASHTAG_REL (CASCADE)

ANSWER 삭제
├─ ANSWER_METRIC (CASCADE)
└─ ANSWER_HASHTAG (CASCADE)

HASHTAG 삭제
├─ HASHTAG_REL (CASCADE)
└─ ANSWER_HASHTAG (CASCADE)

FILE 삭제
└─ ANSWER.answer_video_file_id (SET NULL)
```

## 주요 CASCADE 체인 요약

### 사용자 탈퇴 시 (USER_ACCOUNT 삭제)

```
USER_ACCOUNT 삭제
├─ USER_NOTIFICATION (CASCADE)
├─ NOTIFICATION_JOB (CASCADE)
├─ USER_PTF (CASCADE)
│  └─ USER_PRJ (CASCADE)
│     └─ PRJ_HASHTAG (CASCADE)
├─ ANSWER (CASCADE)
│  ├─ ANSWER_METRIC (CASCADE)
│  └─ ANSWER_HASHTAG (CASCADE)
├─ NOTIFICATION_TARGET (CASCADE)
│  └─ NOTIFICATION_DELIVERY_ATTEMPT (CASCADE)
├─ FILE.account_id (SET NULL)
└─ NOTIFICATION_JOB (CASCADE) # 간소화 버젼에서만 적용
```

### 캠페인 삭제 시 (CAMPAIGN 삭제)

```
CAMPAIGN 삭제
└─ NOTIFICATION (CASCADE)
   └─ USER_NOTIFICATION (CASCADE)
   └─ NOTIFICATION_TARGET (CASCADE)
      └─ NOTIFICATION_DELIVERY_ATTEMPT (CASCADE)
```

### 질문 삭제 시 (QUESTION 삭제)

```
QUESTION 삭제
├─ ANSWER (CASCADE)
│  ├─ ANSWER_METRIC (CASCADE)
│  └─ ANSWER_HASHTAG (CASCADE)
├─ QUESTION_HASHTAG (CASCADE)
└─ QUESTION_HIER (CASCADE)
```

### 주의사항

- **RESTRICT 정책**: QUESTION_CATEGORY, NOTIFICATION_TEMPLATE은 사용 중일 때 삭제 불가
- **SET NULL 정책**: FILE, NOTICE 작성자 정보는 삭제되어도 데이터는 유지

# USER_ACCTOUNT 테이블

- 사용자 계정의 핵심 정보를 관리하는 중앙 테이블
- OAuth 및 일반 로그인을 통합 관리하며, 모든 인증 방식의 사용자를 단일 테이블로 관리

## 설계 배경 및 핵심 결정 사항

### OAuth 우선 설계 + 일반 로그인 확장 대비

- 현재는 Kakao OAuth만 지원하지만, 향후 ID/PW 기반 일반 로그인 확장 가능성을 고려한 통합 설계입니다.
- `acctount_email`, `acctount_pwd_hash` 컬럼을 선택적(NULL 허용)으로 설계하여 OAuth 전용 사용자와 일반 로그인 사용자를 같은 테이블에서 관리합니다.
- OAuth 사용자는 이메일/비밀번호 없이도 계정 생성이 가능하며 나중에 일반 로그인을 추가 연동할 수 있습니다.

### 프로필 이미지: 파일 테이블 분리

- `file_id`를 통해 FILE 테이블을 참조하여 프로필 이미지를 관리합니다.
- URL 직접 저장 대신 파일 테이블 분리 방식을 선택한 이유:
    - 파일 메타데이터(크기, MIME 타입, 저장소 위치) 중앙 관리
    - 저장소 변경(Local → S3) 시 URL만 업데이트하면 되므로 유연성 확보
    - 파일 교체 이력 추적 가능 (Soft Delete)
    - 사용자별 파일 용량 제한 관리 용이
- `ON DELETE SET NULL`로 파일 삭제 시에도 계정은 유지되며, 기본 프로필 이미지로 대체됩니다.

### Soft Delete 방식 채택

- `deleted_at`을 통해 물리적 삭제 대신 논리적 삭제(Soft Delete)를 구현합니다.
- 탈퇴 사용자의 데이터를 일정 기간 보관하여 복구 요청 대응, 법적 의무 준수, 감사 추적을 지원합니다.
- 실제 데이터 삭제는 배치 작업으로 일정 기간(예: 30일) 경과 후 처리하여 실수로 인한 데이터 손실을 방지합니다.

### 계정 상태 관리: Enum vs DB

- `acctount_status_cd`를 VARCHAR 타입으로 설계하고 Application에서 Enum으로 관리합니다.
- 계정 상태는 시스템 고정 값으로 변경 빈도가 낮고 무배포 변경 요구사항이 없습니다.
    - ACTIVE: 활성
    - DORMANT: 휴면
    - SUSPENDED: 정지
    - WITHDRAWN: 탈퇴
- Enum 방식의 장점:
    - 타입 안정성 보장 (컴파일 타임 검증)
    - IDE 자동완성 지원
    - 잘못된 상태 코드 입력 방지
- DB에 별도 코드 테이블을 두지 않아 JOIN 없이 빠른 조회가 가능합니다.

### 이메일 인증 확장 대비

- OAuth는 이미 제공자(Kakao)가 이메일을 검증했으므로 별도 인증이 불필요하지만, 일반 로그인 확장 시 `acctount_email_verified` 컬럼 추가가 필요합니다.
- 현재 설계에서는 제외했으나, 마이그레이션으로 쉽게 추가 가능합니다.

### 닉네임 길이: 카카오 제약 기준

- Kakao 닉네임 최대 길이인 200자를 기준으로 VARCHAR(200)으로 설계했습니다.
    - [Kakao Developers](https://www.notion.so/2d14cff7232680eb978bcd97e334526a?pvs=21)
    - [MySQL Docs](https://dev.mysql.com/doc/refman/8.4/en/char.html)
- 이모지 등 특수문자 포함 시에도 안전한 저장을 보장합니다.

### 마지막 로그인 추적

- `account_last_login_at`으로 휴면 계정 판단 기준을 제공합니다.
- 1년 이상 로그인하지 않은 계정은 배치 작업으로 자동으로 휴면(DORMANT) 상태로 전환됩니다.
- 사용자 활동 패턴 분석, 이탈 사용자 파악 등에도 활용됩니다.

### CASCADE 영향 범위 (사용자 탈퇴 시)

- **USER_DEVICE** → CASCADE 삭제 (모든 디바이스 토큰)
- **USER_NOTIFICATION_PREF** → CASCADE 삭제 (모든 알림 설정)
- **USER_PTF** → CASCADE 삭제 (포트폴리오)
    - → **USER_PRJ** → CASCADE 삭제 (모든 프로젝트)
        - → **PRJ_HASHTAG** → CASCADE 삭제 (프로젝트 태그)
- **ANSWER** → CASCADE 삭제 (모든 답변)
    - → **ANSWER_METRIC** → CASCADE 삭제 (답변 평가 점수)
    - → **ANSWER_HASHTAG** → CASCADE 삭제 (답변 태그)
- **NOTIFICATION_TARGET** → CASCADE 삭제 (발송 대상)
    - → **NOTIFICATION_DELIVERY_ATTEMPT** → CASCADE 삭제 (전송 시도 이력)
- **USER_NOTIFICATION** → CASCADE 삭제 (모든 알림 이력)
- **FILE** → SET NULL (업로더 정보만 제거, 파일은 유지)
- **NOTICE** → SET NULL (작성자 정보만 제거, 공지는 유지)

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 계정 인조 식별자 | acctount_id | BIGINT | USER_ACCTOUNT | Y | - | Y | - | AUTO_INCREMENT |
| 계정 이메일 | account_email | VARCHAR(320) | USER_ACCTOUNT | N | - | - | - |  |
| 파일 식별자 | file_id | BIGINT | FILE | Y | - | - | Y |  |
| 상태 코드 | acctount_status_cd | VARCHAR(20) | USER_ACCTOUNT | Y | - | - | - |  |
| 닉네임 | acctount_nick_nm | VARCHAR(200) | USER_ACCTOUNT | Y | - | - | - |  |
| 생성일자 | created_at | TIMESTAMP | USER_ACCTOUNT | Y | CURRENT_TIMESTAMP | - | - |  |
| 삭제일자 | deleted_at | TIMESTAMP | USER_ACCTOUNT | N | - | - | - |  |
| 마지막 로그인 일시 | account_last_login_at | TIMESTAMP | USER_ACCTOUNT | N | - | - | - |  |

### 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| acctount_id | 사용자를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. |
| acctount_email | 사용자 이메일 주소입니다. **NULL 허용**으로 OAuth 전용 사용자는 이메일 없이도 가입 가능합니다. UNIQUE 제약으로 중복 이메일 방지하며, 최대 320자(RFC 5321 표준: local-part 64자 + @ + domain 255자)입니다. 향후 ID/PW 로그인 추가 시 필수 입력으로 변경될 수 있습니다. OAuth 사용자는 USER_OAUTH 테이블의 oauth_email을 사용합니다. |
| acctount_status_cd | **계정 상태를 나타내는 코드**입니다. Application에서 Enum으로 관리되며 다음 값을 가집니다: `ACTIVE`(활성), `DORMANT`(휴면), `SUSPENDED`(정지), `WITHDRAWN`(탈퇴). 기본값은 ACTIVE이며, 1년 이상 로그인하지 않으면 자동으로 DORMANT로 변경됩니다. 관리자가 부정 사용자를 SUSPENDED로 설정할 수 있으며, 탈퇴 시 WITHDRAWN으로 변경됩니다. VARCHAR(20)으로 향후 상태 추가 시에도 확장 가능합니다. |
| file_id | 사용자 프로필 이미지의 고유 번호입니다. FILE 테이블을 참조하는 외래 키(FK)로 NULL 허용됩니다. NULL인 경우 기본 프로필 이미지를 사용합니다. 파일 삭제 시 ON DELETE SET NULL로 계정은 유지되며 프로필 이미지만 기본값으로 변경됩니다. |
| acctount_nick_nm | 서비스 내부 닉네임입니다. 카카오 닉네임 크기 제약과 동일한 최대 200글자(UTF-8mb4 기준 800바이트)까지 입력됩니다.OAuth 로그인 시 Kakao 닉네임으로 초기 설정되며 사용자가 서비스 내에서 변경할 수 있습니다. 이모지, 특수문자 포함 가능합니다. |
| created_at | **계정 생성 시각**입니다. TIMESTAMP 타입으로 기본값은 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 가입 날짜 기준 통계, 신규 가입자 분석, 계정 연령 계산 등에 활용됩니다. NOT NULL로 모든 계정이 생성 시각을 가지도록 강제합니다. |
| deleted_at | **사용자 탈퇴 시각**입니다. 기본값은 NULL이며, 탈퇴 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 데이터 복구, 법적 의무 준수, 감사 추적을 지원합니다. 배치 작업으로 일정 기간(예: 30일) 경과 후 실제 삭제되며, NULL이 아닌 레코드는 탈퇴한 계정으로 간주되어 로그인이 차단됩니다. account_status_cd도 WITHDRAWN으로 변경됩니다. |
| account_last_login_at | **마지막 로그인 시각**입니다. Refresh Token 발급 시 자동으로 업데이트되며, **휴면 계정 판단의 기준**이 됩니다. 1년 이상 로그인하지 않은 계정은 배치 작업으로 account_status_cd=DORMANT로 변경됩니다. 사용자 활동 패턴 분석, 이탈 사용자 파악, 최근 활성 사용자 통계 등에도 활용됩니다. NULL 허용이며 최초 가입 시에는 NULL 상태입니다. |

### 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (acct_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 모든 사용자 조회의 기준이 되며 외래 키 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_email (account_email) | 이메일 중복을 방지하는 고유 인덱스입니다. NULL 값은 중복 체크에서 제외되므로 OAuth 전용 사용자(email=NULL)는 여러 명 존재할 수 있습니다. 이메일 기반 로그인, 비밀번호 찾기, 이메일 중복 확인 등에서 빠른 조회를 제공합니다. B-Tree 인덱스로 전방 일치 검색(email LIKE ‘user%’)도 지원합니다. |
| idx_status (acctount_status_cd, deleted_at) | **계정 상태 기반 조회 최적화**를 위한 복합 인덱스입니다. 활성 계정 조회 휴면 계정 목록 조회 등 가장 빈번한 쿼리 패턴을 커버합니다. 탈퇴 여부(deleted_at)와 함께 사용되어 효율적인 필터링을 제공합니다. |
| idx_file_id (file_id) | 파일 테이블과의 조인 성능을 최적화합니다. 프로필 이미지를 포함한 사용자 정보 조회 시 사용되며 특정 파일을 참조하는 사용자를 역으로 찾을 때도 활용됩니다. |
| idx_created_at (created_at) | 가입 날짜 기준 조회를 최적화합니다. 특정 기간 신규 가입자 통계, 일별/월별 가입 추이 분석 등에 사용됩니다. |
| idx_last_login (account_last_login_at) | 마지막 로그인 기준 조회를 최적화합니다. 휴면 계정 판단 배치 작업, 활동 사용자 분석, 이탈 위험 사용자 파악 등에 활용됩니다. 배치 작업에서 1년 이상 미로그인 계정을 찾을 때 필수적입니다. NULL 값도 인덱스에 포함되어 “한 번도 로그인하지 않은 계정” 조회도 최적화됩니다. |

# USER_OAUTH 테이블

- 사용자와 OAuth 제공자(Kakao, Google 등) 간의 연동 정보를 관리하는 테이블
- 한 사용자가 여러 OAuth 제공자를 연동할 수 있도록 N:M 관계를 지원

## 설계 배경 및 핵심 결정 사항

### 멀티 OAuth 제공자 지원

- 현재는 Kakao만 지원하지만, 향후 Google, Naver, GitHub 등 다양한 OAuth 제공자 확장을 고려한 설계입니다.
- 한 사용자가 여러 OAuth를 동시에 연동할 수 있어 편의성을 제공합니다 (예: Kakao로 가입 후 Google도 추가 연동).
- `oauth_provider_nm`과 `oauth_provider_user_id`의 조합으로 제공자별 고유 사용자를 식별합니다.

### OAuth 제공자 정보는 환경 변수로 관리

- OAuth Client ID, Secret 등 인증 정보는 DB가 아닌 환경 변수(application.yml, AWS Secrets Manager 등)로 관리합니다.
- 이 테이블은 **“어떤 사용자가 어느 OAuth 제공자와 연동되었는가”**만 기록하며, 인증 메타데이터는 저장하지 않습니다.
- 보안성 향상: DB 탈취 시에도 OAuth 인증 정보는 노출되지 않습니다.

### 연동 해제 지원 (Soft Unlink)

- `oauth_unliked_at` (오타 수정 필요: unliked → unlinked)을 통해 연동 해제 시점을 기록합니다.
- 완전 삭제 대신 Soft Unlink 방식으로 연동 이력을 보존하여 재연동 시 빠른 복구와 감사 추적을 지원합니다.
- 연동 해제 후 재연동 시 기존 레코드를 재활성화(`oauth_unliked_at = NULL`)할 수 있습니다.

### 최소한의 컬럼으로 단순화

- OAuth 프로필 정보(이메일, 이름, 프로필 이미지 등)는 USER_ACCT 테이블에서 통합 관리합니다.
- 이 테이블은 순수하게 “연동 관계”만 관리하여 중복 데이터를 최소화하고 정합성을 유지합니다.
- OAuth에서 제공하는 추가 정보가 필요하다면 Application 레벨에서 API 호출로 실시간 조회합니다.

### 마지막 로그인 추적

- `oauth_last_login_at`으로 각 OAuth 제공자별 마지막 로그인 시점을 추적합니다.
- 사용자가 여러 OAuth를 연동한 경우 어느 경로로 주로 로그인하는지 분석 가능합니다.
- USER_ACCT의 `acct_last_login_at`과 별도로 관리하여 제공자별 사용 패턴을 파악할 수 있습니다.

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OAuth 연동 인조 식별자 | oauth_id | BIGINT | USER_OAUTH | Y | - | Y | - | AUTO_INCREMENT |
| 계정 식별자 | acct_id | BIGINT | USER_ACCT | Y | - | - | Y |  |
| OAuth 제공자 이름 | oauth_provider_nm | VARCHAR(30) | USER_OAUTH | Y | - | - | - |  |
| OAuth 제공자 사용자 ID | oauth_provider_user_id | VARCHAR(255) | USER_OAUTH | Y | - | - | - |  |
| OAuth 연동 일시 | oauth_connected_at | TIMESTAMP | USER_OAUTH | Y | CURRENT_TIMESTAMP | - | - |  |
| OAuth 마지막 로그인 일시 | oauth_last_login_at | TIMESTAMP | USER_OAUTH | N | NULL | - | - |  |
| OAuth 연동 해제 일시 | oauth_unlinked_at | TIMESTAMP | USER_OAUTH | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| oauth_id | OAuth 연동을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 한 사용자가 여러 OAuth 제공자를 연동할 경우 각각 별도의 oauth_id를 가집니다. |
| acct_id | 이 OAuth 연동이 속한 계정의 ID입니다. USER_ACCT 테이블을 참조하는 외래 키(FK)로 계정 삭제 시 연동 정보도 함께 삭제가 필요합니다. 한 사용자가 여러 OAuth를 연동할 수 있으므로 NOT NULL이지만 UNIQUE는 아닙니다. |
| oauth_provider_nm | **OAuth 제공자의 이름**입니다. 현재는 ‘KAKAO’만 사용하며 향후 ’GOOGLE’, ‘NAVER’, ‘GITHUB’ 등으로 확장됩니다. 대문자로 통일하여 저장하며 Application에서 Enum으로 관리할 수 있습니다. 최대 30자로 대부분의 OAuth 제공자 이름을 수용 가능합니다. |
| oauth_provider_user_id | **OAuth 제공자가 부여한 고유 사용자 식별자**입니다. Google의 경우 ‘sub’ 클레임 값, Kakao는 ‘id’ 값이 저장됩니다. 제공자마다 형식이 다르므로 VARCHAR(255)로 충분한 공간을 확보했습니다. 이 값으로 OAuth 로그인 시 기존 연동을 찾아 USER_ACCT와 매핑합니다. |
| oauth_connected_at | **OAuth를 최초로 연동한 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 어떤 OAuth를 추가했는지 추적할 수 있으며 연동 순서를 파악하는 데 활용됩니다. 재연동 시에도 이 값은 변경되지 않고 최초 연동 시각을 유지합니다. |
| oauth_last_login_at | **이 OAuth 제공자를 통해 마지막으로 로그인한 일시**입니다. NULL 허용이며 OAuth 로그인 성공 시마다 현재 시각으로 업데이트됩니다. 사용자가 여러 OAuth를 연동한 경우 어느 경로를 주로 사용하는지 분석할 수 있습니다. |
| oauth_unlinked_at | **OAuth 연동을 해제한 일시**입니다. 기본값은 NULL이며 연동 해제 시 현재 시각이 저장됩니다. Soft Unlink 방식으로 물리적 삭제 대신 논리적 연동 해제를 구현하여 연동 이력을 보존합니다. 재연동 시 이 값을 NULL로 되돌려 기존 레코드를 재활성화할 수 있습니다. NULL이 아닌 경우 연동 해제 상태로 간주되어 해당 OAuth로 로그인이 불가능합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (oauth_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. |
| UNIQUE KEY uk_oauth_provider_user (oauth_provider_nm, oauth_provider_user_id) | **OAuth 제공자별 사용자 중복 연동 방지**를 위한 복합 유니크 인덱스입니다. 같은 제공자의 같은 사용자 ID로 여러 번 연동되는 것을 방지합니다. OAuth 로그인 시 기존 연동을 찾는 가장 중요한 조회 경로입니다. 예: (‘KAKAO’, ‘123456789’)는 하나만 존재 가능합니다. |
| idx_acct_id (acct_id) | 계정별 OAuth 연동 조회를 최적화합니다. 특정 사용자가 어떤 OAuth를 연동했는지 확인하거나 계정 삭제 시 관련 연동을 찾을 때 사용됩니다. |
| idx_provider (oauth_provider_nm) | 제공자별 연동 현황 조회를 최적화합니다. Kakao 사용자 수, Google 사용자 수 등 통계 분석에 활용됩니다. |
| idx_last_login (oauth_last_login_at) | 마지막 로그인 시점 기준 조회를 최적화합니다. 제공자별 활성 사용자 분석, 장기 미사용 OAuth 연동 파악 등에 사용됩니다. |
| idx_unlinked (oauth_unlinked_at) | 연동 해제 상태 필터링을 최적화합니다. 활성 연동과 해제된 연동을 빠르게 구분합니다. |
| idx_acct_provider (acct_id, oauth_provider_nm) | **계정별 특정 제공자 연동 확인**을 위한 복합 인덱스입니다. “이 사용자가 Kakao를 연동했는가?” 같은 쿼리를 최적화합니다. 연동 상태 확인, 추가 연동 가능 여부 판단 등에 활용됩니다. |
| idx_acct_active (acct_id, oauth_unlinked_at) | **계정의 활성 연동 조회**를 위한 복합 인덱스입니다. 특정 사용자의 현재 활성화된 OAuth 목록을 빠르게 조회합니다. 프로필 페이지에서 “연동된 계정” 목록 표시 등에 사용됩니다. |

# USER_OAUTH_REFRESH 테이블

- RTR (Refresh Token Rotation) 구현의 핵심 테이블
- Refresh Token의 생명주기와 사용 이력을 추적하여 보안 위협(토큰 재사용)을 실시간 탐지

## 설계 배경 및 핵심 결정 사항

### 보안: 토큰 해시 저장

- **평문 토큰을 절대 DB에 저장하지 않는다.** DB 탈취 시 모든 토큰이 노출되는 치명적 보안 위험을 방지하기 위해 SHA-256 해시값만 저장한다.
    - SALT 고려 필요
- 일방향 해시 함수 특성상 DB에서 역산이 불가능하므로, 탈취된 해시값으로는 실제 토큰을 생성할 수 없다.
- 클라이언트에서 받은 토큰을 해싱한 후 DB의 `refresh_token_hash`와 비교하여 검증한다.

### RTR 메커니즘: Family 기반 토큰 체인

- `family_id`를 통해 같은 로그인 세션에서 발급된 모든 토큰을 하나의 체인으로 관리한다.
- 토큰 갱신 시마다 새 토큰을 발급하고 이전 토큰은 `refresh_used=TRUE`로 표시하여 1회만 사용 가능하도록 제한한다.
- 이미 사용된 토큰(`refresh_used=TRUE`)이 재사용되면 **Reuse Detection**이 발동되어 해당 Family 전체를 무효화함으로써 공격을 차단한다.

### 성능 최적화: acct_id 비정규화

- `acct_id`를 `USER_OAUTH_RTR_FAMILY`를 거치지 않고 직접 참조하여 토큰 검증 시 JOIN 횟수를 줄인다 (2번 JOIN → 1번 JOIN).
- 사용자별 활성 토큰 조회, 특정 사용자의 모든 토큰 무효화 등 빈번한 쿼리의 성능을 크게 향상시킨다.
- 데이터 중복이 발생하지만 `acct_id`는 불변 속성이므로 업데이트 이상이 발생하지 않으며, 성능 이득이 중복의 단점을 상회한다.

### 감사 추적 및 보안 분석

- `refresh_used_at`, `created_at`을 통해 토큰의 전체 생명주기를 추적하고 비정상적인 사용 패턴을 탐지한다.
- 토큰이 발급 후 몇 초 이내에 사용되는 경우 자동화된 공격으로 의심할 수 있다.
- `refresh_expires_at`으로 공격 윈도우를 제한하며, 만료된 토큰은 배치 작업으로 정리한다.

### 데이터 정리 전략

- `refresh_used=TRUE`인 토큰은 감사 로그 목적으로 일정 기간(예: 30일) 보관 후 삭제한다.
- `refresh_expires_at` 기준으로 만료된 토큰을 주기적으로 정리하여 테이블 크기를 관리한다.

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Refresh Token 인조 식별자 | refresh_id | BIGINT | USER_OAUTH_REFRESH | Y | - | Y | - | AUTO_INCREMENT |
| 토큰 해시값 | refresh_token_hash | VARCHAR(64) | USER_OAUTH_REFRESH | Y | - | - | - | UNIQUE |
| Token Family ID | family_id | BIGINT | USER_OAUTH_RTR_FAMILY | Y | - | - | Y |  |
| 계정 ID (비정규화) | acct_id | BIGINT | USER_ACCT | Y | - | - | Y |  |
| 사용 여부 | refresh_used | BOOLEAN | USER_OAUTH_REFRESH | Y | FALSE | - | - |  |
| 사용 일시 | refresh_used_at | TIMESTAMP | USER_OAUTH_REFRESH | N | NULL | - | - |  |
| 만료 일시 | refresh_expires_at | TIMESTAMP | USER_OAUTH_REFRESH | Y | - | - | - |  |
| 생성 일시 | created_at | TIMESTAMP | USER_OAUTH_REFRESH | Y | CURRENT_TIMESTAMP | - | - |  |

### 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| refresh_id | Refresh Token을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 토큰 체인의 각 단계를 구분하고 감사 로그에서 특정 토큰을 참조할 때 사용됩니다. |
| refresh_token_hash | **보안 필수**: 클라이언트에 발급한 Refresh Token의 SHA-256 해시값입니다. 평문 토큰을 절대 저장하지 않으며, DB 탈취 시에도 원본 토큰을 알아낼 수 없습니다. 64자 고정 길이로 UNIQUE 제약이 있어 중복 발급을 방지합니다. 클라이언트로부터 받은 토큰을 해싱한 후 이 컬럼과 비교하여 검증합니다. |
| family_id | 이 토큰이 속한 Token Family의 ID입니다. RTR의 핵심으로, 같은 로그인 세션에서 발급된 모든 토큰이 동일한 Family에 속합니다. 재사용 방지 시 이 Family ID를 기준으로 모든 관련 토큰을 무효화합니다. Family가 삭제되면 CASCADE로 토큰도 함께 삭제가 필요합니다 |
| acct_id | 이 토큰의 소유자인 계정 ID입니다. **비정규화 설계**로 `USER_OAUTH_RTR_FAMILY`를 거치지 않고 직접 계정을 참조합니다. 토큰 검증 시 JOIN 횟수를 줄여 성능을 향상시키고 사용자별 토큰 조회/무효화를 빠르게 처리합니다. 계정 삭제 시 CASCADE로 토큰도 함께 삭제가 필요합니다. |
| refresh_used | **RTR의 핵심**: 이 토큰이 사용되었는지 여부를 나타냅니다. 기본값은 FALSE이며 토큰 갱신 시 TRUE로 변경됩니다. `used=TRUE`인 토큰이 재사용되면 재사용 방지가 발동되어 보안 위협을 감지하고 Family 전체를 무효화합니다. 토큰은 1회만 사용 가능하며 이를 통해 탈취된 토큰의 재사용을 즉시 차단합니다. |
| refresh_used_at | 토큰이 사용된 정확한 일시를 기록합니다. `used=FALSE`인 경우 NULL이며, `used=TRUE`로 변경될 때 현재 시각이 저장됩니다. 감사 추적 보안 분석(비정상적으로 빠른 사용 패턴 탐지), 사용자 행동 패턴 분석에 활용됩니다. `created_at`과의 차이를 계산하여 토큰의 실제 수명을 파악할 수 있습니다. |
| refresh_expires_at | 토큰의 만료 일시입니다. 이 시각 이후에는 토큰을 사용할 수 없습니다. 보안상 필수적으로 공격 윈도우를 제한하며 만료된 토큰은 배치 작업으로 자동 정리됩니다. NOT NULL로 모든 토큰이 반드시 만료 시간을 가지도록 강제합니다. |
| created_at | 토큰이 생성된 일시입니다. 기본값으로 현재 시각이 자동 설정됩니다. 토큰 체인의 순서를 추적하고 Family 내에서 토큰 발급 이력을 시간순으로 조회할 때 사용됩니다. 감사 로그 타임라인 구성, 시간대별 토큰 발급 패턴 분석에도 활용됩니다. |

### 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (refresh_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. |
| UNIQUE KEY (refresh_token_hash) | 토큰 해시의 고유성을 보장합니다. 동일한 토큰이 중복 저장되는 것을 방지하며 토큰 검증 시 가장 빈번하게 사용되는 조회 경로입니다. VARCHAR(64) 문자열 인덱스이므로 빠른 조회를 위해 UNIQUE 제약과 함께 인덱스가 자동 생성됩니다. |
| idx_family_id (family_id) | Family별 토큰 체인 조회를 최적화합니다. 특정 Family의 모든 토큰을 시간순으로 조회하거나 Family 무효화 시 관련 토큰을 찾을 때 사용됩니다. |
| idx_acct_id (acct_id) | 계정별 토큰 조회를 최적화합니다. 특정 사용자의 모든 토큰 조회, 사용자별 토큰 무효화 등에 사용됩니다. |
| idx_used (refresh_used) | 사용 여부 기준 조회를 최적화합니다. 미사용 토큰 조회, 사용된 토큰 정리 배치 등에 활용됩니다. |
| idx_expires_at (refresh_expires_at) | 만료 시간 기준 조회를 최적화합니다. 만료된 토큰 필터링, 배치 정리 작업에서 사용됩니다. |
| idx_family_created (family_id, created_at DESC) | Family 내 토큰을 생성 시간 역순으로 조회할 때 사용됩니다. 토큰 체인의 최신 토큰을 빠르게 찾거나 발급 이력을 시간순으로 추적할 때 최적화됩니다. |
| idx_cleanup (refresh_expires_at, refresh_used) | 배치 정리 작업 전용 인덱스입니다. 만료되고 사용된 토큰을 효율적으로 찾아 삭제할 때 사용됩니다. 대량 삭제 시 성능을 크게 향상시킵니다. |
| idx_acct_unused (acct_id, refresh_used, refresh_expires_at) | **가장 빈번한 쿼리 패턴 최적화**: 특정 사용자의 미사용 활성 토큰을 조회할 때 사용됩니다. 세 컬럼이 모두 WHERE 절에 사용되므로 복합 인덱스로 최적의 성능을 제공합니다. 토큰 검증 사용자 세션 관리 등 핵심 기능에서 활용됩니다. |

# USER_OAUTH_RTR_FAMILY 테이블

- RTR (Refresh Token Rotation) 구현을 위한 Token Family 관리 테이블
- 같은 로그인 세션에서 발급된 모든 Refresh Token을 하나의 Family로 그룹화하여 추적

## 설계 배경 및 핵심 결정 사항

### RTR의 핵심: Token Family 개념

- **하나의 로그인 세션 = 하나의 Family**로 관리하여 토큰 체인을 추적합니다.
- 토큰 갱신 시마다 새 토큰을 발급하지만 같은 Family에 속하도록 하여 연속성을 유지합니다.
- 이미 사용된 토큰이 재사용되면 (Reuse Detection) 해당 Family 전체를 무효화하여 보안 위협을 차단합니다.

### 디바이스별 세션 분리

- 한 사용자가 여러 디바이스에서 로그인하면 각 디바이스마다 별도의 Family가 생성됩니다.
- 예: 스마트폰(Family ID: 100), 노트북(Family ID: 101), 태블릿(Family ID: 102)
- 각 디바이스는 독립적인 토큰 체인을 유지하며, 한 디바이스의 보안 위협이 다른 디바이스에 영향을 주지 않습니다.

### Family UUID vs Family ID

- `family_id`: 데이터베이스 내부 식별자 (AUTO_INCREMENT)
- `family_uuid`: 전역 고유 식별자 (UUID v4)
    - 외부 API 노출 시 사용
    - 분산 시스템에서 충돌 방지
    - 보안: ID 추측 불가능

### 디바이스 추적을 통한 보안 강화

- `device_info` (User-Agent): 사용자에게 “어떤 기기에서 로그인했는지” 알림 제공
- `client_ip`: 의심스러운 위치에서의 접근 탐지
- 보안 알림: “Windows에서 Chrome 브라우저로 서울에서 로그인했습니다”

### Family 수명 관리

- `expires_at`: Family의 최대 수명 (일반적으로 30일)
    - 개별 Refresh Token의 만료(7일)와는 별개
    - 30일 동안 한 번도 사용하지 않으면 Family 전체 만료
- `last_used_at`: 마지막 토큰 갱신 시각
    - 활동 기반으로 Family 수명 추적
    - 장기 미사용 세션 파악

### Revoke (무효화) 메커니즘

- `revoked`: 무효화 여부 플래그
- `revoked_at`: 무효화 시각
- `revoked_reason`: 무효화 사유 추적
    - `REUSE_DETECTED`: 토큰 재사용 감지 (공격)
    - `USER_LOGOUT`: 사용자 직접 로그아웃
    - `EXPIRED`: 만료
    - `ADMIN_ACTION`: 관리자 강제 로그아웃
    - `SECURITY_BREACH`: 보안 위반

### Family가 없으면 안 되는 이유

- Reuse Detection 불가능: 어느 토큰 체인에서 재사용이 발생했는지 추적 불가
- 디바이스별 관리 불가능: 모든 디바이스의 토큰이 섞여서 관리됨
- 부분 무효화 불가능: 한 디바이스만 로그아웃시키고 싶어도 전체 무효화 필요
- 보안 알림 불가능: 어느 디바이스에서 의심스러운 활동이 있었는지 알 수 없음

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Token Family 인조 식별자 | family_id | BIGINT | USER_OAUTH_RTR_FAMILY | Y | - | Y | - | AUTO_INCREMENT |
| Family UUID | family_uuid | VARCHAR(36) | USER_OAUTH_RTR_FAMILY | Y | - | - | - | UNIQUE |
| 계정 식별자 | acct_id | BIGINT | USER_ACCT | Y | - | - | Y |  |
| 디바이스 정보 | family_device_info | VARCHAR(1000) | USER_OAUTH_RTR_FAMILY | N | NULL | - | - |  |
| 클라이언트 IP | family_client_ip | VARCHAR(45) | USER_OAUTH_RTR_FAMILY | N | NULL | - | - |  |
| 생성일시 | family_created_at | TIMESTAMP | USER_OAUTH_RTR_FAMILY | Y | CURRENT_TIMESTAMP | - | - |  |
| 마지막 사용일시 | family_last_used_at | TIMESTAMP | USER_OAUTH_RTR_FAMILY | Y | CURRENT_TIMESTAMP | - | - |  |
| 만료일시 | family_expires_at | TIMESTAMP | USER_OAUTH_RTR_FAMILY | Y | - | - | - |  |
| 무효화 여부 | family_revoked | BOOLEAN | USER_OAUTH_RTR_FAMILY | Y | FALSE | - | - |  |
| 무효화 일시 | family_revoked_at | TIMESTAMP | USER_OAUTH_RTR_FAMILY | N | NULL | - | - |  |
| 무효화 사유 | family_revoked_reason | VARCHAR(100) | USER_OAUTH_RTR_FAMILY | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| family_id | Token Family를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. USER_OAUTH_REFRESH 테이블에서 이 ID를 외래 키로 참조하여 토큰 체인을 구성합니다. 내부 시스템에서만 사용되며 외부에 노출되지 않습니다. |
| family_uuid | **전역 고유 식별자**로 UUID v4 형식(36자)입니다. 외부 API 응답이나 클라이언트에게 Family를 식별할 때 사용됩니다. family_id와 달리 추측이 불가능하여 보안성이 높으며, 분산 시스템에서도 충돌 없이 고유성을 보장합니다. UNIQUE 제약으로 중복 생성을 방지합니다. 예: “550e8400-e29b-41d4-a716-446655440000” |
| acct_id | 이 Family가 속한 계정의 ID입니다. USER_ACCT 테이블을 참조하는 외래 키(FK)로 계정 삭제 시 Family도 함께 삭제가 필요합니다. 한 사용자가 여러 디바이스에서 로그인하면 동일한 acct_id를 가진 여러 Family가 생성됩니다. |
| family_device_info | **디바이스 정보 (User-Agent)**를 저장합니다. 로그인한 브라우저와 운영체제를 식별할 수 있으며, 보안 알림 시 “Chrome on Windows”처럼 사용자에게 표시됩니다. 최대 1000자로 긴 User-Agent 문자열을 수용할 수 있습니다. NULL 허용이지만 보안 강화를 위해 저장을 권장합니다. 예: “Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36” |
| family_client_ip | **클라이언트 IP 주소**입니다. IPv4(예: “192.168.1.100”)와 IPv6(예: “2001:0db8:85a3::8a2e:0370:7334”) 모두 저장 가능하도록 VARCHAR(45)로 설정했습니다. 의심스러운 지역에서의 접근 탐지, 보안 알림에 활용됩니다. NULL 허용이지만 보안 강화를 위해 저장을 권장합니다. |
| family_created_at | **Family 생성 일시**입니다. 로그인한 시각을 의미하며 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. Family의 수명을 계산하거나 언제 어디서 로그인했는지 추적하는 데 사용됩니다. NOT NULL로 모든 Family가 생성 시각을 가지도록 강제합니다. |
| family_last_used_at | **마지막 사용 일시**입니다. 이 Family에 속한 토큰이 갱신될 때마다 자동으로 현재 시각으로 갱신됩니다(ON updated CURRENT_TIMESTAMP). 장기 미사용 세션을 파악하거나 활성 세션과 휴면 세션을 구분하는 기준이 됩니다. 보안 대시보드에서 “마지막 활동: 2시간 전”처럼 표시할 수 있습니다. |
| family_expires_at | **Family의 최대 수명**입니다. 일반적으로 생성 시점으로부터 30일 후로 설정됩니다. 개별 Refresh Token의 만료(보통 7일)와는 별개로 Family 자체의 절대적 만료 시각입니다. 이 시각 이후에는 Family에 속한 모든 토큰이 무효화됩니다. 장기간 유지되는 세션을 제한하여 보안을 강화합니다. NOT NULL로 모든 Family가 만료 시각을 가지도록 강제합니다. |
| family_revoked | **무효화 여부 플래그**입니다. 기본값은 FALSE이며 TRUE로 설정되면 이 Family에 속한 모든 토큰이 즉시 무효화됩니다. Reuse Detection 발동, 사용자 로그아웃, 관리자 강제 로그아웃 등 다양한 사유로 설정될 수 있습니다. revoked=TRUE인 Family의 토큰으로는 갱신이 불가능하며, 재로그인이 필요합니다. |
| family_revoked_at | **무효화된 정확한 시각**입니다. revoked=FALSE인 경우 NULL이며 revoked=TRUE로 변경될 때 현재 시각이 저장됩니다. 언제 어떤 이유로 세션이 종료되었는지 추적하는 감사 로그 역할을 합니다. 보안 분석 시 “어제 오후 3시에 의심스러운 활동으로 인해 강제 로그아웃됨”처럼 활용할 수 있습니다. |
| family_revoked_reason | **무효화 사유**를 나타내는 코드입니다. 가능한 값: `REUSE_DETECTED`(토큰 재사용 감지), `USER_LOGOUT`(사용자 로그아웃), `EXPIRED`(만료), `ADMIN_ACTION`(관리자 조치), `SECURITY_BREACH`(보안 위반) 등. Application에서 Enum으로 관리하며, 보안 이벤트 분석, 사용자 알림, 감사 로그에 활용됩니다. 예: “보안 위협이 감지되어 모든 디바이스에서 로그아웃되었습니다.” |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (family_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. USER_OAUTH_REFRESH 테이블에서 이 키를 참조하여 토큰 체인을 조회할 때 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_family_uuid (family_uuid) | Family UUID의 고유성을 보장하는 인덱스입니다. 외부 API에서 UUID로 Family를 조회할 때 사용되며, UUID 중복 생성을 방지합니다. 예: GET /api/sessions/{family_uuid} |
| idx_acct_id (acct_id) | 계정별 Family 조회를 최적화합니다. 특정 사용자의 모든 활성 세션(디바이스)을 조회하거나, 계정 삭제 시 관련 Family를 찾을 때 사용됩니다. |
| idx_revoked (family_revoked) | 무효화 상태 기준 조회를 최적화합니다. 활성 Family(`revoked=FALSE`)만 필터링하거나, 무효화된 Family를 배치 정리할 때 사용됩니다. |
| idx_expires_at (family_expires_at) | 만료 시간 기준 조회를 최적화합니다. 만료된 Family를 찾아 정리하는 배치 작업에서 사용됩니다. |
| idx_last_used (family_last_used_at) | 마지막 사용 시각 기준 조회를 최적화합니다. 장기 미사용 세션을 파악하거나, 활성도가 낮은 Family를 찾을 때 사용됩니다. |
| idx_acct_active (acct_id, family_revoked, family_expires_at) | **사용자의 활성 세션 조회 전용 복합 인덱스**입니다. 가장 빈번한 쿼리 패턴인 “특정 사용자의 현재 유효한 Family 목록”을 최적화합니다. WHERE acct_id=? AND revoked=FALSE AND expires_at > NOW() 형태의 쿼리에서 세 컬럼 모두 인덱스를 활용하여 최고 성능을 제공합니다. 프로필 페이지의 “활성 기기” 목록 표시 등에 사용됩니다. |
| idx_cleanup (family_revoked, family_expires_at) | **배치 정리 작업 전용 복합 인덱스**입니다. 무효화되었거나 만료된 Family를 효율적으로 찾아 삭제할 때 사용됩니다. WHERE revoked=TRUE OR expires_at < NOW() 형태의 쿼리를 최적화하여 대량 삭제 시 성능을 향상시킵니다. |

# HASHTAG 테이블

- 기술 스택을 해시태그화하여 저장하는 기준 테이블
- 질문(QUESTION), 답변(ANSWER), 프로젝트(USER_PRJ)에 태깅되어 검색 및 추천의 핵심 축 역할

## 설계 배경 및 핵심 결정 사항

### DB 중심 설계 vs Enum-only 접근

- **DB 테이블 방식 채택**하여 태그 메타데이터를 유연하게 관리합니다.
- 기술 스택 태그는 시스템 고정이지만, 검색/추천 핵심 축이므로 N:M 관계와 인덱싱을 고려한 DB 중심 설계가 적합합니다.
- Enum-only 방식의 한계:
    - 태그 메타데이터(설명, 정렬 순서, 동의어, 다국어) 확장 시 코드 수정 필요
    - 태그 추가/수정마다 배포 필요
    - 200개 이상의 기술 스택을 Enum으로 관리하면 가독성 저하
- DB 테이블 방식의 장점:
    - 태그 메타데이터를 데이터로 관리 (설명, 카테고리, 동의어 등)
    - 마이그레이션으로 태그 추가/수정 가능 (현재 무배포 요구 없음)
    - Elasticsearch 등 검색 엔진 확장 시 RDB를 단일 소스로 유지

### Enum과의 혼용 전략

- **타입 안정성**: Enum은 표준 코드 미러 용도로만 사용
- **Source of Truth**: DB가 진실의 원천
- Application 시작 시 DB에서 로드하여 캐시 검증

### 태그 변경 관리

- **현재 요구사항**: 무배포 태그 관리 없음
- 태그 추가/수정은 마이그레이션 스크립트로 관리
- Application 재배포 없이 태그 추가 가능

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 해시 태그 인조 식별자 | tag_id | BIGINT | HASHTAG | Y | - | Y | - | AUTO_INCREMENT |
| 해시 태그 이름 | tag_nm | VARCHAR(100) | HASHTAG | Y | - | - | - | UNIQUE |
| 태그 상세 설명 | tag_desc | VARCHAR(255) | HASHTAG | N | - | - | - |  |
| 사용 여부 | use_yn | BOOLEAN | HASHTAG | Y | TRUE | - | - |  |
| 생성 일시 | created_at | TIMESTAMP | HASHTAG | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정 일시 | updated_at | TIMESTAMP | HASHTAG | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| tag_id | 해시태그를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 중간 테이블(QUES_HASHTAG, ANS_HASHTAG, PRJ_HASHTAG)에서 이 ID를 외래 키로 참조하여 N:M 관계를 구성합니다. |
| tag_nm | **해시태그의 이름**입니다. 기술 스택 이름을 저장하며, 예: “Java”, “Spring Boot”, “React”, “PostgreSQL”. 최대 100자까지 가능하며(약 30글자 한글), UNIQUE 제약으로 중복 태그를 방지합니다. 대소문자 구분을 위해 케이스를 통일하여 저장하는 것을 권장합니다 (예: “React”, “react” 중 하나로 통일). 검색 시 자주 사용되므로 인덱스가 필수입니다. |
| tag_desc | **해당 태그가 어떤 의미인지 상세 설명**입니다. 예: “Java” → “객체지향 프로그래밍 언어, 엔터프라이즈 애플리케이션 개발에 널리 사용”. 최대 255자까지 가능하며 NULL 허용으로 선택적 입력이 가능합니다. 사용자에게 태그 추천 시 도움말로 표시하거나 검색 품질 향상을 위해 활용할 수 있습니다. |
| use_yn | **사용 여부 플래그**입니다. 기본값은 TRUE이며, FALSE로 설정하면 비활성 태그로 간주됩니다. 완전히 삭제하지 않고 숨기고 싶을 때 사용합니다 (Soft Disable). 예: 더 이상 사용하지 않는 구버전 기술 스택 (AngularJS → Angular로 통합). 비활성 태그는 새로운 태깅에서 제외되지만 기존 태깅은 유지됩니다. |
| created_at | **태그 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 언제 어떤 기술 스택이 추가되었는지 추적할 수 있으며,최신 트렌드 기술 파악에 활용할 수 있습니다. NOT NULL로 모든 태그가 생성 시각을 가지도록 강제합니다. |
| updated_at | **태그 수정 일시**입니다. 태그 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 태그 설명, 카테고리, 정렬 순서 등이 변경될 때마다 기록되어 변경 이력 추적에 활용할 수 있습니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (tag_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 중간 테이블에서 이 키를 참조하여 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_tag_nm (tag_nm) | **태그 이름의 고유성을 보장**하는 인덱스입니다. 중복 태그 생성을 방지하며, 태그 이름으로 조회하는 가장 빈번한 쿼리 패턴을 최적화합니다. 예: “Spring Boot” 태그가 이미 존재하는지 확인, 태그 이름으로 태그 ID 조회 등. |
| idx_use (use_yn) | 사용 여부 기준 필터링을 최적화합니다. 활성 태그(`use_yn=TRUE`)만 조회하거나, 비활성 태그 목록을 관리할 때 사용됩니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최신 추가 태그 목록, 특정 기간 추가된 태그 통계 등에 활용됩니다. |
| FULLTEXT INDEX ft_tag_nm (tag_nm) | **태그 이름 전문 검색**을 위한 인덱스입니다. 사용자가 “Spring”을 입력하면 “Spring Boot”, “Spring Framework”, “Spring Security” 등을 빠르게 찾아줍니다. LIKE ’%Spring%’보다 훨씬 빠른 성능을 제공합니다. |
| FULLTEXT INDEX ft_tag_desc (tag_desc) | 태그 설명 전문 검색을 위한 인덱스입니다. 태그 이름뿐 아니라 설명에 포함된 키워드로도 검색할 수 있습니다. 예: “객체지향” 검색 시 “Java”, “C++” 등이 태그 설명을 통해 검색됩니다. |

# HASHTAG N:M 매핑 테이블

- 해시태그와 다른 엔티티(질문, 답변, 프로젝트) 간의 N:M 관계를 관리하는 중간 테이블 그룹
- 기술 스택 태그를 통한 검색, 필터링, 추천의 핵심 구조

## 설계 배경 및 핵심 결정 사항

### N:M 관계의 필요성

- **한 질문/답변/프로젝트에 여러 해시태그**, **한 해시태그가 여러 질문/답변/프로젝트에 사용**되는 다대다 관계를 구현합니다.
- 중간 테이블 없이는 N:M 관계를 정규화된 형태로 표현할 수 없습니다.
- 예시:
    - 질문 “Spring Boot와 JPA를 활용한 API 설계 방법은?” → “Spring Boot”, “JPA”, “API” 태그
    - 답변에서 “React”, “TypeScript” 언급 → “React”, “TypeScript” 태그
    - 프로젝트 “E-commerce 플랫폼” → “Spring Boot”, “React”, “MySQL”, “Docker” 태그

### 테이블 분리 전략

- QUESTION_HASHTAG, ANSWER_HASHTAG, PRJ_HASHTAG를 **별도 테이블로 분리**합니다.
- 통합 테이블 대신 분리한 이유:
    - 각 엔티티 타입별 명확한 의미 구분
    - 타입 구분 컬럼 없이 간단한 구조 유지
    - 엔티티별 독립적인 인덱스 최적화 가능
    - FK 제약으로 참조 무결성 보장 용이
- 통합 테이블 방식의 단점:
    - `entity_type` + `entity_id` 구조 필요
    - 복잡한 FK 제약 또는 제약 없이 관리
    - 혼재된 데이터로 인한 인덱스 효율 저하

### 복합 기본 키 사용

- 각 테이블 모두 **(엔티티_id, tag_id) 복합 PK**를 사용합니다.
- 인조 식별자(AUTO_INCREMENT) 대신 자연 키 방식 채택 이유:
    - 관계 자체가 유일하므로 추가 ID 불필요
    - 저장 공간 절약
    - 조회 쿼리 단순화
    - 중복 관계 자동 방지

### 타임스탬프 추가

- `created_at`으로 태깅 시점을 기록합니다.
- 언제 태그가 추가되었는지 추적하여 태깅 이력 분석에 활용
- 태그 트렌드 변화, 시간대별 태깅 패턴 파악 가능

### 역방향 조회 지원

- 태그 ID로 해당 태그가 달린 모든 질문/답변/프로젝트 조회 가능
- 예: “Spring Boot” 태그로 관련 질문 검색
- `idx_tag` 인덱스로 역방향 조회 성능 최적화

### CASCADE 영향 범위 (태그 삭제 시)

- **QUESTION_HASHTAG** → CASCADE 삭제 (해당 태그가 달린 모든 질문 매핑)
- **ANSWER_HASHTAG** → CASCADE 삭제 (해당 태그가 달린 모든 답변 매핑)
- **PRJ_HASHTAG** → CASCADE 삭제 (해당 태그가 달린 모든 프로젝트 매핑)

## QUESTION_HASHTAG 테이블

### CASCADE 삭제 정책

- `question_id`: ON DELETE CASCADE - 질문 삭제 시 태그 매핑도 삭제
- `tag_id`: ON DELETE CASCADE - 태그 삭제 시 매핑도 삭제

### 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 질문 식별자 | question_id | BIGINT | QUESTION | Y | - | Y | Y |  |
| 태그 식별자 | tag_id | BIGINT | HASHTAG | Y | - | Y | Y |  |
| 생성일시 | created_at | TIMESTAMP | QUESTION_HASHTAG | Y | CURRENT_TIMESTAMP | - | - |  |

### 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| question_id | 태그가 달린 질문의 ID입니다. QUESTION 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 첫 번째 구성 요소입니다. ON DELETE CASCADE로 질문 삭제 시 태깅도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 태깅이 질문을 참조하도록 강제합니다. |
| tag_id | 질문에 달린 태그의 ID입니다. HASHTAG 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 두 번째 구성 요소입니다. ON DELETE CASCADE로 태그 삭제 시 모든 태깅도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 태깅이 태그를 참조하도록 강제합니다. |
| created_at | 질문에 태그가 추가된 일시입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 태깅 이력 추적, 태그 트렌드 분석 등에 활용됩니다. NOT NULL로 모든 태깅이 생성 시각을 가지도록 강제합니다. |

### 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (question_id, tag_id) | 복합 기본 키로 클러스터드 인덱스입니다. 질문별 태그 조회를 최적화하며, 같은 질문-태그 조합의 중복을 자동으로 방지합니다. |
| idx_tag (tag_id) | 태그별 질문 조회(역방향)를 최적화합니다. 특정 태그가 달린 모든 질문을 검색할 때 사용되며, 외래 키 인덱스로도 기능합니다. 예: “Spring Boot” 태그가 달린 모든 질문 검색. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 태깅된 질문, 특정 기간 태깅 통계 등에 사용됩니다. |

## ANSWER_HASHTAG 테이블

### CASCADE 삭제 정책

- `answer_id`: ON DELETE CASCADE - 답변 삭제 시 태그 매핑도 삭제
- `tag_id`: ON DELETE CASCADE - 태그 삭제 시 매핑도 삭제

### 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 답변 식별자 | answer_id | BIGINT | ANSWER | Y | - | Y | Y |  |
| 태그 식별자 | tag_id | BIGINT | HASHTAG | Y | - | Y | Y |  |
| 생성일시 | created_at | TIMESTAMP | ANSWER_HASHTAG | Y | CURRENT_TIMESTAMP | - | - |  |

### 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| answer_id | 태그가 달린 답변의 ID입니다. ANSWER 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 첫 번째 구성 요소입니다. ON DELETE CASCADE로 답변 삭제 시 태깅도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 태깅이 답변을 참조하도록 강제합니다. |
| tag_id | 답변에 달린 태그의 ID입니다. HASHTAG 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 두 번째 구성 요소입니다. ON DELETE CASCADE로 태그 삭제 시 모든 태깅도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 태깅이 태그를 참조하도록 강제합니다. |
| created_at | 답변에 태그가 추가된 일시입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 답변 작성 시 언급한 기술 스택 추적, 사용자의 기술 역량 분석 등에 활용됩니다. NOT NULL로 모든 태깅이 생성 시각을 가지도록 강제합니다. |

### 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (answer_id, tag_id) | 복합 기본 키로 클러스터드 인덱스입니다. 답변별 태그 조회를 최적화하며, 같은 답변-태그 조합의 중복을 자동으로 방지합니다. |
| idx_tag (tag_id) | 태그별 답변 조회(역방향)를 최적화합니다. 특정 태그가 달린 모든 답변을 검색할 때 사용되며, 외래 키 인덱스로도 기능합니다. 예: “React” 태그가 달린 모든 답변 검색. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 태깅된 답변, 특정 기간 태깅 통계 등에 사용됩니다. |

## PRJ_HASHTAG 테이블

### CASCADE 삭제 정책

- `prj_id`: ON DELETE CASCADE - 프로젝트 삭제 시 태그 매핑도 삭제
- `tag_id`: ON DELETE CASCADE - 태그 삭제 시 매핑도 삭제

### 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 프로젝트 식별자 | prj_id | BIGINT | USER_PRJ | Y | - | Y | Y |  |
| 태그 식별자 | tag_id | BIGINT | HASHTAG | Y | - | Y | Y |  |
| 생성일시 | created_at | TIMESTAMP | PRJ_HASHTAG | Y | CURRENT_TIMESTAMP | - | - |  |

### 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| prj_id | 태그가 달린 프로젝트의 ID입니다. USER_PRJ 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 첫 번째 구성 요소입니다. ON DELETE CASCADE로 프로젝트 삭제 시 태깅도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 태깅이 프로젝트를 참조하도록 강제합니다. |
| tag_id | 프로젝트에 달린 태그의 ID입니다. HASHTAG 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 두 번째 구성 요소입니다. ON DELETE CASCADE로 태그 삭제 시 모든 태깅도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 태깅이 태그를 참조하도록 강제합니다. |
| created_at | 프로젝트에 태그가 추가된 일시입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 프로젝트 기술 스택 변경 이력, 트렌드 분석 등에 활용됩니다. NOT NULL로 모든 태깅이 생성 시각을 가지도록 강제합니다. |

### 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (prj_id, tag_id) | 복합 기본 키로 클러스터드 인덱스입니다. 프로젝트별 태그 조회를 최적화하며, 같은 프로젝트-태그 조합의 중복을 자동으로 방지합니다. |
| idx_tag (tag_id) | 태그별 프로젝트 조회(역방향)를 최적화합니다. 특정 태그가 달린 모든 프로젝트를 검색할 때 사용되며, 외래 키 인덱스로도 기능합니다. 예: “Docker” 태그가 달린 모든 프로젝트 검색. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 태깅된 프로젝트, 특정 기간 태깅 통계 등에 사용됩니다. |

# FILE 테이블

- 시스템에서 사용되는 모든 파일을 중앙 관리하는 실체 테이블
- 프로필 이미지, 프로젝트 아키텍처 다이어그램, 첨부파일 등 모든 파일 정보 통합 관리

## 설계 배경 및 핵심 결정 사항

### 파일 정보 중앙 집중 관리

- 파일 URL을 각 테이블에 직접 저장하지 않고 **별도 FILE 테이블로 분리**하여 다음 이점을 확보합니다:
    - 파일 메타데이터(크기, MIME 타입, 해시, 저장소 위치) 중앙 관리
    - 저장소 변경(Local → S3 → CDN) 시 URL만 업데이트하면 되므로 유연성 확보
    - 파일 교체 이력 추적 가능 (Soft Delete)
    - 사용자별/전체 파일 용량 제한 관리 용이
    - 중복 파일 탐지 (file_hash 활용)

### 원본 파일명 vs 저장 파일명 분리

- **원본 파일명**(사용자가 업로드한 실제 이름)과 **저장 파일명**(서버에 저장된 UUID 이름)을 분리합니다.
- 이유:
    - 한글/특수문자 파일명으로 인한 파일시스템 호환성 문제 방지
    - 파일명 충돌 방지 (UUID 사용)
    - 보안: 원본 파일명으로 파일 경로 추측 불가

### 파일 해시를 통한 중복 탐지

- `file_hash` (SHA-256)를 저장하여 **동일한 파일의 중복 저장을 방지**합니다.
    - SALT 고려 필요
- 사용자가 같은 파일을 여러 번 업로드해도 물리적으로는 1개만 저장하고 FILE 레코드만 별도 생성할 수 있습니다.
- 저장소 비용 절감 및 관리 효율성 향상

### 파일 카테고리 분류

- `file_category`로 파일 용도를 분류하여 관리 및 정책 적용:
    - `PROFILE`: 프로필 이미지 (USER_ACCOUNT.file_id)
    - `ARCHITECTURE`: 프로젝트 아키텍처 다이어그램 (USER_PRJ.arch_file_id)
    - `ATTACHMENT`: 일반 첨부파일
    - `DOCUMENT`: 문서 파일
    - `TEMP`: 임시 파일 (정기 삭제 대상)
- 카테고리별 정책 적용 가능:
    - PROFILE: 최대 5MB, 이미지만 허용
    - ARCHITECTURE: 최대 10MB, 이미지/PDF 허용
    - TEMP: 24시간 후 자동 삭제

### Soft Delete 방식

- `file_deleted_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 파일 삭제 후 일정 기간(예: 7일) 동안 복구 가능하도록 유예 기간 제공
- 실제 파일 삭제는 배치 작업으로 처리하여 실수로 인한 데이터 손실 방지

### CASCADE 영향 범위 (파일 삭제 시)

- **USER_ACCOUNT.file_id** → SET NULL (프로필 이미지 제거, 기본 이미지로 대체)
- **USER_PRJ.file_id** → SET NULL (아키텍처 다이어그램 제거, 프로젝트는 유지)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 파일 인조 식별자 | file_id | BIGINT | FILE | Y | - | Y | - | AUTO_INCREMENT |
| 원본 파일명 | file_original_name | VARCHAR(500) | FILE | Y | - | - | - |  |
| 저장 파일명 | file_stored_name | VARCHAR(500) | FILE | Y | - | - | - |  |
| 파일 경로 | file_path | VARCHAR(1000) | FILE | Y | - | - | - |  |
| 파일 확장자 | file_ext | VARCHAR(20) | FILE | Y | - | - | - |  |
| 파일 크기 | file_size | BIGINT | FILE | Y | - | - | - |  |
| 파일 해시 | file_hash | CHAR(64) | FILE | N | NULL | - | - |  |
| MIME 타입 | file_mime_type | VARCHAR(100) | FILE | Y | - | - | - |  |
| 저장소 타입 | file_storage_type | VARCHAR(20) | FILE | Y | ‘LOCAL’ | - | - |  |
| 파일 URL | file_url | VARCHAR(2000) | FILE | N | NULL | - | - |  |
| 생성일시 | created_at | TIMESTAMP | FILE | Y | CURRENT_TIMESTAMP | - | - |  |
| 삭제일시 | deleted_at | TIMESTAMP | FILE | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| file_id | 파일을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. USER_ACCOUNT, USER_PRJ 등 여러 테이블에서 외래 키로 참조하여 파일을 연결합니다. |
| file_original_name | **사용자가 업로드한 원본 파일명**입니다. 예: “면접 준비자료.pdf”, “프로필사진.jpg”. 최대 500자까지 저장 가능하며, 한글, 이모지, 특수문자 등 모든 문자를 지원합니다. 파일 다운로드 시 이 이름으로 제공하여 사용자 경험을 향상시킵니다. NOT NULL로 모든 파일이 원본 이름을 가지도록 강제합니다. |
| file_stored_name | **서버에 실제로 저장된 파일명**입니다. UUID 기반으로 생성되어 충돌을 방지합니다. 예: “a3c5e7f9-4b2d-4e1a-9f3c-1234567890ab.pdf”. 파일시스템 호환성 문제를 방지하고, 파일명으로 경로를 추측할 수 없어 보안에 유리합니다. 최대 500자까지 저장 가능하며, NOT NULL로 필수 입력을 강제합니다. |
| file_path | **파일의 전체 저장 경로**입니다. 저장소 타입에 따라 다른 형식을 가집니다. LOCAL: “/uploads/2025/01/profile/a3c5e7f9.jpg”, S3: “s3://my-bucket/prod/2025/01/profile/a3c5e7f9.jpg”. 최대 1000자까지 저장 가능하며, 파일 접근 및 관리에 사용됩니다. NOT NULL로 모든 파일이 경로를 가지도록 강제합니다. |
| file_ext | **파일 확장자**입니다. 점(.)을 제외한 확장자만 저장합니다. 예: “jpg”, “pdf”, “png”. 대소문자는 소문자로 통일하여 저장하는 것을 권장합니다. 최대 20자까지 가능하며, 파일 타입 검증 및 필터링에 사용됩니다. NOT NULL로 모든 파일이 확장자를 가지도록 강제합니다. |
| file_size | **파일 크기 (바이트 단위)**입니다. BIGINT 타입으로 최대 9 exabytes까지 저장 가능합니다 (실제로는 몇 GB 이내). 사용자별 용량 제한, 전체 스토리지 사용량 통계 등에 활용됩니다. NOT NULL로 모든 파일이 크기 정보를 가지도록 강제합니다. |
| file_hash | **파일의 SHA-256 해시값 (64자)**입니다. 파일 내용의 무결성 검증 및 중복 파일 탐지에 사용됩니다. NULL 허용이지만, 중복 방지를 위해 저장을 권장합니다. 동일한 파일을 여러 사용자가 업로드해도 file_hash로 중복을 감지하여 물리적으로는 1개만 저장할 수 있습니다. CHAR(64)로 고정 길이를 사용하여 인덱스 성능을 최적화합니다. |
| file_mime_type | **파일의 MIME 타입 (Content-Type)**입니다. 예: “image/jpeg”, “application/pdf”, “video/mp4”. HTTP 응답 시 Content-Type 헤더로 사용되며, 브라우저가 파일을 올바르게 처리할 수 있도록 합니다. 최대 100자까지 가능하며, 파일 업로드 시 검증 및 보안 체크에 활용됩니다. NOT NULL로 모든 파일이 MIME 타입을 가지도록 강제합니다. |
| file_storage_type | **파일이 저장된 저장소 타입**입니다. 가능한 값: “LOCAL” (로컬 파일시스템), “S3” (AWS S3), “CLOUDFRONT” (AWS CloudFront CDN), “GCS” (Google Cloud Storage). 기본값은 LOCAL이며, 저장소별로 다른 접근 방법 및 URL 생성 로직을 적용합니다. 저장소 마이그레이션 시 이 값을 업데이트하여 관리할 수 있습니다. NOT NULL로 모든 파일이 저장소 타입을 가지도록 강제합니다. |
| file_url | **파일에 접근할 수 있는 전체 URL**입니다. LOCAL: “[http://localhost:8080/files/a3c5e7f9.jpg](http://localhost:8080/files/a3c5e7f9.jpg)”, S3: “[https://s3.amazonaws.com/bucket/a3c5e7f9.jpg](https://s3.amazonaws.com/bucket/a3c5e7f9.jpg)”, CDN: “[https://cdn.example.com/a3c5e7f9.jpg](https://cdn.example.com/a3c5e7f9.jpg)”. 최대 2000자까지 가능하며, NULL 허용으로 URL이 동적으로 생성되는 경우 비워둘 수 있습니다. 사용자에게 파일을 제공할 때 이 URL을 사용합니다. |
| created_at | **파일이 업로드된 시각**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 파일 생성 이력, 오래된 파일 정리, 통계 분석 등에 활용됩니다. NOT NULL로 모든 파일이 생성 시각을 가지도록 강제합니다. |
| deleted_at | **파일이 삭제된 시각**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 복구 가능성을 유지합니다. 배치 작업으로 일정 기간 (예: 7일) 경과 후 실제 파일 삭제 및 레코드 삭제를 처리합니다. NULL이 아닌 레코드는 삭제된 파일로 간주되어 접근이 차단됩니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (file_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 다른 테이블에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| idx_stored_name (file_stored_name) | 저장된 파일명으로 조회를 최적화합니다. 파일 접근 요청 시 file_stored_name으로 FILE 레코드를 찾을 때 사용됩니다. 파일 다운로드, 접근 권한 검증 등에서 빈번하게 사용되는 조회 패턴입니다. |
| idx_hash (file_hash) | 파일 해시로 중복 검사를 최적화합니다. 파일 업로드 전 동일한 파일이 이미 존재하는지 빠르게 확인할 수 있습니다. NULL 값도 인덱스에 포함되지만 실제 중복 체크는 NOT NULL 해시만 사용합니다. |
| idx_deleted (file_deleted_at) | 삭제 상태 기준 필터링을 최적화합니다. 활성 파일(`deleted_at IS NULL`)과 삭제된 파일을 빠르게 구분합니다. 배치 정리 작업에서 삭제 대상 파일을 찾을 때 사용됩니다. |
| idx_created (file_created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 업로드 파일 조회, 특정 기간 업로드 통계 등에 사용됩니다. |
| idx_storage (file_storage_type) | 저장소 타입별 조회를 최적화합니다. S3로 마이그레이션 대상 파일 찾기, 저장소별 용량 통계 등에 활용됩니다. |
| idx_ext (file_ext) | 확장자별 조회를 최적화합니다. 이미지 파일만 조회, 특정 확장자 파일 검색 등에 사용됩니다. |

# QUESTION 테이블

- 면접 질문 데이터를 관리하는 핵심 기준 테이블
- CS 이론, 시스템 설계, 프로젝트 경험 등 다양한 면접 질문을 체계적으로 저장

## 설계 배경 및 핵심 결정 사항

### 질문 카테고리 체계

- 면접 질문을 **3가지 주요 카테고리**로 분류합니다:
    - **CS**: Computer Science 이론 질문 (자료구조, 알고리즘, 네트워크, OS 등)
    - **SYSTEM_DESIGN**: 시스템 설계 질문 (아키텍처, 확장성, 성능 최적화 등)
    - **PROJECT**: 프로젝트 경험 질문 (Personalization, 개인 경험 기반)
- `question_ctg` 컬럼으로 카테고리를 구분하며, Application에서 Enum으로 관리 가능합니다.

### 질문 카테고리 테이블 분리

- **카테고리를 별도 QUESTION_CATEGORY 테이블로 관리**하여 재배포 없이 수정 가능하도록 설계합니다.
- `question_ctg` 컬럼은 QUESTION_CATEGORY 테이블의 `question_ctg`를 참조하는 외래 키(FK)입니다.
- DB 기반 카테고리 관리 방식 선택 이유:
    - 카테고리 추가/수정 시 코드 변경 없이 DB 변경 만으로 반영 가능
    - 카테고리 설명(description) 등 메타데이터를 데이터로 관리
    - 무배포 운영: 새 카테고리 추가 시 Application 재배포 불필요
    - 향후 카테고리별 정책(난이도 분포, 출제 비율 등) 확장 용이
- Application에서 Enum을 선택적으로 병행 사용 가능:
    - DB가 진실의 원천(Source of Truth)
    - Enum은 타입 안정성 및 IDE 자동완성 용도
    - 시작 시 DB에서 로드하여 Enum과 검증

### 질문 유형 코드

- `question_type_cd`로 질문의 세부 유형을 분류합니다.
- 카테고리 내에서 더 세밀한 분류 제공:
    - CS 카테고리: “DATA_STRUCTURE”, “ALGORITHM”, “NETWORK”, “DATABASE”, “OS”
    - SYSTEM_DESIGN 카테고리: “ARCHITECTURE”, “SCALABILITY”, “PERFORMANCE”, “RELIABILITY”
    - PROJECT 카테고리: “TECHNICAL_CHALLENGE”, “TEAM_COLLABORATION”, “PROBLEM_SOLVING”

### 질문 내용 길이

- `question_content`는 VARCHAR(200)으로 설계되어 **200자**까지 저장 가능합니다.
- 면접 질문은 일반적으로 간결하게 작성되므로 충분한 길이입니다.
- 예시:
    - “HTTP와 HTTPS의 차이점을 설명해주세요.” (20자)
    - “대용량 트래픽을 처리하기 위한 시스템 설계 전략을 설명해주세요.” (35자)
    - “프로젝트에서 가장 어려웠던 기술적 문제와 해결 방법을 설명해주세요.” (38자)

### 사용 여부 관리

- `use_yn`으로 질문의 활성화/비활성화를 관리합니다.
- 비활성 질문은 새로운 답변 작성에서 제외되지만, 기존 답변 데이터는 유지됩니다.
- 완전 삭제 대신 Soft Disable 방식으로 이력 보존:
    - 예: 더 이상 트렌드에 맞지 않는 질문을 비활성화하되, 과거 답변은 유지

### Soft Delete 방식

- `deleted_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 질문 삭제 후에도 기존 답변 데이터와의 관계를 유지할 수 있습니다.
- 실제 데이터 삭제는 배치 작업으로 일정 기간 경과 후 처리합니다.

### 질문 수정 이력 추적

- `created_at`: 질문 최초 등록 시각
- `updated_at`: 질문 내용 수정 시각 (ON updated CURRENT_TIMESTAMP)
- 질문 내용이나 카테고리가 변경되었을 때 추적 가능합니다.

### 해시태그 연결 (N:M)

- QUESTION_HASHTAG 중간 테이블을 통해 기술 스택 태그와 연결됩니다.
- 한 질문에 여러 태그, 한 태그가 여러 질문에 사용 가능합니다.
- 예: “Spring Boot의 Auto Configuration 원리를 설명하세요” → “Spring Boot”, “Java” 태그

### CASCADE 삭제 정책

- `question_ctg`: ON DELETE RESTRICT - 사용 중인 카테고리 삭제 방지

### CASCADE 영향 범위 (질문 삭제 시)

- **ANSWER** → CASCADE 삭제 (해당 질문의 모든 답변)
    - → **ANSWER_METRIC** → CASCADE 삭제 (답변 평가 점수)
    - → **ANSWER_HASHTAG** → CASCADE 삭제 (답변 태그)
- **QUESTION_HASHTAG** → CASCADE 삭제 (질문 태그)
- **QUESTION_HIER** → CASCADE 삭제 (질문 계층 구조)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 질문 인조 식별자 | question_id | BIGINT | QUESTION | Y | - | Y | - | AUTO_INCREMENT |
| 질문 내용 | question_content | VARCHAR(200) | QUESTION | Y | - | - | - |  |
| 질문 유형 코드 | question_type_cd | VARCHAR(50) | QUESTION | Y | - | - | - |  |
| 질문 카테고리 | question_ctg | VARCHAR(50) | QUESTION_CATEGORY | Y | - | - | Y |  |
| 사용 여부 | use_yn | BOOLEAN | QUESTION | Y | TRUE | - | - |  |
| 생성일시 | created_at | TIMESTAMP | QUESTION | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | QUESTION | N | - | - | - |  |
| 삭제일시 | deleted_at | TIMESTAMP | QUESTION | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| question_id | 질문을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. ANS, QUESTION_HASHTAG, QUESTION_HIER 등 여러 테이블에서 외래 키로 참조하여 질문과 연결됩니다. |
| question_content | **면접 질문의 내용**입니다. 예: “HTTP와 HTTPS의 차이점을 설명해주세요”, “대규모 트래픽을 처리하는 시스템 설계 방법은?”, “프로젝트에서 가장 어려웠던 기술적 문제는?”. 최대 200자까지 가능하며 면접 질문은 간결하게 작성되므로 충분한 길이입니다. NOT NULL로 모든 질문이 내용을 가지도록 강제합니다. 전문 검색(FULLTEXT INDEX)을 통해 키워드 기반 질문 검색을 지원할 수 있습니다. |
| question_type_cd | **질문의 세부 유형 코드**입니다. 카테고리 내에서 더 세밀한 분류를 제공합니다. 가능한 값 예시: CS 카테고리 - “DATA_STRUCTURE”, “ALGORITHM”, “NETWORK”, “DATABASE”, “OS”; SYSTEM_DESIGN 카테고리 - “ARCHITECTURE”, “SCALABILITY”, “PERFORMANCE”; PROJECT 카테고리 - “TECHNICAL_CHALLENGE”, “TEAM_COLLABORATION”. 최대 50자까지 가능하며, Application에서 Enum으로 관리할 수 있습니다. NOT NULL로 모든 질문이 유형을 가지도록 강제합니다. |
| question_ctg | **질문의 카테고리 코드**입니다. QUESTION_CATEGORY 테이블을 참조하는 외래 키(FK)로, 카테고리 코드를 저장합니다. 예: “CS”, “SYSTEM_DESIGN”, “PROJECT”. 최대 50자까지 가능하며, QUESTION_CATEGORY 테이블에 존재하는 카테고리만 참조할 수 있습니다. 카테고리 추가/수정 시 QUESTION_CATEGORY 테이블만 업데이트하면 되므로 재배포 없이 운영 가능합니다. NOT NULL로 모든 질문이 카테고리를 가지도록 강제합니다. ON DELETE RESTRICT로 사용 중인 카테고리는 삭제 불가능하여 데이터 무결성을 보장합니다. |
| use_yn | **사용 여부 플래그**입니다. 기본값은 TRUE이며 FALSE로 설정하면 비활성 질문으로 간주됩니다. 완전히 삭제하지 않고 숨기고 싶을 때 사용합니다 (Soft Disable). 예: 더 이상 트렌드에 맞지 않는 질문 (예: Flash 관련 질문)을 비활성화하되 과거 답변은 유지. 비활성 질문은 새로운 답변 작성에서 제외되지만 기존 ANSWER 데이터는 그대로 유지됩니다. NOT NULL로 모든 질문이 사용 여부 상태를 가지도록 강제합니다. |
| created_at | **질문 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 질문이 언제 등록되었는지 추적할 수 있으며 최신 질문 조회, 질문 등록 추이 분석 등에 활용합니다. NOT NULL로 모든 질문이 생성 시각을 가지도록 강제합니다. |
| updated_at | **질문 수정 일시**입니다. 질문 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 질문 내용, 카테고리, 유형 등이 변경될 때마다 기록되어 변경 이력 추적에 활용할 수 있습니다. |
| deleted_at | **질문 삭제 일시**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 기존 답변 데이터와의 관계를 유지합니다. 배치 작업으로 일정 기간 (예: 30일) 경과 후 실제 삭제를 처리합니다. NULL이 아닌 레코드는 삭제된 질문으로 간주되어 새로운 답변 작성이 불가능합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (question_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 답변, 해시태그 등 다른 테이블에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| idx_type (question_type_cd) | 질문 유형별 조회를 최적화합니다. 특정 유형의 질문만 필터링할 때 사용됩니다. 예: “ALGORITHM” 유형 질문만 조회. |
| idx_ctg (question_ctg) | 카테고리별 조회를 최적화합니다. 특정 카테고리의 질문을 그룹화할 때 사용되며, 가장 빈번한 조회 패턴 중 하나입니다. 외래 키 인덱스로도 기능하여 QUESTION_CATEGORY와의 조인 성능을 향상시킵니다. |
| idx_use (use_yn, deleted_at) | **활성 질문 필터링 전용 복합 인덱스**입니다. 가장 빈번한 쿼리 패턴인 “사용 중이고 삭제되지 않은 질문”을 최적화합니다. WHERE use_yn=TRUE AND deleted_at IS NULL 형태의 쿼리에서 두 컬럼 모두 인덱스를 활용합니다. |
| idx_type_ctg_use (question_type_cd, question_ctg, use_yn) | **유형+카테고리+사용여부 조합 조회 전용 복합 인덱스**입니다. 특정 카테고리의 특정 유형인 활성 질문을 조회하는 쿼리를 최적화합니다. 예: CS 카테고리의 ALGORITHM 유형인 활성 질문 조회. 세 컬럼이 모두 WHERE 절에 사용될 때 최적의 성능을 제공합니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최신 질문 조회, 특정 기간 등록된 질문 통계 등에 사용됩니다. ORDER BY created_at DESC 쿼리에서 인덱스 역순 스캔으로 빠른 정렬을 제공합니다. |
| FULLTEXT INDEX ft_content (question_content) | **질문 내용 전문 검색**을 위한 인덱스입니다. 사용자가 키워드로 질문을 검색할 때 사용됩니다. 예: “HTTP” 검색 시 내용에 “HTTP”가 포함된 모든 질문 검색. LIKE ’%keyword%’보다 훨씬 빠른 성능을 제공하며, 자연어 검색을 지원합니다. |

# QUESTION_CATEGORY 테이블

- 질문 카테고리를 관리하는 코드성 마스터 테이블
- 재배포 없이 카테고리 추가/수정이 가능하도록 DB에서 관리

## 설계 배경 및 핵심 결정 사항

### DB 기반 카테고리 관리의 필요성

- **카테고리를 코드가 아닌 데이터로 관리**하여 유연성을 확보합니다.
- Enum 방식의 한계:
    - 카테고리 추가 시 코드 수정 및 재배포 필요
    - 카테고리 설명, 정렬 순서 등 메타데이터 관리 불가
    - 런타임에 카테고리 변경 불가능
- DB 테이블 방식의 장점:
    - 마이그레이션으로 카테고리 추가/수정 (재배포 불필요)
    - 카테고리별 메타데이터(설명, 정렬 순서 등) 유연하게 관리
    - 운영 중 신규 카테고리 추가 가능

### 카테고리 코드를 PK로 사용

- `question_ctg`를 기본 키(PK)로 설계합니다.
- 인조 식별자(AUTO_INCREMENT) 대신 자연 키(Natural Key) 방식 채택 이유:
    - 의미 있는 코드 값 (CS, SYSTEM_DESIGN, PROJECT)
    - QUESTION 테이블에서 직접 참조 시 가독성 향상
    - JOIN 없이도 카테고리 구분 가능
    - 코드 길이가 짧아 FK 저장 공간 효율적
- VARCHAR(50)으로 충분한 길이 확보하여 확장 가능

### 카테고리 설명 제공

- `description` 컬럼으로 각 카테고리의 상세 설명을 저장합니다.
- 사용자에게 카테고리 선택 가이드 제공
- 관리자 페이지에서 카테고리 이해도 향상
- 예시:
    - CS: “Computer Science 기초 이론 및 알고리즘”
    - SYSTEM_DESIGN: “시스템 설계 및 아키텍처 관련 질문”
    - PROJECT: “개인 프로젝트 경험 및 문제 해결 관련 질문”

### Application과의 연동

- DB를 진실의 원천(Source of Truth)으로 관리
- Application 시작 시 카테고리 목록을 로드하여 캐싱
- Enum을 선택적으로 병행 사용 가능:
    - 타입 안정성 및 IDE 자동완성
    - DB 데이터와 정합성 검증

### CASCADE 영향 범위 (카테고리 삭제 시)

- **QUESTION.question_ctg** → RESTRICT (사용 중인 카테고리는 삭제 불가)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 카테고리 코드 | question_ctg | VARCHAR(50) | QUESTION_CATEGORY | Y | - | Y | - |  |
| 카테고리 설명 | description | VARCHAR(255) | QUESTION_CATEGORY | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| question_ctg | **카테고리를 식별하는 코드**입니다. 기본 키(PK)로 사용되며, 의미 있는 영문 대문자 코드로 구성합니다. 예: “CS”, “SYSTEM_DESIGN”, “PROJECT”. 최대 50자까지 가능하며, 일반적으로 10~20자 이내의 간결한 코드를 사용합니다. QUESTION 테이블에서 외래 키로 참조하므로 한 번 생성된 코드는 변경하지 않는 것을 권장합니다. NOT NULL로 모든 카테고리가 코드를 가지도록 강제하며 공백이나 특수문자 대신 언더스코어(_)를 사용합니다. |
| description | **카테고리의 상세 설명**입니다. 해당 카테고리가 어떤 유형의 질문을 포함하는지 설명합니다. 예: CS → “Computer Science 기초 이론, 자료구조, 알고리즘, 네트워크, OS 등”. 최대 255자까지 가능하며 (한글 약 85자), NULL 허용으로 선택적 입력이 가능합니다. 사용자에게 카테고리 선택 가이드를 제공하거나, 관리자 페이지에서 카테고리를 이해하는 데 활용됩니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (question_ctg) | 기본 키로 클러스터드 인덱스입니다. VARCHAR 타입이지만 카테고리 개수가 적고 성능 영향은 미미합니다. QUESTION 테이블에서 외래 키로 참조 시 조인 성능을 보장하며, 카테고리 코드로 직접 조회하는 가장 빈번한 패턴을 최적화합니다. |

# QUESTION_HIER 테이블

- 질문 간의 계층 구조를 관리하는 테이블
- Nested Sets 모델을 사용하여 꼬리 질문(Follow-up Questions) 관계를 효율적으로 표현

## 설계 배경 및 핵심 결정 사항

### Nested Sets 모델 채택

- **Nested Sets (중첩 집합) 모델**을 사용하여 계층 구조를 표현합니다.
- 모델 비교:
    - Adjacency List (인접 리스트): 부모 ID만 저장, 쓰기 빠름, 전체 트리 조회 느림 (재귀 필요)
    - Nested Sets: Left/Right 값 저장, 읽기 매우 빠름, 쓰기 느림 (노드 삽입 시 많은 업데이트)
    - Closure Table: 모든 관계 저장, 유연하지만 공간 많이 사용
- **Nested Sets 선택 이유**:
    - 트리 변경이 잦지 않음
        - AI 질문 생성은 빈번하지만 트리 구조 자체 변경은 드뭄
    - 전체 트리 조회가 매우 빠름
        - 1번의 쿼리로 서브트리 전체 조회
    - 깊이 계산, 경로 추적이 간단함
    - 최대 20 depth로 제한되어 관리 가능한 수준

### Left/Right 번호 체계

- `lft_no`와 `rgt_no`로 노드의 위치를 표현합니다.
- 규칙:
    - 부모의 Left < 자식의 Left < 자식의 Right < 부모의 Right
    - 리프 노드: Right = Left + 1
    - 서브트리 크기: (Right - Left - 1) / 2

### 깊이(Depth) 관리

- `depth_no`로 질문의 계층 레벨을 저장합니다.
- 루트 질문: depth = 1
- 1차 꼬리 질문: depth = 2
- 최대 depth = 20으로 제한하여 무한 재귀 방지
- UI에서 들여쓰기 렌더링에 활용

### 정렬 순서(Order)

- `ord_no`로 같은 부모 아래 형제 노드의 순서를 관리합니다.
- AI가 여러 꼬리 질문을 생성할 때 순서 지정 가능
- 예: 첫 번째 꼬리 질문 (ord_no=1), 두 번째 꼬리 질문 (ord_no=2)

### AI 생성 꼬리 질문

- AI가 빈번하게 꼬리 질문을 생성하는 특성을 고려:
    - 새 리프 노드 추가는 부모의 Right만 증가 : 영향 범위 작음
    - 배치로 여러 질문을 한 번에 추가 가능
    - Left/Right 재계산은 트리 구조 변경 시에만 필요

### 트리 변경이 드문 특성

- **읽기 중심 워크로드**에 최적화되어 있습니다.
- 변경 시나리오:
    - 빈번함: 리프 노드 추가 : AI 생성
    - 드뭄: 노드 이동, 삭제, 중간 삽입
- Nested Sets의 단점인 쓰기가 느린 것이 이 케이스에서는 크게 문제되지 않음

### question_id와의 관계

- `question_id`는 QUESTION 테이블을 참조하는 외래 키입니다.
- 한 질문은 여러 계층 구조에 포함될 수 있지만, 일반적으로 1:1 관계로 사용합니다.
- 같은 질문을 다른 컨텍스트에서 재사용하려면 별도 레코드 생성

### question_tree_id의 역할

- 각 계층 레코드를 고유하게 식별하는 인조 식별자입니다.
- question_id와 분리하여 같은 질문이 여러 트리에 포함될 수 있도록 확장성 확보
- AUTO_INCREMENT로 순차 증가

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 질문 트리 인조 식별자 | question_hier_tree_id | BIGINT | QUESTION_HIER | Y | - | Y | - | AUTO_INCREMENT |
| 질문 식별자 | question_id | BIGINT | QUESTION | Y | - | - | Y |  |
| Left 번호 | question_hier_lft_no | INT | QUESTION_HIER | Y | - | - | - |  |
| Right 번호 | question_hier_rgt_no | INT | QUESTION_HIER | Y | - | - | - |  |
| 깊이 번호 | question_hier_depth_no | INT | QUESTION_HIER | Y | - | - | - |  |
| 정렬 순서 | question_hier_ord_no | INT | QUESTION_HIER | Y | 1 | - | - |  |
| 생성 일시 | created_at | TIMESTAMP | QUESTION_HIER | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| question_tree_id | 질문 트리 노드를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 같은 질문이 여러 트리 구조에 포함될 수 있도록 question_id와 별도로 관리합니다. |
| question_id | 이 노드가 나타내는 질문의 ID입니다. QUESTION 테이블을 참조하는 외래 키(FK)로 질문 삭제 시 계층 구조도 함께 삭제가 필요합니다. NOT NULL로 모든 노드가 실제 질문을 참조하도록 강제합니다. |
| question_hier_lft_no | **Nested Sets 모델의 Left 값**입니다. INT 타입으로 노드의 왼쪽 경계를 나타냅니다. 부모의 Left < 자식의 Left 관계를 유지하며, 서브트리 조회의 핵심 값입니다. 루트 노드는 1부터 시작하며, NOT NULL로 모든 노드가 Left 값을 가지도록 강제합니다. Left/Right 값으로 전체 트리를 1번의 쿼리로 조회 가능합니다. |
| question_hier_rgt_no | **Nested Sets 모델의 Right 값**입니다. INT 타입으로 노드의 오른쪽 경계를 나타냅니다. 자식의 Right < 부모의 Right 관계를 유지하며 리프 노드의 경우 Right = Left + 1입니다. 서브트리 크기는 (Right - Left - 1) / 2로 계산할 수 있습니다. NOT NULL로 모든 노드가 Right 값을 가지도록 강제합니다. |
| question_hier_depth_no | **노드의 계층 깊이**입니다. INT 타입으로 루트 노드는 1, 1차 꼬리 질문은 2, 2차 꼬리 질문은 3과 같이 증가합니다. 최대 20까지 허용되며 이를 초과하는 깊이는 생성을 방지합니다. UI에서 들여쓰기 렌더링 시 활용되며 (예: depth * 20px), 특정 깊이의 노드만 조회할 때 사용합니다. NOT NULL로 모든 노드가 깊이 정보를 가지도록 강제합니다. |
| question_hier_ord_no | **같은 부모 아래 형제 노드의 정렬 순서**입니다. INT 타입으로 기본값은 1이며 형제 노드 간 표시 순서를 결정합니다. AI가 여러 꼬리 질문을 생성할 때 순서를 지정할 수 있으며 1부터 시작하여 순차 증가합니다. NOT NULL로 모든 노드가 순서 값을 가지도록 강제합니다. |
| created_at | **노드가 트리에 추가된 시각**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. AI가 언제 꼬리 질문을 생성했는지 추적할 수 있으며 노드 추가 이력 및 트리 구축 시간 분석에 활용됩니다. NOT NULL로 모든 노드가 생성 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (question_hier_tree_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 개별 노드를 식별하고 조회할 때 사용됩니다. |
| UNIQUE KEY uk_question (question_id) | 한 질문이 트리에 중복으로 포함되는 것을 방지하는 유니크 인덱스입니다. 같은 질문은 하나의 노드로만 존재하도록 강제하며, question_id로 노드를 빠르게 찾을 수 있습니다. |
| idx_lft_rgt (question_hier_lft_no, question_hier_rgt_no) | **Nested Sets 조회 전용 복합 인덱스**입니다. 서브트리 조회의 핵심 인덱스로, WHERE question_hier_lft_no > ? AND question_hier_rgt_no < ? 형태의 쿼리를 최적화합니다. 전체 트리 또는 특정 노드의 모든 자손을 1번의 쿼리로 조회할 때 필수적입니다. |
| idx_depth (question_hier_depth_no) | 깊이별 노드 조회를 최적화합니다. 특정 깊이의 모든 노드를 조회하거나, 최대 깊이를 계산할 때 사용됩니다. 루트 노드만 조회 (depth=1), 1차 꼬리 질문만 조회 (depth=2) 등의 쿼리에 활용됩니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 추가된 노드 조회, AI 생성 이력 추적, 특정 기간 트리 변경 통계 등에 사용됩니다. |

# ANSWER 테이블

- 사용자가 작성한 면접 질문에 대한 답변을 저장하는 핵심 트랜잭션 테이블
- 질문/답변/AI 피드백을 통합 관리하며, 답변 평가 시스템의 중심

## 설계 배경 및 핵심 결정 사항

### 질문과 답변의 관계

- `question_id`를 통해 QUESTION 테이블과 N:1 관계를 형성합니다.
- 한 질문에 여러 사용자의 답변 또는 한 사용자의 여러 버전 답변이 가능합니다.
- 꼬리 질문(QUESTION_HIER)에 대한 답변도 동일하게 관리됩니다.

### 사용자별 답변 관리

- `account_id`를 통해 USER_ACCOUNT 테이블과 N:1 관계를 형성합니다.
- 사용자별 답변 이력, 학습 진도, 성장 추적에 활용됩니다.
- 한 사용자가 같은 질문에 여러 번 답변할 수 있어 개선 과정을 기록할 수 있습니다.

### 답변 내용: TEXT 타입 사용

- `answer_content`는 TEXT 타입으로 설계하여 긴 답변을 수용합니다.
- VARCHAR(1500) 대신 TEXT를 선택한 이유:
    - 검색의 요구사항이 없음
    - 면접 답변은 1500자를 초과할 수 있음 (특히 시스템 설계, 프로젝트 경험)
    - TEXT는 최대 65,535 bytes 저장 가능
    - 답변 길이 제한을 DB가 아닌 Application 레벨에서 관리
- NULL 허용으로 임시 저장(초안) 기능 지원 가능

### AI 피드백 통합 저장

- `answer_ai_feedback`에 AI가 생성한 피드백을 TEXT로 저장합니다.
- 답변과 피드백을 한 테이블에 관리하는 이유:
    - 1:1 관계로 별도 테이블 분리 시 불필요한 JOIN 증가
    - 답변 조회 시 피드백도 함께 조회하는 경우가 대부분
    - 트랜잭션 일관성 유지 용이
- NULL 허용으로 피드백 생성 전/실패 시에도 답변 저장 가능

### 답변 버전 관리 전략

- 현재 설계는 **단순 누적 방식**입니다.
- 한 사용자가 같은 질문에 여러 답변을 작성하면 모두 개별 레코드로 저장됩니다.
- 최신 답변 조회 시 `created_at DESC` 정렬로 처리합니다.
- 향후 확장 가능:
    - `answer_version` 컬럼 추가
    - `answer_parent_id` 컬럼으로 수정 이력 체인 구성

### 평가 지표와의 N:M 관계

- ANSWER_METRIC 중간 테이블을 통해 평가 지표별 점수를 저장합니다.
- 한 답변에 여러 지표 점수 (논리성, 명확성, 깊이 등)
- AI 피드백 생성 시 각 지표별 점수도 함께 저장됩니다.

### 타임스탬프 관리

- `created_at`: 답변 최초 작성 시각
- `updated_at`: 답변 수정 시각 (ON updated CURRENT_TIMESTAMP)
- `deleted_at`: Soft Delete (답변 삭제 시)

### Soft Delete 방식

- `deleted_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 사용자가 실수로 답변을 삭제한 경우 복구 가능
- 삭제된 답변도 학습 통계 분석에는 포함 가능 (선택적)

### CASCADE 삭제 정책

- `question_id`: ON DELETE CASCADE - 질문 삭제 시 답변도 삭제
- `account_id`: ON DELETE CASCADE - 사용자 삭제 시 답변도 삭제

### CASCADE 영향 범위 (답변 삭제 시)

- **ANSWER_METRIC** → CASCADE 삭제 (답변의 모든 평가 점수)
- **ANSWER_HASHTAG** → CASCADE 삭제 (답변의 모든 태그)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 답변 인조 식별자 | answer_id | BIGINT | ANSWER | Y | - | Y | - | AUTO_INCREMENT |
| 질문 식별자 | question_id | BIGINT | QUESTION | Y | - | - | Y |  |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y |  |
| 답변 내용 | answer_content | TEXT | ANSWER | N | NULL | - | - |  |
| AI 피드백 | answer_ai_feedback | TEXT | ANSWER | N | NULL | - | - |  |
| 생성일시 | created_at | TIMESTAMP | ANSWER | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | ANSWER | N | - | - | - |  |
| 삭제일시 | deleted_at | TIMESTAMP | ANSWER | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| answer_id | 답변을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. ANSWER_METRIC, ANSWER_HASHTAG 등 여러 테이블에서 외래 키로 참조하여 답변과 연결됩니다. |
| question_id | 이 답변이 작성된 질문의 ID입니다. QUESTION 테이블을 참조하는 외래 키(FK)로 ON DELETE CASCADE 설정으로 질문 삭제 시 해당 답변도 함께 삭제가 필요합니다. NOT NULL로 모든 답변이 질문을 참조하도록 강제합니다. 같은 질문에 대한 여러 답변을 조회하거나 질문별 답변 통계를 집계할 때 사용됩니다. |
| account_id | 이 답변을 작성한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 ON DELETE CASCADE 설정으로 계정 삭제 시 해당 답변도 함께 삭제가 필요합니다. NOT NULL로 모든 답변이 작성자를 가지도록 강제합니다. 사용자별 답변 이력, 학습 진도, 성장 추적 등에 활용됩니다. |
| answer_content | **사용자가 작성한 답변 내용**입니다. TEXT 타입으로 최대 65,535 bytes 까지 저장 가능합니다. 면접 답변은 길이 제한 없이 자유롭게 작성할 수 있으며 실제 길이 제한은 Application 레벨에서 관리합니다. NULL 허용으로 임시 저장(초안) 기능을 지원할 수 있으며 나중에 내용을 채워 넣을 수 있습니다. |
| answer_ai_feedback | **AI가 생성한 피드백 텍스트**입니다. TEXT 타입으로 평가 지표별 점수와 개선 제안을 포함합니다. 예: “논리성(85점): 답변의 흐름이 명확합니다. 명확성(80점): 전문 용어 설명을 추가하면 좋겠습니다.” NULL 허용으로 피드백 생성 전 또는 생성 실패 시에도 답변을 저장할 수 있습니다. AI 피드백은 비동기로 생성되어 나중에 업데이트될 수 있습니다. |
| created_at | **답변 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 답변을 작성했는지 추적할 수 있으며, 답변 작성 이력, 학습 활동 패턴 분석 등에 활용됩니다. NOT NULL로 모든 답변이 생성 시각을 가지도록 강제합니다. |
| updated_at | **답변 수정 일시**입니다. 답변 내용이나 AI 피드백이 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 답변 수정 이력, AI 피드백 생성 시각 추적 등에 활용됩니다. |
| deleted_at | **답변 삭제 일시**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 실수로 삭제한 답변을 복구할 수 있습니다. 배치 작업으로 일정 기간 (예: 30일) 경과 후 실제 삭제를 처리합니다. NULL이 아닌 레코드는 삭제된 답변으로 간주되어 일반 조회에서 제외됩니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (answer_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 개별 답변을 조회하고 평가 지표와 조인할 때 사용됩니다. |
| idx_question_id (question_id) | 질문별 답변 조회를 최적화합니다. 특정 질문에 대한 모든 답변 목록을 조회하거나 질문별 답변 수 통계를 집계할 때 사용됩니다. 외래 키 인덱스로도 기능하여 QUESTION과의 조인 성능을 향상시킵니다. |
| idx_account_id (account_id) | 사용자별 답변 조회를 최적화합니다. 특정 사용자의 모든 답변 이력, 학습 진도, 답변 통계 등을 조회할 때 사용됩니다. 외래 키 인덱스로도 기능하여 USER_ACCOUNT와의 조인 성능을 향상시킵니다. |
| idx_account_question (account_id, question_id) | **사용자+질문 조합 조회 전용 복합 인덱스**입니다. 특정 사용자가 특정 질문에 작성한 답변을 조회하거나, 사용자별 답변 여부를 확인할 때 사용됩니다. 가장 빈번한 쿼리 패턴 중 하나를 최적화합니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 작성된 답변 조회, 특정 기간 답변 통계, 답변 작성 추이 분석 등에 사용됩니다. ORDER BY created_at DESC 쿼리에서 인덱스 역순 스캔으로 빠른 정렬을 제공합니다. |
| idx_deleted (deleted_at) | 삭제 상태 기준 필터링을 최적화합니다. 활성 답변(`deleted_at IS NULL`)과 삭제된 답변을 빠르게 구분합니다. 배치 정리 작업에서 삭제 대상 답변을 찾을 때 사용됩니다. |
| idx_account_created (account_id, created_at, deleted_at) | **사용자별 최신 답변 조회 전용 복합 인덱스**입니다. 특정 사용자의 활성 답변을 시간 순으로 조회하는 가장 빈번한 쿼리 패턴을 최적화합니다. WHERE account_id=? AND deleted_at IS NULL ORDER BY created_at DESC 형태의 쿼리에서 세 컬럼 모두 인덱스를 활용하여 최고 성능을 제공합니다. |

# ANSWER_SESSION 테이블

메인 질문과 꼬리질문을 포함한 연속 답변을 하나의 세션으로 그룹핑하는 컨테이너 테이블로 답변들의 맥락을 유지하고 현재 진행 상태를 추적

## 설계 배경 및 핵심 결정 사항

### 세션의 핵심 목적: 답변 그룹핑 및 꼬리질문 맥락 관리

- **주요 목적**: 메인 질문과 AI 생성 꼬리질문의 **연결 관계와 맥락**을 세션 단위로 관리
- 꼬리질문은 사용자의 답변 내용을 실시간 분석하여 동적으로 생성되므로 세션 단위 맥락 유지가 필수입니다.
- 답변 흐름 예시:

```smalltalk
    [세션 시작 - depth=1]
    메인 질문: "프로세스와 스레드의 차이는?"
    → 답변 1 (ANSWER, answer_session_id='uuid-123'): "프로세스는..."
    
    [AI 분석 → 꼬리질문 생성 및 QUESTION_HIER 저장 - depth=2]
    → 세션 depth 증가 (1 → 2)
    꼬리질문 1: "컨텍스트 스위칭 비용은?"
    → 답변 2 (ANSWER, answer_session_id='uuid-123'): "컨텍스트 스위칭은..."
    
    [AI 분석 → 2차 꼬리질문 생성 - depth=3]
    → 세션 depth 증가 (2 → 3)
    꼬리질문 2: "멀티스레드 환경에서는?"
    → 답변 3 (ANSWER, answer_session_id='uuid-123'): "스레드 풀을..."
```

- 세션 없이는 "답변 2가 어떤 메인 질문의 흐름에서 나왔는지" 추적 불가능

### 극단적 단순화: 순수 메타데이터만 저장

- **설계 철학**: 세션 테이블은 "답변들을 하나로 묶는 것"에만 집중
- 통계, 분석, 모니터링은 외부 시스템으로 분리:
    - Application Log (Structured Logging)
    - Elasticsearch (로그 집계/분석)
    - Spring Actuator Metrics (실시간 메트릭)
    - Grafana/Prometheus (모니터링)
- 추가 가능한 컬럼들과 대체 방안

| 추가 가능한 컬럼 | 이유 | 대체 방안 |
| --- | --- | --- |
| answer_session_question_ids JSON | 질문 목록 저장 불필요 | QUESTION_HIER에서 조회 |
| answer_session_total_questions | 통계 | `SELECT COUNT(DISTINCT question_id) FROM ANSWER WHERE answer_session_id=?` |
| answer_session_preparation_time_sec | 설정 관리 | application.yml 또는 애플리케이션 로직 |
| answer_session_answer_time_limit_sec | 설정 관리 | application.yml 또는 애플리케이션 로직 |
| answer_session_enable_follow_up | 모드별 기본 정책 | 애플리케이션 로직 (mode 기반) |
| answer_session_enable_tts | 설정 관리 | 애플리케이션 로직 |
| answer_session_current_question_index | 순서 관리 불필요 | ANSWER.created_at으로 순서 판단 |
| answer_session_answered_questions | 통계 | `SELECT COUNT(*) FROM ANSWER WHERE answer_session_id=?` |
| answer_session_started_at | 통계 | `SELECT MIN(created_at) FROM ANSWER WHERE answer_session_id=?` |
| answer_session_ended_at | 통계 | PRACTICE_SESSION.updated_at (status=COMPLETED 시) |
| answer_session_last_activity_at | 모니터링 | PRACTICE_SESSION.updated_at |
| answer_session_timeout_at | 타임아웃 제어 | 배치 작업 (updated_at 기준) |
| answer_session_score | 통계 | Elasticsearch 집계 또는 캐싱 |
| answer_session_total_duration_sec | 통계 | Elasticsearch 집계 |

### answer_session_id: UUID 선택

- `answer_session_id`는 VARCHAR(50) 타입의 UUID를 사용합니다.
- BIGINT AUTO_INCREMENT 대신 UUID를 선택한 이유:
    - API에서 session_id를 URL에 직접 노출 (`/api/v1/practice/sessions/{session_id}`)
    - 예측 불가능한 ID로 보안 강화 (다른 사용자 세션 추측 불가)
    - 분산 환경에서 충돌 없이 전역적으로 유일한 ID 생성 가능
    - 샤딩 환경에서도 재생성 불필요
- 단점인 인덱스 크기 증가(36바이트)는 보안과 확장성을 위해 감수

### 질문 목록 및 계층 구조: QUESTION_HIER 활용

- SESSION_QUESTION 테이블을 **추가하지 않음**
- 이유:
    - 질문 순서 관리 복잡도 제거 (seq_no 불필요)
    - 부모-자식 관계는 QUESTION_HIER에 이미 존재 (Single Source of Truth)
    - 답변 순서는 ANSWER.created_at으로 자연스럽게 판단
- QUESTION_HIER와의 관계:

```smalltalk
    QUESTION_HIER (질문 계층 구조)
      메인 질문 1 (depth=1, lft=1, rgt=10)
        ├─ 꼬리질문 1-1 (depth=2, lft=2, rgt=5)
        │   └─ 꼬리질문 1-1-1 (depth=3, lft=3, rgt=4)
        └─ 꼬리질문 1-2 (depth=2, lft=6, rgt=9)
    
    PRACTICE_SESSION
      answer_session_current_depth = 2 → 현재 1차 꼬리질문 단계
    
    ANSWER (답변 순서)
      seq 1: question_id=1 (메인, depth=1)
      seq 2: question_id=101 (꼬리1, depth=2)
      seq 3: question_id=102 (꼬리2, depth=3)
```

### 실전 모드 vs 연습 모드

**실전 모드 (V2)**

- 연속된 메인 질문 + 꼬리질문 흐름
- 세션 필수 (`answer_session_id` 존재)
- `answer_session_mode` = 'REAL_INTERVIEW'
- 타임아웃 적용 (배치 작업으로 ABANDONED 처리)

**연습 모드 (현재 V1)**

- 한 문제씩 독립적으로 풀이
- **현재는 꼬리질문 없음**
- 세션 불필요 (`answer_session_id` = NULL)

**연습 모드 향후 확장 (V2+)**

- 꼬리질문 기능 추가 시 세션 개념 도입
- 메인 질문 1개 + 동적 생성 꼬리질문 N개를 하나의 세션으로 묶음
- `answer_session_mode` = 'PRACTICE'로 구분
- 실전 모드와 동일한 테이블 구조 활용 (타임아웃 없음)

### 세션과 답변의 관계

```smalltalk
PRACTICE_SESSION (1)
    ↓ 1:N
ANSWER (N)
    - answer_session_id = NULL → 일반 연습 모드 (꼬리질문 없음, 독립 답변)
    - answer_session_id = UUID → 세션 모드 (꼬리질문 포함, 맥락 있는 연속 답변)
        - 답변 순서: created_at으로 자동 정렬
        - 질문 계층: QUESTION_HIER에서 조회
```

### 세션 상태 관리

- `answer_session_status` 컬럼으로 세션 생명주기를 추적합니다:
    - **READY**: 세션 생성됨, 아직 시작 전
    - **IN_PROGRESS**: 사용자가 답변 진행 중
    - **COMPLETED**: 모든 질문 답변 완료, 정상 종료
    - **ABANDONED**: 중도 포기 또는 타임아웃
- 상태 전이: READY → IN_PROGRESS → COMPLETED/ABANDONED
- 동시 세션 방지: 한 사용자당 IN_PROGRESS 상태는 1개만 허용

### depth 관리: 꼬리질문 제어용

- `answer_session_current_depth`로 현재 질문 계층 레벨을 추적합니다.
- depth 의미:
    - 1 = 메인 질문
    - 2 = 1차 꼬리질문
    - 3 = 2차 꼬리질문 (최대)
- **용도**: 꼬리질문 생성 제어 (통계 목적 아님)

```java
    // 꼬리질문 생성 가능 여부 판단
    if (session.getCurrentDepth() < 3) {
        // AI가 답변 분석 후 꼬리질문 생성
        generateFollowUpQuestion();
        session.setCurrentDepth(session.getCurrentDepth() + 1);
    } else {
        // 최대 depth 도달 → 다음 메인 질문으로
        session.setCurrentDepth(1);
    }
```

- 메인 질문 완료 후 depth 1로 초기화
- 통계는 QUESTION_HIER.question_hier_depth_no로 집계

### 통계 및 모니터링 외부화

**1. Application Log (Structured Logging)**

```java
log.info("session.answer.submitted", 
    kv("session_id", sessionId),
    kv("account_id", accountId),
    kv("question_id", questionId),
    kv("depth", session.getCurrentDepth()),
    kv("duration_ms", durationMs)
);
```

**2. Elasticsearch (로그 집계/분석)**

```json
// 평균 세션 소요 시간
GET qfeed-sessions-*/_search
{
  "aggs": {
    "avg_duration": {
      "avg": { "field": "duration_sec" }
    }
  }
}
```

**3. Spring Actuator Metrics**

```java
meterRegistry.counter("session.answers.submitted",
    "mode", mode,
    "depth", String.valueOf(depth)
).increment();
```

**4. 실시간 통계는 캐싱**

```java
@Cacheable(value = "session-stats", key = "#sessionId")
public SessionStats getSessionStats(String sessionId) {
    int totalAnswers = answerRepository.countBySessionId(sessionId);
    Instant startedAt = answerRepository.findMinCreatedAt(sessionId);
    // ...
}
```

### CASCADE 삭제 정책

- `account_id`: ON DELETE CASCADE - 사용자 탈퇴 시 세션도 삭제
- 세션 삭제 시 ANSWER 테이블의 연결된 답변들도 CASCADE 삭제
- 세션 → 답변 → 답변 메트릭 → 해시태그 → 파일 순으로 연쇄 삭제

### CASCADE 영향 범위 (세션 삭제 시)

- **ANSWER** → CASCADE 삭제 (세션의 모든 답변: 메인 + 꼬리질문)
    - **ANSWER_METRIC** → CASCADE 삭제 (답변의 모든 평가 점수)
    - **ANSWER_HASHTAG** → CASCADE 삭제 (답변의 모든 태그)
    - **FILE** (video) → SET NULL 또는 CASCADE (답변 영상 파일)
- **QUESTION_HIER** → 영향 없음 (꼬리질문은 독립적으로 유지, 다른 세션에서 재사용 가능)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 세션 식별자 | answer_session_id | VARCHAR(50) | PRACTICE_SESSION | Y | - | Y | - | UUID |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y |  |
| 세션 모드 | answer_session_mode | VARCHAR(20) | PRACTICE_SESSION | Y | 'REAL_INTERVIEW' | - | - |  |
| 세션 상태 | answer_session_status | VARCHAR(20) | PRACTICE_SESSION | Y | 'READY' | - | - |  |
| 세션 현재 depth | answer_session_current_depth | INT | PRACTICE_SESSION | Y | 1 | - | - |  |
| 생성일시 | created_at | TIMESTAMP | PRACTICE_SESSION | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | PRACTICE_SESSION | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| answer_session_id | 세션을 식별하는 **전역 고유 ID**입니다. UUID 형식의 문자열(예: `550e8400-e29b-41d4-a716-446655440000`)로 저장되며 기본 키(PK)입니다. API URL에 직접 노출되므로(`/sessions/{session_id}`) 예측 불가능하여 보안성이 높고, 분산 환경에서도 충돌 없이 생성 가능합니다. ANSWER 테이블의 `answer_session_id`에서 외래 키로 참조하여 답변과 세션을 연결합니다. |
| account_id | 이 세션을 생성한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 ON DELETE CASCADE 설정으로 사용자 탈퇴 시 세션도 함께 삭제됩니다. NOT NULL로 모든 세션이 사용자를 가지도록 강제하며 사용자별 세션 이력 조회, 완주율 통계 등에 활용됩니다. |
| answer_session_mode | **세션 모드**를 나타냅니다. 'REAL_INTERVIEW'(실전 모드, 기본값) 또는 'PRACTICE'(연습 모드, V2+ 확장)를 저장합니다. 향후 'MOCK_INTERVIEW', 'SPEED_PRACTICE' 등 다양한 모드 추가 가능하며 모드별로 다른 평가 기준 및 UI 제공 시 활용됩니다. 모드에 따라 애플리케이션 로직에서 시간 제한, TTS, 꼬리질문 활성화 등을 다르게 처리합니다. |
| answer_session_status | **세션 상태**를 나타냅니다. 'READY'(생성됨, 기본값), 'IN_PROGRESS'(진행 중), 'COMPLETED'(완료), 'ABANDONED'(포기/타임아웃) 중 하나입니다. 첫 답변 제출 시 'IN_PROGRESS'로 전환되며, 동시 세션 방지를 위해 한 사용자는 IN_PROGRESS 상태 세션을 1개만 가질 수 있습니다. 배치 작업으로 장시간 IN_PROGRESS 세션을 ABANDONED로 전환합니다. |
| answer_session_current_depth | **현재 진행 중인 질문 계층 깊이**입니다. 1=메인 질문, 2=1차 꼬리질문, 3=2차 꼬리질문을 의미하며 기본값은 1입니다. **용도는 꼬리질문 생성 제어**로 AI가 답변 분석 후 꼬리질문을 생성할 수 있습니다. 통계 목적이 아니며 실제 질문 계층 정보는 QUESTION_HIER.question_hier_depth_no에서 조회합니다. 메인 질문 답변 완료 후 다시 1로 초기화됩니다. |
| created_at | **세션 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 세션을 시작했는지 추적할 수 있으며, 세션 이력 관리, 일일/주간/월간 연습 통계 집계 등에 활용됩니다. NOT NULL로 모든 세션이 생성 시각을 가지도록 강제합니다. 변경되지 않는 고정값입니다. |
| updated_at | **세션 마지막 수정 일시**입니다. 기본값은 CURRENT_TIMESTAMP이며 ON UPDATE CURRENT_TIMESTAMP 설정으로 세션 정보가 변경될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 진행 상태 변경, depth 업데이트, 상태 전이 등의 이력 추적에 활용되며 **타임아웃 판단 기준**으로도 사용됩니다 (updated_at < NOW() - 10분 → ABANDONED). NOT NULL로 모든 세션이 최종 수정 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (answer_session_id) | 기본 키로 UUID 문자열을 인덱싱합니다. 세션을 고유하게 식별하며 ANSWER 테이블에서 외래 키로 참조 시 사용됩니다. UUID의 무작위성으로 인해 클러스터드 인덱스 효율은 낮지만 보안성과 분산 생성 이점이 더 중요합니다. |
| idx_account_status (account_id, answer_session_status) | **사용자별 세션 조회 전용 복합 인덱스**입니다. 특정 사용자의 특정 상태 세션을 조회하는 가장 빈번한 쿼리 패턴을 최적화합니다. WHERE account_id=? AND answer_session_status='IN_PROGRESS' 형태의 쿼리에서 두 컬럼 모두 인덱스를 활용합니다. 동시 세션 방지 체크, 사용자별 세션 이력 조회, 완주율 통계 등에 활용됩니다. |
| idx_status_updated (answer_session_status, updated_at) | **타임아웃 세션 감지 전용 복합 인덱스**입니다. 배치 작업에서 장시간 무응답 세션을 찾을 때 사용됩니다. WHERE answer_session_status='IN_PROGRESS' AND updated_at < DATE_SUB(NOW(), INTERVAL 10 MINUTE) 형태의 쿼리를 최적화하여 좀비 세션을 효율적으로 정리합니다. |

# ANSWER_METRIC 테이블

- 답변에 대한 평가 지표별 점수를 저장하는 N:M 관계 테이블
- AI 피드백의 정량적 평가 결과를 구조화하여 관리

## 설계 배경 및 핵심 결정 사항

### 답변과 평가 지표의 N:M 관계

- **한 답변에 여러 평가 지표**, **한 평가 지표가 여러 답변에 사용**되는 다대다 관계를 구현합니다.
- 답변을 다차원적으로 평가하기 위한 구조:
    - 논리성: 85점
    - 명확성: 80점
    - 깊이: 75점
    - 구체성: 90점
    - 일관성: 88점
- 각 지표별로 독립적인 점수를 관리하여 세밀한 피드백 제공

### 정량적 평가와 정성적 피드백 분리

- **정량적 평가**(점수)는 ANSWER_METRIC에 구조화된 데이터로 저장
- **정성적 피드백**(텍스트)은 ANSWER 테이블의 `answer_ai_feedback`에 저장
- 분리의 장점:
    - 점수 기반 통계 및 분석 용이 (평균, 추이, 비교)
    - 지표별 성장 추이 그래프 생성 가능
    - SQL 집계 함수로 빠른 통계 계산
    - 텍스트 피드백과 점수를 독립적으로 관리

### 복합 기본 키 사용

- **(answer_id, metric_id) 복합 PK**로 설계합니다.
- 인조 식별자 대신 자연 키 방식 채택 이유:
    - 답변-지표 조합 자체가 유일한 식별자
    - 중복 평가 자동 방지
    - 저장 공간 절약
    - 조회 쿼리 단순화

### 점수 범위: 0-100점

- `answer_metric_score`는 INT 타입으로 0~100 범위의 점수를 저장합니다.
- 100점 만점 체계 선택 이유:
    - 직관적이고 이해하기 쉬움
    - 백분율(%)로 즉시 변환 가능
    - UI에서 프로그레스 바, 차트 등으로 시각화 용이
- CHECK 제약으로 범위 검증 (0 ≤ score ≤ 100)

### NOT NULL 점수

- `answer_metric_score`는 NOT NULL로 설계합니다.
- 평가가 완료되지 않은 경우 레코드 자체를 생성하지 않음
- 부분 평가 방지: 모든 지표에 대해 점수가 있어야 평가 완료로 간주

### 타임스탬프 추가

- `created_at`: 평가 생성 시각 (AI 피드백 생성 시점)
- `updated_at`: 평가 수정 시각 (재평가 시)
- AI 피드백 생성 소요 시간, 재평가 이력 등 추적 가능

### 평가 점수 활용 시나리오

- 답변 품질 점수 계산 (전체 평균 또는 가중 평균)
- 지표별 성장 추이 분석 (시간에 따른 점수 변화)
- 강점/약점 파악 (지표별 점수 비교)
- 사용자 간 비교 (같은 질문에 대한 평균 점수)
- 개선이 필요한 영역 식별 (낮은 점수 지표)

### CASCADE 삭제 정책

- `answer_id`: ON DELETE CASCADE - 답변 삭제 시 평가 점수도 삭제
- `metric_id`: ON DELETE CASCADE - 평가 지표 삭제 시 관련 점수도 삭제

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 답변 식별자 | answer_id | BIGINT | ANSWER | Y | - | Y | Y |  |
| 평가 지표 식별자 | metric_id | BIGINT | METRIC | Y | - | Y | Y |  |
| 평가 점수 | answer_metric_score | INT | ANSWER_METRIC | Y | - | - | - |  |
| 생성일시 | created_at | TIMESTAMP | ANSWER_METRIC | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | ANSWER_METRIC | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| answer_id | 평가 대상 답변의 ID입니다. ANSWER 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 첫 번째 구성 요소입니다. ON DELETE CASCADE로 답변 삭제 시 평가 점수도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 평가가 답변을 참조하도록 강제합니다. |
| metric_id | 평가 지표의 ID입니다. METRIC 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 두 번째 구성 요소입니다. ON DELETE CASCADE로 지표 삭제 시 관련 평가 점수도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 평가가 지표를 참조하도록 강제하며 같은 답변-지표 조합의 중복을 자동으로 방지합니다. |
| answer_metric_score | **평가 점수 (0-100점)**입니다. INT 타입으로 해당 답변이 특정 지표에서 받은 점수를 나타냅니다. 0점(매우 부족)부터 100점(매우 우수)까지 범위를 가지며 CHECK 제약으로 범위를 강제합니다. NOT NULL로 평가 완료된 지표만 레코드로 생성되도록 합니다. 예: 논리성 85점, 명확성 80점. UI에서 프로그레스 바, 레이더 차트 등으로 시각화됩니다. |
| created_at | 평가 점수가 생성된 일시입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. AI 피드백 생성 시점을 추적하며 평가 소요 시간 분석 등에 활용됩니다. NOT NULL로 모든 평가가 생성 시각을 가지도록 강제합니다. |
| updated_at | 평가 점수가 수정된 일시입니다. 점수가 변경될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 재평가 이력, 평가 수정 추적 등에 활용되며 AI 모델 업데이트 후 재평가 시점을 파악할 수 있습니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (answer_id, metric_id) | 복합 기본 키로 클러스터드 인덱스입니다. 답변별 모든 지표 점수를 조회할 때 최적화되며, 같은 답변-지표 조합의 중복을 자동으로 방지합니다. |
| idx_metric (metric_id) | 지표별 점수 조회(역방향)를 최적화합니다. 특정 지표의 전체 평균 점수, 지표별 점수 분포 통계 등을 계산할 때 사용되며, 외래 키 인덱스로도 기능합니다. 예: “논리성” 지표의 평균 점수 계산. |
| idx_score (answer_metric_score) | 점수 기준 정렬 및 필터링을 최적화합니다. 고득점 답변 조회, 낮은 점수 답변 찾기, 점수 구간별 통계 등에 사용됩니다. ORDER BY answer_metric_score DESC 쿼리에서 빠른 정렬을 제공합니다. |
| idx_answer_score (answer_id, answer_metric_score) | **답변별 점수 기준 조회 전용 복합 인덱스**입니다. 특정 답변의 모든 지표를 점수 순으로 정렬하거나, 답변의 평균 점수를 계산할 때 최적화됩니다. WHERE answer_id=? ORDER BY answer_metric_score DESC 형태의 쿼리에 활용됩니다. |

# METRIC 테이블

- 답변 평가를 위한 지표(기준)를 관리하는 기준 테이블
- 면접 답변의 품질을 다차원적으로 평가하기 위한 평가 항목 정의

## 설계 배경 및 핵심 결정 사항

### 평가 지표의 역할

- 면접 답변을 **다차원적으로 평가**하기 위한 기준을 제공합니다.
- 예시 평가 지표 : 논리성, 명확성, 깊이, 구체성, 일관성
- ANSWER_METRIC 테이블을 통해 각 답변에 지표별 점수(0-100점)를 부여합니다.

### 시스템 고정 vs 동적 관리

- 평가 지표는 **시스템에서 관리하는 고정 항목**이지만 DB 테이블로 분리하여 다음을 지원합니다:
    - 지표 이름, 설명 수정 시 코드 변경 없이 DB 업데이트만으로 반영
    - 새로운 평가 지표 추가 시 마이그레이션으로 처리
    - 지표별 메타데이터(설명, 사용 여부) 유연하게 관리
- Enum과 DB 혼용 가능:
    - DB는 진실의 원천(Source of Truth)
    - Application은 Enum으로 타입 안정성 확보 (선택적)

### 사용 여부 관리

- `use_yn`으로 평가 지표의 활성화/비활성화를 관리합니다.
- 비활성 지표는 새로운 평가에서 제외되지만 기존 평가 데이터는 유지됩니다.
- 완전 삭제 대신 Soft Disable 방식으로 이력 보존
    - 예: “유창성” 지표를 더 이상 사용하지 않지만 과거 평가 데이터는 유지

### 지표명 길이 제한

- 평가 지표명은 간결하게 유지: “논리성”, “명확성”, “깊이” 등
- 상세한 설명은 `metric_desc`(255자)에 저장합니다.

### CASCADE 영향 범위 (평가 지표 삭제 시)

- **ANSWER_METRIC** → CASCADE 삭제 (해당 지표의 모든 평가 점수)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 평가 지표 인조 식별자 | metric_id | BIGINT | METRIC | Y | - | Y | - | AUTO_INCREMENT |
| 지표 이름 | metric_nm | VARCHAR(30) | METRIC | Y | - | - | - | UNIQUE |
| 지표 설명 | metric_desc | VARCHAR(255) | METRIC | N | NULL | - | - |  |
| 사용 여부 | metric_use_yn | BOOLEAN | METRIC | Y | TRUE | - | - |  |
| 생성일시 | metric_created_at | TIMESTAMP | METRIC | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | metric_updated_at | TIMESTAMP | METRIC | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| metric_id | 평가 지표를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. ANS_METRIC 테이블에서 이 ID를 외래 키로 참조하여 답변에 지표별 점수를 부여합니다. |
| metric_nm | **평가 지표의 이름**입니다. 예: “논리성”, “명확성”, “깊이”, “구체성”, “일관성”. 최대 30자까지 가능하며(한글 약 10자) UNIQUE 제약으로 중복 지표명을 방지합니다. 간결하고 명확한 이름을 사용하며 상세한 설명은 metric_desc에 저장합니다. NOT NULL로 모든 지표가 이름을 가지도록 강제합니다. |
| metric_desc | **해당 지표가 무엇을 평가하는지 상세 설명**입니다. 예: “논리성” → “답변의 논리적 구조와 흐름, 주장과 근거의 연결성을 평가”. 최대 255자까지 가능하며(한글 약 80자), NULL 허용으로 선택적 입력이 가능합니다. AI 피드백 생성 시 지표 설명을 참고하거나 사용자에게 평가 기준을 안내할 때 활용합니다. |
| use_yn | **사용 여부 플래그**입니다. 기본값은 TRUE이며, FALSE로 설정하면 비활성 지표로 간주됩니다. 완전히 삭제하지 않고 숨기고 싶을 때 사용합니다 (Soft Disable). 예: 더 이상 사용하지 않는 평가 기준을 비활성화하되, 과거 평가 데이터는 유지. 비활성 지표는 새로운 답변 평가에서 제외되지만 기존 ANS_METRIC 데이터는 그대로 유지됩니다. NOT NULL로 모든 지표가 사용 여부 상태를 가지도록 강제합니다. |
| created_at | **지표 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 언제 어떤 평가 기준이 추가되었는지 추적할 수 있으며 평가 시스템의 변화 이력을 파악하는 데 활용합니다. NOT NULL로 모든 지표가 생성 시각을 가지도록 강제합니다. |
| updated_at | **지표 수정 일시**입니다. 지표 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 지표 이름, 설명, 사용 여부 등이 변경될 때마다 기록되어 변경 이력 추적에 활용할 수 있습니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (metric_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. ANS_METRIC 테이블에서 이 키를 참조하여 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_metric_nm (metric_nm) | **지표 이름의 고유성을 보장**하는 인덱스입니다. 중복 지표 생성을 방지하며, 지표 이름으로 조회하는 쿼리 패턴을 최적화합니다. 예: “논리성” 지표가 이미 존재하는지 확인, 지표 이름으로 지표 ID 조회 등. |
| idx_use_yn (use_yn) | 사용 여부 기준 필터링을 최적화합니다. 활성 지표(`use_yn=TRUE`)만 조회하거나, 비활성 지표 목록을 관리할 때 사용됩니다. 가장 빈번한 쿼리 패턴인 “사용 중인 지표만 조회”를 최적화합니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 지표 추가 이력, 특정 기간 추가된 지표 등을 조회할 때 사용됩니다. |

# USER_PRJ 테이블

## 기준 엔티티

- 사용자의 프로젝트 정보를 관리하는 포트폴리오 구성 테이블
- 면접 준비를 위한 프로젝트 경험 및 성과를 체계적으로 저장

## 설계 배경 및 핵심 결정 사항

### 포트폴리오와의 관계

- `ptf_id`를 통해 USER_PTF(포트폴리오) 테이블과 N:1 관계를 형성합니다.
- 한 포트폴리오에 여러 프로젝트를 포함하여 체계적으로 관리합니다.
    - 한 포트폴리오에 최대 3개의 프로젝트
- 포트폴리오별로 프로젝트를 그룹화하여 맥락 있는 구성 가능:
    - 예: “백엔드 프로젝트 모음”, “풀스택 프로젝트”, “팀 프로젝트” 등

### 아키텍처 다이어그램 파일 연결

- `file_id`를 통해 FILE 테이블을 참조하여 아키텍처 다이어그램을 연결합니다.
- 시스템 설계 면접 대비용으로 프로젝트 구조를 시각적으로 표현
- NULL 허용으로 다이어그램이 없는 프로젝트도 저장 가능
- ON DELETE SET NULL로 파일 삭제 시에도 프로젝트 정보는 유지

### 프로젝트명 길이: VARCHAR(500)

- UTF-8mb4 기준으로 이모지 포함 시에도 안전한 저장 보장
- Application 레벨에서 실제 150자 제한 적용 권장
- 예시: “Spring Boot와 React를 활용한 실시간 채팅 E-commerce 플랫폼”

### 성과/업적 텍스트: TEXT 타입

- `prj_achv_txt`는 TEXT 타입으로 프로젝트 성과, 기술적 도전, 해결 과정 등을 상세히 기록합니다.
- VARCHAR 대신 TEXT를 선택한 이유:
    - 프로젝트 성과 설명은 길이 제한 없이 자유롭게 작성
    - 면접 시 말할 내용을 상세히 준비 가능
    - TEXT는 최대 65,535 bytes 저장 가능
- NULL 허용으로 작성 중인 프로젝트도 등록 가능

### 사용 여부 관리

- `prj_use_yn`으로 프로젝트 활성화/비활성화를 관리합니다.
- 포트폴리오에 노출할 프로젝트 선택적으로 관리 가능
- 완성되지 않은 프로젝트는 비활성화하여 임시 저장
- Soft Disable 방식으로 이력 보존

### Soft Delete 방식

- `deleted_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 실수로 삭제한 프로젝트 복구 가능
- 삭제된 프로젝트도 통계 분석에는 포함 가능 (선택적)
- 배치 작업으로 일정 기간 경과 후 실제 삭제

### 프로젝트 수정 이력 추적

- `created_at`: 프로젝트 최초 등록 시각
- `updated_at`: 프로젝트 정보 수정 시각 (ON updated CURRENT_TIMESTAMP)
- 프로젝트 작성 및 업데이트 패턴 분석 가능

### 해시태그를 통한 기술 스택 관리

- PRJ_HASHTAG 중간 테이블을 통해 프로젝트 기술 스택을 태깅합니다.
- 한 프로젝트에 여러 기술 태그 (Spring Boot, React, MySQL, Docker 등)
- 기술 스택 기반 프로젝트 검색 및 필터링 지원

### 포트폴리오 없는 프로젝트 방지

- `ptf_id`는 NOT NULL로 설계하여 모든 프로젝트가 반드시 포트폴리오에 속하도록 강제합니다.
- 고아 프로젝트 방지 및 체계적인 관리 보장
- 프로젝트 등록 시 기본 포트폴리오 자동 생성 또는 선택 필수

### CASCADE 삭제 정책

- `ptf_id`: ON DELETE CASCADE - 포트폴리오 삭제 시 프로젝트도 삭제
- `file_id`: ON DELETE SET NULL - 아키텍처 파일 삭제 시 프로젝트는 유지

### CASCADE 영향 범위 (프로젝트 삭제 시)

- **PRJ_HASHTAG** → CASCADE 삭제 (프로젝트의 모든 태그)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 프로젝트 인조 식별자 | prj_id | BIGINT | USER_PRJ | Y | - | Y | - | AUTO_INCREMENT |
| 포트폴리오 식별자 | ptf_id | BIGINT | USER_PTF | Y | - | - | Y |  |
| 아키텍처 파일 식별자 | file_id | BIGINT | FILE | N | NULL | - | Y |  |
| 프로젝트명 | prj_nm | VARCHAR(500) | USER_PRJ | Y | - | - | - |  |
| 성과/업적 텍스트 | prj_achv_txt | TEXT | USER_PRJ | N | NULL | - | - |  |
| 사용 여부 | prj_use_yn | BOOLEAN | USER_PRJ | Y | TRUE | - | - |  |
| 생성일시 | created_at | TIMESTAMP | USER_PRJ | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | USER_PRJ | N | - | - | - |  |
| 삭제일시 | deleted_at | TIMESTAMP | USER_PRJ | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| prj_id | 프로젝트를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. PRJ_HASHTAG 등 다른 테이블에서 외래 키로 참조하여 프로젝트와 연결됩니다. |
| ptf_id | 이 프로젝트가 속한 포트폴리오의 ID입니다. USER_PTF 테이블을 참조하는 외래 키(FK)로 포트폴리오 삭제 시 프로젝트도 함께 삭제가 필요합니다. NOT NULL로 모든 프로젝트가 반드시 포트폴리오에 속하도록 강제하여 고아 프로젝트를 방지합니다. |
| file_id | 프로젝트의 아키텍처 다이어그램 파일 ID입니다. FILE 테이블을 참조하는 외래 키(FK)로 NULL 허용으로 다이어그램이 없는 프로젝트도 저장 가능합니다. ON DELETE SET NULL로 파일 삭제 시에도 프로젝트 정보는 유지됩니다. 시스템 설계 면접 대비용으로 프로젝트 구조를 시각적으로 표현할 수 있습니다. |
| prj_nm | **프로젝트 이름**입니다. VARCHAR(500)으로 최대 500바이트까지 저장 가능하지만 Application에서 150자 이내로 제한하는 것을 권장합니다. 예: “Spring Boot와 React를 활용한 실시간 채팅 플랫폼”. NOT NULL로 모든 프로젝트가 이름을 가지도록 강제합니다. |
| prj_achv_txt | **프로젝트 성과 및 기술적 업적**입니다. TEXT 타입으로 프로젝트에서 달성한 성과, 해결한 기술적 문제, 개선 결과 등을 상세히 기록합니다. 예: “Redis Pub/Sub으로 응답 속도 300ms → 50ms 개선”, “동시 접속자 1,000명 처리”. NULL 허용으로 선택적 입력 가능하며, 면접에서 말할 내용을 미리 정리하는 용도로 활용됩니다. |
| use_yn | **사용 여부 플래그**입니다. 기본값은 TRUE이며 FALSE로 설정하면 비활성 프로젝트로 간주됩니다. 포트폴리오에 노출할 프로젝트를 선택적으로 관리하거나 작성 중인 프로젝트를 임시로 숨길 수 있습니다. NOT NULL로 모든 프로젝트가 사용 여부 상태를 가지도록 강제합니다. |
| created_at | **프로젝트 등록 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 프로젝트를 포트폴리오에 추가했는지 추적할 수 있습니다. NOT NULL로 모든 프로젝트가 생성 시각을 가지도록 강제합니다. |
| updated_at | **프로젝트 수정 일시**입니다. 프로젝트 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 프로젝트 내용, 성과, 기술 스택 등이 변경될 때마다 기록되어 업데이트 이력 추적에 활용됩니다. |
| deleted_at | **프로젝트 삭제 일시**입니다. 기본값은 NULL이며 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 실수로 삭제한 프로젝트를 복구할 수 있습니다. 배치 작업으로 일정 기간 (예: 30일) 경과 후 실제 삭제를 처리합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (prj_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 개별 프로젝트를 조회하고 해시태그와 조인할 때 사용됩니다. |
| idx_arch_file_id (file_id) | 아키텍처 파일별 프로젝트 조회를 최적화합니다. 특정 다이어그램을 참조하는 프로젝트를 찾거나, FILE과의 조인 성능을 향상시킵니다. |

# USER_PTF 테이블

## 기준 엔티티

- 사용자의 포트폴리오를 관리하는 컨테이너 테이블
- 사용자당 1개의 포트폴리오만 생성 가능하며, 여러 프로젝트를 그룹화하는 역할

## 설계 배경 및 핵심 결정 사항

### 사용자당 1개 포트폴리오 정책

- **1 사용자 = 1 포트폴리오** 정책으로 설계되었습니다.
- `account_id`에 UNIQUE 제약을 적용하여 중복 생성을 방지합니다.
- 단일 포트폴리오 정책 선택 이유:
    - 사용자 경험 단순화 (복잡한 포트폴리오 선택 불필요)
    - 하나의 통합된 포트폴리오로 면접 준비 자료 관리
    - 포트폴리오 간 프로젝트 이동 등 복잡한 관리 불필요
- 향후 다중 포트폴리오 요구 시 UNIQUE 제약 제거로 확장 가능

### 포트폴리오와 프로젝트의 1:N 관계

- USER_PTF (1) ← USER_PRJ (N) 관계를 형성합니다.
- 한 포트폴리오에 여러 프로젝트를 포함할 수 있습니다.
- 포트폴리오는 프로젝트들의 컨테이너 역할만 수행합니다.

### 최소한의 메타데이터

- 포트폴리오 자체의 메타데이터(제목, 설명 등)는 현재 DDL에 없습니다.
- 포트폴리오는 단순히 사용자와 프로젝트를 연결하는 중간 엔티티로 기능합니다.
- 현재 설계로는 포트폴리오 = “사용자의 프로젝트 모음” 그 자체를 의미합니다.
- 향후 필요 시 확장 가능:
    - `ptf_title`: 포트폴리오 제목
    - `ptf_desc`: 포트폴리오 설명
    - `is_public`: 공개 여부

### 자동 생성 전략

- 사용자 회원가입 시 자동으로 포트폴리오가 생성됩니다.
- 사용자는 포트폴리오 존재를 의식하지 않고 바로 프로젝트를 추가할 수 있습니다.
- Application 레벨에서 첫 프로젝트 등록 시 포트폴리오 자동 생성 처리

### Soft Delete 방식

- `deleted_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 포트폴리오 삭제 시 포함된 프로젝트는 CASCADE로 함께 삭제됩니다.
- 실수로 삭제한 포트폴리오 복구 가능
- 배치 작업으로 일정 기간 경과 후 실제 삭제

### 타임스탬프 관리

- `created_at`: 포트폴리오 최초 생성 시각 (회원가입 시)
- `updated_at`: 포트폴리오 정보 수정 시각
- `deleted_at`: 포트폴리오 삭제 시각 (Soft Delete)

### CASCADE 삭제 정책

- `account_id`: ON DELETE CASCADE (UNIQUE) - 사용자 삭제 시 포트폴리오도 삭제

### CASCADE 영향 범위 (포트폴리오 삭제 시)

- **USER_PRJ** → CASCADE 삭제 (포트폴리오의 모든 프로젝트)
    - → **PRJ_HASHTAG** → CASCADE 삭제 (프로젝트 태그)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 포트폴리오 인조 식별자 | ptf_id | BIGINT | USER_PTF | Y | - | Y | - | AUTO_INCREMENT |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y | UNIQUE |
| 생성일시 | created_at | TIMESTAMP | USER_PTF | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | USER_PTF | N | - | - | - |  |
| 삭제일시 | deleted_at | TIMESTAMP | USER_PTF | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| ptf_id | 포트폴리오를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. USER_PRJ 테이블에서 외래 키로 참조하여 프로젝트와 포트폴리오를 연결합니다. |
| account_id | 이 포트폴리오를 소유한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로, **UNIQUE 제약**을 통해 한 사용자당 1개의 포트폴리오만 생성할 수 있도록 강제합니다. 사용자 탈퇴 시 포트폴리오도 함께 삭제 연쇄적으로 프로젝트들도 삭제되도록 구현이 필요합니다. NOT NULL로 모든 포트폴리오가 소유자를 가지도록 강제합니다. |
| ptf_created_at | **포트폴리오 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 일반적으로 사용자 회원가입 직후 또는 첫 프로젝트 등록 시 자동 생성되므로 회원가입 시점과 거의 동일합니다. NOT NULL로 모든 포트폴리오가 생성 시각을 가지도록 강제합니다. |
| ptf_updated_at | **포트폴리오 수정 일시**입니다. 포트폴리오 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 현재 DDL에는 수정 가능한 메타데이터가 없지만 향후 제목/설명 추가 시 수정 이력 추적에 활용됩니다. |
| ptf_deleted_at | **포트폴리오 삭제 일시**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 실수로 삭제한 포트폴리오를 복구할 수 있습니다. 포트폴리오 삭제 시 포함된 프로젝트들은 함께 삭제 처리되도록 구현이 필요합니다. 배치 작업으로 일정 기간 (예: 30일) 경과 후 실제 삭제를 처리합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (ptf_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. USER_PRJ에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_account (account_id) | **사용자당 1개 포트폴리오 정책을 강제**하는 유니크 인덱스입니다. 같은 사용자가 여러 포트폴리오를 생성하려 할 때 중복 오류를 발생시킵니다. 사용자 ID로 포트폴리오를 조회하는 가장 빈번한 쿼리 패턴을 최적화하며, 외래 키 인덱스로도 기능하여 USER_ACCOUNT와의 조인 성능을 향상시킵니다. |
| idx_deleted (deleted_at) | 삭제 상태 기준 필터링을 최적화합니다. 활성 포트폴리오(`ptf_deleted_at IS NULL`)와 삭제된 포트폴리오를 빠르게 구분합니다. 배치 정리 작업에서 삭제 대상 포트폴리오를 찾을 때 사용됩니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 생성된 포트폴리오 조회, 특정 기간 가입 사용자 통계 등에 사용됩니다. |

# 9개 테이블 버젼(V3 기준 복잡성 설계)
### 현재는 간소화 버젼으로 진행 예정
- USER_DEVICE (웹 푸시 토큰)
- USER_NOTIFICATION_PREF (수신 설정)
- USER_NOTIFICATION (인앱 알림 이력)
- NOTICE (공지사항 원본)

# USER_DEVICE 테이블

- 사용자별 **푸시 발송 엔드포인트(Push Endpoint)** 를 관리하는 멀티 디바이스 지원의 핵심 테이블
- **APNs(iOS) / FCM(Android) 토큰**과 **PWA Web Push(subscription)** 를 동일한 “발송 대상 단위”로 통합 관리
- NOTIFICATION_TARGET에서 `device_id`를 참조하여 실제 발송 대상(디바이스/브라우저)을 지정

## 설계 배경 및 핵심 결정 사항

### 멀티 디바이스 지원

- **한 사용자가 여러 디바이스/브라우저에서 로그인** 가능한 구조를 지원합니다.
- 디바이스/브라우저별로 독립적인 푸시 수단을 관리하여 각 엔드포인트에 알림 전송 가능
- 예시:
    - 사용자 A: iPhone(APNs Token) + iPad(APNs Token) + Android(FCM Token) + Chrome PWA(WebPush)
    - 사용자 B: Android(FCM Token) + Safari PWA(WebPush)

### 푸시 방식 공존 (Token vs Web Push Subscription)

- PWA(Web Push)는 네이티브 앱과 달리 **토큰이 아닌 구독(subscription) 정보 기반 구조**입니다.
- USER_DEVICE는 서로 다른 푸시 방식을 하나의 엔드포인트 개념으로 통합 관리합니다.

### `device_push_type_cd` (발송 방식 구분)

- `APNS_TOKEN` : iOS 네이티브(APNs)
- `FCM_TOKEN` : Android 네이티브(FCM)
- `WEBPUSH` : PWA Web Push (endpoint + keys)

> 발송 서버는 device_push_type_cd 값을 기준으로 APNs / FCM / Web Push 발송 로직을 분기합니다.
> 

### 플랫폼 코드: `device_platform_cd`

- 실행 환경(클라이언트 플랫폼) 구분
    - `IOS`, `ANDROID`, `WEB`
- 플랫폼은 **환경 구분**, 발송 방식은 `device_push_type_cd`가 최종 결정

### 푸시 식별자 저장 규칙

USER_DEVICE의 한 Row는 **하나의 푸시 방식만 대표**합니다.

### 네이티브 앱 (APNs / FCM)

- `device_push_type_cd` = `APNS_TOKEN` / `FCM_TOKEN`
- `device_push_token` 사용

### PWA (Web Push)

- `device_push_type_cd` = `WEBPUSH`
- 웹 푸시 : 브라우저/디바이스 구독 정보 필요
- `device_push_endpoint` : 푸시를 보낼 주소
- `device_push_p256dh`, `device_push_auth` : 해당 구독에만 맞는 암호화 키 재료
- 사용자마다 값이 다르고 같은 사용자라도 크롬/사파리/엣지, PC/모바일에 따라 다름
- 같은 브라우저라도 프로필/시크릿/재설치/권한 변경에 따라 구독 변경 및 새로 발급

### 토큰/구독 갱신 및 회전

- 네이티브: 앱 재설치, OS 업데이트, 토큰 회전 정책
- 웹푸시: 브라우저 정책 변경, 권한 해제, 구독 만료
- `device_token_updated_at`으로 마지막 갱신 시각 관리

### 유효성 관리

- `device_use_yn`으로 발송 가능 여부 관리
- 비활성 처리 사례:
    - APNs/FCM: Invalid / Unregistered / NotRegistered
    - Web Push: 410 Gone, 404 Not Found

### 중복 방지 전략

- 토큰 방식: `UNIQUE (account_id, device_push_type_cd, device_push_token)`
- Web Push 방식: `UNIQUE (account_id, device_push_type_cd, device_push_endpoint)`

### 토큰/구독 품질 관리

- `device_last_seen_at`: 마지막 활동 시각
- 장기 미사용 엔드포인트 자동 정리 정책
    - 6개월: 비활성화
    - 1년: 삭제

### NOTIFICATION_TARGET 연계

- NOTIFICATION_TARGET → USER_DEVICE (1:N)
- 실제 발송 단위 기준 테이블

---

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 | Not Null | Default | 설명 |
| --- | --- | --- | --- | --- | --- |
| 디바이스 식별자 | device_id | BIGINT | Y | - | PK, AUTO_INCREMENT |
| 사용자 식별자 | account_id | BIGINT | Y | - | USER_ACCOUNT FK |
| 플랫폼 코드 | device_platform_cd | VARCHAR(20) | Y | - | IOS / ANDROID / WEB |
| 푸시 방식 코드 | device_push_type_cd | VARCHAR(20) | Y | - | APNS_TOKEN / FCM_TOKEN / WEBPUSH |
| 푸시 토큰 | device_push_token | VARCHAR(500) | N | - | APNs/FCM 전용 |
| Web Push endpoint | device_push_endpoint | VARCHAR(2000) | N | - | WEBPUSH 전용 |
| Web Push p256dh | device_push_p256dh | VARCHAR(256) | N | - | WEBPUSH 전용 |
| Web Push auth | device_push_auth | VARCHAR(256) | N | - | WEBPUSH 전용 |
| Web Push 만료 | device_push_expired_at | TIMESTAMP | N | - | WEBPUSH 전용 |
| 활성 여부 | device_use_yn | BOOLEAN | Y | TRUE | 발송 가능 여부 |
| 토큰/구독 갱신일 | device_token_updated_at | TIMESTAMP | Y | CURRENT_TIMESTAMP | 갱신 시 업데이트 |
| 마지막 활동일 | device_last_seen_at | TIMESTAMP | Y | CURRENT_TIMESTAMP | 정리 기준 |
| 생성일시 | device_created_at | TIMESTAMP | Y | CURRENT_TIMESTAMP | 최초 등록 시각 |

---

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| device_id | 푸시 엔드포인트를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. NOTIFICATION_TARGET 테이블에서 외래 키로 참조하여 실제 푸시 발송 대상을 지정합니다. 하나의 device_id는 하나의 푸시 발송 엔드포인트(APNs 토큰, FCM 토큰, 또는 Web Push 구독)를 의미합니다. |
| account_id | 이 푸시 엔드포인트를 소유한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)이며, 사용자 탈퇴 시 함께 정리 대상이 됩니다. NOT NULL로 모든 엔드포인트가 반드시 소유 사용자를 가지도록 강제하며, 한 사용자는 여러 개의 USER_DEVICE를 가질 수 있습니다. |
| device_platform_cd | 디바이스/클라이언트 실행 플랫폼 코드입니다. 가능한 값 예시: “IOS”, “ANDROID”, “WEB”. 사용자가 어떤 환경에서 생성한 엔드포인트인지 구분하기 위한 컬럼이며, 통계 및 운영 관리 목적에 사용됩니다. NOT NULL로 모든 엔드포인트가 플랫폼 정보를 가지도록 강제합니다. |
| device_push_type_cd | 푸시 발송 방식 구분 코드입니다. 가능한 값 예시: “APNS_TOKEN”, “FCM_TOKEN”, “WEBPUSH”. 이 컬럼은 실제 발송 로직 분기의 기준이 되며, 토큰 기반 발송(APNs/FCM)인지, Web Push(subscription) 기반 발송인지 구분하는 핵심 컬럼입니다. NOT NULL로 모든 엔드포인트가 발송 방식을 명확히 가지도록 강제합니다. |
| device_push_token | 네이티브 앱 푸시 토큰입니다. APNs device token 또는 FCM registration token을 저장합니다. VARCHAR(500)으로 APNs(64자), FCM(가변 길이, 평균 152자) 모두 수용 가능하도록 설계했습니다. device_push_type_cd가 APNS_TOKEN 또는 FCM_TOKEN인 경우 필수로 사용되며, 앱 재설치, OS 업데이트, 토큰 회전 정책에 따라 변경될 수 있으므로 갱신 경로가 필요합니다. |
| device_push_endpoint | Web Push 발송 대상 endpoint URL입니다. 브라우저 푸시 서버가 제공하는 URL이며, Web Push 메시지를 전송할 실제 목적지입니다. device_push_type_cd = WEBPUSH 인 경우 필수 값이며, 이 값이 변경되면 기존 구독은 더 이상 유효하지 않은 것으로 간주합니다. |
| device_push_p256dh | Web Push 암호화를 위한 공개키(p256dh)입니다. 브라우저가 생성하여 제공하는 공개키로, 서버가 메시지를 암호화할 때 사용됩니다. device_push_type_cd = WEBPUSH 인 경우 필수 값이며, 없을 경우 Web Push 메시지 생성이 불가능합니다. |
| device_push_auth | Web Push 암호화를 위한 auth secret입니다. 메시지별 암호화 키 파생에 사용되는 보조 비밀값으로, p256dh와 함께 Web Push 보안 규격(AES-GCM)에 필수 요소입니다. device_push_type_cd = WEBPUSH 인 경우 필수 값입니다. |
| device_push_expired_at | Web Push 구독 만료 시각입니다. 브라우저가 제공하는 expirationTime 값으로, 구독 만료 여부 판단 및 정리 정책에 활용됩니다. 값이 존재하고 현재 시각이 초과된 경우 발송 대상에서 제외하거나 재구독을 유도합니다. |
| use_yn | 푸시 발송 가능 여부 플래그입니다. 기본값은 TRUE이며, 발송 실패 결과에 따라 비활성화됩니다. FALSE로 설정되는 대표 사례는 다음과 같습니다: APNs/FCM의 Invalid/Unregistered/NotRegistered 응답, Web Push의 410 Gone 또는 404 Not Found 응답. 비활성 엔드포인트는 발송 대상에서 제외하여 실패율 감소 및 불필요한 호출을 방지합니다. |
| device_token_updated_at | 푸시 식별자(토큰 또는 구독 정보) 마지막 갱신 일시입니다. 네이티브 앱에서는 토큰 변경 시, Web Push에서는 재구독 시 업데이트됩니다. 토큰/구독 회전 주기 추적, 오래된 엔드포인트 식별에 활용됩니다. |
| device_last_seen_at | 디바이스/브라우저 마지막 활동 일시입니다. 앱 실행, PWA 접속, API 호출, 푸시 수신 확인 등 사용자의 실제 활동이 있을 때마다 업데이트됩니다. 장기 미사용 엔드포인트를 식별하여 자동 비활성화 또는 삭제하는 정리 정책에 활용됩니다. |
| created_at | 푸시 엔드포인트 최초 등록 일시입니다. 기본값으로 CURRENT_TIMESTAMP가 자동 설정됩니다. 최초 등록 시점을 추적하며, 엔드포인트 수명 분석, 등록 이력 관리, 이상 패턴 탐지 등에 활용됩니다. |

---

## 인덱스

| 인덱스 | 설명 |
| --- | --- |
| PRIMARY KEY (device_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. NOTIFICATION_TARGET에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_account_push_token (account_id, device_push_type_cd, device_push_token) | 토큰 기반 엔드포인트의 고유성을 보장합니다. 동일한 사용자가 동일한 토큰을 중복 등록하는 것을 방지하며, 토큰 갱신 시 UPSERT 패턴에서 기존 레코드를 빠르게 찾는 핵심 인덱스입니다. |
| UNIQUE KEY uk_account_webpush_endpoint (account_id, device_push_type_cd, device_push_endpoint) | Web Push endpoint의 고유성을 보장합니다. 동일 사용자가 동일 endpoint를 중복 등록하는 것을 방지하며, 재구독/재로그인 상황에서 중복 데이터 생성을 차단합니다. |
| idx_account_active (account_id, device_use_yn, device_push_type_cd) | 가장 빈번한 조회 경로 최적화: 특정 사용자의 활성 엔드포인트 목록 조회에 사용됩니다. 푸시 발송 대상 선정 시 핵심적으로 활용됩니다. |
| idx_last_seen (device_last_seen_at) | 마지막 활동 시각 기준 조회를 최적화합니다. 장기 미사용 엔드포인트 식별 및 정리 배치 작업에 활용됩니다. |
| idx_platform_active (device_platform_cd, device_use_yn) | 플랫폼별 활성 엔드포인트 통계 및 운영 조회를 최적화합니다. 예: iOS/Android/Web 분포 분석, 플랫폼별 활성 비율 산출 등에 사용됩니다. |

# NOTIFICATION 테이블

- 발송 메시지의 "정의(내용)" 단위를 관리하는 테이블
- 캠페인에서 생성되는 실제 메시지 내용과 페이로드를 저장

## 설계 배경 및 핵심 결정 사항

### 알림 메시지의 역할

- **"무엇을 보낼 것인가"**를 정의합니다.
- 캠페인이 "언제, 누구에게" 발송할지 결정했다면, NOTIFICATION은 "어떤 내용을" 정의합니다.
- NOTIFICATION (메시지 정의) → NOTIFICATION_TARGET (발송 대상) → 실제 푸시 전송

### 캠페인과의 관계

- `noti_campaign_id`를 통해 CAMPAIGN과 N:1 관계를 형성합니다.
- 한 캠페인에 여러 알림이 생성될 수 있습니다:
    - 공통 메시지: 1개 NOTIFICATION → N개 TARGET (효율적)
    - 개인화 메시지: N개 NOTIFICATION → N개 TARGET (개인화)
- ON DELETE CASCADE로 캠페인 삭제 시 알림도 함께 삭제

### 템플릿 연결 및 렌더링

- `noti_template_id`를 통해 NOTIFICATION_TEMPLATE과 연결됩니다.
- 템플릿 변수를 실제 값으로 치환하여 최종 메시지 생성
- 템플릿과 분리하여 같은 템플릿으로 다양한 메시지 생성 가능

### 페이로드 저장: noti_payload_json

- `noti_payload_json`은 **실제 전송할 데이터**를 JSON 형식으로 저장합니다.
- 페이로드 구성 요소:
    - **title**: 푸시 알림 제목 (템플릿 렌더링 결과)
    - **body**: 푸시 알림 본문 (템플릿 렌더링 결과)
    - **data**: 추가 데이터 (딥링크, 참조 ID 등)

### 공통 메시지 vs 개인화 메시지 전략

- **공통 메시지 (권장)**:
    - 모든 사용자에게 동일한 내용 발송
    - NOTIFICATION 1건 → TARGET N건
    - 예: 공지사항 "시스템 점검 안내"
    - 장점: 저장 공간 절약, 관리 용이
- **개인화 메시지**:
    - 사용자마다 다른 내용 발송
    - NOTIFICATION N건 → TARGET N건 (1:1 대응)
    - 예: "홍길동님, 3일째 학습이 멈췄어요"
    - 단점: 데이터 증가, TARGET 테이블 무거워짐
- **트레이드오프**: 개인화 정도에 따라 선택
    - 약한 개인화(이름만): payload를 TARGET으로 내릴 수도 있음
    - 강한 개인화(콘텐츠 다름): NOTIFICATION 분리 필요

### 딥링크 컬럼

- 인앱 알림 클릭 시 이동할 URL을 저장합니다.
- USER_NOTIFICATION은 메타데이터만 관리하고, 실제 내용은 NOTIFICATION에서 JOIN
- 데이터 중복 최소화 (사용자별로 같은 딥링크를 중복 저장하지 않음)

### JSON 타입 사용의 장점

- MySQL 5.7+ JSON 네이티브 타입 사용
- 장점:
    - 유효성 검증 자동 (잘못된 JSON 저장 불가)
    - JSON 함수로 쿼리 가능 (`JSON_EXTRACT`, `JSON_CONTAINS` 등)
    - 인덱스 생성 가능 (Generated Column + Index)
- 단점:
    - TEXT보다 약간 큰 저장 공간
    - 복잡한 JSON 쿼리는 성능 저하 가능

### 채널 구분: noti_channel_cd

- `noti_channel_cd`로 알림 채널을 구분합니다:
    - **PUSH**: 푸시 알림 (APNs/FCM)
    - **EMAIL**: 이메일 (향후 확장)
    - **SMS**: 문자 메시지 (향후 확장)
    - **IN_APP**: 인앱 알림 (향후 확장)
- 현재는 PUSH만 지원하지만, 멀티 채널 확장 대비

### 타임스탬프 관리

- `created_at`: 알림 생성 시각 (캠페인 실행 시)
- 발송 시각은 NOTIFICATION_TARGET에서 관리 (sent_at)

### CASCADE 삭제 정책

- `noti_campaign_id`: ON DELETE CASCADE - 캠페인 삭제 시 알림도 삭제
- `noti_template_id`: ON DELETE RESTRICT - 사용 중인 템플릿 삭제 방지

### 영향 범위 (알림 삭제 시)

- **NOTIFICATION_TARGET** → CASCADE 삭제 (알림의 모든 발송 대상)
    - → **NOTIFICATION_DELIVERY_ATTEMPT** → CASCADE 삭제 (전송 시도 이력)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 알림 인조 식별자 | noti_id | BIGINT | NOTIFICATION | Y | - | Y | - | AUTO_INCREMENT |
| 캠페인 식별자 | campaign_id | BIGINT | CAMPAIGN | Y | - | - | Y |  |
| 템플릿 식별자 | noti_template_id | BIGINT | NOTIFICATION_TEMPLATE | Y | - | - | Y |  |
| 딥링크 | noti_deeplink | VARCHAR(500) | NOTIFICATION | N | NULL | - | - |  |
| 채널 코드 | noti_channel_cd | VARCHAR(20) | NOTIFICATION | Y | 'PUSH' | - | - |  |
| 페이로드 JSON | noti_payload_json | JSON | NOTIFICATION | Y | - | - | - |  |
| 생성일시 | created_at | TIMESTAMP | NOTIFICATION | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| noti_id | 알림을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. NOTIFICATION_TARGET 테이블에서 외래 키로 참조하여 알림과 발송 대상을 연결합니다. |
| campaign_id | 이 알림이 속한 캠페인의 ID입니다. CAMPAIGN 테이블을 참조하는 외래 키(FK)로, ON DELETE CASCADE 설정으로 캠페인 삭제 시 알림도 함께 삭제됩니다. NOT NULL로 모든 알림이 캠페인에 속하도록 강제하며 한 캠페인에 여러 알림이 속할 수 있습니다. |
| noti_template_id | 이 알림에서 사용한 템플릿의 ID입니다. NOTIFICATION_TEMPLATE 테이블을 참조하는 외래 키(FK)로, ON DELETE RESTRICT 설정으로 사용 중인 템플릿 삭제를 방지합니다. NOT NULL로 모든 알림이 템플릿을 참조하도록 강제하며 템플릿 변수를 치환하여 최종 메시지를 생성합니다. |
| noti_deeplink | **클릭 시 이동할 URL**입니다. NULL 허용으로 링크가 없는 단순 알림도 지원합니다. 예: "/notice/123", "/answers/456", "/projects". 최대 500자까지 가능하며 프론트엔드에서 라우팅 처리에 사용됩니다. 인앱 알림과 웹 푸시 모두 같은 딥링크를 사용합니다. |
| noti_channel_cd | **알림 채널 코드**입니다. 가능한 값: "PUSH" (푸시 알림), "EMAIL" (이메일), "SMS" (문자), "IN_APP" (인앱 알림). 기본값은 PUSH이며 현재는 푸시 알림만 지원하지만 향후 멀티 채널 확장을 대비합니다. NOT NULL로 모든 알림이 채널 정보를 가지도록 강제하며 Application에서 Enum으로 관리할 수 있습니다. |
| noti_payload_json | **실제 전송할 메시지 데이터**입니다. JSON 타입으로 제목, 본문, 추가 데이터를 포함합니다. 구조: `{"title": "...", "body": "...", "data": {...}}`. 템플릿 렌더링 결과가 저장되며 APNs/FCM 전송 시 이 데이터를 그대로 사용합니다. JSON 네이티브 타입으로 유효성 자동 검증되며 NOT NULL로 모든 알림이 페이로드를 가지도록 강제합니다. 공통 메시지는 동일한 payload를 여러 TARGET이 참조하고 개인화 메시지는 TARGET마다 다른 NOTIFICATION을 생성합니다. |
| created_at | **알림 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 캠페인 실행 시 알림이 생성되는 시점을 기록하며 메시지 생성 소요 시간 분석 등에 활용됩니다. NOT NULL로 모든 알림이 생성 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (noti_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. NOTIFICATION_TARGET에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| idx_campaign (campaign_id) | 캠페인별 알림 조회를 최적화합니다. 특정 캠페인의 모든 알림 목록을 조회하거나 캠페인별 발송 메시지 통계를 계산할 때 사용됩니다. 외래 키 인덱스로도 기능하여 CAMPAIGN과의 조인 성능을 향상시킵니다. WHERE campaign_id=? 쿼리를 최적화합니다. |
| idx_template (noti_template_id) | 템플릿별 알림 조회를 최적화합니다. 특정 템플릿을 사용한 알림 목록 조회, 템플릿 사용 통계 등에 사용되며 외래 키 인덱스로도 기능합니다. |
| idx_channel (noti_channel_cd) | 채널별 알림 조회를 최적화합니다. 푸시/이메일/SMS 등 채널별 발송 통계, 채널별 알림 관리 등에 사용됩니다. 향후 멀티 채널 지원 시 중요한 인덱스가 됩니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 생성된 알림 조회, 특정 기간 알림 통계 등에 사용됩니다. ORDER BY created_at DESC 쿼리에서 인덱스 역순 스캔으로 빠른 정렬을 제공합니다. |

# NOTIFICATION_TARGET 테이블

- 팬아웃(fan-out) 결과물을 관리하는 발송 대상 테이블
- "이 알림을 이 디바이스로 보낸다" 단위이며 워커가 처리하는 실제 작업 큐 역할

## 설계 배경 및 핵심 결정 사항

### 팬아웃의 개념

- **팬아웃(Fan-out)**은 1개의 알림을 N명의 사용자/디바이스로 확산하는 과정입니다.
- 흐름:

```
CAMPAIGN (1) 
    → NOTIFICATION (1 or N)
      → NOTIFICATION_TARGET (N) - 팬아웃 결과
        → 메시지 큐 (Kafka/SQS)
          → APNs/FCM 전송
```

- 예시:
    - 공지사항 1건 → 활성 사용자 10,000명 → TARGET 10,000건 생성
    - 재방문 D3 → 3일 미접속 500명 → TARGET 500건 생성

### DB의 역할: 정합성 및 이력 관리

- **DB는 메시지 큐가 아닌 정합성 및 이력 관리 목적**으로 사용합니다.
- DB의 책임:
    - 중복 발송 방지 (dedupe_key)
    - 발송 대상 기록 (누구에게 보냈는가)
    - 발송 결과 추적 (성공/실패 여부)
    - 감사 및 통계 (발송 이력 조회)
- 메시지 큐의 책임:
    - 실제 작업 분배 및 처리
    - 워커 간 부하 분산
    - 재시도 메커니즘
    - 빠른 Enqueue/Dequeue

### 아키텍처 패턴

- **Write-Through 패턴**:

```
1. DB에 TARGET 생성 (정합성 보장)
2. 메시지 큐에 발송 작업 Enqueue
3. 워커가 큐에서 작업 처리
4. DB에 결과 업데이트 (상태, sent_at)
```

- 장점:
    - DB는 가벼운 상태 관리만 수행
    - 메시지 큐로 대규모 트래픽 처리
    - 중복 방지는 DB UNIQUE 제약 활용
    - 발송 이력은 DB에서 안전하게 보관

### 발송 상태 관리

- `noti_target_status_cd`로 발송 진행 상태를 추적합니다:
    - **PENDING**: 발송 대기 중 (큐에 Enqueue됨)
    - **SENT**: 발송 완료 (APNs/FCM 응답 성공)
    - **FAILED**: 발송 실패 (영구 실패)
    - **SKIPPED**: 발송 건너뜀 (수신 거부, 비활성 토큰 등)

### 중복 발송 방지: noti_target_dedupe_key

- **UNIQUE (noti_target_dedupe_key)** 제약으로 중복 발송을 방지합니다.
- `noti_target_dedupe_key`는 "이 사용자에게 이 알림은 1회만" 정책을 구현하는 키입니다.
- 설계 전략:
    - 공지 1회: `NOTICE:{notice_id}:{account_id}`
    - 재방문 D3 하루 1회: `REVISIT:D3:{yyyyMMdd}:{account_id}`
    - 답변 피드백 1회: `ANSWER_FEEDBACK:{answer_id}:{account_id}`
- 팬아웃 중복 실행해도 DB가 UNIQUE 위반으로 차단
- 멱등성(Idempotency) 보장

### 사용자 및 디바이스 참조

- `noti_target_account_id`: 알림을 받을 사용자
- `noti_target_device_id`: 실제 푸시를 받을 디바이스
- NOT NULL로 관리하여 명확한 발송 대상 보장
- 한 사용자가 여러 디바이스를 가진 경우 디바이스 수만큼 TARGET 생성

### 발송 제공자 구분

- `noti_target_provider_cd`로 푸시 서비스 제공자를 구분합니다:
    - **APNS**: Apple Push Notification service (iOS)
    - **FCM**: Firebase Cloud Messaging (Android/Web)
- 디바이스 플랫폼에 따라 자동 결정
- 제공자별로 다른 API 엔드포인트 및 페이로드 형식 사용

### 타임스탬프 추적

- `noti_target_queued_at`: 큐에 추가된 시각 (TARGET 생성 시)
- `noti_target_sent_at`: 실제 발송된 시각 (APNs/FCM 응답 수신 시)
- 발송 지연 시간 = sent_at - queued_at
- SLA 모니터링, 성능 분석에 활용

### 알림 선호도 필터링

- 팬아웃 전에 USER_NOTIFICATION_PREF로 필터링 진행

### 메시지 큐 기반 아키텍처

- **왜 메시지 큐를 사용하는가**
    - DB 부하 최소화
        - 상태 관리만, 작업 분배는 MQ
    - 대규모 트래픽 처리
    - 워커 동시성 제어 간소화
    - 빠른 Enqueue/Dequeue 성능
    - 내장 재시도 메커니즘
- **DB와 큐의 역할 분리**
    - DB(NOTIFICATION_TARGET):
        - 발송 대상 등록
            - 중복 방지
        - 발송 이력 기록
        - 상태 추적
        - 감사 및 통계
    - 메시지 큐:
        - 작업 분배
        - 워커 간 부하 분산
        - 재시도 처리
        - 처리 순서 보장

### CASCADE 삭제 정책

- `noti_id`: ON DELETE CASCADE - 알림 삭제 시 발송 대상도 삭제
- `account_id`: ON DELETE CASCADE - 사용자 탈퇴 시 발송 대상 삭제
- `device_id`: ON DELETE CASCADE - 디바이스 삭제 시 발송 대상 삭제

### CASCADE 영향 범위 (발송 대상 삭제 시)

- **NOTIFICATION_DELIVERY_ATTEMPT** → CASCADE 삭제 (해당 대상의 모든 전송 시도 이력)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 발송 대상 인조 식별자 | noti_target_id | BIGINT | NOTIFICATION_TARGET | Y | - | Y | - | AUTO_INCREMENT |
| 알림 식별자 | noti_id | BIGINT | NOTIFICATION | Y | - | - | Y |  |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y |  |
| 디바이스 식별자 | device_id | BIGINT | USER_DEVICE | Y | - | - | Y |  |
| 제공자 코드 | noti_target_provider_cd | VARCHAR(20) | NOTIFICATION_TARGET | Y | - | - | - |  |
| 상태 코드 | noti_target_status_cd | VARCHAR(20) | NOTIFICATION_TARGET | Y | 'PENDING' | - | - |  |
| 딥링크 | noti_deeplink | VARCHAR(500) | NOTIFICATION_TARGET | N | NULL | - | - |  |
| 읽음여부 | noti_is_read | BOOLEAN | NOTIFICATION_TARGET | Y | FALSE |  |  |  |
| 중복 방지 키 | noti_target_dedupe_key | VARCHAR(200) | NOTIFICATION_TARGET | Y | - | - | - | UNIQUE |
| 큐 등록 일시 | noti_target_queued_at | TIMESTAMP | NOTIFICATION_TARGET | Y | CURRENT_TIMESTAMP | - | - |  |
| 발송 완료 일시 | noti_target_sent_at | TIMESTAMP | NOTIFICATION_TARGET | N | NULL | - | - |  |
| 읽은일시 | read_at | TIMESTAMP | NOTIFICATION_TARGET | Y | CURRENT_TIMESTAMP |  |  |  |
| 생성일시 | created_at | TIMESTAMP | NOTIFICATION_TARGET | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| noti_target_id | 발송 대상을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. NOTIFICATION_DELIVERY_ATTEMPT 테이블에서 외래 키로 참조하여 발송 시도 이력을 연결합니다. |
| noti_id | 발송할 알림의 ID입니다. NOTIFICATION 테이블을 참조하는 외래 키(FK)로 알림 삭제 시 발송 대상도 함께 삭제가 필요합니다. NOT NULL로 모든 발송 대상이 알림을 참조하도록 강제하며 팬아웃 시 1개 알림에 N개 TARGET이 생성됩니다. |
| account_id | 알림을 받을 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 사용자 탈퇴 시 발송 대상도 함께 삭제가 필요합니다. NOT NULL로 모든 발송 대상이 사용자를 가지도록 강제하며 dedupe_key 생성 및 수신 설정 확인에 사용됩니다. |
| device_id | 실제 푸시를 받을 디바이스의 ID입니다. USER_DEVICE 테이블을 참조하는 외래 키(FK)로 디바이스 삭제 시 발송 대상도 함께 삭제가 필요합니다. NOT NULL로 모든 발송 대상이 디바이스를 가지도록 강제하며 디바이스의 push_token으로 실제 푸시를 전송합니다. 한 사용자가 여러 디바이스를 가진 경우 디바이스 수만큼 TARGET이 생성됩니다. |
| noti_target_provider_cd | **푸시 서비스 제공자 코드**입니다. 가능한 값: "APNS" (Apple Push Notification service, iOS), "FCM" (Firebase Cloud Messaging, Android/Web). 디바이스 플랫폼에 따라 자동 결정되며 NOT NULL로 모든 발송 대상이 제공자 정보를 가지도록 강제합니다. 제공자별로 다른 API 엔드포인트, 인증 방식, 페이로드 형식을 사용합니다. |
| noti_target_status_cd | **발송 상태 코드**입니다. 가능한 값: "PENDING" (대기), "RUNNING" (처리 중), "SENT" (발송 완료), "FAILED" (실패), "SKIPPED" (건너뜀). 기본값은 PENDING이며 워커가 이 상태를 기준으로 처리할 TARGET을 조회합니다. NOT NULL로 모든 발송 대상이 상태를 가지도록 강제하며 Application에서 Enum으로 관리할 수 있습니다. SKIPPED는 수신 거부, 비활성 토큰 등으로 발송하지 않은 경우입니다. |
| noti_target_dedupe_key | **중복 발송 방지 키**입니다. UNIQUE 제약으로 같은 키의 TARGET이 여러 번 생성되는 것을 방지합니다. 형식: "NOTICE:{notice_id}:{account_id}", "REVISIT:D3:{yyyyMMdd}:{account_id}". 최대 200자까지 가능하며 NOT NULL로 모든 발송 대상이 키를 가지도록 강제합니다. 팬아웃 중복 실행, 재시도 등으로 같은 TARGET이 생성되어도 DB가 차단하여 멱등성을 보장합니다. |
| noti_target_queued_at | **큐에 등록된 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 워커가 이 시각을 기준으로 오래된 순서대로 처리하며 발송 지연 시간 계산의 시작 시점입니다. NOT NULL로 모든 발송 대상이 큐 등록 시각을 가지도록 강제합니다. |
| noti_target_sent_at | **실제 발송 완료 일시**입니다. APNs/FCM 응답을 받아 status_cd가 SENT로 변경될 때 현재 시각으로 설정됩니다. NULL인 경우 아직 발송되지 않은 상태를 의미하며 발송 지연 시간(noti_target_sent_at - noti_target_queued_at) 계산, SLA 모니터링 등에 활용됩니다. |
| created_at | **발송 대상 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 팬아웃 시점을 기록하며 캠페인 실행부터 팬아웃까지 소요 시간 분석 등에 활용됩니다. NOT NULL로 모든 발송 대상이 생성 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (noti_target_target_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. NOTIFICATION_DELIVERY_ATTEMPT에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_dedupe_key (noti_target_dedupe_key) | **중복 발송 방지를 위한 유니크 인덱스**입니다. 팬아웃 중복 실행, 재시도 등으로 같은 TARGET 생성을 시도해도 DB가 자동으로 차단합니다. 멱등성을 보장하는 핵심 제약이며 "이 사용자에게 이 알림은 1회만" 정책을 구현합니다. |
| idx_status_queued (noti_target_status_cd, noti_target_queued_at) | **워커가 처리할 작업 조회 전용 복합 인덱스**입니다. 가장 핵심적이고 빈번한 쿼리 패턴인 "PENDING 상태인 발송 대기 작업"을 최적화합니다. WHERE status_cd='PENDING' AND queued_at <= NOW() ORDER BY queued_at ASC 형태의 쿼리에서 두 컬럼 모두 인덱스를 활용하여 워커가 오래된 작업부터 빠르게 가져갈 수 있습니다. DB를 큐로 사용하는 패턴의 핵심 인덱스입니다. |
| idx_noti (noti_id) | 알림별 발송 대상 조회를 최적화합니다. 특정 알림의 모든 발송 대상 목록 조회, 알림별 발송 통계(총 대상 수, 성공/실패 수) 등에 사용되며 외래 키 인덱스로도 기능합니다. |
| idx_account (account_id) | 사용자별 발송 대상 조회를 최적화합니다. 특정 사용자에게 발송된 알림 이력 조회, 사용자별 수신 통계 등에 사용되며 외래 키 인덱스로도 기능합니다. |
| idx_device (device_id) | 디바이스별 발송 대상 조회를 최적화합니다. 특정 디바이스로 발송된 알림 이력 추적, 디바이스별 수신 통계 등에 사용되며 외래 키 인덱스로도 기능합니다. |
| idx_provider (noti_target_provider_cd) | 제공자별 발송 대상 조회를 최적화합니다. APNs/FCM별 발송 통계, 제공자별 성공률 분석 등에 사용됩니다. |
| idx_sent (noti_target_sent_at) | 발송 완료 시각 기준 조회를 최적화합니다. 최근 발송 이력 조회, 발송 지연 통계, SLA 모니터링 등에 사용됩니다. NULL 값도 인덱스에 포함되어 미발송 TARGET 필터링에도 활용됩니다. |

# USER_NOTIFICATION 테이블

- 인앱 알림 이력 관리 (알림 센터 )
- 읽음/안읽음 상태 관리
- 사용자가 놓친 알림 확인 가능
- 푸시 발송 이력(NOTIFICATION_TARGET)과 독립적으로 관리

## 설계 배경 및 핵심 결정 사항

### 인앱 알림과 푸시 발송의 완전 분리

- **USER_NOTIFICATION**: 인앱 알림 이력 (알림 센터에 표시)
- **NOTIFICATION_TARGET**: 푸시 발송 이력 (APNs/FCM 전송 기록)
- 분리 이유:
    - 인앱 알림은 사용자당 1개 (디바이스 개수 무관)
    - 푸시 발송은 디바이스별로 여러 개
    - 푸시 발송 실패해도 인앱 알림은 정상 표시
    - 읽음 처리는 디바이스 간 동기화 (사용자 중심)
- 예시:
    - 사용자 A가 Chrome, Firefox 2개 디바이스 보유
    - USER_NOTIFICATION: 1개 (사용자별)
    - NOTIFICATION_TARGET: 2개 (디바이스별 푸시 발송)
    - Chrome에서 읽음 처리 → Firefox에서도 읽음으로 표시

### NOTIFICATION과의 관계

- `noti_id`를 통해 NOTIFICATION과 N:1 관계를 형성합니다.
- NOTIFICATION에서 제목, 본문, 딥링크를 JOIN으로 가져옵니다.
- NOTIFICATION의 payload_json에서 title, body 추출

### 사용자당 알림별 1개 보장

- **UNIQUE (account_id, noti_id)** 제약으로 중복 생성 방지
- 같은 사용자가 같은 알림에 대해 1개의 이력만 가짐
- 팬아웃 중복 실행해도 DB가 자동 차단

### 읽음/안읽음 관리

- `is_read`: 읽음 여부 (기본값 FALSE)
- `read_at`: 읽은 시각 (읽음 처리 시 자동 설정)
- 알림 센터 배지에 안읽은 개수 표시
- 사용자가 어떤 디바이스에서든 읽으면 모든 디바이스에서 읽음으로 표시

### 딥링크는 NOTIFICATION에 저장

- USER_NOTIFICATION은 메타데이터만 관리
- 실제 내용(제목, 본문, 딥링크)은 NOTIFICATION에서 JOIN
- 데이터 중복 최소화

### TTL (Time To Live) 정책

- 읽은 알림: 30일 후 자동 삭제
- 안읽은 알림: 90일 후 자동 삭제
- 배치 작업으로 주기적 정리

### 팬아웃 시 생성 시점

- CAMPAIGN 실행 → NOTIFICATION 생성
- 대상 사용자 필터링 (USER_NOTIFICATION_PREF)
- 각 사용자에 대해:
    1. USER_NOTIFICATION 생성 (인앱 알림)
    2. NOTIFICATION_TARGET 생성 (푸시 발송, 디바이스별)

### CASCADE 삭제 정책

- `account_id`: ON DELETE CASCADE - 사용자 탈퇴 시 알림 이력도 삭제
- `noti_id`: ON DELETE CASCADE - 알림 삭제 시 사용자별 이력도 삭제

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 사용자 알림 인조 식별자 | user_noti_id | BIGINT | USER_NOTIFICATION | Y | - | Y | - | AUTO_INCREMENT |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y |  |
| 알림 식별자 | noti_id | BIGINT | NOTIFICATION | Y | - | - | Y |  |
| 읽음 여부 | is_read | BOOLEAN | USER_NOTIFICATION | Y | FALSE | - | - |  |
| 읽은 일시 | read_at | TIMESTAMP | USER_NOTIFICATION | N | NULL | - | - |  |
| 생성일시 | created_at | TIMESTAMP | USER_NOTIFICATION | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| user_noti_id | 사용자별 알림을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 알림 센터에서 개별 알림을 조회하고 읽음 처리할 때 사용됩니다. |
| account_id | 이 알림을 받은 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 ON DELETE CASCADE 설정으로 사용자 탈퇴 시 알림 이력도 함께 삭제가 필요합니다. NOT NULL로 모든 알림이 수신자를 가지도록 강제하며 UNIQUE 제약의 일부로 사용됩니다. |
| noti_id | 이 알림이 참조하는 NOTIFICATION의 ID입니다. NOTIFICATION 테이블을 참조하는 외래 키(FK)로 ON DELETE CASCADE 설정으로 알림 삭제 시 사용자별 이력도 함께 삭제가 필요합니다. NOT NULL로 모든 알림이 원본 알림을 참조하도록 강제하며 account_id와 함께 UNIQUE 제약을 구성하여 사용자당 알림별 1개의 이력만 허용합니다. NOTIFICATION과 JOIN하여 제목, 본문, 딥링크를 가져옵니다. |
| is_read | **읽음 여부**입니다. 기본값은 FALSE이며, 사용자가 알림을 클릭하면 TRUE로 변경됩니다. NOT NULL로 모든 알림이 읽음 상태를 가지도록 강제하며 알림 센터 배지(안읽은 개수)에 활용됩니다. 사용자가 어떤 디바이스에서든 읽으면 다른 디바이스에서도 읽음으로 표시됩니다. |
| read_at | **읽은 일시**입니다. is_read가 TRUE로 변경될 때 현재 시각이 저장됩니다. NULL인 경우 아직 읽지 않은 상태를 의미하며, 읽은 알림의 TTL 계산에 사용됩니다 (읽은 지 30일 경과 시 삭제). |
| created_at | **알림 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 팬아웃 시점을 기록하며, 알림 센터에서 최신순 정렬, TTL 계산 등에 활용됩니다. NOT NULL로 모든 알림이 생성 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (user_noti_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 개별 알림 조회 및 읽음 처리 시 사용됩니다. |
| UNIQUE KEY uk_account_noti (account_id, noti_id) | **사용자당 알림별 1개 이력 보장**을 위한 복합 유니크 인덱스입니다. 같은 사용자가 같은 알림에 대해 중복 이력을 생성하는 것을 방지합니다. 팬아웃 중복 실행 시 DB가 자동으로 차단하여 멱등성을 보장합니다. |
| idx_account_read (account_id, is_read, created_at) | **사용자별 알림 조회 전용 복합 인덱스**입니다. 가장 빈번한 쿼리 패턴인 "특정 사용자의 안읽은 알림을 최신순으로 조회"를 최적화합니다. WHERE account_id=? AND is_read=FALSE ORDER BY created_at DESC 형태의 쿼리에서 세 컬럼 모두 인덱스를 활용합니다. 알림 센터 메인 화면 로딩 성능을 극대화합니다. |
| idx_noti (noti_id) | 알림별 사용자 이력 조회를 최적화합니다. 특정 알림이 몇 명에게 발송되었는지 몇 명이 읽었는지 통계를 계산할 때 사용되며 외래 키 인덱스로도 기능합니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. TTL 배치 작업에서 오래된 알림을 삭제할 때 사용됩니다. 예: WHERE created_at < DATE_SUB(NOW(), INTERVAL 90 DAY) AND is_read=FALSE. |

# USER_NOTIFICATION_PREF 테이블

- 사용자별 알림 수신 설정을 관리하는 선호도 테이블
- 알림 타입별로 푸시 수신 여부를 제어하여 사용자 경험 및 규제 준수 지원

## 설계 배경 및 핵심 결정 사항

### 알림 타입별 세분화된 제어

- **알림 타입별로 개별 수신 설정**을 관리합니다.
- `noti_pref_type_cd`로 알림 종류를 구분:
    - **NOTICE**: 공지사항 알림
    - **REVISIT**: 재방문 유도 알림 (리텐션 푸시)
    - **ANSWER_FEEDBACK**: 답변 AI 피드백 완료 알림
    - **PROJECT_REMINDER**: 프로젝트 작성 독려 알림
- 사용자가 필요한 알림만 선택적으로 수신 가능

### 재방문 푸시의 중요성

- **리텐션 푸시(재방문 유도)**는 사용자 피로도 및 규제 이슈에 민감합니다.
- 사용자가 명시적으로 수신 거부한 경우 발송하지 않아야 함:
    - 정보통신망법: 수신 거부 의사 존중 의무
    - 사용자 경험: 원치 않는 알림은 앱 삭제로 이어짐
- 타입별 설정으로 중요 알림(공지)은 받되 재방문 푸시는 거부 가능

### 사용자당 알림 타입별 1개 설정

- **UNIQUE (account_id, noti_pref_type_cd)** 제약으로 설정 중복 방지
- 같은 사용자가 같은 알림 타입에 대해 1개의 설정만 가짐
- UPSERT 패턴으로 설정 생성 또는 업데이트

### 기본값 정책 (Opt-in vs Opt-out)

- **중요한 설계 결정**: 설정이 없을 때 기본 동작 정의
- 옵션 1: **Opt-out (기본 허용)**
    - 설정 레코드 없음 = 수신 허용
    - 사용자가 명시적으로 거부해야 수신 차단
    - 장점: 신규 사용자에게 즉시 알림 가능
    - 단점: 규제 리스크, 사용자 피로도
- 옵션 2: **Opt-in (기본 거부)**
    - 설정 레코드 없음 = 수신 거부
    - 사용자가 명시적으로 허용해야 수신
    - 장점: 규제 준수, 사용자 존중
    - 단점: 알림 도달률 감소
- **권장**: 알림 타입에 따라 혼합 전략
    - NOTICE (공지): Opt-out (기본 허용)
    - REVISIT (재방문): Opt-in (기본 거부) 또는 회원가입 시 동의

### 타입별 수신자 조회 최적화

- `(noti_pref_type_cd, noti_pref_push_enabled)` 복합 인덱스로 발송 대상 조회 최적화
- 캠페인 생성 시 "이 알림 타입을 수신 허용한 사용자" 빠르게 조회
- 예: 재방문 D3 푸시 발송 시 REVISIT 타입 수신 허용 사용자만 대상

### Application 레벨 기본값 처리

- DB에 레코드가 없는 경우 Application에서 기본값 적용:

### 설정 변경 이력 추적

- `noti_pref_created_at`: 설정 최초 생성 시각
- `noti_pref_updated_at`: 설정 마지막 변경 시각
- 사용자가 언제 수신 설정을 변경했는지 추적 가능

### CASCADE 삭제 정책

- `account_id`: ON DELETE CASCADE - 사용자 삭제 시 알림 설정도 삭제

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 선호도 인조 식별자 | noti_pref_id | BIGINT | USER_NOTIFICATION_PREF | Y | - | Y | - | AUTO_INCREMENT |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y |  |
| 알림 타입 코드 | noti_pref_type_cd | VARCHAR(50) | USER_NOTIFICATION_PREF | Y | - | - | - |  |
| 푸시 수신 여부 | noti_pref_push_enabled | BOOLEAN | USER_NOTIFICATION_PREF | Y | TRUE | - | - |  |
| 생성일시 | created_at | TIMESTAMP | USER_NOTIFICATION_PREF | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | USER_NOTIFICATION_PREF | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| noti_pref_id | 알림 선호도 설정을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. |
| account_id | 이 설정을 소유한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 사용자 탈퇴 시 알림 설정도 함께 삭제가 필요합니다. NOT NULL로 모든 설정이 소유자를 가지도록 강제하며 UNIQUE 제약의 일부로 사용됩니다. |
| noti_pref_type_cd | **알림 타입 코드**입니다. 가능한 값: "NOTICE" (공지사항), "REVISIT" (재방문 유도), "ANSWER_FEEDBACK" (답변 피드백), "PROJECT_REMINDER" (프로젝트 독려) 등. 최대 50자까지 가능하며 Application에서 Enum으로 관리할 수 있습니다. NOT NULL로 모든 설정이 알림 타입을 가지도록 강제하며 account_id와 함께 UNIQUE 제약을 구성하여 사용자당 타입별 1개의 설정만 허용합니다. |
| noti_pref_push_enabled | **푸시 수신 여부**입니다. TRUE는 수신 허용, FALSE는 수신 거부를 의미합니다. 기본값은 TRUE이지만, Application 레벨에서 알림 타입별로 다른 기본값을 적용할 수 있습니다. NOT NULL로 모든 설정이 명시적인 수신 여부를 가지도록 강제합니다. 재방문 푸시 같은 리텐션 알림은 사용자 피로도 및 규제 준수를 위해 수신 거부 설정을 존중해야 합니다. |
| created_at | **설정 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 최초로 이 알림 타입에 대한 설정을 했는지 추적할 수 있습니다. NOT NULL로 모든 설정이 생성 시각을 가지도록 강제합니다. |
| updated_at | **설정 수정 일시**입니다. noti_pref_push_enabled 값이 변경될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 사용자가 언제 수신 설정을 변경했는지 추적하며 설정 변경 빈도 분석 등에 활용할 수 있습니다. NOT NULL로 모든 설정이 수정 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (noti_pref_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. |
| UNIQUE KEY uk_account_noti_type (account_id, noti_pref_type_cd) | **사용자당 알림 타입별 1개 설정 보장**을 위한 복합 유니크 인덱스입니다. 같은 사용자가 같은 알림 타입에 대해 중복 설정을 생성하는 것을 방지합니다. 사용자의 특정 알림 타입 설정을 조회할 때 사용되며, UPSERT 패턴에서 기존 레코드를 찾는 데 활용됩니다. WHERE account_id=? AND noti_pref_type_cd=? 쿼리를 최적화합니다. |
| idx_noti_type_enabled (noti_pref_type_cd, noti_pref_push_enabled) | **알림 타입별 수신자 조회 전용 복합 인덱스**입니다. 캠페인 생성 시 "이 알림 타입을 수신 허용한 사용자 목록"을 빠르게 조회합니다. WHERE noti_type_cd=? AND push_enabled=TRUE 형태의 쿼리를 최적화하여 대량 발송 시 발송 대상 필터링 성능을 크게 향상시킵니다. 예: REVISIT 타입 수신 허용 사용자만 추출. |
| idx_account (account_id) | 사용자별 모든 알림 설정 조회를 최적화합니다. 설정 페이지에서 사용자의 전체 알림 설정 목록을 표시할 때 사용됩니다. uk_account_noti_type 인덱스로도 커버 가능하지만 단일 컬럼 조회의 명시성을 위해 추가할 수 있습니다. |

# NOTIFICATION_TEMPLATE 테이블

- 알림 메시지 템플릿을 관리하는 마스터 테이블
- 제목, 본문, 데이터 페이로드 구조를 재사용 가능한 템플릿으로 정의

## 설계 배경 및 핵심 결정 사항

### 템플릿 재사용을 통한 일관성 확보

- **여러 캠페인이 같은 템플릿을 재사용**할 수 있습니다.
- 템플릿 중앙 관리의 장점:
    - 메시지 일관성 유지 (같은 알림은 항상 같은 형식)
    - 수정 시 한 곳만 변경 (배포 없이 DB 업데이트)
    - A/B 테스트 용이 (템플릿 변경으로 효과 비교)
- 예시:
    - 공지사항 템플릿: "새 공지: {title}"
    - 재방문 D3 템플릿: "3일째 학습이 멈췄어요. 다시 시작해볼까요?"

### 템플릿 코드를 통한 참조

- `noti_template_cd`를 UNIQUE 제약으로 코드 기반 참조 지원
- Application에서 하드코딩된 코드로 템플릿 참조 가능:
- 코드 방식의 장점:
    - 배포/정책에서 참조하기 쉬움
    - ID보다 가독성 높음
    - 환경 간 동기화 용이 (dev/stage/prod)

### 템플릿 변수 치환

- `noti_template_title`, `noti_template_body`은 **변수 치환이 가능한 템플릿 문자열**입니다.
- 변수 치환 방식 예시:
    - Mustache 스타일: `"안녕하세요 {{userName}}님"`
    - Spring 표현식: `"${userName}님의 답변이 평가되었습니다"`
    - Python 스타일: `"프로젝트 '{projectName}' 작성을 완료하세요"`
- 런타임에 실제 값으로 치환하여 개인화된 메시지 생성

### 데이터 페이로드 스키마 정의

- `noti_template_data_json_schema`로 푸시 알림의 **payload 구조 규격**을 정의합니다.
- JSON Schema 형식으로 저장하여 유효성 검증:
- NULL 허용으로 스키마가 필요 없는 간단한 템플릿도 지원

### 템플릿 활성화/비활성화

- `use_yn`로 템플릿 사용 여부를 제어합니다.
- 템플릿 수정 중이거나 더 이상 사용하지 않는 경우 비활성화
- Soft Disable 방식으로 이력 보존 및 기존 캠페인 유지

### 템플릿 버전 관리 (향후 확장)

- 현재 설계는 단일 버전이지만, 향후 버전 관리 가능:
    - `noti_template_version` 컬럼 추가
    - `template_cd` + `noti_template_version`으로 복합 유니크 키
    - A/B 테스트 시 버전별 효과 측정

### 다국어 지원 (향후 확장)

- 현재는 단일 언어이지만, 트래픽 증가 시 분리 고려:
    - 별도 `NOTIFICATION_TEMPLATE_I18N` 테이블 생성
    - `(template_id, locale)` 조합으로 다국어 관리
    - 예: ko-KR, en-US, ja-JP

### CASCADE 영향 범위 (템플릿 삭제 시)

- **CAMPAIGN.noti_template_id** → RESTRICT (사용 중인 템플릿은 삭제 불가)
- **NOTIFICATION.noti_template_id** → RESTRICT (사용 중인 템플릿은 삭제 불가)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 템플릿 인조 식별자 | noti_template_id | BIGINT | NOTIFICATION_TEMPLATE | Y | - | Y | - | AUTO_INCREMENT |
| 템플릿 코드 | noti_template_cd | VARCHAR(50) | NOTIFICATION_TEMPLATE | Y | - | - | - | UNIQUE |
| 제목 템플릿 | noti_template_title | VARCHAR(200) | NOTIFICATION_TEMPLATE | Y | - | - | - |  |
| 본문 템플릿 | noti_template_body | VARCHAR(500) | NOTIFICATION_TEMPLATE | Y | - | - | - |  |
| 데이터 JSON 스키마 | noti_template_data_json_schema | JSON | NOTIFICATION_TEMPLATE | N | NULL | - | - |  |
| 활성 여부 | use_yn | BOOLEAN | NOTIFICATION_TEMPLATE | Y | TRUE | - | - |  |
| 생성일시 | created_at | TIMESTAMP | NOTIFICATION_TEMPLATE | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | NOTIFICATION_TEMPLATE | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| noti_template_id | 템플릿을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. CAMPAIGN, NOTIFICATION 테이블에서 외래 키로 참조하여 템플릿을 연결합니다. |
| noti_template_cd | **템플릿을 식별하는 코드**입니다. 예: "NOTICE_NEW", "REVISIT_D3", "ANSWER_FEEDBACK_COMPLETE". UNIQUE 제약으로 중복 코드를 방지하며 Application에서 하드코딩된 코드로 템플릿을 참조할 때 사용됩니다. 최대 50자까지 가능하며 영문 대문자와 언더스코어 조합을 권장합니다. NOT NULL로 모든 템플릿이 코드를 가지도록 강제합니다. 배포 및 정책에서 참조하기 쉬우며 환경 간 동기화가 용이합니다. |
| noti_template_title | **알림 제목 템플릿 문자열**입니다. 변수 치환이 가능한 형식으로 저장됩니다. 예: "새 공지: {{title}}", "${userName}님의 답변 평가 완료". 최대 200자까지 가능하며 푸시 알림 제목 길이 제한을 고려하여 간결하게 작성합니다. NOT NULL로 모든 템플릿이 제목을 가지도록 강제합니다. 런타임에 실제 값으로 치환되어 개인화된 메시지가 생성됩니다. |
| noti_template_body | **알림 본문 템플릿 문자열**입니다. 변수 치환이 가능한 형식으로 저장됩니다. 예: "프로젝트 '{{projectName}}'을 작성해보세요!", "3일째 학습이 멈췄어요. 다시 시작해볼까요?". 최대 500자까지 가능하며 푸시 알림 본문 길이 제한을 고려합니다. NOT NULL로 모든 템플릿이 본문을 가지도록 강제합니다. 템플릿 렌더링 실패(치환 변수 누락) 시 에러 처리 로직이 필요합니다. |
| noti_template_data_json_schema | **푸시 알림 데이터 페이로드의 구조 규격**입니다. JSON Schema 형식으로 저장되며 페이로드 유효성 검증에 사용됩니다. 예: `{"type": "object", "required": ["noticeId"], "properties": {"noticeId": {"type": "integer"}}}`. NULL 허용으로 스키마가 필요 없는 간단한 템플릿도 지원합니다. 앱에서 딥링크 추가 데이터 등을 처리할 때 구조를 보장하여 런타임 에러를 방지합니다. |
| use_yn | **템플릿 사용 가능 여부**입니다. 기본값은 TRUE이며, FALSE로 설정하면 비활성 템플릿으로 간주됩니다. 템플릿 수정 중이거나 더 이상 사용하지 않을 때 비활성화하여 새로운 캠페인에서 사용을 방지합니다. NOT NULL로 모든 템플릿이 활성 상태 정보를 가지도록 강제합니다. Soft Disable 방식으로 기존 캠페인에서 사용 중인 템플릿은 유지됩니다. |
| created_at | **템플릿 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 템플릿이 언제 등록되었는지 추적할 수 있으며 템플릿 관리 이력에 활용됩니다. NOT NULL로 모든 템플릿이 생성 시각을 가지도록 강제합니다. |
| updated_at | **템플릿 수정 일시**입니다. ON updated CURRENT_TIMESTAMP로 템플릿 내용이 수정될 때마다 자동으로 현재 시각으로 갱신됩니다. 템플릿 제목, 본문, 스키마 등이 변경될 때마다 기록되어 변경 이력 추적에 활용됩니다. NOT NULL로 모든 템플릿이 수정 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (noti_template_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. CAMPAIGN, NOTIFICATION에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_template_cd (noti_template_cd) | **템플릿 코드의 고유성을 보장**하는 유니크 인덱스입니다. 중복 코드 생성을 방지하며, Application에서 코드로 템플릿을 조회하는 가장 빈번한 패턴을 최적화합니다. WHERE noti_template_cd=? 쿼리를 빠르게 처리하며, 배포 스크립트나 정책 코드에서 템플릿을 참조할 때 사용됩니다. |
| idx_active (use_yn) | 활성 템플릿 필터링을 최적화합니다. 템플릿 선택 UI에서 사용 가능한 템플릿만 조회할 때 사용되며, WHERE use_yn=TRUE 쿼리를 빠르게 처리합니다. 비활성 템플릿 제외하여 잘못된 템플릿 사용을 방지합니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 추가된 템플릿 조회, 템플릿 관리 이력 등에 사용됩니다. |

# NOTICE 테이블

- 공지사항 콘텐츠를 관리하는 도메인 데이터 테이블
- 공지 발행 시 이를 기반으로 CAMPAIGN이 생성되어 실제 푸시 발송이 진행됨

## 설계 배경 및 핵심 결정 사항

### 공지사항의 생명주기

- 공지사항은 **작성 → 발행 → 발송**의 라이프사이클을 가집니다.
- `notice_status_cd`로 상태를 관리:
    - **DRAFT**: 작성 중 (임시 저장)
    - **PUBLISHED**: 발행됨 (푸시 발송 대기/진행 중)
    - **COMPLETED**: 발송 완료
    - **CANCELLED**: 발행 취소

### 공지 내용과 발송 분리

- *도메인 데이터(NOTICE)**와 **발송 작업(CAMPAIGN)**을 분리합니다.
- NOTICE는 "무엇을 공지할 것인가" (콘텐츠)
- CAMPAIGN은 "언제, 누구에게 발송할 것인가" (작업)
- 분리의 장점:
    - 같은 공지를 여러 번 발송 가능 (재공지)
    - 공지 수정이 발송 작업에 영향 없음
    - 발송 실패 시 재시도 용이

### 발행 시점 관리

- `notice_published_at`은 공지가 발행된 시각을 기록합니다.
- NULL인 경우 아직 발행되지 않은 상태 (DRAFT)
- 발행 시 현재 시각으로 설정되며, 이 시점에 CAMPAIGN 생성
- 발행 후 내용 수정 제한 (수정 정책 필요)

### 공지 수정 정책의 중요성

- **이미 발송된 푸시는 취소/수정이 불가능**합니다.
- 발행 후 내용 수정 시 문제:
    - 푸시로 받은 내용과 앱에서 보는 내용 불일치
    - 사용자 혼란 및 신뢰도 저하
- 권장 정책:
    - 발행 전(DRAFT): 자유롭게 수정 가능
    - 발행 후(PUBLISHED): 수정 불가, 새로운 "정정 공지" 발행
    - 또는 수정 이력 관리 (버전 테이블)

### 제목과 본문 관리

- `notice_title`: 공지사항 제목 (푸시 제목으로 사용)
- `notice_body`: 공지사항 본문 (상세 내용)
- VARCHAR vs TEXT 선택:
    - title: VARCHAR(200) - 간결한 제목
    - body: TEXT - 긴 본문 지원
- 푸시 알림 전송 시:
    - title → 푸시 제목
    - body 일부 → 푸시 본문 (요약)
    - 전체 body → 딥링크로 앱 내 상세 페이지

### CAMPAIGN 생성 트리거

- 공지 발행(status_cd = PUBLISHED) 시 자동으로 CAMPAIGN 생성
- Application 레벨에서 처리 필요

### Soft Delete 방식

- `deleted_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 발행된 공지는 삭제하지 않고 상태를 CANCELLED로 변경 권장
- 삭제된 공지도 발송 이력은 CAMPAIGN/NOTIFICATION에 유지

### CASCADE 삭제 정책

- `account_id`: ON DELETE SET NULL - 작성자 삭제 시 공지는 유지

### CASCADE 영향 범위 (공지 삭제 시)

- CAMPAIGN을 직접 참조하지 않음 (campaign_key로 간접 참조)
- 공지 삭제해도 이미 생성된 CAMPAIGN은 독립적으로 존재

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 공지 인조 식별자 | notice_id | BIGINT | NOTICE | Y | - | Y | - | AUTO_INCREMENT |
| 제목 | notice_title | VARCHAR(200) | NOTICE | Y | - | - | - |  |
| 본문 | notice_body | TEXT | NOTICE | Y | - | - | - |  |
| 상태 코드 | notice_status_cd | VARCHAR(20) | NOTICE | Y | 'DRAFT' | - | - |  |
| 발행일시 | notice_published_at | TIMESTAMP | NOTICE | N | NULL | - | - |  |
| 작성자 | account_id | BIGINT | USER_ACCOUNT | N | NULL | - | Y |  |
| 생성일시 | created_at | TIMESTAMP | NOTICE | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | NOTICE | N | - | - | - |  |
| 삭제일시 | deleted_at | TIMESTAMP | NOTICE | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| notice_id | 공지사항을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. CAMPAIGN 테이블의 campaign_key에 "NOTICE:{notice_id}" 형식으로 참조되어 공지와 캠페인을 연결합니다. |
| notice_title | **공지사항 제목**입니다. VARCHAR(200)으로 최대 200자까지 저장 가능하며, 푸시 알림의 제목으로 사용됩니다. 예: "📢 시스템 점검 안내", "🎉 신규 기능 업데이트". NOT NULL로 모든 공지가 제목을 가지도록 강제합니다. 간결하고 명확한 제목으로 사용자의 주목을 끌어야 합니다. |
| notice_body | **공지사항 본문**입니다. TEXT 타입으로 긴 상세 내용을 저장할 수 있습니다. 푸시 알림 본문에는 일부만 표시되고 전체 내용은 앱 내 상세 페이지에서 확인 가능합니다. 마크다운, HTML 등 서식 포함 가능하며 NOT NULL로 모든 공지가 본문을 가지도록 강제합니다. |
| notice_status_cd | **공지사항 상태 코드**입니다. 가능한 값: "DRAFT" (작성 중), "PUBLISHED" (발행됨), "COMPLETED" (발송 완료), "CANCELLED" (취소됨). 기본값은 DRAFT이며 공지의 생명주기를 관리합니다. PUBLISHED로 변경 시 CAMPAIGN이 생성되어 푸시 발송이 시작됩니다. NOT NULL로 모든 공지가 상태를 가지도록 강제하며 Application에서 Enum으로 관리할 수 있습니다. |
| notice_published_at | **공지 발행 일시**입니다. NULL인 경우 아직 발행되지 않은 상태(DRAFT)를 의미하며 status_cd가 PUBLISHED로 변경될 때 현재 시각으로 설정됩니다. 발행 시점을 기준으로 발송 시기를 결정하며 발행 후 내용 수정 정책의 기준이 됩니다. PUBLISHED 상태인데 notice_published_at이 NULL인 경우는 데이터 무결성 오류입니다. |
| account_id | 공지를 작성한 관리자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 NULL 허용으로 시스템 생성 공지도 지원합니다. 데이터 삭제 NULL로 처리가 필요합니다. 관리자 계정 삭제 시에도 공지는 유지되며 작성자 추적 및 권한 관리에 활용됩니다. |
| created_at | **공지 작성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 공지가 언제 작성되었는지 추적하며 작성 시각 기준 정렬 및 통계에 활용됩니다. NOT NULL로 모든 공지가 생성 시각을 가지도록 강제합니다. |
| updated_at | **공지 수정 일시**입니다. 공지 내용이 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 제목, 본문, 상태 등이 변경될 때마다 기록되어 수정 이력 추적에 활용됩니다. 발행 후 수정이 발생한 경우 정정 공지 발행 필요성을 판단하는 데 사용됩니다. |
| deleted_at | **공지 삭제 일시**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 실수로 삭제한 공지를 복구할 수 있습니다. 발행된 공지(PUBLISHED)는 삭제 대신 notice_status_cd를 CANCELLED로 변경하는 것을 권장합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (notice_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. CAMPAIGN에서 campaign_key를 통해 간접 참조됩니다. |
| idx_status_published (notice_status_cd, notice_published_at) | **발행된 공지 조회 전용 복합 인덱스**입니다. 가장 빈번한 쿼리 패턴인 "발행된 공지를 발행일 순으로 조회"를 최적화합니다. WHERE notice_status_cd='PUBLISHED' ORDER BY notice_published_at DESC 형태의 쿼리에서 두 컬럼 모두 인덱스를 활용하여 최고 성능을 제공합니다. 공지 목록 페이지, 최신 공지 조회 등에 사용됩니다. |
| idx_created (notice_created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 작성된 공지 조회, 관리자 페이지에서 작성일 순 정렬 등에 사용됩니다. ORDER BY notice_created_at DESC 쿼리에서 인덱스 역순 스캔으로 빠른 정렬을 제공합니다. |
| idx_deleted (notice_deleted_at) | 삭제 상태 기준 필터링을 최적화합니다. 활성 공지와 삭제된 공지를 빠르게 구분합니다. 일반 조회에서는 삭제된 공지를 자동으로 제외하는 데 사용됩니다. |
| idx_created_by (created_by) | 작성자별 공지 조회를 최적화합니다. 특정 관리자가 작성한 공지 목록 조회, 작성자 통계 등에 사용되며 외래 키 인덱스로도 기능합니다. |

# CAMPAIGN 테이블

- 알림 발송 작업 단위를 관리하는 핵심 테이블
- 스케줄, 대상 조건, 발송 상태를 관리하며 중복 실행 방지의 중심 역할

## 설계 배경 및 핵심 결정 사항

### 캠페인의 역할

- **"한 번의 발송 작업" 단위**를 표현합니다.
- 캠페인은 특정 알림을 특정 시점에 특정 대상에게 발송하는 작업입니다.
- 예시:
    - `NOTICE:123` - 123번 공지사항 발송
    - `REVISIT:D3:20260108` - 2026-01-08의 재방문 D3 푸시
    - `ANSWER_FEEDBACK:456` - 456번 답변 피드백 완료 알림

### 캠페인 타입별 구분

- `campaign_type_cd`로 캠페인 종류를 구분합니다:
    - **NOTICE**: 공지사항 발송
    - **REVISIT**: 재방문 유도 (D1, D3, D7 등)
    - **ANSWER_FEEDBACK**: 답변 AI 피드백 완료 알림
    - **PROJECT_REMINDER**: 프로젝트 작성 독려
- 타입별로 다른 발송 로직 및 대상 선정 기준 적용

### 중복 실행 방지: campaign_key

- **UNIQUE (campaign_key)** 제약으로 중복 캠페인 생성을 방지합니다.
- `campaign_key`는 "이 캠페인은 유일하다"를 보장하는 비즈니스 키입니다.
- 설계 전략:
    - 공지: `NOTICE:{notice_id}` - 같은 공지는 1회만 발송
    - 재방문 D3: `REVISIT:D3:{yyyyMMdd}` - 하루에 1회만 발송
    - 답변 피드백: `ANSWER_FEEDBACK:{answer_id}` - 같은 답변 1회만
- Quartz/스케줄러가 중복 생성을 시도해도 DB가 UNIQUE 위반으로 차단
- **SPOF(Single Point of Failure) 방지 및 재시도 안전성 확보**

### 캠페인 상태 관리

- `campaign_status_cd`로 캠페인 실행 상태를 추적합니다:
    - **READY**: 실행 대기 중
    - **RUNNING**: 실행 중 (워커가 처리 중)
    - **COMPLETED**: 완료
    - **FAILED**: 실패
    - **CANCELLED**: 취소됨

### 스케줄링 시점 관리

- `campaign_scheduled_at`은 캠페인이 실행될 예정 시각입니다.
- 워커가 이 시각을 기준으로 실행할 캠페인을 조회합니다
    - 즉시 발송: `campaign_scheduled_at = NOW()`
    - 예약 발송: `campaign_scheduled_at = 미래 시각`

### 템플릿 연결

- `noti_template_id`를 통해 NOTIFICATION_TEMPLATE과 연결됩니다.
- 캠페인 생성 시 어떤 메시지 템플릿을 사용할지 지정
- 같은 템플릿을 여러 캠페인에서 재사용 가능
- ON DELETE RESTRICT로 사용 중인 템플릿 삭제 방지

### 실행 시점 추적

- `campaign_started_at`: 캠페인 실행 시작 시각 (RUNNING 전환 시)
- `campaign_completed_at`: 캠페인 완료 시각 (COMPLETED/FAILED 전환 시)
- 실행 소요 시간 = completed_at - started_at
- 성능 모니터링 및 병목 구간 파악에 활용

### 재방문 푸시의 날짜 정책

- **"재방문 D3는 하루 1회"** 같은 정책은 campaign_key에 날짜 포함:
    - `REVISIT:D3:20260108` - 2026-01-08의 D3 푸시
    - `REVISIT:D3:20260109` - 2026-01-09의 D3 푸시
- 날짜가 바뀌면 새로운 campaign_key로 별도 캠페인 생성
- UNIQUE 제약으로 같은 날짜에 중복 실행 방지

### 캠페인과 알림의 관계

- CAMPAIGN (1) → NOTIFICATION (1 or N) → NOTIFICATION_TARGET (N)
- 발송 전략에 따라 다름:
    - **공통 메시지**: CAMPAIGN → NOTIFICATION 1건 → TARGET N건
    - **개인화 메시지**: CAMPAIGN → NOTIFICATION N건 → TARGET N건

### 워커 동시성 제어

- 여러 워커가 동시에 같은 캠페인을 처리하지 않도록 제어 필요
- Pessimistic(비관적) Lock 사용

### CASCADE 삭제 정책

- `noti_template_id`: ON DELETE RESTRICT - 사용 중인 템플릿 삭제 방지

### 영향 범위 (캠페인 삭제 시)

- **NOTIFICATION** → CASCADE 삭제 (캠페인의 모든 알림)
    - → **NOTIFICATION_TARGET** → CASCADE 삭제 (모든 발송 대상)
        - → **NOTIFICATION_DELIVERY_ATTEMPT** → CASCADE 삭제 (모든 전송 시도 이력)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 캠페인 인조 식별자 | campaign_id | BIGINT | CAMPAIGN | Y | - | Y | - | AUTO_INCREMENT |
| 캠페인 타입 코드 | campaign_type_cd | VARCHAR(50) | CAMPAIGN | Y | - | - | - |  |
| 캠페인 키 | campaign_key | VARCHAR(200) | CAMPAIGN | Y | - | - | - | UNIQUE |
| 템플릿 식별자 | noti_template_id | BIGINT | NOTIFICATION_TEMPLATE | Y | - | - | Y |  |
| 상태 코드 | campaign_status_cd | VARCHAR(20) | CAMPAIGN | Y | 'READY' | - | - |  |
| 예약 실행 일시 | campaign_scheduled_at | TIMESTAMP | CAMPAIGN | Y | - | - | - |  |
| 시작 일시 | campaign_started_at | TIMESTAMP | CAMPAIGN | N | NULL | - | - |  |
| 완료 일시 | campaign_completed_at | TIMESTAMP | CAMPAIGN | N | NULL | - | - |  |
| 생성일시 | created_at | TIMESTAMP | CAMPAIGN | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | CAMPAIGN | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| campaign_id | 캠페인을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. NOTIFICATION 테이블에서 외래 키로 참조하여 캠페인과 알림을 연결합니다. |
| campaign_type_cd | **캠페인 타입 코드**입니다. 가능한 값: "NOTICE" (공지사항), "REVISIT" (재방문 유도), "ANSWER_FEEDBACK" (답변 피드백), "PROJECT_REMINDER" (프로젝트 독려). 최대 50자까지 가능하며 Application에서 Enum으로 관리할 수 있습니다. NOT NULL로 모든 캠페인이 타입을 가지도록 강제하며 타입별로 다른 발송 로직 및 대상 선정 기준을 적용합니다. |
| campaign_key | **캠페인 유일성을 보장하는 비즈니스 키**입니다. UNIQUE 제약으로 중복 캠페인 생성을 방지하며, 스케줄러가 중복 생성을 시도해도 DB가 차단합니다. 형식: "NOTICE:{notice_id}", "REVISIT:D3:{yyyyMMdd}", "ANSWER_FEEDBACK:{answer_id}". 최대 200자까지 가능하며 NOT NULL로 모든 캠페인이 키를 가지도록 강제합니다. 재방문 푸시처럼 날짜별 1회 실행이 필요한 경우 campaign_key에 날짜를 포함합니다. |
| noti_template_id | 이 캠페인에서 사용할 메시지 템플릿의 ID입니다. NOTIFICATION_TEMPLATE 테이블을 참조하는 외래 키(FK)로, ON DELETE RESTRICT 설정으로 사용 중인 템플릿 삭제를 방지합니다. NOT NULL로 모든 캠페인이 템플릿을 참조하도록 강제하며 템플릿을 통해 제목, 본문, 데이터 스키마를 정의합니다. |
| campaign_status_cd | **캠페인 실행 상태 코드**입니다. 가능한 값: "READY" (대기), "RUNNING" (실행 중), "COMPLETED" (완료), "FAILED" (실패), "CANCELLED" (취소). 기본값은 READY이며 워커가 이 상태를 기준으로 처리할 캠페인을 조회합니다. NOT NULL로 모든 캠페인이 상태를 가지도록 강제하며, Application에서 Enum으로 관리할 수 있습니다. |
| campaign_scheduled_at | **캠페인 실행 예정 일시**입니다. 워커가 이 시각 이후의 READY 상태 캠페인을 조회하여 실행합니다. 즉시 발송은 현재 시각, 예약 발송은 미래 시각으로 설정합니다. NOT NULL로 모든 캠페인이 실행 시각을 가지도록 강제하며 인덱스 조회의 핵심 컬럼입니다. |
| campaign_started_at | **캠페인 실행 시작 일시**입니다. status_cd가 RUNNING으로 전환될 때 현재 시각으로 설정됩니다. NULL인 경우 아직 실행되지 않은 상태를 의미하며 실행 소요 시간 계산(campaign_completed_at - scampaign_tarted_at)에 사용됩니다. |
| campaign_completed_at | **캠페인 완료 일시**입니다. status_cd가 COMPLETED 또는 FAILED로 전환될 때 현재 시각으로 설정됩니다. NULL인 경우 아직 완료되지 않은 상태를 의미하며 실행 소요 시간, 완료 통계 등에 활용됩니다. |
| created_at | **캠페인 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 공지 발행 시점, 스케줄러 실행 시점 등 캠페인이 생성된 시각을 추적하며 NOT NULL로 모든 캠페인이 생성 시각을 가지도록 강제합니다. |
| updated_at | **캠페인 수정 일시**입니다. 캠페인 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 상태 변경, 실행 시각 기록 등이 발생할 때마다 업데이트되어 변경 이력 추적에 활용됩니다.  |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (campaign_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. NOTIFICATION에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_campaign_key (campaign_key) | **중복 캠페인 생성 방지를 위한 유니크 인덱스**입니다. 스케줄러나 배치 작업이 중복으로 캠페인을 생성하려 해도 DB가 자동으로 차단합니다. SPOF 방지 및 재시도 안전성을 확보하는 핵심 제약이며 campaign_key로 캠페인 존재 여부를 빠르게 확인하는 데도 사용됩니다. |
| idx_status_scheduled (campaign_status_cd, campaign_scheduled_at) | **워커가 실행할 캠페인 조회 전용 복합 인덱스**입니다. 가장 핵심적이고 빈번한 쿼리 패턴인 "READY 상태이고 실행 시각이 된 캠페인"을 최적화합니다. WHERE campaign_status_cd='READY' AND campaign_scheduled_at <= NOW() ORDER BY campaign_scheduled_at ASC 형태의 쿼리에서 두 컬럼 모두 인덱스를 활용하여 워커 성능을 극대화합니다. |
| idx_type (campaign_type_cd) | 캠페인 타입별 조회를 최적화합니다. 타입별 캠페인 통계, 특정 타입 캠페인 관리 등에 사용됩니다. 예: NOTICE 타입 캠페인만 조회, REVISIT 캠페인 실행 이력 분석. |
| idx_template (noti_template_id) | 템플릿별 캠페인 조회를 최적화합니다. 특정 템플릿을 사용한 캠페인 목록 조회, 템플릿 사용 통계 등에 사용되며 외래 키 인덱스로도 기능합니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 생성된 캠페인 조회, 특정 기간 캠페인 통계 등에 사용됩니다. |
| idx_completed (campaign_completed_at) | 완료 시각 기준 조회를 최적화합니다. 최근 완료된 캠페인 조회, 완료 통계, 성능 분석 등에 사용됩니다. NULL 값도 인덱스에 포함되어 미완료 캠페인 필터링에도 활용됩니다. |

# NOTIFICATION_DELIVERY_ATTEMPT 테이블

- 푸시 알림 전송 시도 및 재시도 이력을 관리하는 관측성(Observability) 테이블
- 전송 성공/실패 원인, 지연 시간, 재시도 횟수 등을 기록하여 운영 품질 향상

## 설계 배경 및 핵심 결정 사항

### 관측성의 중요성

- **"왜 실패했는지"를 기록**하여 운영 품질을 높입니다.
- 추적 가능한 정보:
    - 전송 시도 횟수
    - 각 시도별 결과 (성공/재시도 가능/영구 실패)
    - APNs/FCM 에러 코드 및 메시지
    - 응답 지연 시간 (latency)
    - 시도 시각
- 활용:
    - 실패 원인 분석 및 개선
    - 푸시 서비스 품질 모니터링
    - SLA 준수 여부 확인
    - 디바이스 토큰 품질 관리

### 발송 대상과의 관계

- `noti_target_id`를 통해 NOTIFICATION_TARGET과 N:1 관계를 형성합니다.
- 한 발송 대상(TARGET)에 여러 전송 시도(ATTEMPT)가 발생할 수 있습니다:
    - 1차 시도: 네트워크 타임아웃 → RETRYABLE
    - 2차 시도: 일시적 에러 → RETRYABLE
    - 3차 시도: 성공 → SUCCESS
- ON DELETE CASCADE로 TARGET 삭제 시 시도 이력도 함께 삭제

### 시도 번호 관리

- `noti_devilery_attempt_no`는 재시도 횟수를 나타냅니다 (1, 2, 3, ...).
- **UNIQUE (target_id, attempt_no)** 제약으로 중복 기록 방지
- 시도 번호는 1부터 시작하며 순차 증가:
    - attempt_no=1: 첫 번째 시도
    - attempt_no=2: 첫 번째 재시도
    - attempt_no=3: 두 번째 재시도
- 최대 재시도 횟수는 Application에서 제한 (예: 3회)

### 결과 코드 분류

- `noti_devilery_result_cd`로 전송 시도 결과를 분류합니다:
    - **SUCCESS**: 성공 (APNs/FCM 응답 200 OK)
    - **RETRYABLE**: 재시도 가능한 실패 (네트워크 타임아웃, 503 Service Unavailable)
    - **PERMANENT**: 영구 실패 (Invalid Token, Unregistered, 400 Bad Request)
- 결과별 처리 전략:

```
SUCCESS → TARGET.status_cd = 'SENT', 재시도 종료
RETRYABLE → 재시도 큐에 재등록 (exponential backoff)
PERMANENT → TARGET.status_cd = 'FAILED', 재시도 중단
            → USER_DEVICE.is_active = FALSE (토큰 무효화)
```

### 제공자 에러 코드 저장

- `provider_error_cd`: APNs/FCM이 반환한 에러 코드
- `provider_error_msg`: 에러 메시지 상세 내용
- APNs 에러 예시:
    - `BadDeviceToken`: 잘못된 디바이스 토큰
    - `Unregistered`: 토큰 등록 해제됨 (앱 삭제)
    - `DeviceTokenNotForTopic`: 토큰과 인증서 불일치
- FCM 에러 예시:
    - `InvalidRegistration`: 잘못된 등록 토큰
    - `NotRegistered`: 토큰 만료/삭제
    - `MismatchSenderId`: 발신자 ID 불일치

### 응답 지연 시간 측정

- `noti_devilery_latency_ms`는 APNs/FCM 요청부터 응답까지 소요 시간을 밀리초 단위로 저장합니다.
- 활용:
    - P50, P95, P99 지연 시간 통계
    - 제공자별 성능 비교 (APNs vs FCM)
    - 네트워크 품질 모니터링
    - SLA 준수 확인 (예: 95%는 1초 이내)

### 재시도 전략

- **Exponential Backoff**: 재시도 간격을 지수적으로 증가
    - Application 레벨에서 구현
- 메시지 큐 재시도 정책 활용 (Kafka, SQS 등)

### 고트래픽 환경 고려

- **ATTEMPT 로그는 급격히 증가**할 수 있습니다:
    - TARGET 10만 건 × 평균 1.5회 시도 = 15만 ATTEMPT 레코드
- 데이터 관리 전략:
    - **파티셔닝**: attempted_at 기준 월별 파티션
    - **TTL**: 3개월 이상 된 레코드 자동 삭제
    - **아카이빙**: 오래된 데이터는 S3/Glacier로 이동
- Hot/Warm/Cold 데이터 분리:
    - Hot (최근 7일): DB 보관, 빠른 조회
    - Warm (7일~3개월): DB 보관, 압축
    - Cold (3개월 이상): S3 아카이빙, 필요 시 복원

### 타임스탬프 관리

- `noti_devilery_attempted_at`: 전송 시도 시각

### CASCADE 삭제 정책

- `target_id`: ON DELETE CASCADE - 발송 대상 삭제 시 전송 시도 이력도 삭제

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 전송 시도 인조 식별자 | noti_devilery_attempt_id | BIGINT | NOTIFICATION_DELIVERY_ATTEMPT | Y | - | Y | - | AUTO_INCREMENT |
| 발송 대상 식별자 | noti_devilery_target_id | BIGINT | NOTIFICATION_TARGET | Y | - | - | Y |  |
| 시도 번호 | noti_devilery_attempt_no | INT | NOTIFICATION_DELIVERY_ATTEMPT | Y | - | - | - |  |
| 결과 코드 | noti_devilery_result_cd | VARCHAR(20) | NOTIFICATION_DELIVERY_ATTEMPT | Y | - | - | - |  |
| 제공자 에러 코드 | noti_devilery_provider_error_cd | VARCHAR(50) | NOTIFICATION_DELIVERY_ATTEMPT | N | NULL | - | - |  |
| 제공자 에러 메시지 | noti_devilery_provider_error_msg | VARCHAR(500) | NOTIFICATION_DELIVERY_ATTEMPT | N | NULL | - | - |  |
| 응답 지연 시간 | noti_devilery_latency_ms | INT | NOTIFICATION_DELIVERY_ATTEMPT | N | NULL | - | - |  |
| 시도 일시 | noti_devilery_attempted_at | TIMESTAMP | NOTIFICATION_DELIVERY_ATTEMPT | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| noti_devilery_attempt_id | 전송 시도를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. |
| noti_devilery_target_id | 이 시도가 속한 발송 대상의 ID입니다. NOTIFICATION_TARGET 테이블을 참조하는 외래 키(FK)로, ON DELETE CASCADE 설정으로 발송 대상 삭제 시 시도 이력도 함께 삭제가 필요합니다. NOT NULL로 모든 시도가 발송 대상을 참조하도록 강제하며 noti_devilery_attempt_no와 함께 UNIQUE 제약을 구성합니다. |
| noti_devilery_attempt_no | **재시도 횟수**입니다. INT 타입으로 1부터 시작하여 순차 증가합니다. 1은 첫 번째 시도, 2는 첫 번째 재시도, 3은 두 번째 재시도를 의미합니다. NOT NULL로 모든 시도가 번호를 가지도록 강제하며 UNIQUE (noti_devilery_target_id, noti_devilery_attempt_no) 제약으로 같은 대상의 같은 번호가 중복 기록되는 것을 방지합니다. 최대 재시도 횟수는 Application에서 제한합니다 (예: 3회). |
| noti_devilery_result_cd | **전송 시도 결과 코드**입니다. 가능한 값: "SUCCESS" (성공, 재시도 종료), "RETRYABLE" (재시도 가능, 일시적 실패), "PERMANENT" (영구 실패, 재시도 중단). NOT NULL로 모든 시도가 결과를 가지도록 강제하며 Application에서 Enum으로 관리할 수 있습니다. SUCCESS는 TARGET.noti_target_status_cd를 SENT로 변경하고, PERMANENT는 FAILED로 변경하며 재시도를 중단합니다. |
| noti_devilery_provider_error_cd | **APNs/FCM이 반환한 에러 코드**입니다. 예: "BadDeviceToken", "Unregistered", "NotRegistered", "DeviceTokenNotForTopic". 최대 50자까지 가능하며 NULL 허용으로 성공 시에는 비어 있습니다. 에러 코드 기반으로 토큰 비활성화, 재시도 정책 결정 등 자동 처리가 가능합니다. |
| noti_devilery_provider_error_msg | **에러 메시지 상세 내용**입니다. 제공자가 반환한 에러 메시지를 그대로 저장하며 최대 500자까지 가능합니다. NULL 허용으로 성공 시에는 비어 있습니다. 운영자가 실패 원인을 파악하는 데 활용되며 로그 분석 및 트러블슈팅에 사용됩니다. |
| noti_devilery_latency_ms | **응답 지연 시간 (밀리초)**입니다. APNs/FCM 요청 전송부터 응답 수신까지 소요된 시간을 밀리초 단위로 저장합니다. NULL 허용으로 측정 실패 시 비어 있을 수 있습니다. P50, P95, P99 지연 시간 통계, 제공자별 성능 비교, SLA 모니터링 등에 활용됩니다. |
| noti_devilery_attempted_at | **전송 시도 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 각 시도가 언제 발생했는지 기록하며 재시도 간격 계산, 시간대별 실패 패턴 분석 등에 활용됩니다. NOT NULL로 모든 시도가 시도 시각을 가지도록 강제합니다. |

## 인덱스
| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (noti_devilery_attempt_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. |
| UNIQUE KEY uk_target_attempt (noti_devilery_target_id, noti_devilery_attempt_no) | **같은 발송 대상의 같은 시도 번호 중복 방지**를 위한 복합 유니크 인덱스입니다. 재시도 로직에서 동일한 attempt_no가 중복 생성되는 것을 방지하며 특정 대상의 시도 이력을 attempt_no 순으로 빠르게 조회할 수 있습니다. WHERE target_id=? ORDER BY attempt_no ASC 쿼리를 최적화합니다. |
| idx_result (noti_devilery_result_cd) | 결과 코드별 조회를 최적화합니다. 성공률 통계 (SUCCESS vs FAILED), 재시도 필요 건 조회 (RETRYABLE), 영구 실패 분석 (PERMANENT) 등에 사용됩니다. |
| idx_attempted (noti_devilery_attempted_at) | 시도 시각 기준 조회를 최적화합니다. 최근 시도 이력 조회, 특정 기간 통계, 시간대별 실패 패턴 분석 등에 사용됩니다. 파티셔닝 키로도 활용 가능합니다 (월별 파티션). |
| idx_error_cd (noti_devilery_provider_error_cd) | 에러 코드별 조회를 최적화합니다. 특정 에러의 발생 빈도 분석, 에러 유형별 통계 등에 사용됩니다. 예: "Unregistered" 에러가 얼마나 자주 발생하는지 분석. |
| idx_latency (noti_devilery_latency_ms) | 지연 시간 기준 조회를 최적화합니다. 느린 응답 시간 조회, P95/P99 계산, 성능 임계값 초과 건 분석 등에 사용됩니다. NULL 값도 인덱스에 포함되어 측정 실패 건 필터링에도 활용됩니다. |

# 4개 테이블 버젼(V1 기준 간소화 설계)
# USER_DEVICE 테이블

- 사용자별 **푸시 발송 엔드포인트(Push Endpoint)** 를 관리하는 멀티 디바이스 지원의 핵심 테이블  
- **APNs(iOS) / FCM(Android) 토큰**과 **PWA Web Push(subscription)** 를 동일한 “발송 대상 단위”로 통합 관리  
- NOTIFICATION_TARGET에서 `device_id`를 참조하여 실제 발송 대상(디바이스/브라우저)을 지정

---

## 설계 배경 및 핵심 결정 사항

### 멀티 디바이스 지원

- **한 사용자가 여러 디바이스/브라우저에서 로그인** 가능한 구조를 지원합니다.
- 디바이스/브라우저별로 독립적인 푸시 수단을 관리하여 각 엔드포인트에 알림 전송 가능
- 예시:
  - 사용자 A: iPhone(APNs Token) + iPad(APNs Token) + Android(FCM Token) + Chrome PWA(WebPush)
  - 사용자 B: Android(FCM Token) + Safari PWA(WebPush)

---

### 푸시 방식 공존 (Token vs Web Push Subscription)

- PWA(Web Push)는 네이티브 앱과 달리 **토큰이 아닌 구독(subscription) 정보 기반 구조**입니다.
- USER_DEVICE는 서로 다른 푸시 방식을 하나의 엔드포인트 개념으로 통합 관리합니다.

#### `device_push_type_cd` (발송 방식 구분)

- `APNS_TOKEN` : iOS 네이티브(APNs)
- `FCM_TOKEN` : Android 네이티브(FCM)
- `WEBPUSH` : PWA Web Push (endpoint + keys)

> 발송 서버는 `device_push_type_cd` 값을 기준으로 APNs / FCM / Web Push 발송 로직을 분기합니다.

---

### 플랫폼 코드: `device_platform_cd`

- 실행 환경(클라이언트 플랫폼) 구분
  - `IOS`, `ANDROID`, `WEB`
- 플랫폼은 **환경 구분**, 발송 방식은 `device_push_type_cd`가 최종 결정

---

### 푸시 식별자 저장 규칙

USER_DEVICE의 한 Row는 **하나의 푸시 방식만 대표**합니다.

#### 네이티브 앱 (APNs / FCM)
- `device_push_type_cd` = `APNS_TOKEN` / `FCM_TOKEN`
- `device_push_token` 사용

#### PWA (Web Push)
- `device_push_type_cd` = `WEBPUSH`
- 웹 푸시 : 브라우저/디바이스 구독 정보 필요
- `device_push_endpoint` : 푸시를 보낼 주소
- `device_push_p256dh`, `device_push_auth` : 해당 구독에만 맞는 암호화 키 재료
- 사용자마다 값이 다르고 같은 사용자라도 크롬/사파리/엣지, PC/모바일에 따라 다름
- 같은 브라우저라도 프로필/시크릿/재설치/권한 변경에 따라 구독 변경 및 새로 발급
---

### 토큰/구독 갱신 및 회전

- 네이티브: 앱 재설치, OS 업데이트, 토큰 회전 정책
- 웹푸시: 브라우저 정책 변경, 권한 해제, 구독 만료
- `device_token_updated_at`으로 마지막 갱신 시각 관리

---

### 유효성 관리

- `device_use_yn`으로 발송 가능 여부 관리
- 비활성 처리 사례:
  - APNs/FCM: Invalid / Unregistered / NotRegistered
  - Web Push: 410 Gone, 404 Not Found

---

### 중복 방지 전략

- 토큰 방식: `UNIQUE (account_id, device_push_type_cd, device_push_token)`
- Web Push 방식: `UNIQUE (account_id, device_push_type_cd, device_push_endpoint)`

---

### 토큰/구독 품질 관리

- `device_last_seen_at`: 마지막 활동 시각
- 장기 미사용 엔드포인트 자동 정리 정책
  - 6개월: 비활성화
  - 1년: 삭제

---

### NOTIFICATION_TARGET 연계

- NOTIFICATION_TARGET → USER_DEVICE (1:N)
- 실제 발송 단위 기준 테이블

---

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 | Not Null | Default | 설명 |
|-------|--------|------|----------|---------|------|
| 디바이스 식별자 | device_id | BIGINT | Y | - | PK, AUTO_INCREMENT |
| 사용자 식별자 | account_id | BIGINT | Y | - | USER_ACCOUNT FK |
| 플랫폼 코드 | device_platform_cd | VARCHAR(20) | Y | - | IOS / ANDROID / WEB |
| 푸시 방식 코드 | device_push_type_cd | VARCHAR(20) | Y | - | APNS_TOKEN / FCM_TOKEN / WEBPUSH |
| 푸시 토큰 | device_push_token | VARCHAR(500) | N | - | APNs/FCM 전용 |
| Web Push endpoint | device_push_endpoint | VARCHAR(2000) | N | - | WEBPUSH 전용 |
| Web Push p256dh | device_push_p256dh | VARCHAR(256) | N | - | WEBPUSH 전용 |
| Web Push auth | device_push_auth | VARCHAR(256) | N | - | WEBPUSH 전용 |
| Web Push 만료 | device_push_expired_at | TIMESTAMP | N | - | WEBPUSH 전용 |
| 활성 여부 | device_use_yn | BOOLEAN | Y | TRUE | 발송 가능 여부 |
| 토큰/구독 갱신일 | device_token_updated_at | TIMESTAMP | Y | CURRENT_TIMESTAMP | 갱신 시 업데이트 |
| 마지막 활동일 | device_last_seen_at | TIMESTAMP | Y | CURRENT_TIMESTAMP | 정리 기준 |
| 생성일시 | device_created_at | TIMESTAMP | Y | CURRENT_TIMESTAMP | 최초 등록 시각 |

---

## 컬럼 설명

| 항목 | 설명 |
|------|------|
| device_id | 푸시 엔드포인트를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. NOTIFICATION_TARGET 테이블에서 외래 키로 참조하여 실제 푸시 발송 대상을 지정합니다. 하나의 device_id는 하나의 푸시 발송 엔드포인트(APNs 토큰, FCM 토큰, 또는 Web Push 구독)를 의미합니다. |
| account_id | 이 푸시 엔드포인트를 소유한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)이며, 사용자 탈퇴 시 함께 정리 대상이 됩니다. NOT NULL로 모든 엔드포인트가 반드시 소유 사용자를 가지도록 강제하며, 한 사용자는 여러 개의 USER_DEVICE를 가질 수 있습니다. |
| device_platform_cd | 디바이스/클라이언트 실행 플랫폼 코드입니다. 가능한 값 예시: “IOS”, “ANDROID”, “WEB”. 사용자가 어떤 환경에서 생성한 엔드포인트인지 구분하기 위한 컬럼이며, 통계 및 운영 관리 목적에 사용됩니다. NOT NULL로 모든 엔드포인트가 플랫폼 정보를 가지도록 강제합니다. |
| device_push_type_cd | 푸시 발송 방식 구분 코드입니다. 가능한 값 예시: “APNS_TOKEN”, “FCM_TOKEN”, “WEBPUSH”. 이 컬럼은 실제 발송 로직 분기의 기준이 되며, 토큰 기반 발송(APNs/FCM)인지, Web Push(subscription) 기반 발송인지 구분하는 핵심 컬럼입니다. NOT NULL로 모든 엔드포인트가 발송 방식을 명확히 가지도록 강제합니다. |
| device_push_token | 네이티브 앱 푸시 토큰입니다. APNs device token 또는 FCM registration token을 저장합니다. VARCHAR(500)으로 APNs(64자), FCM(가변 길이, 평균 152자) 모두 수용 가능하도록 설계했습니다. device_push_type_cd가 APNS_TOKEN 또는 FCM_TOKEN인 경우 필수로 사용되며, 앱 재설치, OS 업데이트, 토큰 회전 정책에 따라 변경될 수 있으므로 갱신 경로가 필요합니다. |
| device_push_endpoint | Web Push 발송 대상 endpoint URL입니다. 브라우저 푸시 서버가 제공하는 URL이며, Web Push 메시지를 전송할 실제 목적지입니다. device_push_type_cd = WEBPUSH 인 경우 필수 값이며, 이 값이 변경되면 기존 구독은 더 이상 유효하지 않은 것으로 간주합니다. |
| device_push_p256dh | Web Push 암호화를 위한 공개키(p256dh)입니다. 브라우저가 생성하여 제공하는 공개키로, 서버가 메시지를 암호화할 때 사용됩니다. device_push_type_cd = WEBPUSH 인 경우 필수 값이며, 없을 경우 Web Push 메시지 생성이 불가능합니다. |
| device_push_auth | Web Push 암호화를 위한 auth secret입니다. 메시지별 암호화 키 파생에 사용되는 보조 비밀값으로, p256dh와 함께 Web Push 보안 규격(AES-GCM)에 필수 요소입니다. device_push_type_cd = WEBPUSH 인 경우 필수 값입니다. |
| device_push_expired_at | Web Push 구독 만료 시각입니다. 브라우저가 제공하는 expirationTime 값으로, 구독 만료 여부 판단 및 정리 정책에 활용됩니다. 값이 존재하고 현재 시각이 초과된 경우 발송 대상에서 제외하거나 재구독을 유도합니다. |
| use_yn | 푸시 발송 가능 여부 플래그입니다. 기본값은 TRUE이며, 발송 실패 결과에 따라 비활성화됩니다. FALSE로 설정되는 대표 사례는 다음과 같습니다: APNs/FCM의 Invalid/Unregistered/NotRegistered 응답, Web Push의 410 Gone 또는 404 Not Found 응답. 비활성 엔드포인트는 발송 대상에서 제외하여 실패율 감소 및 불필요한 호출을 방지합니다. |
| device_token_updated_at | 푸시 식별자(토큰 또는 구독 정보) 마지막 갱신 일시입니다. 네이티브 앱에서는 토큰 변경 시, Web Push에서는 재구독 시 업데이트됩니다. 토큰/구독 회전 주기 추적, 오래된 엔드포인트 식별에 활용됩니다. |
| device_last_seen_at | 디바이스/브라우저 마지막 활동 일시입니다. 앱 실행, PWA 접속, API 호출, 푸시 수신 확인 등 사용자의 실제 활동이 있을 때마다 업데이트됩니다. 장기 미사용 엔드포인트를 식별하여 자동 비활성화 또는 삭제하는 정리 정책에 활용됩니다. |
| created_at | 푸시 엔드포인트 최초 등록 일시입니다. 기본값으로 CURRENT_TIMESTAMP가 자동 설정됩니다. 최초 등록 시점을 추적하며, 엔드포인트 수명 분석, 등록 이력 관리, 이상 패턴 탐지 등에 활용됩니다. |

---

## 인덱스

| 인덱스 | 설명 |
|--------|------|
| PRIMARY KEY (device_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. NOTIFICATION_TARGET에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_account_push_token (account_id, device_push_type_cd, device_push_token) | 토큰 기반 엔드포인트의 고유성을 보장합니다. 동일한 사용자가 동일한 토큰을 중복 등록하는 것을 방지하며, 토큰 갱신 시 UPSERT 패턴에서 기존 레코드를 빠르게 찾는 핵심 인덱스입니다. |
| UNIQUE KEY uk_account_webpush_endpoint (account_id, device_push_type_cd, device_push_endpoint) | Web Push endpoint의 고유성을 보장합니다. 동일 사용자가 동일 endpoint를 중복 등록하는 것을 방지하며, 재구독/재로그인 상황에서 중복 데이터 생성을 차단합니다. |
| idx_account_active (account_id, device_use_yn, device_push_type_cd) | 가장 빈번한 조회 경로 최적화: 특정 사용자의 활성 엔드포인트 목록 조회에 사용됩니다. 푸시 발송 대상 선정 시 핵심적으로 활용됩니다. |
| idx_last_seen (device_last_seen_at) | 마지막 활동 시각 기준 조회를 최적화합니다. 장기 미사용 엔드포인트 식별 및 정리 배치 작업에 활용됩니다. |
| idx_platform_active (device_platform_cd, device_use_yn) | 플랫폼별 활성 엔드포인트 통계 및 운영 조회를 최적화합니다. 예: iOS/Android/Web 분포 분석, 플랫폼별 활성 비율 산출 등에 사용됩니다. |

# USER_NOTIFICATION_PREF 테이블

- 사용자별 알림 수신 설정을 관리하는 선호도 테이블
- 알림 타입별로 푸시 수신 여부를 제어하여 사용자 경험 및 규제 준수 지원

## 설계 배경 및 핵심 결정 사항

### 알림 타입별 세분화된 제어

- **알림 타입별로 개별 수신 설정**을 관리합니다.
- `noti_pref_type_cd`로 알림 종류를 구분:
    - **NOTICE**: 공지사항 알림
    - **REVISIT**: 재방문 유도 알림 (리텐션 푸시)
    - **ANSWER_FEEDBACK**: 답변 AI 피드백 완료 알림
    - **PROJECT_REMINDER**: 프로젝트 작성 독려 알림
- 사용자가 필요한 알림만 선택적으로 수신 가능

### 재방문 푸시의 중요성

- **리텐션 푸시(재방문 유도)**는 사용자 피로도 및 규제 이슈에 민감합니다.
- 사용자가 명시적으로 수신 거부한 경우 발송하지 않아야 함:
    - 정보통신망법: 수신 거부 의사 존중 의무
    - 사용자 경험: 원치 않는 알림은 앱 삭제로 이어짐
- 타입별 설정으로 중요 알림(공지)은 받되 재방문 푸시는 거부 가능

### 사용자당 알림 타입별 1개 설정

- **UNIQUE (account_id, noti_pref_type_cd)** 제약으로 설정 중복 방지
- 같은 사용자가 같은 알림 타입에 대해 1개의 설정만 가짐
- UPSERT 패턴으로 설정 생성 또는 업데이트

### 기본값 정책 (Opt-in vs Opt-out)

- **중요한 설계 결정**: 설정이 없을 때 기본 동작 정의
- 옵션 1: **Opt-out (기본 허용)**
    - 설정 레코드 없음 = 수신 허용
    - 사용자가 명시적으로 거부해야 수신 차단
    - 장점: 신규 사용자에게 즉시 알림 가능
    - 단점: 규제 리스크, 사용자 피로도
- 옵션 2: **Opt-in (기본 거부)**
    - 설정 레코드 없음 = 수신 거부
    - 사용자가 명시적으로 허용해야 수신
    - 장점: 규제 준수, 사용자 존중
    - 단점: 알림 도달률 감소
- **권장**: 알림 타입에 따라 혼합 전략
    - NOTICE (공지): Opt-out (기본 허용)
    - REVISIT (재방문): Opt-in (기본 거부) 또는 회원가입 시 동의

### 타입별 수신자 조회 최적화

- `(noti_pref_type_cd, noti_pref_push_enabled)` 복합 인덱스로 발송 대상 조회 최적화
- 캠페인 생성 시 "이 알림 타입을 수신 허용한 사용자" 빠르게 조회
- 예: 재방문 D3 푸시 발송 시 REVISIT 타입 수신 허용 사용자만 대상

### Application 레벨 기본값 처리

- DB에 레코드가 없는 경우 Application에서 기본값 적용:

### 설정 변경 이력 추적

- `noti_pref_created_at`: 설정 최초 생성 시각
- `noti_pref_updated_at`: 설정 마지막 변경 시각
- 사용자가 언제 수신 설정을 변경했는지 추적 가능

### CASCADE 삭제 정책

- `account_id`: ON DELETE CASCADE - 사용자 삭제 시 알림 설정도 삭제

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 선호도 인조 식별자 | noti_pref_id | BIGINT | USER_NOTIFICATION_PREF | Y | - | Y | - | AUTO_INCREMENT |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y |  |
| 알림 타입 코드 | noti_pref_type_cd | VARCHAR(50) | USER_NOTIFICATION_PREF | Y | - | - | - |  |
| 푸시 수신 여부 | noti_pref_push_enabled | BOOLEAN | USER_NOTIFICATION_PREF | Y | TRUE | - | - |  |
| 생성일시 | created_at | TIMESTAMP | USER_NOTIFICATION_PREF | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | USER_NOTIFICATION_PREF | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| noti_pref_id | 알림 선호도 설정을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. |
| account_id | 이 설정을 소유한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 사용자 탈퇴 시 알림 설정도 함께 삭제가 필요합니다. NOT NULL로 모든 설정이 소유자를 가지도록 강제하며 UNIQUE 제약의 일부로 사용됩니다. |
| noti_pref_type_cd | **알림 타입 코드**입니다. 가능한 값: "NOTICE" (공지사항), "REVISIT" (재방문 유도), "ANSWER_FEEDBACK" (답변 피드백), "PROJECT_REMINDER" (프로젝트 독려) 등. 최대 50자까지 가능하며 Application에서 Enum으로 관리할 수 있습니다. NOT NULL로 모든 설정이 알림 타입을 가지도록 강제하며 account_id와 함께 UNIQUE 제약을 구성하여 사용자당 타입별 1개의 설정만 허용합니다. |
| noti_pref_push_enabled | **푸시 수신 여부**입니다. TRUE는 수신 허용, FALSE는 수신 거부를 의미합니다. 기본값은 TRUE이지만, Application 레벨에서 알림 타입별로 다른 기본값을 적용할 수 있습니다. NOT NULL로 모든 설정이 명시적인 수신 여부를 가지도록 강제합니다. 재방문 푸시 같은 리텐션 알림은 사용자 피로도 및 규제 준수를 위해 수신 거부 설정을 존중해야 합니다. |
| created_at | **설정 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 최초로 이 알림 타입에 대한 설정을 했는지 추적할 수 있습니다. NOT NULL로 모든 설정이 생성 시각을 가지도록 강제합니다. |
| updated_at | **설정 수정 일시**입니다. noti_pref_push_enabled 값이 변경될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 사용자가 언제 수신 설정을 변경했는지 추적하며 설정 변경 빈도 분석 등에 활용할 수 있습니다. NOT NULL로 모든 설정이 수정 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (noti_pref_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. |
| UNIQUE KEY uk_account_noti_type (account_id, noti_pref_type_cd) | **사용자당 알림 타입별 1개 설정 보장**을 위한 복합 유니크 인덱스입니다. 같은 사용자가 같은 알림 타입에 대해 중복 설정을 생성하는 것을 방지합니다. 사용자의 특정 알림 타입 설정을 조회할 때 사용되며, UPSERT 패턴에서 기존 레코드를 찾는 데 활용됩니다. WHERE account_id=? AND noti_pref_type_cd=? 쿼리를 최적화합니다. |
| idx_noti_type_enabled (noti_pref_type_cd, noti_pref_push_enabled) | **알림 타입별 수신자 조회 전용 복합 인덱스**입니다. 캠페인 생성 시 "이 알림 타입을 수신 허용한 사용자 목록"을 빠르게 조회합니다. WHERE noti_type_cd=? AND push_enabled=TRUE 형태의 쿼리를 최적화하여 대량 발송 시 발송 대상 필터링 성능을 크게 향상시킵니다. 예: REVISIT 타입 수신 허용 사용자만 추출. |
| idx_account (account_id) | 사용자별 모든 알림 설정 조회를 최적화합니다. 설정 페이지에서 사용자의 전체 알림 설정 목록을 표시할 때 사용됩니다. uk_account_noti_type 인덱스로도 커버 가능하지만 단일 컬럼 조회의 명시성을 위해 추가할 수 있습니다. |

# NOTIFICATION_TEMPLATE 테이블

- 알림 메시지 템플릿을 관리하는 마스터 테이블
- 제목, 본문, 데이터 페이로드 구조를 재사용 가능한 템플릿으로 정의

## 설계 배경 및 핵심 결정 사항

### 템플릿 재사용을 통한 일관성 확보

- **여러 캠페인이 같은 템플릿을 재사용**할 수 있습니다.
- 템플릿 중앙 관리의 장점:
    - 메시지 일관성 유지 (같은 알림은 항상 같은 형식)
    - 수정 시 한 곳만 변경 (배포 없이 DB 업데이트)
    - A/B 테스트 용이 (템플릿 변경으로 효과 비교)
- 예시:
    - 공지사항 템플릿: "새 공지: {title}"
    - 재방문 D3 템플릿: "3일째 학습이 멈췄어요. 다시 시작해볼까요?"

### 템플릿 코드를 통한 참조

- `noti_template_cd`를 UNIQUE 제약으로 코드 기반 참조 지원
- Application에서 하드코딩된 코드로 템플릿 참조 가능:
- 코드 방식의 장점:
    - 배포/정책에서 참조하기 쉬움
    - ID보다 가독성 높음
    - 환경 간 동기화 용이 (dev/stage/prod)

### 템플릿 변수 치환

- `noti_template_title`, `noti_template_body`은 **변수 치환이 가능한 템플릿 문자열**입니다.
- 변수 치환 방식 예시:
    - Mustache 스타일: `"안녕하세요 {{userName}}님"`
    - Spring 표현식: `"${userName}님의 답변이 평가되었습니다"`
    - Python 스타일: `"프로젝트 '{projectName}' 작성을 완료하세요"`
- 런타임에 실제 값으로 치환하여 개인화된 메시지 생성

### 데이터 페이로드 스키마 정의

- `noti_template_data_json_schema`로 푸시 알림의 **payload 구조 규격**을 정의합니다.
- JSON Schema 형식으로 저장하여 유효성 검증:
- NULL 허용으로 스키마가 필요 없는 간단한 템플릿도 지원

### 템플릿 활성화/비활성화

- `use_yn`로 템플릿 사용 여부를 제어합니다.
- 템플릿 수정 중이거나 더 이상 사용하지 않는 경우 비활성화
- Soft Disable 방식으로 이력 보존 및 기존 캠페인 유지

### 템플릿 버전 관리 (향후 확장)

- 현재 설계는 단일 버전이지만, 향후 버전 관리 가능:
    - `noti_template_version` 컬럼 추가
    - `template_cd` + `noti_template_version`으로 복합 유니크 키
    - A/B 테스트 시 버전별 효과 측정

### 다국어 지원 (향후 확장)

- 현재는 단일 언어이지만, 트래픽 증가 시 분리 고려:
    - 별도 `NOTIFICATION_TEMPLATE_I18N` 테이블 생성
    - `(template_id, locale)` 조합으로 다국어 관리
    - 예: ko-KR, en-US, ja-JP

### CASCADE 영향 범위 (템플릿 삭제 시)

- **CAMPAIGN.noti_template_id** → RESTRICT (사용 중인 템플릿은 삭제 불가)
- **NOTIFICATION.noti_template_id** → RESTRICT (사용 중인 템플릿은 삭제 불가)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 템플릿 인조 식별자 | noti_template_id | BIGINT | NOTIFICATION_TEMPLATE | Y | - | Y | - | AUTO_INCREMENT |
| 템플릿 코드 | noti_template_cd | VARCHAR(50) | NOTIFICATION_TEMPLATE | Y | - | - | - | UNIQUE |
| 제목 템플릿 | noti_template_title | VARCHAR(200) | NOTIFICATION_TEMPLATE | Y | - | - | - |  |
| 본문 템플릿 | noti_template_body | VARCHAR(500) | NOTIFICATION_TEMPLATE | Y | - | - | - |  |
| 데이터 JSON 스키마 | noti_template_data_json_schema | JSON | NOTIFICATION_TEMPLATE | N | NULL | - | - |  |
| 활성 여부 | use_yn | BOOLEAN | NOTIFICATION_TEMPLATE | Y | TRUE | - | - |  |
| 생성일시 | created_at | TIMESTAMP | NOTIFICATION_TEMPLATE | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | NOTIFICATION_TEMPLATE | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| noti_template_id | 템플릿을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. CAMPAIGN, NOTIFICATION 테이블에서 외래 키로 참조하여 템플릿을 연결합니다. |
| noti_template_cd | **템플릿을 식별하는 코드**입니다. 예: "NOTICE_NEW", "REVISIT_D3", "ANSWER_FEEDBACK_COMPLETE". UNIQUE 제약으로 중복 코드를 방지하며 Application에서 하드코딩된 코드로 템플릿을 참조할 때 사용됩니다. 최대 50자까지 가능하며 영문 대문자와 언더스코어 조합을 권장합니다. NOT NULL로 모든 템플릿이 코드를 가지도록 강제합니다. 배포 및 정책에서 참조하기 쉬우며 환경 간 동기화가 용이합니다. |
| noti_template_title | **알림 제목 템플릿 문자열**입니다. 변수 치환이 가능한 형식으로 저장됩니다. 예: "새 공지: {{title}}", "${userName}님의 답변 평가 완료". 최대 200자까지 가능하며 푸시 알림 제목 길이 제한을 고려하여 간결하게 작성합니다. NOT NULL로 모든 템플릿이 제목을 가지도록 강제합니다. 런타임에 실제 값으로 치환되어 개인화된 메시지가 생성됩니다. |
| noti_template_body | **알림 본문 템플릿 문자열**입니다. 변수 치환이 가능한 형식으로 저장됩니다. 예: "프로젝트 '{{projectName}}'을 작성해보세요!", "3일째 학습이 멈췄어요. 다시 시작해볼까요?". 최대 500자까지 가능하며 푸시 알림 본문 길이 제한을 고려합니다. NOT NULL로 모든 템플릿이 본문을 가지도록 강제합니다. 템플릿 렌더링 실패(치환 변수 누락) 시 에러 처리 로직이 필요합니다. |
| noti_template_data_json_schema | **푸시 알림 데이터 페이로드의 구조 규격**입니다. JSON Schema 형식으로 저장되며 페이로드 유효성 검증에 사용됩니다. 예: `{"type": "object", "required": ["noticeId"], "properties": {"noticeId": {"type": "integer"}}}`. NULL 허용으로 스키마가 필요 없는 간단한 템플릿도 지원합니다. 앱에서 딥링크 추가 데이터 등을 처리할 때 구조를 보장하여 런타임 에러를 방지합니다. |
| use_yn | **템플릿 사용 가능 여부**입니다. 기본값은 TRUE이며, FALSE로 설정하면 비활성 템플릿으로 간주됩니다. 템플릿 수정 중이거나 더 이상 사용하지 않을 때 비활성화하여 새로운 캠페인에서 사용을 방지합니다. NOT NULL로 모든 템플릿이 활성 상태 정보를 가지도록 강제합니다. Soft Disable 방식으로 기존 캠페인에서 사용 중인 템플릿은 유지됩니다. |
| created_at | **템플릿 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 템플릿이 언제 등록되었는지 추적할 수 있으며 템플릿 관리 이력에 활용됩니다. NOT NULL로 모든 템플릿이 생성 시각을 가지도록 강제합니다. |
| updated_at | **템플릿 수정 일시**입니다. ON updated CURRENT_TIMESTAMP로 템플릿 내용이 수정될 때마다 자동으로 현재 시각으로 갱신됩니다. 템플릿 제목, 본문, 스키마 등이 변경될 때마다 기록되어 변경 이력 추적에 활용됩니다. NOT NULL로 모든 템플릿이 수정 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (noti_template_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. CAMPAIGN, NOTIFICATION에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_template_cd (noti_template_cd) | **템플릿 코드의 고유성을 보장**하는 유니크 인덱스입니다. 중복 코드 생성을 방지하며, Application에서 코드로 템플릿을 조회하는 가장 빈번한 패턴을 최적화합니다. WHERE noti_template_cd=? 쿼리를 빠르게 처리하며, 배포 스크립트나 정책 코드에서 템플릿을 참조할 때 사용됩니다. |
| idx_active (use_yn) | 활성 템플릿 필터링을 최적화합니다. 템플릿 선택 UI에서 사용 가능한 템플릿만 조회할 때 사용되며, WHERE use_yn=TRUE 쿼리를 빠르게 처리합니다. 비활성 템플릿 제외하여 잘못된 템플릿 사용을 방지합니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 추가된 템플릿 조회, 템플릿 관리 이력 등에 사용됩니다. |

# NOTICE 테이블

- 공지사항 콘텐츠를 관리하는 도메인 데이터 테이블
- 공지 발행 시 이를 기반으로 CAMPAIGN이 생성되어 실제 푸시 발송이 진행됨

## 설계 배경 및 핵심 결정 사항

### 공지사항의 생명주기

- 공지사항은 **작성 → 발행 → 발송**의 라이프사이클을 가집니다.
- `notice_status_cd`로 상태를 관리:
    - **DRAFT**: 작성 중 (임시 저장)
    - **PUBLISHED**: 발행됨 (푸시 발송 대기/진행 중)
    - **COMPLETED**: 발송 완료
    - **CANCELLED**: 발행 취소

### 공지 내용과 발송 분리

- *도메인 데이터(NOTICE)**와 **발송 작업(CAMPAIGN)**을 분리합니다.
- NOTICE는 "무엇을 공지할 것인가" (콘텐츠)
- CAMPAIGN은 "언제, 누구에게 발송할 것인가" (작업)
- 분리의 장점:
    - 같은 공지를 여러 번 발송 가능 (재공지)
    - 공지 수정이 발송 작업에 영향 없음
    - 발송 실패 시 재시도 용이

### 발행 시점 관리

- `notice_published_at`은 공지가 발행된 시각을 기록합니다.
- NULL인 경우 아직 발행되지 않은 상태 (DRAFT)
- 발행 시 현재 시각으로 설정되며, 이 시점에 CAMPAIGN 생성
- 발행 후 내용 수정 제한 (수정 정책 필요)

### 공지 수정 정책의 중요성

- **이미 발송된 푸시는 취소/수정이 불가능**합니다.
- 발행 후 내용 수정 시 문제:
    - 푸시로 받은 내용과 앱에서 보는 내용 불일치
    - 사용자 혼란 및 신뢰도 저하
- 권장 정책:
    - 발행 전(DRAFT): 자유롭게 수정 가능
    - 발행 후(PUBLISHED): 수정 불가, 새로운 "정정 공지" 발행
    - 또는 수정 이력 관리 (버전 테이블)

### 제목과 본문 관리

- `notice_title`: 공지사항 제목 (푸시 제목으로 사용)
- `notice_body`: 공지사항 본문 (상세 내용)
- VARCHAR vs TEXT 선택:
    - title: VARCHAR(200) - 간결한 제목
    - body: TEXT - 긴 본문 지원
- 푸시 알림 전송 시:
    - title → 푸시 제목
    - body 일부 → 푸시 본문 (요약)
    - 전체 body → 딥링크로 앱 내 상세 페이지

### CAMPAIGN 생성 트리거

- 공지 발행(status_cd = PUBLISHED) 시 자동으로 CAMPAIGN 생성
- Application 레벨에서 처리 필요

### Soft Delete 방식

- `deleted_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 발행된 공지는 삭제하지 않고 상태를 CANCELLED로 변경 권장
- 삭제된 공지도 발송 이력은 CAMPAIGN/NOTIFICATION에 유지

### CASCADE 삭제 정책

- `account_id`: ON DELETE SET NULL - 작성자 삭제 시 공지는 유지

### CASCADE 영향 범위 (공지 삭제 시)

- CAMPAIGN을 직접 참조하지 않음 (campaign_key로 간접 참조)
- 공지 삭제해도 이미 생성된 CAMPAIGN은 독립적으로 존재

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 공지 인조 식별자 | notice_id | BIGINT | NOTICE | Y | - | Y | - | AUTO_INCREMENT |
| 제목 | notice_title | VARCHAR(200) | NOTICE | Y | - | - | - |  |
| 본문 | notice_body | TEXT | NOTICE | Y | - | - | - |  |
| 상태 코드 | notice_status_cd | VARCHAR(20) | NOTICE | Y | 'DRAFT' | - | - |  |
| 발행일시 | notice_published_at | TIMESTAMP | NOTICE | N | NULL | - | - |  |
| 작성자 | account_id | BIGINT | USER_ACCOUNT | N | NULL | - | Y |  |
| 생성일시 | created_at | TIMESTAMP | NOTICE | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | NOTICE | N | - | - | - |  |
| 삭제일시 | deleted_at | TIMESTAMP | NOTICE | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| notice_id | 공지사항을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. CAMPAIGN 테이블의 campaign_key에 "NOTICE:{notice_id}" 형식으로 참조되어 공지와 캠페인을 연결합니다. |
| notice_title | **공지사항 제목**입니다. VARCHAR(200)으로 최대 200자까지 저장 가능하며, 푸시 알림의 제목으로 사용됩니다. 예: "📢 시스템 점검 안내", "🎉 신규 기능 업데이트". NOT NULL로 모든 공지가 제목을 가지도록 강제합니다. 간결하고 명확한 제목으로 사용자의 주목을 끌어야 합니다. |
| notice_body | **공지사항 본문**입니다. TEXT 타입으로 긴 상세 내용을 저장할 수 있습니다. 푸시 알림 본문에는 일부만 표시되고 전체 내용은 앱 내 상세 페이지에서 확인 가능합니다. 마크다운, HTML 등 서식 포함 가능하며 NOT NULL로 모든 공지가 본문을 가지도록 강제합니다. |
| notice_status_cd | **공지사항 상태 코드**입니다. 가능한 값: "DRAFT" (작성 중), "PUBLISHED" (발행됨), "COMPLETED" (발송 완료), "CANCELLED" (취소됨). 기본값은 DRAFT이며 공지의 생명주기를 관리합니다. PUBLISHED로 변경 시 CAMPAIGN이 생성되어 푸시 발송이 시작됩니다. NOT NULL로 모든 공지가 상태를 가지도록 강제하며 Application에서 Enum으로 관리할 수 있습니다. |
| notice_published_at | **공지 발행 일시**입니다. NULL인 경우 아직 발행되지 않은 상태(DRAFT)를 의미하며 status_cd가 PUBLISHED로 변경될 때 현재 시각으로 설정됩니다. 발행 시점을 기준으로 발송 시기를 결정하며 발행 후 내용 수정 정책의 기준이 됩니다. PUBLISHED 상태인데 notice_published_at이 NULL인 경우는 데이터 무결성 오류입니다. |
| account_id | 공지를 작성한 관리자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 NULL 허용으로 시스템 생성 공지도 지원합니다. 데이터 삭제 NULL로 처리가 필요합니다. 관리자 계정 삭제 시에도 공지는 유지되며 작성자 추적 및 권한 관리에 활용됩니다. |
| created_at | **공지 작성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 공지가 언제 작성되었는지 추적하며 작성 시각 기준 정렬 및 통계에 활용됩니다. NOT NULL로 모든 공지가 생성 시각을 가지도록 강제합니다. |
| updated_at | **공지 수정 일시**입니다. 공지 내용이 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 제목, 본문, 상태 등이 변경될 때마다 기록되어 수정 이력 추적에 활용됩니다. 발행 후 수정이 발생한 경우 정정 공지 발행 필요성을 판단하는 데 사용됩니다. |
| deleted_at | **공지 삭제 일시**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 실수로 삭제한 공지를 복구할 수 있습니다. 발행된 공지(PUBLISHED)는 삭제 대신 notice_status_cd를 CANCELLED로 변경하는 것을 권장합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (notice_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. CAMPAIGN에서 campaign_key를 통해 간접 참조됩니다. |
| idx_status_published (notice_status_cd, notice_published_at) | **발행된 공지 조회 전용 복합 인덱스**입니다. 가장 빈번한 쿼리 패턴인 "발행된 공지를 발행일 순으로 조회"를 최적화합니다. WHERE notice_status_cd='PUBLISHED' ORDER BY notice_published_at DESC 형태의 쿼리에서 두 컬럼 모두 인덱스를 활용하여 최고 성능을 제공합니다. 공지 목록 페이지, 최신 공지 조회 등에 사용됩니다. |
| idx_created (notice_created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 작성된 공지 조회, 관리자 페이지에서 작성일 순 정렬 등에 사용됩니다. ORDER BY notice_created_at DESC 쿼리에서 인덱스 역순 스캔으로 빠른 정렬을 제공합니다. |
| idx_deleted (notice_deleted_at) | 삭제 상태 기준 필터링을 최적화합니다. 활성 공지와 삭제된 공지를 빠르게 구분합니다. 일반 조회에서는 삭제된 공지를 자동으로 제외하는 데 사용됩니다. |
| idx_created_by (created_by) | 작성자별 공지 조회를 최적화합니다. 특정 관리자가 작성한 공지 목록 조회, 작성자 통계 등에 사용되며 외래 키 인덱스로도 기능합니다. |


# USER_NOTIFICATION 테이블

## 역할

- 인앱 알림 이력 관리 (알림 센터 )
- 읽음/안읽음 상태 관리
- 사용자가 놓친 알림 확인 가능
- 푸시 발송 이력(NOTIFICATION_TARGET)과 독립적으로 관리

## 설계 배경 및 핵심 결정 사항

### 인앱 알림과 푸시 발송의 완전 분리

- **USER_NOTIFICATION**: 인앱 알림 이력 (알림 센터에 표시)
- **NOTIFICATION_TARGET**: 푸시 발송 이력 (APNs/FCM 전송 기록)
- 분리 이유:
    - 인앱 알림은 사용자당 1개 (디바이스 개수 무관)
    - 푸시 발송은 디바이스별로 여러 개
    - 푸시 발송 실패해도 인앱 알림은 정상 표시
    - 읽음 처리는 디바이스 간 동기화 (사용자 중심)
- 예시:
    - 사용자 A가 Chrome, Firefox 2개 디바이스 보유
    - USER_NOTIFICATION: 1개 (사용자별)
    - NOTIFICATION_TARGET: 2개 (디바이스별 푸시 발송)
    - Chrome에서 읽음 처리 → Firefox에서도 읽음으로 표시

### NOTIFICATION과의 관계

- `noti_id`를 통해 NOTIFICATION과 N:1 관계를 형성합니다.
- NOTIFICATION에서 제목, 본문, 딥링크를 JOIN으로 가져옵니다.
- NOTIFICATION의 payload_json에서 title, body 추출

### 사용자당 알림별 1개 보장

- **UNIQUE (account_id, noti_id)** 제약으로 중복 생성 방지
- 같은 사용자가 같은 알림에 대해 1개의 이력만 가짐
- 팬아웃 중복 실행해도 DB가 자동 차단

### 읽음/안읽음 관리

- `is_read`: 읽음 여부 (기본값 FALSE)
- `read_at`: 읽은 시각 (읽음 처리 시 자동 설정)
- 알림 센터 배지에 안읽은 개수 표시
- 사용자가 어떤 디바이스에서든 읽으면 모든 디바이스에서 읽음으로 표시

### 딥링크는 NOTIFICATION에 저장

- USER_NOTIFICATION은 메타데이터만 관리
- 실제 내용(제목, 본문, 딥링크)은 NOTIFICATION에서 JOIN
- 데이터 중복 최소화

### TTL (Time To Live) 정책

- 읽은 알림: 30일 후 자동 삭제
- 안읽은 알림: 90일 후 자동 삭제
- 배치 작업으로 주기적 정리

### 팬아웃 시 생성 시점

- CAMPAIGN 실행 → NOTIFICATION 생성
- 대상 사용자 필터링 (USER_NOTIFICATION_PREF)
- 각 사용자에 대해:
    1. USER_NOTIFICATION 생성 (인앱 알림)
    2. NOTIFICATION_TARGET 생성 (푸시 발송, 디바이스별)

### CASCADE 삭제 정책

- `account_id`: ON DELETE CASCADE - 사용자 탈퇴 시 알림 이력도 삭제
- `noti_id`: ON DELETE CASCADE - 알림 삭제 시 사용자별 이력도 삭제

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 사용자 알림 인조 식별자 | user_noti_id | BIGINT | USER_NOTIFICATION | Y | - | Y | - | AUTO_INCREMENT |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y |  |
| 알림 식별자 | noti_id | BIGINT | NOTIFICATION | Y | - | - | Y |  |
| 읽음 여부 | is_read | BOOLEAN | USER_NOTIFICATION | Y | FALSE | - | - |  |
| 읽은 일시 | read_at | TIMESTAMP | USER_NOTIFICATION | N | NULL | - | - |  |
| 생성일시 | created_at | TIMESTAMP | USER_NOTIFICATION | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| user_noti_id | 사용자별 알림을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 알림 센터에서 개별 알림을 조회하고 읽음 처리할 때 사용됩니다. |
| account_id | 이 알림을 받은 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 ON DELETE CASCADE 설정으로 사용자 탈퇴 시 알림 이력도 함께 삭제가 필요합니다. NOT NULL로 모든 알림이 수신자를 가지도록 강제하며 UNIQUE 제약의 일부로 사용됩니다. |
| noti_id | 이 알림이 참조하는 NOTIFICATION의 ID입니다. NOTIFICATION 테이블을 참조하는 외래 키(FK)로 ON DELETE CASCADE 설정으로 알림 삭제 시 사용자별 이력도 함께 삭제가 필요합니다. NOT NULL로 모든 알림이 원본 알림을 참조하도록 강제하며 account_id와 함께 UNIQUE 제약을 구성하여 사용자당 알림별 1개의 이력만 허용합니다. NOTIFICATION과 JOIN하여 제목, 본문, 딥링크를 가져옵니다. |
| is_read | **읽음 여부**입니다. 기본값은 FALSE이며, 사용자가 알림을 클릭하면 TRUE로 변경됩니다. NOT NULL로 모든 알림이 읽음 상태를 가지도록 강제하며 알림 센터 배지(안읽은 개수)에 활용됩니다. 사용자가 어떤 디바이스에서든 읽으면 다른 디바이스에서도 읽음으로 표시됩니다. |
| read_at | **읽은 일시**입니다. is_read가 TRUE로 변경될 때 현재 시각이 저장됩니다. NULL인 경우 아직 읽지 않은 상태를 의미하며, 읽은 알림의 TTL 계산에 사용됩니다 (읽은 지 30일 경과 시 삭제). |
| created_at | **알림 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 팬아웃 시점을 기록하며, 알림 센터에서 최신순 정렬, TTL 계산 등에 활용됩니다. NOT NULL로 모든 알림이 생성 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (user_noti_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 개별 알림 조회 및 읽음 처리 시 사용됩니다. |
| UNIQUE KEY uk_account_noti (account_id, noti_id) | **사용자당 알림별 1개 이력 보장**을 위한 복합 유니크 인덱스입니다. 같은 사용자가 같은 알림에 대해 중복 이력을 생성하는 것을 방지합니다. 팬아웃 중복 실행 시 DB가 자동으로 차단하여 멱등성을 보장합니다. |
| idx_account_read (account_id, is_read, created_at) | **사용자별 알림 조회 전용 복합 인덱스**입니다. 가장 빈번한 쿼리 패턴인 "특정 사용자의 안읽은 알림을 최신순으로 조회"를 최적화합니다. WHERE account_id=? AND is_read=FALSE ORDER BY created_at DESC 형태의 쿼리에서 세 컬럼 모두 인덱스를 활용합니다. 알림 센터 메인 화면 로딩 성능을 극대화합니다. |
| idx_noti (noti_id) | 알림별 사용자 이력 조회를 최적화합니다. 특정 알림이 몇 명에게 발송되었는지 몇 명이 읽었는지 통계를 계산할 때 사용되며 외래 키 인덱스로도 기능합니다. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. TTL 배치 작업에서 오래된 알림을 삭제할 때 사용됩니다. 예: WHERE created_at < DATE_SUB(NOW(), INTERVAL 90 DAY) AND is_read=FALSE. |

# NOTIFICATION_JOB 테이블

알림 발송 작업을 관리하고 중복 발송 방지 및 재시도 제어를 담당하는 간소화된 테이블로, 멱등성을 보장하고 발송 통계를 추적

## 설계 배경 및 핵심 결정 사항

### 발송 작업 테이블의 필요성

- **중복 발송 방지**: 동일한 알림이 여러 번 발송되는 것을 DB 레벨에서 차단
- **재시도 제어**: 웹 푸시 발송 실패 시 자동 재시도 (최대 3회)
- **멱등성 보장**: 동일 작업이 중복 실행되지 않도록 보장
- **발송 통계**: 성공/실패율, 재시도 횟수 등 추적
- **디버깅 지원**: 실패 원인 추적 및 문제 해결

### 간소화 설계: 작업 제어에만 집중

**역할 한정**

- 발송 작업 테이블은 "누구에게 언제 발송했는가"만 관리
- 알림 내용(제목, 본문 등) → USER_NOTIFICATION에 저장
- 참조 정보(공지 ID, 답변 ID 등) → USER_NOTIFICATION에 저장

**USER_NOTIFICATION과의 1:1 관계**

```smalltalk
NOTIFICATION_JOB (1) ←→ (1) USER_NOTIFICATION
  - 발송 제어                     - 알림 내용
  - 재시도 관리                   - 참조 정보
  - 상태 추적                     - 사용자 읽음 상태
  - noti_job_user_noti_id (FK)   - user_noti_id (PK)
```

### 유니크 키 설계: (account_id, noti_job_user_noti_id)

- **중복 방지 기준**: 같은 사용자에게 같은 인앱 알림은 한 번만 발송
- `noti_job_user_noti_id`로 USER_NOTIFICATION과 1:1 연결
- 예시:

```sql
    -- 인앱 알림 생성
    INSERT INTO USER_NOTIFICATION (...) VALUES (...);  -- user_noti_id = 100
    
    -- 발송 작업 생성
    INSERT INTO NOTIFICATION_JOB (account_id, noti_job_user_noti_id)
    VALUES (1, 100);
    
    -- 동일 작업 재등록 시도 → UNIQUE 위반 → 중복 방지`
```

### 작업 상태 관리

- `noti_job_status`: 4가지 상태
    - **PENDING**: 발송 대기 중 (초기 상태)
    - **PROCESSING**: 발송 진행 중 (워커가 처리 시작)
    - **SUCCESS**: 발송 성공 (웹 푸시 발송 완료)
    - **FAILED**: 최종 실패 (최대 재시도 횟수 초과)
- 상태 전이:

```
    PENDING → PROCESSING → SUCCESS
                         ↓
                       FAILED (retry_count >= max_retry)
                         ↓
                       PENDING (재시도)
```

### 재시도 정책

- `noti_job_retry_count`: 현재까지 재시도한 횟수 (0부터 시작)
- `noti_job_max_retry`: 최대 재시도 횟수 (기본값 3)
- 재시도 간격: Exponential Backoff (1분 → 5분 → 15분)

### 타임스탬프 관리

- `created_at`: 작업 생성 시각 (알림 발행 시점)
- `updated_at`: 마지막 상태 변경 시각 (재시도 시 갱신)
- `noti_job_processed_at`: 최종 처리 완료 시각 (SUCCESS/FAILED)
- 통계 계산:
    - 평균 처리 시간: `processed_at - created_at`
    - 재시도 소요 시간: `processed_at - created_at` (재시도 포함)

### CASCADE 삭제 정책

- `account_id`: ON DELETE CASCADE - 사용자 삭제 시 발송 작업도 삭제
- `noti_job_user_noti_id`: ON DELETE CASCADE - 인앱 알림 삭제 시 발송 작업도 삭제

### CASCADE 영향 범위 (발송 작업 삭제 시)

- 없음 (NOTIFICATION_JOB은 말단 테이블)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 작업 식별자 | noti_job_id | BIGINT | NOTIFICATION_JOB | Y | AUTO_INCREMENT | Y | - |  |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y | ON DELETE CASCADE |
| 사용자 알림 식별자 | noti_job_user_noti_id | BIGINT | USER_NOTIFICATION | Y | - | - | Y | ON DELETE CASCADE |
| 작업 상태 | noti_job_status | VARCHAR(20) | NOTIFICATION_JOB | Y | 'PENDING' | - | - |  |
| 재시도 횟수 | noti_job_retry_count | INT | NOTIFICATION_JOB | Y | 0 | - | - |  |
| 최대 재시도 횟수 | noti_job_max_retry | INT | NOTIFICATION_JOB | Y | 3 | - | - |  |
| 오류 메시지 | noti_job_error_message | TEXT | NOTIFICATION_JOB | N | NULL | - | - |  |
| 처리 완료 일시 | noti_job_processed_at | TIMESTAMP | NOTIFICATION_JOB | N | NULL | - | - |  |
| 생성일시 | created_at | TIMESTAMP | NOTIFICATION_JOB | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | NOTIFICATION_JOB | Y | CURRENT_TIMESTAMP | - | - | ON UPDATE CURRENT_TIMESTAMP |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| noti_job_id | 발송 작업을 식별하는 **고유 ID**입니다. BIGINT AUTO_INCREMENT로 순차적으로 생성되며 기본 키(PK)입니다. API 응답이나 로그 추적에 사용됩니다. |
| account_id | 알림을 받을 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로 ON DELETE CASCADE 설정으로 사용자 탈퇴 시 발송 작업도 함께 삭제됩니다. NOT NULL로 모든 작업이 사용자를 가지도록 강제하며 중복 방지 유니크 키의 구성 요소입니다. |
| user_noti_id | **USER_NOTIFICATION과 1:1 연결**하는 외래 키입니다. 발송할 인앱 알림의 ID를 참조하며, 알림 내용(제목, 본문, 참조 정보 등)은 USER_NOTIFICATION 테이블에서 조회합니다. ON DELETE CASCADE로 인앱 알림 삭제 시 발송 작업도 함께 삭제되며 중복 방지 유니크 키의 구성 요소입니다. NOT NULL로 모든 작업이 인앱 알림을 참조하도록 강제합니다. |
| noti_job_status | **작업 상태**를 나타냅니다. 'PENDING'(대기, 기본값), 'PROCESSING'(처리 중), 'SUCCESS'(성공), 'FAILED'(최종 실패) 중 하나입니다. 상태 전이는 PENDING → PROCESSING → SUCCESS/FAILED 순서로 진행되며, 재시도 시 FAILED → PENDING으로 복귀할 수 있습니다. 배치 작업에서 PENDING 상태 작업을 조회하여 재시도 처리합니다. |
| noti_job_retry_count | **현재까지 재시도한 횟수**입니다. 기본값 0에서 시작하며 발송 실패 시마다 1씩 증가합니다. max_retry와 비교하여 재시도 가능 여부를 판단하며 retry_count < max_retry이면 재시도, 그렇지 않으면 최종 FAILED 처리합니다. |
| noti_job_max_retry | **최대 재시도 횟수**입니다. 기본값 3으로 총 4번(최초 1회 + 재시도 3회) 발송을 시도합니다. retry_count가 이 값에 도달하면 상태를 FAILED로 전환하고 더 이상 재시도하지 않습니다. 알림 유형에 따라 다른 값을 설정할 수 있습니다. |
| noti_job_error_message | **발송 실패 시 에러 메시지**입니다. TEXT 타입으로 Exception 메시지나 스택 트레이스를 저장합니다. NULL 허용으로 성공 시에는 비어있으며 실패 시 디버깅 및 모니터링에 활용됩니다. 재시도 시마다 최신 에러 메시지로 덮어쓰기됩니다. |
| noti_job_processed_at | **작업이 최종 처리된 시각**입니다. SUCCESS 또는 FAILED 상태가 된 시각을 저장합니다. NULL 허용으로 PENDING/PROCESSING 상태에서는 NULL입니다. 처리 시간 통계(`processed_at - created_at`) 계산에 사용되며 일일/주간/월간 발송 성공률 집계의 기준이 됩니다. |
| created_at | **작업 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 알림 발행 시점을 추적하며 재시도 대기 시간 계산의 기준점으로도 사용됩니다. NOT NULL로 모든 작업이 생성 시각을 가지도록 강제합니다. |
| updated_at | **작업 마지막 수정 일시**입니다. 기본값은 CURRENT_TIMESTAMP이며 ON UPDATE CURRENT_TIMESTAMP 설정으로 상태 변경, 재시도 횟수 증가 등 작업 정보가 변경될 때마다 자동으로 현재 시각으로 갱신됩니다. 재시도 간격 계산(Exponential Backoff)의 기준점으로 사용됩니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (noti_job_id) | 기본 키로 작업을 고유하게 식별합니다. AUTO_INCREMENT로 순차 증가하므로 클러스터드 인덱스 효율이 높으며, 작업 ID 기반 단건 조회에 최적화됩니다. |
| UNIQUE KEY uk_job (account_id, user_noti_id) | **중복 발송 방지 전용 유니크 제약**입니다. 같은 사용자에게 같은 인앱 알림이 중복 발송되는 것을 DB 레벨에서 차단합니다. INSERT 시 DUPLICATE KEY 에러를 발생시키거나 ON DUPLICATE KEY UPDATE로 재시도 처리할 수 있습니다. |
| idx_status_created (noti_job_status, created_at) | **재시도 큐 조회 전용 복합 인덱스**입니다. WHERE status='PENDING' ORDER BY created_at 형태의 쿼리를 최적화하여 배치 작업에서 대기 중인 작업을 빠르게 조회합니다. 재시도 간격 계산 시 created_at 기준 정렬에도 활용됩니다. |
| idx_account (account_id) | **사용자별 작업 조회 전용 인덱스**입니다. 특정 사용자의 발송 이력, 실패 작업 목록 등을 조회할 때 사용됩니다. 외래 키 인덱스로도 기능하며 CASCADE 삭제 시 성능을 최적화합니다. |
| idx_user_noti (noti_job_user_noti_id) | **인앱 알림 기반 작업 조회 전용 인덱스**입니다. 특정 인앱 알림의 발송 상태를 확인하거나 외래 키 제약 및 CASCADE 삭제 성능을 최적화합니다. |
| idx_processed (noti_job_processed_at) | **통계 집계 전용 인덱스**입니다. 일일/주간/월간 발송 성공률, 평균 처리 시간 등 시계열 통계를 계산할 때 사용됩니다. WHERE processed_at BETWEEN ? AND ? 형태의 범위 쿼리를 최적화합니다. |
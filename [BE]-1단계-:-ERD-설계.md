ERD
 - [ERD Cloud Link](https://www.erdcloud.com/d/bXiZqs7FNFkdGngFD)

- Identifier(ID)
    - BIGINT
    - 서비스 확장성 고려
    - INT에서 BIGINT 변경 시 비용 높음
        - INT : 최대 값 약 42억(Unsigned)/21억(signed)
        - BIGINT : 최대 값 약 1844경/922경
    - 초기 BIGINT 지정

# USER_ACCTOUNT 테이블

- 사용자 계정의 핵심 정보를 관리하는 중앙 테이블
- OAuth 및 일반 로그인을 통합 관리하며, 모든 인증 방식의 사용자를 단일 테이블로 관리

## 설계 배경 및 핵심 결정 사항

### OAuth 우선 설계 + 일반 로그인 확장 대비

- 현재는 Kakao OAuth만 지원하지만, 향후 ID/PW 기반 일반 로그인 확장 가능성을 고려한 통합 설계입니다.
- `acct_email`, `acct_pwd_hash` 컬럼을 선택적(NULL 허용)으로 설계하여 OAuth 전용 사용자와 일반 로그인 사용자를 같은 테이블에서 관리합니다.
- OAuth 사용자는 이메일/비밀번호 없이도 계정 생성이 가능하며, 나중에 일반 로그인을 추가 연동할 수 있습니다.

### 프로필 이미지: 파일 테이블 분리

- `file_id`를 통해 FILE 테이블을 참조하여 프로필 이미지를 관리합니다.
- URL 직접 저장 대신 파일 테이블 분리 방식을 선택한 이유:
    - 파일 메타데이터(크기, MIME 타입, 저장소 위치) 중앙 관리
    - 저장소 변경(Local → S3) 시 URL만 업데이트하면 되므로 유연성 확보
    - 파일 교체 이력 추적 가능 (Soft Delete)
    - 사용자별 파일 용량 제한 관리 용이
- `ON DELETE SET NULL`로 파일 삭제 시에도 계정은 유지되며, 기본 프로필 이미지로 대체됩니다.

### Soft Delete 방식 채택

- `acct_delete_at`을 통해 물리적 삭제 대신 논리적 삭제(Soft Delete)를 구현합니다.
- 탈퇴 사용자의 데이터를 일정 기간 보관하여 복구 요청 대응, 법적 의무 준수, 감사 추적을 지원합니다.
- 실제 데이터 삭제는 배치 작업으로 일정 기간(예: 30일) 경과 후 처리하여 실수로 인한 데이터 손실을 방지합니다.

### 계정 상태 관리: Enum vs DB

- `acct_status_cd`를 VARCHAR 타입으로 설계하고 Application에서 Enum으로 관리합니다.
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

- OAuth는 이미 제공자(Kakao)가 이메일을 검증했으므로 별도 인증이 불필요하지만, 일반 로그인 확장 시 `acct_email_verified` 컬럼 추가가 필요합니다.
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

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 계정 인조 식별자 | acctount_id | BIGINT | USER_ACCTOUNT | Y | - | Y | - | AUTO_INCREMENT |
| 계정 이메일 | account_email | VARCHAR(320) | USER_ACCTOUNT | N | - | - | - |  |
| 파일 식별자 | file_id | BIGINT | FILE | Y | - | - | Y |  |
| 상태 코드 | acctount_status_cd | VARCHAR(20) | USER_ACCTOUNT | Y | - | - | - |  |
| 닉네임 | acctount_nick_nm | VARCHAR(200) | USER_ACCTOUNT | Y | - | - | - |  |
| 생성일자 | acctount_create_at | TIMESTAMP | USER_ACCTOUNT | Y | CURRENT_TIMESTAMP | - | - |  |
| 삭제일자 | acctount_delete_at | TIMESTAMP | USER_ACCTOUNT | N | - | - | - |  |
| 마지막 로그인 일시 | account_last_login_at | TIMESTAMP | USER_ACCTOUNT | N | - | - | - |  |

### 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| acctount_id | 사용자를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. |
| acctount_email | 사용자 이메일 주소입니다. **NULL 허용**으로 OAuth 전용 사용자는 이메일 없이도 가입 가능합니다. UNIQUE 제약으로 중복 이메일 방지하며, 최대 320자(RFC 5321 표준: local-part 64자 + @ + domain 255자)입니다. 향후 ID/PW 로그인 추가 시 필수 입력으로 변경될 수 있습니다. OAuth 사용자는 USER_OAUTH 테이블의 oauth_email을 사용합니다. |
| acctount_status_cd | **계정 상태를 나타내는 코드**입니다. Application에서 Enum으로 관리되며 다음 값을 가집니다: `ACTIVE`(활성), `DORMANT`(휴면), `SUSPENDED`(정지), `WITHDRAWN`(탈퇴). 기본값은 ACTIVE이며, 1년 이상 로그인하지 않으면 자동으로 DORMANT로 변경됩니다. 관리자가 부정 사용자를 SUSPENDED로 설정할 수 있으며, 탈퇴 시 WITHDRAWN으로 변경됩니다. VARCHAR(20)으로 향후 상태 추가 시에도 확장 가능합니다. |
| file_id | 사용자 프로필 이미지의 고유 번호입니다. FILE 테이블을 참조하는 외래 키(FK)로 NULL 허용됩니다.  NULL인 경우 기본 프로필 이미지를 사용합니다. 파일 삭제 시 ON DELETE SET NULL로 계정은 유지되며 프로필 이미지만 기본값으로 변경됩니다.  |
| acctount_nick_nm | 서비스 내부 닉네임입니다. 카카오 닉네임 크기 제약과 동일한 최대 200글자(UTF-8mb4 기준 800바이트)까지 입력됩니다.OAuth 로그인 시 Kakao 닉네임으로 초기 설정되며 사용자가 서비스 내에서 변경할 수 있습니다. 이모지, 특수문자 포함 가능합니다. |
| acctount_create_at | **계정 생성 시각**입니다. TIMESTAMP 타입으로 기본값은 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 가입 날짜 기준 통계, 신규 가입자 분석, 계정 연령 계산 등에 활용됩니다. NOT NULL로 모든 계정이 생성 시각을 가지도록 강제합니다. |
| acctount_delete_at | **사용자 탈퇴 시각**입니다. 기본값은 NULL이며, 탈퇴 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 데이터 복구, 법적 의무 준수, 감사 추적을 지원합니다. 배치 작업으로 일정 기간(예: 30일) 경과 후 실제 삭제되며, NULL이 아닌 레코드는 탈퇴한 계정으로 간주되어 로그인이 차단됩니다. account_status_cd도 WITHDRAWN으로 변경됩니다. |
| account_last_login_at | **마지막 로그인 시각**입니다. Refresh Token 발급 시 자동으로 업데이트되며, **휴면 계정 판단의 기준**이 됩니다. 1년 이상 로그인하지 않은 계정은 배치 작업으로 account_status_cd=DORMANT로 변경됩니다. 사용자 활동 패턴 분석, 이탈 사용자 파악, 최근 활성 사용자 통계 등에도 활용됩니다. NULL 허용이며 최초 가입 시에는 NULL 상태입니다. |

### 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (acct_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 모든 사용자 조회의 기준이 되며 외래 키 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_email (account_email) | 이메일 중복을 방지하는 고유 인덱스입니다. NULL 값은 중복 체크에서 제외되므로 OAuth 전용 사용자(email=NULL)는 여러 명 존재할 수 있습니다. 이메일 기반 로그인, 비밀번호 찾기, 이메일 중복 확인 등에서 빠른 조회를 제공합니다. B-Tree 인덱스로 전방 일치 검색(email LIKE 'user%')도 지원합니다. |
| idx_status (acctount_status_cd, acctount_delete_at) | **계정 상태 기반 조회 최적화**를 위한 복합 인덱스입니다.활성 계정 조회 휴면 계정 목록 조회 등 가장 빈번한 쿼리 패턴을 커버합니다. 탈퇴 여부(acct_delete_at)와 함께 사용되어 효율적인 필터링을 제공합니다. |
| idx_file_id (file_id) | 파일 테이블과의 조인 성능을 최적화합니다. 프로필 이미지를 포함한 사용자 정보 조회 시 사용되며 특정 파일을 참조하는 사용자를 역으로 찾을 때도 활용됩니다. |
| idx_create_at (acctount_create_at) | 가입 날짜 기준 조회를 최적화합니다. 특정 기간 신규 가입자 통계, 일별/월별 가입 추이 분석 등에 사용됩니다. |
| idx_last_login (account_last_login_at) | 마지막 로그인 기준 조회를 최적화합니다. 휴면 계정 판단 배치 작업, 활동 사용자 분석, 이탈 위험 사용자 파악 등에 활용됩니다. 배치 작업에서 1년 이상 미로그인 계정을 찾을 때 필수적입니다(`account_last_login_at < DATE_SUB(NOW(), INTERVAL 1 YEAR)`). NULL 값도 인덱스에 포함되어 "한 번도 로그인하지 않은 계정" 조회도 최적화됩니다. |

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
- 이 테이블은 **"어떤 사용자가 어느 OAuth 제공자와 연동되었는가"**만 기록하며, 인증 메타데이터는 저장하지 않습니다.
- 보안성 향상: DB 탈취 시에도 OAuth 인증 정보는 노출되지 않습니다.

### 연동 해제 지원 (Soft Unlink)

- `oauth_unliked_at` (오타 수정 필요: unliked → unlinked)을 통해 연동 해제 시점을 기록합니다.
- 완전 삭제 대신 Soft Unlink 방식으로 연동 이력을 보존하여 재연동 시 빠른 복구와 감사 추적을 지원합니다.
- 연동 해제 후 재연동 시 기존 레코드를 재활성화(`oauth_unliked_at = NULL`)할 수 있습니다.

### 최소한의 컬럼으로 단순화

- OAuth 프로필 정보(이메일, 이름, 프로필 이미지 등)는 USER_ACCT 테이블에서 통합 관리합니다.
- 이 테이블은 순수하게 "연동 관계"만 관리하여 중복 데이터를 최소화하고 정합성을 유지합니다.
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

| 항목 | 설명                                                                                                                                                                                                               |
| --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| oauth_id | OAuth 연동을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다.한 사용자가 여러 OAuth 제공자를 연동할 경우 각각 별도의 oauth_id를 가집니다.                                                                                                      |
| acct_id | 이 OAuth 연동이 속한 계정의 ID입니다. USER_ACCT 테이블을 참조하는 외래 키(FK)로 계정 삭제 시 연동 정보도 함께 삭제가 필요합니다. 한 사용자가 여러 OAuth를 연동할 수 있으므로 NOT NULL이지만 UNIQUE는 아닙니다.                                                                       |
| oauth_provider_nm | **OAuth 제공자의 이름**입니다. 현재는 'KAKAO'만 사용하며 향후 'GOOGLE', 'NAVER', 'GITHUB' 등으로 확장됩니다. 대문자로 통일하여 저장하며 Application에서 Enum으로 관리할 수 있습니다. 최대 30자로 대부분의 OAuth 제공자 이름을 수용 가능합니다.                                           |
| oauth_provider_user_id | **OAuth 제공자가 부여한 고유 사용자 식별자**입니다. Google의 경우 'sub' 클레임 값, Kakao는 'id' 값이 저장됩니다. 제공자마다 형식이 다르므로 VARCHAR(255)로 충분한 공간을 확보했습니다. 이 값으로 OAuth 로그인 시 기존 연동을 찾아 USER_ACCT와 매핑합니다.                                       |
| oauth_connected_at | **OAuth를 최초로 연동한 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 어떤 OAuth를 추가했는지 추적할 수 있으며 연동 순서를 파악하는 데 활용됩니다. 재연동 시에도 이 값은 변경되지 않고 최초 연동 시각을 유지합니다.                                                 |
| oauth_last_login_at | **이 OAuth 제공자를 통해 마지막으로 로그인한 일시**입니다. NULL 허용이며 OAuth 로그인 성공 시마다 현재 시각으로 업데이트됩니다. 사용자가 여러 OAuth를 연동한 경우 어느 경로를 주로 사용하는지 분석할 수 있습니다.                                                                              |
| oauth_unlinked_at | **OAuth 연동을 해제한 일시**입니다. 기본값은 NULL이며 연동 해제 시 현재 시각이 저장됩니다. Soft Unlink 방식으로 물리적 삭제 대신 논리적 연동 해제를 구현하여 연동 이력을 보존합니다. 재연동 시 이 값을 NULL로 되돌려 기존 레코드를 재활성화할 수 있습니다. NULL이 아닌 경우 연동 해제 상태로 간주되어 해당 OAuth로 로그인이 불가능합니다. |

## 인덱스

| 항목 | 설명                                                                                                                                                                   |
| --- |----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PRIMARY KEY (oauth_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다.                                                                                                       |
| UNIQUE KEY uk_oauth_provider_user (oauth_provider_nm, oauth_provider_user_id) | **OAuth 제공자별 사용자 중복 연동 방지**를 위한 복합 유니크 인덱스입니다. 같은 제공자의 같은 사용자 ID로 여러 번 연동되는 것을 방지합니다.  OAuth 로그인 시 기존 연동을 찾는 가장 중요한 조회 경로입니다. 예: ('KAKAO', '123456789')는 하나만 존재 가능합니다. |
| idx_acct_id (acct_id) | 계정별 OAuth 연동 조회를 최적화합니다. 특정 사용자가 어떤 OAuth를 연동했는지 확인하거나 계정 삭제 시 관련 연동을 찾을 때 사용됩니다.                                                                                    |
| idx_provider (oauth_provider_nm) | 제공자별 연동 현황 조회를 최적화합니다. Kakao 사용자 수, Google 사용자 수 등 통계 분석에 활용됩니다.                                                                                                     |
| idx_last_login (oauth_last_login_at) | 마지막 로그인 시점 기준 조회를 최적화합니다. 제공자별 활성 사용자 분석, 장기 미사용 OAuth 연동 파악 등에 사용됩니다.                                                                                               |
| idx_unlinked (oauth_unlinked_at) | 연동 해제 상태 필터링을 최적화합니다. 활성 연동과 해제된 연동을 빠르게 구분합니다.                                                                                                                      |
| idx_acct_provider (acct_id, oauth_provider_nm) | **계정별 특정 제공자 연동 확인**을 위한 복합 인덱스입니다. "이 사용자가 Kakao를 연동했는가?" 같은 쿼리를 최적화합니다. 연동 상태 확인, 추가 연동 가능 여부 판단 등에 활용됩니다.                                                         |
| idx_acct_active (acct_id, oauth_unlinked_at) | **계정의 활성 연동 조회**를 위한 복합 인덱스입니다. 특정 사용자의 현재 활성화된 OAuth 목록을 빠르게 조회합니다. 프로필 페이지에서 "연동된 계정" 목록 표시 등에 사용됩니다. |

# USER_OAUTH_REFRESH 테이블

- RTR (Refresh Token Rotation) 구현의 핵심 테이블
- Refresh Token의 생명주기와 사용 이력을 추적하여 보안 위협(토큰 재사용)을 실시간 탐지

## 설계 배경 및 핵심 결정 사항

### 보안: 토큰 해시 저장

- **평문 토큰을 절대 DB에 저장하지 않는다.** DB 탈취 시 모든 토큰이 노출되는 치명적 보안 위험을 방지하기 위해 SHA-256 해시값만 저장한다.
    - salt 고려 필요
- 일방향 해시 함수 특성상 DB에서 역산이 불가능하므로, 탈취된 해시값으로는 실제 토큰을 생성할 수 없다.
- 클라이언트에서 받은 토큰을 해싱한 후 DB의 `token_hash`와 비교하여 검증한다.

### RTR 메커니즘: Family 기반 토큰 체인

- `family_id`를 통해 같은 로그인 세션에서 발급된 모든 토큰을 하나의 체인으로 관리한다.
- 토큰 갱신 시마다 새 토큰을 발급하고 이전 토큰은 `used=TRUE`로 표시하여 1회만 사용 가능하도록 제한한다.
- 이미 사용된 토큰(`used=TRUE`)이 재사용되면 **Reuse Detection**이 발동되어 해당 Family 전체를 무효화함으로써 공격을 차단한다.

### 성능 최적화: acct_id 비정규화

- `acct_id`를 `USER_OAUTH_RTR_FAMILY`를 거치지 않고 직접 참조하여 토큰 검증 시 JOIN 횟수를 줄인다 (2번 JOIN → 1번 JOIN).
- 사용자별 활성 토큰 조회, 특정 사용자의 모든 토큰 무효화 등 빈번한 쿼리의 성능을 크게 향상시킨다.
- 데이터 중복이 발생하지만 `acct_id`는 불변 속성이므로 업데이트 이상이 발생하지 않으며, 성능 이득이 중복의 단점을 상회한다.

### 감사 추적 및 보안 분석

- `used_at`, `create_at`을 통해 토큰의 전체 생명주기를 추적하고 비정상적인 사용 패턴을 탐지한다.
- 토큰이 발급 후 몇 초 이내에 사용되는 경우 자동화된 공격으로 의심할 수 있다.
- `expires_at`으로 공격 윈도우를 제한하며, 만료된 토큰은 배치 작업으로 정리한다.

### 데이터 정리 전략

- `used=TRUE`인 토큰은 감사 로그 목적으로 일정 기간(예: 30일) 보관 후 삭제한다.
- `expires_at` 기준으로 만료된 토큰을 주기적으로 정리하여 테이블 크기를 관리한다.

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Refresh Token 인조 식별자 | refresh_id | BIGINT | USER_OAUTH_REFRESH | Y | - | Y | - | AUTO_INCREMENT |
| 토큰 해시값 | token_hash | VARCHAR(64) | USER_OAUTH_REFRESH | Y | - | - | - | UNIQUE, SHA-256 해시 저장 |
| Token Family ID | family_id | BIGINT | USER_OAUTH_RTR_FAMILY | Y | - | - | Y |  |
| 계정 ID (비정규화) | acct_id | BIGINT | USER_ACCT | Y | - | - | Y |  |
| 사용 여부 | used | BOOLEAN | USER_OAUTH_REFRESH | Y | FALSE | - | - |  |
| 사용 일시 | used_at | TIMESTAMP | USER_OAUTH_REFRESH | N | NULL | - | - |  |
| 만료 일시 | expires_at | TIMESTAMP | USER_OAUTH_REFRESH | Y | - | - | - |  |
| 생성 일시 | create_at | TIMESTAMP | USER_OAUTH_REFRESH | Y | CURRENT_TIMESTAMP | - | - |  |

### 컬럼 설명

| 항목 | 설명                                                                                                                                                                                                                                                                               |
| --- |----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| refresh_id | Refresh Token을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 토큰 체인의 각 단계를 구분하고 감사 로그에서 특정 토큰을 참조할 때 사용됩니다.                                                                                                                                                                     |
| token_hash | **보안 필수**: 클라이언트에 발급한 Refresh Token의 SHA-256 해시값입니다. 평문 토큰을 절대 저장하지 않으며, DB 탈취 시에도 원본 토큰을 알아낼 수 없습니다. 64자 고정 길이로 UNIQUE 제약이 있어 중복 발급을 방지합니다.  클라이언트로부터 받은 토큰을 해싱한 후 이 컬럼과 비교하여 검증합니다.                                                                                            |
| family_id | 이 토큰이 속한 Token Family의 ID입니다. RTR의 핵심으로, 같은 로그인 세션에서 발급된 모든 토큰이 동일한 Family에 속합니다. 재사용 방지 시 이 Family ID를 기준으로 모든 관련 토큰을 무효화합니다.  Family가 삭제되면 CASCADE로 토큰도 함께 삭제가 필요합니다                                                                                                           |
| acct_id | 이 토큰의 소유자인 계정 ID입니다. **비정규화 설계**로 `USER_OAUTH_RTR_FAMILY`를 거치지 않고 직접 계정을 참조합니다. 토큰 검증 시 JOIN 횟수를 줄여 성능을 향상시키고 사용자별 토큰 조회/무효화를 빠르게 처리합니다.  계정 삭제 시 CASCADE로 토큰도 함께 삭제가 필요합니다.                                                                                                     |
| used | **RTR의 핵심**: 이 토큰이 사용되었는지 여부를 나타냅니다. 기본값은 FALSE이며 토큰 갱신 시 TRUE로 변경됩니다. `used=TRUE`인 토큰이 재사용되면 재사용 방지가 발동되어 보안 위협을 감지하고 Family 전체를 무효화합니다.  토큰은 1회만 사용 가능하며 이를 통해 탈취된 토큰의 재사용을 즉시 차단합니다.                                                                                          |
| used_at | 토큰이 사용된 정확한 일시를 기록합니다. `used=FALSE`인 경우 NULL이며, `used=TRUE`로 변경될 때 현재 시각이 저장됩니다. 감사 추적 보안 분석(비정상적으로 빠른 사용 패턴 탐지), 사용자 행동 패턴 분석에 활용됩니다. `create_at`과의 차이를 계산하여 토큰의 실제 수명을 파악할 수 있습니다.                                                                                             |
| expires_at | 토큰의 만료 일시입니다. 이 시각 이후에는 토큰을 사용할 수 없습니다. 보안상 필수적으로 공격 윈도우를 제한하며 만료된 토큰은 배치 작업으로 자동 정리됩니다. NOT NULL로 모든 토큰이 반드시 만료 시간을 가지도록 강제합니다. |
| create_at | 토큰이 생성된 일시입니다. 기본값으로 현재 시각이 자동 설정됩니다. 토큰 체인의 순서를 추적하고 Family 내에서 토큰 발급 이력을 시간순으로 조회할 때 사용됩니다.  감사 로그 타임라인 구성, 시간대별 토큰 발급 패턴 분석에도 활용됩니다.                                                                                                                                          |

### 인덱스

| 항목 | 설명                                                                                                                                                                                                                       |
| --- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PRIMARY KEY (refresh_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다.                                                                                                                                                           |
| UNIQUE KEY (token_hash) | 토큰 해시의 고유성을 보장합니다. 동일한 토큰이 중복 저장되는 것을 방지하며 토큰 검증 시 가장 빈번하게 사용되는 조회 경로입니다. VARCHAR(64) 문자열 인덱스이므로 빠른 조회를 위해 UNIQUE 제약과 함께 인덱스가 자동 생성됩니다.                                                                                  |
| idx_family_id (family_id) | Family별 토큰 체인 조회를 최적화합니다. 특정 Family의 모든 토큰을 시간순으로 조회하거나 Family 무효화 시 관련 토큰을 찾을 때 사용됩니다.                                                                                                                                  |
| idx_acct_id (acct_id) | 계정별 토큰 조회를 최적화합니다. 특정 사용자의 모든 토큰 조회, 사용자별 토큰 무효화 등에 사용됩니다.                                                                                                                                                               |
| idx_used (used) | 사용 여부 기준 조회를 최적화합니다. 미사용 토큰 조회, 사용된 토큰 정리 배치 등에 활용됩니다.                                                                                                                                                                   |
| idx_expires_at (expires_at) | 만료 시간 기준 조회를 최적화합니다. 만료된 토큰 필터링, 배치 정리 작업에서 사용됩니다.                                                                                                                                                                       |
| idx_family_create (family_id, create_at DESC) | Family 내 토큰을 생성 시간 역순으로 조회할 때 사용됩니다. 토큰 체인의 최신 토큰을 빠르게 찾거나 발급 이력을 시간순으로 추적할 때 최적화됩니다.                                                                                                                                    |
| idx_cleanup (expires_at, used) | 배치 정리 작업 전용 인덱스입니다. 만료되고 사용된 토큰을 효율적으로 찾아 삭제할 때 사용됩니다. 대량 삭제 시 성능을 크게 향상시킵니다.                                                                                                                                            |
| idx_acct_unused (acct_id, used, expires_at) | **가장 빈번한 쿼리 패턴 최적화**: 특정 사용자의 미사용 활성 토큰을 조회할 때 사용됩니다. 세 컬럼이 모두 WHERE 절에 사용되므로 복합 인덱스로 최적의 성능을 제공합니다. 토큰 검증 사용자 세션 관리 등 핵심 기능에서 활용됩니다. |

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

- `device_info` (User-Agent): 사용자에게 "어떤 기기에서 로그인했는지" 알림 제공
- `client_ip`: 의심스러운 위치에서의 접근 탐지
- 보안 알림: "Windows에서 Chrome 브라우저로 서울에서 로그인했습니다"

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
| Family UUID | family_uuid | VARCHAR(36) | USER_OAUTH_RTR_FAMILY | Y | - | - | - | UNIQUE, UUID v4 형식 |
| 계정 식별자 | acct_id | BIGINT | USER_ACCT | Y | - | - | Y |  |
| 디바이스 정보 | family_device_info | VARCHAR(1000) | USER_OAUTH_RTR_FAMILY | N | NULL | - | - |  |
| 클라이언트 IP | family_client_ip | VARCHAR(45) | USER_OAUTH_RTR_FAMILY | N | NULL | - | - |  |
| 생성일시 | family_create_at | TIMESTAMP | USER_OAUTH_RTR_FAMILY | Y | CURRENT_TIMESTAMP | - | - |  |
| 마지막 사용일시 | family_last_used_at | TIMESTAMP | USER_OAUTH_RTR_FAMILY | Y | CURRENT_TIMESTAMP | - | - |  |
| 만료일시 | family_expires_at | TIMESTAMP | USER_OAUTH_RTR_FAMILY | Y | - | - | - |  |
| 무효화 여부 | family_revoked | BOOLEAN | USER_OAUTH_RTR_FAMILY | Y | FALSE | - | - |  |
| 무효화 일시 | family_revoked_at | TIMESTAMP | USER_OAUTH_RTR_FAMILY | N | NULL | - | - |  |
| 무효화 사유 | family_revoked_reason | VARCHAR(100) | USER_OAUTH_RTR_FAMILY | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| family_id | Token Family를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. USER_OAUTH_REFRESH 테이블에서 이 ID를 외래 키로 참조하여 토큰 체인을 구성합니다. 내부 시스템에서만 사용되며 외부에 노출되지 않습니다. |
| family_uuid | **전역 고유 식별자**로 UUID v4 형식(36자)입니다. 외부 API 응답이나 클라이언트에게 Family를 식별할 때 사용됩니다. family_id와 달리 추측이 불가능하여 보안성이 높으며, 분산 시스템에서도 충돌 없이 고유성을 보장합니다. UNIQUE 제약으로 중복 생성을 방지합니다. 예: "550e8400-e29b-41d4-a716-446655440000" |
| acct_id | 이 Family가 속한 계정의 ID입니다. USER_ACCT 테이블을 참조하는 외래 키(FK)로 계정 삭제 시 Family도 함께 삭제가 필요합니다. 한 사용자가 여러 디바이스에서 로그인하면 동일한 acct_id를 가진 여러 Family가 생성됩니다. |
| family_device_info | **디바이스 정보 (User-Agent)**를 저장합니다. 로그인한 브라우저와 운영체제를 식별할 수 있으며, 보안 알림 시 "Chrome on Windows"처럼 사용자에게 표시됩니다. 최대 1000자로 긴 User-Agent 문자열을 수용할 수 있습니다. NULL 허용이지만 보안 강화를 위해 저장을 권장합니다. 예: "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" |
| family_client_ip | **클라이언트 IP 주소**입니다. IPv4(예: "192.168.1.100")와 IPv6(예: "2001:0db8:85a3::8a2e:0370:7334") 모두 저장 가능하도록 VARCHAR(45)로 설정했습니다. 의심스러운 지역에서의 접근 탐지, 보안 알림에 활용됩니다. NULL 허용이지만 보안 강화를 위해 저장을 권장합니다. |
| family_create_at | **Family 생성 일시**입니다. 로그인한 시각을 의미하며 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. Family의 수명을 계산하거나 언제 어디서 로그인했는지 추적하는 데 사용됩니다. NOT NULL로 모든 Family가 생성 시각을 가지도록 강제합니다. |
| family_last_used_at | **마지막 사용 일시**입니다. 이 Family에 속한 토큰이 갱신될 때마다 자동으로 현재 시각으로 갱신됩니다(ON UPDATE CURRENT_TIMESTAMP). 장기 미사용 세션을 파악하거나 활성 세션과 휴면 세션을 구분하는 기준이 됩니다. 보안 대시보드에서 "마지막 활동: 2시간 전"처럼 표시할 수 있습니다. |
| family_expires_at | **Family의 최대 수명**입니다. 일반적으로 생성 시점으로부터 30일 후로 설정됩니다. 개별 Refresh Token의 만료(보통 7일)와는 별개로 Family 자체의 절대적 만료 시각입니다. 이 시각 이후에는 Family에 속한 모든 토큰이 무효화됩니다. 장기간 유지되는 세션을 제한하여 보안을 강화합니다. NOT NULL로 모든 Family가 만료 시각을 가지도록 강제합니다. |
| family_revoked | **무효화 여부 플래그**입니다. 기본값은 FALSE이며 TRUE로 설정되면 이 Family에 속한 모든 토큰이 즉시 무효화됩니다. Reuse Detection 발동, 사용자 로그아웃, 관리자 강제 로그아웃 등 다양한 사유로 설정될 수 있습니다. revoked=TRUE인 Family의 토큰으로는 갱신이 불가능하며, 재로그인이 필요합니다. |
| family_revoked_at | **무효화된 정확한 시각**입니다. revoked=FALSE인 경우 NULL이며 revoked=TRUE로 변경될 때 현재 시각이 저장됩니다. 언제 어떤 이유로 세션이 종료되었는지 추적하는 감사 로그 역할을 합니다. 보안 분석 시 "어제 오후 3시에 의심스러운 활동으로 인해 강제 로그아웃됨"처럼 활용할 수 있습니다. |
| family_revoked_reason | **무효화 사유**를 나타내는 코드입니다. 가능한 값: `REUSE_DETECTED`(토큰 재사용 감지), `USER_LOGOUT`(사용자 로그아웃), `EXPIRED`(만료), `ADMIN_ACTION`(관리자 조치), `SECURITY_BREACH`(보안 위반) 등. Application에서 Enum으로 관리하며, 보안 이벤트 분석, 사용자 알림, 감사 로그에 활용됩니다. 예: "보안 위협이 감지되어 모든 디바이스에서 로그아웃되었습니다." |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (family_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. USER_OAUTH_REFRESH 테이블에서 이 키를 참조하여 토큰 체인을 조회할 때 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_family_uuid (family_uuid) | Family UUID의 고유성을 보장하는 인덱스입니다. 외부 API에서 UUID로 Family를 조회할 때 사용되며, UUID 중복 생성을 방지합니다. 예: GET /api/sessions/{family_uuid} |
| idx_acct_id (acct_id) | 계정별 Family 조회를 최적화합니다. 특정 사용자의 모든 활성 세션(디바이스)을 조회하거나, 계정 삭제 시 관련 Family를 찾을 때 사용됩니다. |
| idx_revoked (family_revoked) | 무효화 상태 기준 조회를 최적화합니다. 활성 Family(`revoked=FALSE`)만 필터링하거나, 무효화된 Family를 배치 정리할 때 사용됩니다. |
| idx_expires_at (family_expires_at) | 만료 시간 기준 조회를 최적화합니다. 만료된 Family를 찾아 정리하는 배치 작업에서 사용됩니다. |
| idx_last_used (family_last_used_at) | 마지막 사용 시각 기준 조회를 최적화합니다. 장기 미사용 세션을 파악하거나, 활성도가 낮은 Family를 찾을 때 사용됩니다. |
| idx_acct_active (acct_id, family_revoked, family_expires_at) | **사용자의 활성 세션 조회 전용 복합 인덱스**입니다. 가장 빈번한 쿼리 패턴인 "특정 사용자의 현재 유효한 Family 목록"을 최적화합니다. WHERE acct_id=? AND revoked=FALSE AND expires_at > NOW() 형태의 쿼리에서 세 컬럼 모두 인덱스를 활용하여 최고 성능을 제공합니다. 프로필 페이지의 "활성 기기" 목록 표시 등에 사용됩니다. |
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
| 생성 일시 | tag_create_at | TIMESTAMP | HASHTAG | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정 일시 | tag_update_at | TIMESTAMP | HASHTAG | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| tag_id | 해시태그를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 중간 테이블(QUES_HASHTAG, ANS_HASHTAG, PRJ_HASHTAG)에서 이 ID를 외래 키로 참조하여 N:M 관계를 구성합니다. |
| tag_nm | **해시태그의 이름**입니다. 기술 스택 이름을 저장하며, 예: "Java", "Spring Boot", "React", "PostgreSQL". 최대 100자까지 가능하며(약 30글자 한글), UNIQUE 제약으로 중복 태그를 방지합니다. 대소문자 구분을 위해 케이스를 통일하여 저장하는 것을 권장합니다 (예: "React", "react" 중 하나로 통일). 검색 시 자주 사용되므로 인덱스가 필수입니다. |
| tag_desc | **해당 태그가 어떤 의미인지 상세 설명**입니다. 예: "Java" → "객체지향 프로그래밍 언어, 엔터프라이즈 애플리케이션 개발에 널리 사용". 최대 255자까지 가능하며(약 80글자 한글), NULL 허용으로 선택적 입력이 가능합니다. 사용자에게 태그 추천 시 도움말로 표시하거나, 검색 품질 향상을 위해 활용할 수 있습니다. |
| use_yn | **사용 여부 플래그**입니다. 기본값은 TRUE이며, FALSE로 설정하면 비활성 태그로 간주됩니다. 완전히 삭제하지 않고 숨기고 싶을 때 사용합니다 (Soft Disable). 예: 더 이상 사용하지 않는 구버전 기술 스택 (AngularJS → Angular로 통합). 비활성 태그는 새로운 태깅에서 제외되지만, 기존 태깅은 유지됩니다. |
| tag_create_at | **태그 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 언제 어떤 기술 스택이 추가되었는지 추적할 수 있으며, 최신 트렌드 기술 파악에 활용할 수 있습니다. NOT NULL로 모든 태그가 생성 시각을 가지도록 강제합니다. |
| tag_update_at | **태그 수정 일시**입니다. 태그 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 태그 설명, 카테고리, 정렬 순서 등이 변경될 때마다 기록되어 변경 이력 추적에 활용할 수 있습니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (tag_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 중간 테이블에서 이 키를 참조하여 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_tag_nm (tag_nm) | **태그 이름의 고유성을 보장**하는 인덱스입니다. 중복 태그 생성을 방지하며, 태그 이름으로 조회하는 가장 빈번한 쿼리 패턴을 최적화합니다. 예: "Spring Boot" 태그가 이미 존재하는지 확인, 태그 이름으로 태그 ID 조회 등. |
| idx_use (use_yn) | 사용 여부 기준 필터링을 최적화합니다. 활성 태그(`use_yn=TRUE`)만 조회하거나, 비활성 태그 목록을 관리할 때 사용됩니다. |
| idx_create (tag_create_at) | 생성 시각 기준 조회를 최적화합니다. 최신 추가 태그 목록, 특정 기간 추가된 태그 통계 등에 활용됩니다. |
| FULLTEXT INDEX ft_tag_nm (tag_nm) | **태그 이름 전문 검색**을 위한 인덱스입니다. 사용자가 "Spring"을 입력하면 "Spring Boot", "Spring Framework", "Spring Security" 등을 빠르게 찾아줍니다. LIKE '%Spring%'보다 훨씬 빠른 성능을 제공합니다. |
| FULLTEXT INDEX ft_tag_desc (tag_desc) | 태그 설명 전문 검색을 위한 인덱스입니다. 태그 이름뿐 아니라 설명에 포함된 키워드로도 검색할 수 있습니다. 예: "객체지향" 검색 시 "Java", "C++" 등이 태그 설명을 통해 검색됩니다. |

# HASHTAG N:M 매핑 테이블

## 기준 엔티티

- 해시태그와 다른 엔티티(질문, 답변, 프로젝트) 간의 N:M 관계를 관리하는 중간 테이블 그룹
- 기술 스택 태그를 통한 검색, 필터링, 추천의 핵심 구조

## 설계 배경 및 핵심 결정 사항

### N:M 관계의 필요성

- **한 질문/답변/프로젝트에 여러 해시태그**, **한 해시태그가 여러 질문/답변/프로젝트에 사용**되는 다대다 관계를 구현합니다.
- 중간 테이블 없이는 N:M 관계를 정규화된 형태로 표현할 수 없습니다.
- 예시:
    - 질문 "Spring Boot와 JPA를 활용한 API 설계 방법은?" → "Spring Boot", "JPA", "API" 태그
    - 답변에서 "React", "TypeScript" 언급 → "React", "TypeScript" 태그
    - 프로젝트 "E-commerce 플랫폼" → "Spring Boot", "React", "MySQL", "Docker" 태그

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
- 예: "Spring Boot" 태그로 관련 질문 검색
- `idx_tag` 인덱스로 역방향 조회 성능 최적화

## QUESTION_HASHTAG 테이블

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
| idx_tag (tag_id) | 태그별 질문 조회(역방향)를 최적화합니다. 특정 태그가 달린 모든 질문을 검색할 때 사용되며, 외래 키 인덱스로도 기능합니다. 예: "Spring Boot" 태그가 달린 모든 질문 검색. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 태깅된 질문, 특정 기간 태깅 통계 등에 사용됩니다. |

## ANSWER_HASHTAG 테이블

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
| idx_tag (tag_id) | 태그별 답변 조회(역방향)를 최적화합니다. 특정 태그가 달린 모든 답변을 검색할 때 사용되며, 외래 키 인덱스로도 기능합니다. 예: "React" 태그가 달린 모든 답변 검색. |
| idx_created (created_at) | 생성 시각 기준 조회를 최적화합니다. 최근 태깅된 답변, 특정 기간 태깅 통계 등에 사용됩니다. |

## PRJ_HASHTAG 테이블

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
| idx_tag (tag_id) | 태그별 프로젝트 조회(역방향)를 최적화합니다. 특정 태그가 달린 모든 프로젝트를 검색할 때 사용되며, 외래 키 인덱스로도 기능합니다. 예: "Docker" 태그가 달린 모든 프로젝트 검색. |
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
    - Salt 고려 필요
- 사용자가 같은 파일을 여러 번 업로드해도 물리적으로는 1개만 저장하고, FILE 레코드만 별도 생성할 수 있습니다.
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

- `file_delete_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 파일 삭제 후 일정 기간(예: 7일) 동안 복구 가능하도록 유예 기간 제공
- 실제 파일 삭제는 배치 작업으로 처리하여 실수로 인한 데이터 손실 방지

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 파일 인조 식별자 | file_id | BIGINT | FILE | Y | - | Y | - | AUTO_INCREMENT |
| 원본 파일명 | original_name | VARCHAR(500) | FILE | Y | - | - | - |  |
| 저장 파일명 | stored_name | VARCHAR(500) | FILE | Y | - | - | - |  |
| 파일 경로 | file_path | VARCHAR(1000) | FILE | Y | - | - | - |  |
| 파일 확장자 | file_ext | VARCHAR(20) | FILE | Y | - | - | - |  |
| 파일 크기 | file_size | BIGINT | FILE | Y | - | - | - |  |
| 파일 해시 | file_hash | CHAR(64) | FILE | N | NULL | - | - |  |
| MIME 타입 | mime_type | VARCHAR(100) | FILE | Y | - | - | - |  |
| 저장소 타입 | storage_type | VARCHAR(20) | FILE | Y | 'LOCAL' | - | - |  |
| 파일 URL | file_url | VARCHAR(2000) | FILE | N | NULL | - | - |  |
| 생성일시 | file_create_at | TIMESTAMP | FILE | Y | CURRENT_TIMESTAMP | - | - |  |
| 삭제일시 | file_delete_at | TIMESTAMP | FILE | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| file_id | 파일을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. USER_ACCOUNT, USER_PRJ 등 여러 테이블에서 외래 키로 참조하여 파일을 연결합니다. |
| original_name | **사용자가 업로드한 원본 파일명**입니다. 예: "면접 준비자료.pdf", "프로필사진.jpg". 최대 500자까지 저장 가능하며, 한글, 이모지, 특수문자 등 모든 문자를 지원합니다. 파일 다운로드 시 이 이름으로 제공하여 사용자 경험을 향상시킵니다. NOT NULL로 모든 파일이 원본 이름을 가지도록 강제합니다. |
| stored_name | **서버에 실제로 저장된 파일명**입니다. UUID 기반으로 생성되어 충돌을 방지합니다. 예: "a3c5e7f9-4b2d-4e1a-9f3c-1234567890ab.pdf". 파일시스템 호환성 문제를 방지하고, 파일명으로 경로를 추측할 수 없어 보안에 유리합니다. 최대 500자까지 저장 가능하며, NOT NULL로 필수 입력을 강제합니다. |
| file_path | **파일의 전체 저장 경로**입니다. 저장소 타입에 따라 다른 형식을 가집니다. LOCAL: "/uploads/2025/01/profile/a3c5e7f9.jpg", S3: "s3://my-bucket/prod/2025/01/profile/a3c5e7f9.jpg". 최대 1000자까지 저장 가능하며, 파일 접근 및 관리에 사용됩니다. NOT NULL로 모든 파일이 경로를 가지도록 강제합니다. |
| file_ext | **파일 확장자**입니다. 점(.)을 제외한 확장자만 저장합니다. 예: "jpg", "pdf", "png". 대소문자는 소문자로 통일하여 저장하는 것을 권장합니다. 최대 20자까지 가능하며, 파일 타입 검증 및 필터링에 사용됩니다. NOT NULL로 모든 파일이 확장자를 가지도록 강제합니다. |
| file_size | **파일 크기 (바이트 단위)**입니다. BIGINT 타입으로 최대 9 exabytes까지 저장 가능합니다 (실제로는 몇 GB 이내). 사용자별 용량 제한, 전체 스토리지 사용량 통계 등에 활용됩니다. NOT NULL로 모든 파일이 크기 정보를 가지도록 강제합니다. |
| file_hash | **파일의 SHA-256 해시값 (64자)**입니다. 파일 내용의 무결성 검증 및 중복 파일 탐지에 사용됩니다. NULL 허용이지만, 중복 방지를 위해 저장을 권장합니다. 동일한 파일을 여러 사용자가 업로드해도 file_hash로 중복을 감지하여 물리적으로는 1개만 저장할 수 있습니다. CHAR(64)로 고정 길이를 사용하여 인덱스 성능을 최적화합니다. |
| mime_type | **파일의 MIME 타입 (Content-Type)**입니다. 예: "image/jpeg", "application/pdf", "video/mp4". HTTP 응답 시 Content-Type 헤더로 사용되며, 브라우저가 파일을 올바르게 처리할 수 있도록 합니다. 최대 100자까지 가능하며, 파일 업로드 시 검증 및 보안 체크에 활용됩니다. NOT NULL로 모든 파일이 MIME 타입을 가지도록 강제합니다. |
| storage_type | **파일이 저장된 저장소 타입**입니다. 가능한 값: "LOCAL" (로컬 파일시스템), "S3" (AWS S3), "CLOUDFRONT" (AWS CloudFront CDN), "GCS" (Google Cloud Storage). 기본값은 LOCAL이며, 저장소별로 다른 접근 방법 및 URL 생성 로직을 적용합니다. 저장소 마이그레이션 시 이 값을 업데이트하여 관리할 수 있습니다. NOT NULL로 모든 파일이 저장소 타입을 가지도록 강제합니다. |
| file_url | **파일에 접근할 수 있는 전체 URL**입니다. LOCAL: "[http://localhost:8080/files/a3c5e7f9.jpg](http://localhost:8080/files/a3c5e7f9.jpg)", S3: "[https://s3.amazonaws.com/bucket/a3c5e7f9.jpg](https://s3.amazonaws.com/bucket/a3c5e7f9.jpg)", CDN: "[https://cdn.example.com/a3c5e7f9.jpg](https://cdn.example.com/a3c5e7f9.jpg)". 최대 2000자까지 가능하며, NULL 허용으로 URL이 동적으로 생성되는 경우 비워둘 수 있습니다. 사용자에게 파일을 제공할 때 이 URL을 사용합니다. |
| file_create_at | **파일이 업로드된 시각**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 파일 생성 이력, 오래된 파일 정리, 통계 분석 등에 활용됩니다. NOT NULL로 모든 파일이 생성 시각을 가지도록 강제합니다. |
| file_delete_at | **파일이 삭제된 시각**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 복구 가능성을 유지합니다. 배치 작업으로 일정 기간 (예: 7일) 경과 후 실제 파일 삭제 및 레코드 삭제를 처리합니다. NULL이 아닌 레코드는 삭제된 파일로 간주되어 접근이 차단됩니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (file_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 다른 테이블에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| idx_stored_name (stored_name) | 저장된 파일명으로 조회를 최적화합니다. 파일 접근 요청 시 stored_name으로 FILE 레코드를 찾을 때 사용됩니다. 파일 다운로드, 접근 권한 검증 등에서 빈번하게 사용되는 조회 패턴입니다. |
| idx_hash (file_hash) | 파일 해시로 중복 검사를 최적화합니다. 파일 업로드 전 동일한 파일이 이미 존재하는지 빠르게 확인할 수 있습니다. NULL 값도 인덱스에 포함되지만 실제 중복 체크는 NOT NULL 해시만 사용합니다. |
| idx_deleted (file_delete_at) | 삭제 상태 기준 필터링을 최적화합니다. 활성 파일(`file_delete_at IS NULL`)과 삭제된 파일을 빠르게 구분합니다. 배치 정리 작업에서 삭제 대상 파일을 찾을 때 사용됩니다. |
| idx_created (file_create_at) | 생성 시각 기준 조회를 최적화합니다. 최근 업로드 파일 조회, 특정 기간 업로드 통계 등에 사용됩니다. |
| idx_storage (storage_type) | 저장소 타입별 조회를 최적화합니다. S3로 마이그레이션 대상 파일 찾기, 저장소별 용량 통계 등에 활용됩니다. |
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
    - CS 카테고리: "DATA_STRUCTURE", "ALGORITHM", "NETWORK", "DATABASE", "OS"
    - SYSTEM_DESIGN 카테고리: "ARCHITECTURE", "SCALABILITY", "PERFORMANCE", "RELIABILITY"
    - PROJECT 카테고리: "TECHNICAL_CHALLENGE", "TEAM_COLLABORATION", "PROBLEM_SOLVING"

### 질문 내용 길이

- `question_content`는 VARCHAR(200)으로 설계되어 **200자**까지 저장 가능합니다.
- 면접 질문은 일반적으로 간결하게 작성되므로 충분한 길이입니다.
- 예시:
    - "HTTP와 HTTPS의 차이점을 설명해주세요." (20자)
    - "대용량 트래픽을 처리하기 위한 시스템 설계 전략을 설명해주세요." (35자)
    - "프로젝트에서 가장 어려웠던 기술적 문제와 해결 방법을 설명해주세요." (38자)

### 사용 여부 관리

- `use_yn`으로 질문의 활성화/비활성화를 관리합니다.
- 비활성 질문은 새로운 답변 작성에서 제외되지만, 기존 답변 데이터는 유지됩니다.
- 완전 삭제 대신 Soft Disable 방식으로 이력 보존:
    - 예: 더 이상 트렌드에 맞지 않는 질문을 비활성화하되, 과거 답변은 유지

### Soft Delete 방식

- `question_delete_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 질문 삭제 후에도 기존 답변 데이터와의 관계를 유지할 수 있습니다.
- 실제 데이터 삭제는 배치 작업으로 일정 기간 경과 후 처리합니다.

### 질문 수정 이력 추적

- `question_create_at`: 질문 최초 등록 시각
- `question_update_at`: 질문 내용 수정 시각 (ON UPDATE CURRENT_TIMESTAMP)
- 질문 내용이나 카테고리가 변경되었을 때 추적 가능합니다.

### 해시태그 연결 (N:M)

- QUESTION_HASHTAG 중간 테이블을 통해 기술 스택 태그와 연결됩니다.
- 한 질문에 여러 태그, 한 태그가 여러 질문에 사용 가능합니다.
- 예: "Spring Boot의 Auto Configuration 원리를 설명하세요" → "Spring Boot", "Java" 태그

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 질문 인조 식별자 | question_id | BIGINT | QUESTION | Y | - | Y | - | AUTO_INCREMENT |
| 질문 내용 | question_content | VARCHAR(200) | QUESTION | Y | - | - | - |  |
| 질문 유형 코드 | question_type_cd | VARCHAR(50) | QUESTION | Y | - | - | - |  |
| 질문 카테고리 | question_ctg | VARCHAR(50) | QUESTION_CATEGORY | Y | - | - | Y | ON DELETE RESTRICT |
| 사용 여부 | use_yn | BOOLEAN | QUESTION | Y | TRUE | - | - |  |
| 생성일시 | question_create_at | TIMESTAMP | QUESTION | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | question_update_at | TIMESTAMP | QUESTION | N | - | - | - |  |
| 삭제일시 | question_delete_at | TIMESTAMP | QUESTION | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| question_id | 질문을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. ANS, QUESTION_HASHTAG, QUESTION_HIER 등 여러 테이블에서 외래 키로 참조하여 질문과 연결됩니다. |
| question_content | **면접 질문의 내용**입니다. 예: "HTTP와 HTTPS의 차이점을 설명해주세요", "대규모 트래픽을 처리하는 시스템 설계 방법은?", "프로젝트에서 가장 어려웠던 기술적 문제는?". 최대 200자까지 가능하며 면접 질문은 간결하게 작성되므로 충분한 길이입니다. NOT NULL로 모든 질문이 내용을 가지도록 강제합니다. 전문 검색(FULLTEXT INDEX)을 통해 키워드 기반 질문 검색을 지원할 수 있습니다. |
| question_type_cd | **질문의 세부 유형 코드**입니다. 카테고리 내에서 더 세밀한 분류를 제공합니다. 가능한 값 예시: CS 카테고리 - "DATA_STRUCTURE", "ALGORITHM", "NETWORK", "DATABASE", "OS"; SYSTEM_DESIGN 카테고리 - "ARCHITECTURE", "SCALABILITY", "PERFORMANCE"; PROJECT 카테고리 - "TECHNICAL_CHALLENGE", "TEAM_COLLABORATION". 최대 50자까지 가능하며, Application에서 Enum으로 관리할 수 있습니다. NOT NULL로 모든 질문이 유형을 가지도록 강제합니다. |
| question_ctg | **질문의 카테고리 코드**입니다. QUESTION_CATEGORY 테이블을 참조하는 외래 키(FK)로, 카테고리 코드를 저장합니다. 예: "CS", "SYSTEM_DESIGN", "PROJECT". 최대 50자까지 가능하며, QUESTION_CATEGORY 테이블에 존재하는 카테고리만 참조할 수 있습니다. 카테고리 추가/수정 시 QUESTION_CATEGORY 테이블만 업데이트하면 되므로 재배포 없이 운영 가능합니다. NOT NULL로 모든 질문이 카테고리를 가지도록 강제합니다. ON DELETE RESTRICT로 사용 중인 카테고리는 삭제 불가능하여 데이터 무결성을 보장합니다. |
| use_yn | **사용 여부 플래그**입니다. 기본값은 TRUE이며 FALSE로 설정하면 비활성 질문으로 간주됩니다. 완전히 삭제하지 않고 숨기고 싶을 때 사용합니다 (Soft Disable). 예: 더 이상 트렌드에 맞지 않는 질문 (예: Flash 관련 질문)을 비활성화하되 과거 답변은 유지. 비활성 질문은 새로운 답변 작성에서 제외되지만 기존 ANSWER 데이터는 그대로 유지됩니다. NOT NULL로 모든 질문이 사용 여부 상태를 가지도록 강제합니다. |
| question_create_at | **질문 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 질문이 언제 등록되었는지 추적할 수 있으며 최신 질문 조회, 질문 등록 추이 분석 등에 활용합니다. NOT NULL로 모든 질문이 생성 시각을 가지도록 강제합니다. |
| question_update_at | **질문 수정 일시**입니다. 질문 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 질문 내용, 카테고리, 유형 등이 변경될 때마다 기록되어 변경 이력 추적에 활용할 수 있습니다. NOT NULL로 모든 질문이 수정 시각을 가지도록 강제합니다. |
| question_delete_at | **질문 삭제 일시**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 기존 답변 데이터와의 관계를 유지합니다. 배치 작업으로 일정 기간 (예: 30일) 경과 후 실제 삭제를 처리합니다. NULL이 아닌 레코드는 삭제된 질문으로 간주되어 새로운 답변 작성이 불가능합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (question_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 답변, 해시태그 등 다른 테이블에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| idx_type (question_type_cd) | 질문 유형별 조회를 최적화합니다. 특정 유형의 질문만 필터링할 때 사용됩니다. 예: "ALGORITHM" 유형 질문만 조회. |
| idx_ctg (question_ctg) | 카테고리별 조회를 최적화합니다. 특정 카테고리의 질문을 그룹화할 때 사용되며, 가장 빈번한 조회 패턴 중 하나입니다. 외래 키 인덱스로도 기능하여 QUESTION_CATEGORY와의 조인 성능을 향상시킵니다. |
| idx_use (use_yn, question_delete_at) | **활성 질문 필터링 전용 복합 인덱스**입니다. 가장 빈번한 쿼리 패턴인 "사용 중이고 삭제되지 않은 질문"을 최적화합니다. WHERE use_yn=TRUE AND question_delete_at IS NULL 형태의 쿼리에서 두 컬럼 모두 인덱스를 활용합니다. |
| idx_type_ctg_use (question_type_cd, question_ctg, use_yn) | **유형+카테고리+사용여부 조합 조회 전용 복합 인덱스**입니다. 특정 카테고리의 특정 유형인 활성 질문을 조회하는 쿼리를 최적화합니다. 예: CS 카테고리의 ALGORITHM 유형인 활성 질문 조회. 세 컬럼이 모두 WHERE 절에 사용될 때 최적의 성능을 제공합니다. |
| idx_created (question_create_at) | 생성 시각 기준 조회를 최적화합니다. 최신 질문 조회, 특정 기간 등록된 질문 통계 등에 사용됩니다. ORDER BY question_create_at DESC 쿼리에서 인덱스 역순 스캔으로 빠른 정렬을 제공합니다. |
| FULLTEXT INDEX ft_content (question_content) | **질문 내용 전문 검색**을 위한 인덱스입니다. 사용자가 키워드로 질문을 검색할 때 사용됩니다. 예: "HTTP" 검색 시 내용에 "HTTP"가 포함된 모든 질문 검색. LIKE '%keyword%'보다 훨씬 빠른 성능을 제공하며, 자연어 검색을 지원합니다. |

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
    - CS: "Computer Science 기초 이론 및 알고리즘"
    - SYSTEM_DESIGN: "시스템 설계 및 아키텍처 관련 질문"
    - PROJECT: "개인 프로젝트 경험 및 문제 해결 관련 질문"

### Application과의 연동

- DB를 진실의 원천(Source of Truth)으로 관리
- Application 시작 시 카테고리 목록을 로드하여 캐싱
- Enum을 선택적으로 병행 사용 가능:
    - 타입 안정성 및 IDE 자동완성
    - DB 데이터와 정합성 검증

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 카테고리 코드 | question_ctg | VARCHAR(50) | QUESTION_CATEGORY | Y | - | Y | - |  |
| 카테고리 설명 | description | VARCHAR(255) | QUESTION_CATEGORY | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| question_ctg | **카테고리를 식별하는 코드**입니다. 기본 키(PK)로 사용되며, 의미 있는 영문 대문자 코드로 구성합니다. 예: "CS", "SYSTEM_DESIGN", "PROJECT". 최대 50자까지 가능하며, 일반적으로 10~20자 이내의 간결한 코드를 사용합니다. QUESTION 테이블에서 외래 키로 참조하므로 한 번 생성된 코드는 변경하지 않는 것을 권장합니다. NOT NULL로 모든 카테고리가 코드를 가지도록 강제하며, 공백이나 특수문자 대신 언더스코어(_)를 사용합니다. |
| description | **카테고리의 상세 설명**입니다. 해당 카테고리가 어떤 유형의 질문을 포함하는지 설명합니다. 예: CS → "Computer Science 기초 이론, 자료구조, 알고리즘, 네트워크, OS 등". 최대 255자까지 가능하며 (한글 약 85자), NULL 허용으로 선택적 입력이 가능합니다. 사용자에게 카테고리 선택 가이드를 제공하거나, 관리자 페이지에서 카테고리를 이해하는 데 활용됩니다. |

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
        - AI 생성은 빈번하지만 트리 구조 자체 변경은 드뭄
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
| 질문 트리 인조 식별자 | question_tree_id | BIGINT | QUESTION_HIER | Y | - | Y | - | AUTO_INCREMENT |
| 질문 식별자 | question_id | BIGINT | QUESTION | Y | - | - | Y |  |
| Left 번호 | lft_no | INT | QUESTION_HIER | Y | - | - | - |  |
| Right 번호 | rgt_no | INT | QUESTION_HIER | Y | - | - | - |  |
| 깊이 번호 | depth_no | INT | QUESTION_HIER | Y | - | - | - |  |
| 정렬 순서 | ord_no | INT | QUESTION_HIER | Y | 1 | - | - |  |
| 생성일시 | create_at | TIMESTAMP | QUESTION_HIER | Y | CURRENT_TIMESTAMP | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| question_tree_id | 질문 트리 노드를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 같은 질문이 여러 트리 구조에 포함될 수 있도록 question_id와 별도로 관리합니다. |
| question_id | 이 노드가 나타내는 질문의 ID입니다. QUESTION 테이블을 참조하는 외래 키(FK)로 질문 삭제 시 계층 구조도 함께 삭제가 필요합니다. NOT NULL로 모든 노드가 실제 질문을 참조하도록 강제합니다. |
| lft_no | **Nested Sets 모델의 Left 값**입니다. INT 타입으로 노드의 왼쪽 경계를 나타냅니다. 부모의 Left < 자식의 Left 관계를 유지하며, 서브트리 조회의 핵심 값입니다. 루트 노드는 1부터 시작하며, NOT NULL로 모든 노드가 Left 값을 가지도록 강제합니다. Left/Right 값으로 전체 트리를 1번의 쿼리로 조회 가능합니다. |
| rgt_no | **Nested Sets 모델의 Right 값**입니다. INT 타입으로 노드의 오른쪽 경계를 나타냅니다. 자식의 Right < 부모의 Right 관계를 유지하며 리프 노드의 경우 Right = Left + 1입니다. 서브트리 크기는 (Right - Left - 1) / 2로 계산할 수 있습니다. NOT NULL로 모든 노드가 Right 값을 가지도록 강제합니다. |
| depth_no | **노드의 계층 깊이**입니다. INT 타입으로 루트 노드는 1, 1차 꼬리 질문은 2, 2차 꼬리 질문은 3과 같이 증가합니다. 최대 20까지 허용되며 이를 초과하는 깊이는 생성을 방지합니다. UI에서 들여쓰기 렌더링 시 활용되며 (예: depth * 20px), 특정 깊이의 노드만 조회할 때 사용합니다. NOT NULL로 모든 노드가 깊이 정보를 가지도록 강제합니다. |
| ord_no | **같은 부모 아래 형제 노드의 정렬 순서**입니다. INT 타입으로 기본값은 1이며 형제 노드 간 표시 순서를 결정합니다. AI가 여러 꼬리 질문을 생성할 때 순서를 지정할 수 있으며 1부터 시작하여 순차 증가합니다. NOT NULL로 모든 노드가 순서 값을 가지도록 강제합니다. |
| create_at | **노드가 트리에 추가된 시각**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. AI가 언제 꼬리 질문을 생성했는지 추적할 수 있으며 노드 추가 이력 및 트리 구축 시간 분석에 활용됩니다. NOT NULL로 모든 노드가 생성 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (question_tree_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 개별 노드를 식별하고 조회할 때 사용됩니다. |
| UNIQUE KEY uk_question (question_id) | 한 질문이 트리에 중복으로 포함되는 것을 방지하는 유니크 인덱스입니다. 같은 질문은 하나의 노드로만 존재하도록 강제하며, question_id로 노드를 빠르게 찾을 수 있습니다. |
| idx_lft_rgt (lft_no, rgt_no) | **Nested Sets 조회 전용 복합 인덱스**입니다. 서브트리 조회의 핵심 인덱스로, WHERE lft_no > ? AND rgt_no < ? 형태의 쿼리를 최적화합니다. 전체 트리 또는 특정 노드의 모든 자손을 1번의 쿼리로 조회할 때 필수적입니다. |
| idx_depth (depth_no) | 깊이별 노드 조회를 최적화합니다. 특정 깊이의 모든 노드를 조회하거나, 최대 깊이를 계산할 때 사용됩니다. 루트 노드만 조회 (depth=1), 1차 꼬리 질문만 조회 (depth=2) 등의 쿼리에 활용됩니다. |
| idx_created (create_at) | 생성 시각 기준 조회를 최적화합니다. 최근 추가된 노드 조회, AI 생성 이력 추적, 특정 기간 트리 변경 통계 등에 사용됩니다. |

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
- 최신 답변 조회 시 `create_at DESC` 정렬로 처리합니다.
- 향후 확장 가능:
    - `version` 컬럼 추가
    - `parent_answer_id` 컬럼으로 수정 이력 체인 구성

### 평가 지표와의 N:M 관계

- ANSWER_METRIC 중간 테이블을 통해 평가 지표별 점수를 저장합니다.
- 한 답변에 여러 지표 점수 (논리성, 명확성, 깊이 등)
- AI 피드백 생성 시 각 지표별 점수도 함께 저장됩니다.

### 타임스탬프 관리

- `created_at`: 답변 최초 작성 시각
- `updated_at`: 답변 수정 시각 (ON UPDATE CURRENT_TIMESTAMP)
- `deleted_at`: Soft Delete (답변 삭제 시)
- 답변 작성 소요 시간 추적 가능 (시작 시각은 별도 관리 필요)

### Soft Delete 방식

- `deleted_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 사용자가 실수로 답변을 삭제한 경우 복구 가능
- 삭제된 답변도 학습 통계 분석에는 포함 가능 (선택적)

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 답변 인조 식별자 | answer_id | BIGINT | ANSWER | Y | - | Y | - | AUTO_INCREMENT |
| 질문 식별자 | question_id | BIGINT | QUESTION | Y | - | - | Y | ON DELETE CASCADE |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y | ON DELETE CASCADE |
| 답변 내용 | answer_content | TEXT | ANSWER | N | NULL | - | - |  |
| AI 피드백 | answer_ai_feedback | TEXT | ANSWER | N | NULL | - | - |  |
| 생성일시 | created_at | TIMESTAMP | ANSWER | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | ANSWER | N | - | - | - | ON UPDATE CURRENT_TIMESTAMP |
| 삭제일시 | deleted_at | TIMESTAMP | ANSWER | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| answer_id | 답변을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. ANSWER_METRIC, ANSWER_HASHTAG 등 여러 테이블에서 외래 키로 참조하여 답변과 연결됩니다. |
| question_id | 이 답변이 작성된 질문의 ID입니다. QUESTION 테이블을 참조하는 외래 키(FK)로, ON DELETE CASCADE 설정으로 질문 삭제 시 해당 답변도 함께 삭제됩니다. NOT NULL로 모든 답변이 질문을 참조하도록 강제합니다. 같은 질문에 대한 여러 답변을 조회하거나 질문별 답변 통계를 집계할 때 사용됩니다. |
| account_id | 이 답변을 작성한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로, ON DELETE CASCADE 설정으로 계정 삭제 시 해당 답변도 함께 삭제됩니다. NOT NULL로 모든 답변이 작성자를 가지도록 강제합니다. 사용자별 답변 이력, 학습 진도, 성장 추적 등에 활용됩니다. |
| answer_content | **사용자가 작성한 답변 내용**입니다. TEXT 타입으로 최대 65,535 bytes 까지 저장 가능합니다. 면접 답변은 길이 제한 없이 자유롭게 작성할 수 있으며 실제 길이 제한은 Application 레벨에서 관리합니다. NULL 허용으로 임시 저장(초안) 기능을 지원할 수 있으며 나중에 내용을 채워 넣을 수 있습니다. |
| answer_ai_feedback | **AI가 생성한 피드백 텍스트**입니다. TEXT 타입으로 평가 지표별 점수와 개선 제안을 포함합니다. 예: "논리성(85점): 답변의 흐름이 명확합니다. 명확성(80점): 전문 용어 설명을 추가하면 좋겠습니다." NULL 허용으로 피드백 생성 전 또는 생성 실패 시에도 답변을 저장할 수 있습니다. AI 피드백은 비동기로 생성되어 나중에 업데이트될 수 있습니다. |
| created_at | **답변 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 답변을 작성했는지 추적할 수 있으며, 답변 작성 이력, 학습 활동 패턴 분석 등에 활용됩니다. NOT NULL로 모든 답변이 생성 시각을 가지도록 강제합니다. |
| updated_at | **답변 수정 일시**입니다. 답변 내용이나 AI 피드백이 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 답변 수정 이력, AI 피드백 생성 시각 추적 등에 활용됩니다. NOT NULL로 모든 답변이 수정 시각을 가지도록 강제합니다. |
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

# ANSWER_METRIC 테이블

## 기준 엔티티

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

- `metric_score`는 INT 타입으로 0~100 범위의 점수를 저장합니다.
- 100점 만점 체계 선택 이유:
    - 직관적이고 이해하기 쉬움
    - 백분율(%)로 즉시 변환 가능
    - UI에서 프로그레스 바, 차트 등으로 시각화 용이
- CHECK 제약으로 범위 검증 (0 ≤ score ≤ 100)

### NOT NULL 점수

- `metric_score`는 NOT NULL로 설계합니다.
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

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 답변 식별자 | answer_id | BIGINT | ANSWER | Y | - | Y | Y |  |
| 평가 지표 식별자 | metric_id | BIGINT | METRIC | Y | - | Y | Y |  |
| 평가 점수 | metric_score | INT | ANSWER_METRIC | Y | - | - | - |  |
| 생성일시 | created_at | TIMESTAMP | ANSWER_METRIC | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | updated_at | TIMESTAMP | ANSWER_METRIC | N | - | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| answer_id | 평가 대상 답변의 ID입니다. ANSWER 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 첫 번째 구성 요소입니다. ON DELETE CASCADE로 답변 삭제 시 평가 점수도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 평가가 답변을 참조하도록 강제합니다. |
| metric_id | 평가 지표의 ID입니다. METRIC 테이블을 참조하는 외래 키(FK)이며, 복합 기본 키의 두 번째 구성 요소입니다. ON DELETE CASCADE로 지표 삭제 시 관련 평가 점수도 자동 삭제되도록 구현이 필요합니다. NOT NULL로 모든 평가가 지표를 참조하도록 강제하며, 같은 답변-지표 조합의 중복을 자동으로 방지합니다. |
| metric_score | **평가 점수 (0-100점)**입니다. INT 타입으로 해당 답변이 특정 지표에서 받은 점수를 나타냅니다. 0점(매우 부족)부터 100점(매우 우수)까지 범위를 가지며, CHECK 제약으로 범위를 강제합니다. NOT NULL로 평가 완료된 지표만 레코드로 생성되도록 합니다. 예: 논리성 85점, 명확성 80점. UI에서 프로그레스 바, 레이더 차트 등으로 시각화됩니다. |
| created_at | 평가 점수가 생성된 일시입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. AI 피드백 생성 시점을 추적하며, 평가 소요 시간 분석 등에 활용됩니다. NOT NULL로 모든 평가가 생성 시각을 가지도록 강제합니다. |
| updated_at | 평가 점수가 수정된 일시입니다. 점수가 변경될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 재평가 이력, 평가 수정 추적 등에 활용되며, AI 모델 업데이트 후 재평가 시점을 파악할 수 있습니다. NOT NULL로 모든 평가가 수정 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (answer_id, metric_id) | 복합 기본 키로 클러스터드 인덱스입니다. 답변별 모든 지표 점수를 조회할 때 최적화되며, 같은 답변-지표 조합의 중복을 자동으로 방지합니다. |
| idx_metric (metric_id) | 지표별 점수 조회(역방향)를 최적화합니다. 특정 지표의 전체 평균 점수, 지표별 점수 분포 통계 등을 계산할 때 사용되며, 외래 키 인덱스로도 기능합니다. 예: "논리성" 지표의 평균 점수 계산. |
| idx_score (metric_score) | 점수 기준 정렬 및 필터링을 최적화합니다. 고득점 답변 조회, 낮은 점수 답변 찾기, 점수 구간별 통계 등에 사용됩니다. ORDER BY metric_score DESC 쿼리에서 빠른 정렬을 제공합니다. |
| idx_answer_score (answer_id, metric_score) | **답변별 점수 기준 조회 전용 복합 인덱스**입니다. 특정 답변의 모든 지표를 점수 순으로 정렬하거나, 답변의 평균 점수를 계산할 때 최적화됩니다. WHERE answer_id=? ORDER BY metric_score DESC 형태의 쿼리에 활용됩니다. |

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
    - 예: "유창성" 지표를 더 이상 사용하지 않지만 과거 평가 데이터는 유지

### 지표명 길이 제한

- 평가 지표명은 간결하게 유지: "논리성", "명확성", "깊이" 등
- 상세한 설명은 `metric_desc`(255자)에 저장합니다.

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 평가 지표 인조 식별자 | metric_id | BIGINT | METRIC | Y | - | Y | - | AUTO_INCREMENT |
| 지표 이름 | metric_nm | VARCHAR(30) | METRIC | Y | - | - | - | UNIQUE, 지표명 |
| 지표 설명 | metric_desc | VARCHAR(255) | METRIC | N | NULL | - | - | 지표 상세 설명 |
| 사용 여부 | use_yn | BOOLEAN | METRIC | Y | TRUE | - | - | 활성/비활성 |
| 생성일시 | create_at | TIMESTAMP | METRIC | Y | CURRENT_TIMESTAMP | - | - | 지표 추가 시각 |
| 수정일시 | update_at | TIMESTAMP | METRIC | N | - | - | - | ON UPDATE CURRENT_TIMESTAMP |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| metric_id | 평가 지표를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. ANS_METRIC 테이블에서 이 ID를 외래 키로 참조하여 답변에 지표별 점수를 부여합니다. |
| metric_nm | **평가 지표의 이름**입니다. 예: "논리성", "명확성", "깊이", "구체성", "일관성". 최대 30자까지 가능하며(한글 약 10자), UNIQUE 제약으로 중복 지표명을 방지합니다. 간결하고 명확한 이름을 사용하며, 상세한 설명은 metric_desc에 저장합니다. NOT NULL로 모든 지표가 이름을 가지도록 강제합니다. |
| metric_desc | **해당 지표가 무엇을 평가하는지 상세 설명**입니다. 예: "논리성" → "답변의 논리적 구조와 흐름, 주장과 근거의 연결성을 평가". 최대 255자까지 가능하며(한글 약 80자), NULL 허용으로 선택적 입력이 가능합니다. AI 피드백 생성 시 지표 설명을 참고하거나, 사용자에게 평가 기준을 안내할 때 활용합니다. |
| use_yn | **사용 여부 플래그**입니다. 기본값은 TRUE이며, FALSE로 설정하면 비활성 지표로 간주됩니다. 완전히 삭제하지 않고 숨기고 싶을 때 사용합니다 (Soft Disable). 예: 더 이상 사용하지 않는 평가 기준을 비활성화하되, 과거 평가 데이터는 유지. 비활성 지표는 새로운 답변 평가에서 제외되지만, 기존 ANS_METRIC 데이터는 그대로 유지됩니다. NOT NULL로 모든 지표가 사용 여부 상태를 가지도록 강제합니다. |
| create_at | **지표 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 언제 어떤 평가 기준이 추가되었는지 추적할 수 있으며, 평가 시스템의 변화 이력을 파악하는 데 활용합니다. NOT NULL로 모든 지표가 생성 시각을 가지도록 강제합니다. |
| update_at | **지표 수정 일시**입니다. 지표 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 지표 이름, 설명, 사용 여부 등이 변경될 때마다 기록되어 변경 이력 추적에 활용할 수 있습니다. NOT NULL로 모든 지표가 수정 시각을 가지도록 강제합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (metric_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. ANS_METRIC 테이블에서 이 키를 참조하여 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_metric_nm (metric_nm) | **지표 이름의 고유성을 보장**하는 인덱스입니다. 중복 지표 생성을 방지하며, 지표 이름으로 조회하는 쿼리 패턴을 최적화합니다. 예: "논리성" 지표가 이미 존재하는지 확인, 지표 이름으로 지표 ID 조회 등. |
| idx_use_yn (use_yn) | 사용 여부 기준 필터링을 최적화합니다. 활성 지표(`use_yn=TRUE`)만 조회하거나, 비활성 지표 목록을 관리할 때 사용됩니다. 가장 빈번한 쿼리 패턴인 "사용 중인 지표만 조회"를 최적화합니다. |
| idx_created (create_at) | 생성 시각 기준 조회를 최적화합니다. 지표 추가 이력, 특정 기간 추가된 지표 등을 조회할 때 사용됩니다. |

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
    - 예: "백엔드 프로젝트 모음", "풀스택 프로젝트", "팀 프로젝트" 등

### 아키텍처 다이어그램 파일 연결

- `arch_file_id`를 통해 FILE 테이블을 참조하여 아키텍처 다이어그램을 연결합니다.
- 시스템 설계 면접 대비용으로 프로젝트 구조를 시각적으로 표현
- NULL 허용으로 다이어그램이 없는 프로젝트도 저장 가능
- ON DELETE SET NULL로 파일 삭제 시에도 프로젝트 정보는 유지

### 프로젝트명 길이: VARCHAR(500)

- UTF-8mb4 기준으로 이모지 포함 시에도 안전한 저장 보장
- Application 레벨에서 실제 150자 제한 적용 권장
- 예시: "Spring Boot와 React를 활용한 실시간 채팅 E-commerce 플랫폼"

### 성과/업적 텍스트: TEXT 타입

- `achv_txt`는 TEXT 타입으로 프로젝트 성과, 기술적 도전, 해결 과정 등을 상세히 기록합니다.
- VARCHAR 대신 TEXT를 선택한 이유:
    - 프로젝트 성과 설명은 길이 제한 없이 자유롭게 작성
    - 면접 시 말할 내용을 상세히 준비 가능
    - TEXT는 최대 65,535 bytes 저장 가능
- NULL 허용으로 작성 중인 프로젝트도 등록 가능

### 사용 여부 관리

- `use_yn`으로 프로젝트 활성화/비활성화를 관리합니다.
- 포트폴리오에 노출할 프로젝트 선택적으로 관리 가능
- 완성되지 않은 프로젝트는 비활성화하여 임시 저장
- Soft Disable 방식으로 이력 보존

### Soft Delete 방식

- `prj_delete_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 실수로 삭제한 프로젝트 복구 가능
- 삭제된 프로젝트도 통계 분석에는 포함 가능 (선택적)
- 배치 작업으로 일정 기간 경과 후 실제 삭제

### 프로젝트 수정 이력 추적

- `prj_create_at`: 프로젝트 최초 등록 시각
- `prj_update_at`: 프로젝트 정보 수정 시각 (ON UPDATE CURRENT_TIMESTAMP)
- 프로젝트 작성 및 업데이트 패턴 분석 가능

### 해시태그를 통한 기술 스택 관리

- PRJ_HASHTAG 중간 테이블을 통해 프로젝트 기술 스택을 태깅합니다.
- 한 프로젝트에 여러 기술 태그 (Spring Boot, React, MySQL, Docker 등)
- 기술 스택 기반 프로젝트 검색 및 필터링 지원

### 포트폴리오 없는 프로젝트 방지

- `ptf_id`는 NOT NULL로 설계하여 모든 프로젝트가 반드시 포트폴리오에 속하도록 강제합니다.
- 고아 프로젝트 방지 및 체계적인 관리 보장
- 프로젝트 등록 시 기본 포트폴리오 자동 생성 또는 선택 필수

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 프로젝트 인조 식별자 | prj_id | BIGINT | USER_PRJ | Y | - | Y | - | AUTO_INCREMENT |
| 포트폴리오 식별자 | ptf_id | BIGINT | USER_PTF | Y | - | - | Y |  |
| 아키텍처 파일 식별자 | arch_file_id | BIGINT | FILE | N | NULL | - | Y | ON DELETE SET NULL |
| 프로젝트명 | prj_nm | VARCHAR(500) | USER_PRJ | Y | - | - | - |  |
| 성과/업적 텍스트 | achv_txt | TEXT | USER_PRJ | N | NULL | - | - |  |
| 사용 여부 | use_yn | BOOLEAN | USER_PRJ | Y | TRUE | - | - |  |
| 생성일시 | prj_create_at | TIMESTAMP | USER_PRJ | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | prj_update_at | TIMESTAMP | USER_PRJ | N | - | - | - |  |
| 삭제일시 | prj_delete_at | TIMESTAMP | USER_PRJ | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| prj_id | 프로젝트를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. PRJ_HASHTAG 등 다른 테이블에서 외래 키로 참조하여 프로젝트와 연결됩니다. |
| ptf_id | 이 프로젝트가 속한 포트폴리오의 ID입니다. USER_PTF 테이블을 참조하는 외래 키(FK)로 포트폴리오 삭제 시 프로젝트도 함께 삭제가 필요합니다. NOT NULL로 모든 프로젝트가 반드시 포트폴리오에 속하도록 강제하여 고아 프로젝트를 방지합니다. |
| arch_file_id | 프로젝트의 아키텍처 다이어그램 파일 ID입니다. FILE 테이블을 참조하는 외래 키(FK)로, NULL 허용으로 다이어그램이 없는 프로젝트도 저장 가능합니다. ON DELETE SET NULL로 파일 삭제 시에도 프로젝트 정보는 유지됩니다. 시스템 설계 면접 대비용으로 프로젝트 구조를 시각적으로 표현할 수 있습니다. |
| prj_nm | **프로젝트 이름**입니다. VARCHAR(500)으로 최대 500바이트까지 저장 가능하지만, Application에서 150자 이내로 제한하는 것을 권장합니다. 예: "Spring Boot와 React를 활용한 실시간 채팅 플랫폼". NOT NULL로 모든 프로젝트가 이름을 가지도록 강제합니다. |
| prj_desc | **프로젝트 개요 설명**입니다. TEXT 타입으로 프로젝트의 목적, 주요 기능, 사용 기술 등을 간략히 설명합니다. NULL 허용으로 작성 중인 프로젝트도 등록 가능하며, achv_txt와 구분하여 "무엇을 만들었는가"에 초점을 맞춥니다. |
| achv_txt | **프로젝트 성과 및 기술적 업적**입니다. TEXT 타입으로 프로젝트에서 달성한 성과, 해결한 기술적 문제, 개선 결과 등을 상세히 기록합니다. 예: "Redis Pub/Sub으로 응답 속도 300ms → 50ms 개선", "동시 접속자 1,000명 처리". NULL 허용으로 선택적 입력 가능하며, 면접에서 말할 내용을 미리 정리하는 용도로 활용됩니다. |
| use_yn | **사용 여부 플래그**입니다. 기본값은 TRUE이며, FALSE로 설정하면 비활성 프로젝트로 간주됩니다. 포트폴리오에 노출할 프로젝트를 선택적으로 관리하거나, 작성 중인 프로젝트를 임시로 숨길 수 있습니다. NOT NULL로 모든 프로젝트가 사용 여부 상태를 가지도록 강제합니다. |
| prj_create_at | **프로젝트 등록 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 사용자가 언제 프로젝트를 포트폴리오에 추가했는지 추적할 수 있습니다. NOT NULL로 모든 프로젝트가 생성 시각을 가지도록 강제합니다. |
| prj_update_at | **프로젝트 수정 일시**입니다. 프로젝트 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 프로젝트 내용, 성과, 기술 스택 등이 변경될 때마다 기록되어 업데이트 이력 추적에 활용됩니다. NOT NULL로 모든 프로젝트가 수정 시각을 가지도록 강제합니다. |
| prj_delete_at | **프로젝트 삭제 일시**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 실수로 삭제한 프로젝트를 복구할 수 있습니다. 배치 작업으로 일정 기간 (예: 30일) 경과 후 실제 삭제를 처리합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (prj_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 개별 프로젝트를 조회하고 해시태그와 조인할 때 사용됩니다. |
| idx_arch_file_id (arch_file_id) | 아키텍처 파일별 프로젝트 조회를 최적화합니다. 특정 다이어그램을 참조하는 프로젝트를 찾거나, FILE과의 조인 성능을 향상시킵니다. |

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
- 현재 설계로는 포트폴리오 = "사용자의 프로젝트 모음" 그 자체를 의미합니다.
- 향후 필요 시 확장 가능:
    - `ptf_title`: 포트폴리오 제목
    - `ptf_desc`: 포트폴리오 설명
    - `is_public`: 공개 여부

### 자동 생성 전략

- 사용자 회원가입 시 자동으로 포트폴리오가 생성됩니다.
- 사용자는 포트폴리오 존재를 의식하지 않고 바로 프로젝트를 추가할 수 있습니다.
- Application 레벨에서 첫 프로젝트 등록 시 포트폴리오 자동 생성 처리

### Soft Delete 방식

- `ptf_delete_at`을 통해 물리적 삭제 대신 논리적 삭제를 구현합니다.
- 포트폴리오 삭제 시 포함된 프로젝트는 CASCADE로 함께 삭제됩니다.
- 실수로 삭제한 포트폴리오 복구 가능
- 배치 작업으로 일정 기간 경과 후 실제 삭제

### 타임스탬프 관리

- `ptf_create_at`: 포트폴리오 최초 생성 시각 (회원가입 시)
- `ptf_update_at`: 포트폴리오 정보 수정 시각
- `ptf_delete_at`: 포트폴리오 삭제 시각 (Soft Delete)

### 계정 삭제 시 CASCADE

- `account_id`는 USER_ACCOUNT를 참조하며, ON DELETE CASCADE 설정입니다.
- 사용자 탈퇴 시 포트폴리오 → 프로젝트 → 프로젝트 해시태그 순으로 연쇄 삭제됩니다.
- 데이터 정합성 보장 및 고아 레코드 방지

## 테이블 정의

| 컬럼명 | 컬럼ID | 타입 및 길이 | Domain | Not Null | Default | PK | FK | 제약 조건 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 포트폴리오 인조 식별자 | ptf_id | BIGINT | USER_PTF | Y | - | Y | - | AUTO_INCREMENT |
| 계정 식별자 | account_id | BIGINT | USER_ACCOUNT | Y | - | - | Y | UNIQUE |
| 생성일시 | ptf_create_at | TIMESTAMP | USER_PTF | Y | CURRENT_TIMESTAMP | - | - |  |
| 수정일시 | ptf_update_at | TIMESTAMP | USER_PTF | N | - | - | - |  |
| 삭제일시 | ptf_delete_at | TIMESTAMP | USER_PTF | N | NULL | - | - |  |

## 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| ptf_id | 포트폴리오를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. USER_PRJ 테이블에서 외래 키로 참조하여 프로젝트와 포트폴리오를 연결합니다. |
| account_id | 이 포트폴리오를 소유한 사용자의 ID입니다. USER_ACCOUNT 테이블을 참조하는 외래 키(FK)로, **UNIQUE 제약**을 통해 한 사용자당 1개의 포트폴리오만 생성할 수 있도록 강제합니다. 사용자 탈퇴 시 포트폴리오도 함께 삭제, 연쇄적으로 프로젝트들도 삭제되도록 구현이 필요합니다. NOT NULL로 모든 포트폴리오가 소유자를 가지도록 강제합니다. |
| ptf_create_at | **포트폴리오 생성 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다. 일반적으로 사용자 회원가입 직후 또는 첫 프로젝트 등록 시 자동 생성되므로, 회원가입 시점과 거의 동일합니다. NOT NULL로 모든 포트폴리오가 생성 시각을 가지도록 강제합니다. |
| ptf_update_at | **포트폴리오 수정 일시**입니다. 포트폴리오 정보가 수정될 때마다 자동으로 현재 시각으로 갱신이 필요합니다. 현재 DDL에는 수정 가능한 메타데이터가 없지만 향후 제목/설명 추가 시 수정 이력 추적에 활용됩니다. NOT NULL로 모든 포트폴리오가 수정 시각을 가지도록 강제합니다. |
| ptf_delete_at | **포트폴리오 삭제 일시**입니다. 기본값은 NULL이며, 삭제 시 현재 시각이 저장됩니다. Soft Delete 방식으로 물리적 삭제 대신 논리적 삭제를 구현하여 실수로 삭제한 포트폴리오를 복구할 수 있습니다. 포트폴리오 삭제 시 포함된 프로젝트들은 함께 삭제 처리되도록 구현이 필요합니다. 배치 작업으로 일정 기간 (예: 30일) 경과 후 실제 삭제를 처리합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (ptf_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. USER_PRJ에서 외래 키로 참조 시 빠른 조인을 보장합니다. |
| UNIQUE KEY uk_account (account_id) | **사용자당 1개 포트폴리오 정책을 강제**하는 유니크 인덱스입니다. 같은 사용자가 여러 포트폴리오를 생성하려 할 때 중복 오류를 발생시킵니다. 사용자 ID로 포트폴리오를 조회하는 가장 빈번한 쿼리 패턴을 최적화하며, 외래 키 인덱스로도 기능하여 USER_ACCOUNT와의 조인 성능을 향상시킵니다. |
| idx_deleted (ptf_delete_at) | 삭제 상태 기준 필터링을 최적화합니다. 활성 포트폴리오(`ptf_delete_at IS NULL`)와 삭제된 포트폴리오를 빠르게 구분합니다. 배치 정리 작업에서 삭제 대상 포트폴리오를 찾을 때 사용됩니다. |
| idx_created (ptf_create_at) | 생성 시각 기준 조회를 최적화합니다. 최근 생성된 포트폴리오 조회, 특정 기간 가입 사용자 통계 등에 사용됩니다. |

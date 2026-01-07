ERD
 - [ERD Cloud Link](https://www.erdcloud.com/d/bXiZqs7FNFkdGngFD)

Identifier(ID)    
    - BIGINT
    - 서비스 확장성 고려
    - INT에서 BIGINT 변경 시 비용 높음
        - INT : 최대 값 약 42억(Unsigned)/21억(signed)
        - BIGINT : 최대 값 약 1844경/922경
    - 초기 BIGINT 지정

# USER_ACCT 테이블

## 실체 엔티티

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

- `acct_status_cd`를 NUMBER 타입으로 설계하고 Application에서 Enum으로 관리합니다.
- 계정 상태는 시스템 고정 값(1:활성, 2:휴면, 3:정지, 9:탈퇴)으로 변경 빈도가 낮고 무배포 변경 요구사항이 없습니다.
- Enum 방식의 장점:
    - 타입 안정성 보장 (컴파일 타임 검증)
    - IDE 자동완성 지원
    - 잘못된 상태 코드 입력 방지
- DB에 별도 코드 테이블을 두지 않아 JOIN 없이 빠른 조회가 가능합니다.

### 이메일 인증 확장 대비

- OAuth는 이미 제공자(Kakao)가 이메일을 검증했으므로 별도 인증이 불필요하지만, 일반 로그인 확장 시 `acct_email_verified` 컬럼 추가가 필요합니다.
- 현재 설계에서는 제외했으나, 마이그레이션으로 쉽게 추가 가능합니다.

### 닉네임 길이: 카카오 제약 기준

- Kakao 닉네임 최대 길이인 200자를 기준으로 VARCHAR(600)으로 설계했습니다.
- UTF-8mb4 기준 한글 1글자 = 3바이트이므로, 200글자 × 3바이트 = 600바이트입니다.
- 이모지 등 특수문자 포함 시에도 안전한 저장을 보장합니다.

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 계정 인조 식별자 | acct_id | BIGINT | USER_ACCT | Y |  | Y |  | AUTO_INCREMENT |
| 상태 코드 | acct_status_cd | Number | USER_ACCT | Y |  |  |  |  |
| 파일 식별자 | file_id | BIGINT | FILE | Y |  |  | Y |  |
| 닉네임 | acct_nick_nm | VARCHAR(600) | USER_ACCT | Y |  |  |  |  |
| 생성일자 | acct_create_at | TIMESTAMP | USER_ACCT | Y | CURRENT_TIMESTAMP |  |  |  |
| 삭제일자 | acct_delete_at | TIMESTAMP | USER_ACCT |  |  |  |  |  |

### 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| acct_id | 사용자를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. |
| acct_status_cd | 계정 상태 정보를 나타내는 코드 번호입니다. 
Application에서 Enum으로 관리되며 다음 값을 가집니다: 1(활성), 2(휴면), 3(정지), 9(탈퇴). 
기본값은 1(활성)이며 1년 이상 로그인하지 않으면 자동으로 2(휴면)로 변경됩니다. 
관리자가 부정 사용자를 3(정지)로 설정할 수 있으며 탈퇴 시 9(탈퇴)로 변경됩니다. |
| file_id | 사용자 프로필 이미지의 고유 번호입니다. FILE 테이블을 참조하는 외래 키(FK)로 NULL 허용됩니다. 
NULL인 경우 기본 프로필 이미지를 사용합니다. 
파일 삭제 시 ON DELETE SET NULL로 계정은 유지되며 프로필 이미지만 기본값으로 변경됩니다.  |
| acct_nick_nm | 서비스 내부 닉네임입니다. 카카오 닉네임 크기 제약과 동일한 최대 200글자(UTF-8mb4 기준 600바이트)까지 입력됩니다.
OAuth 로그인 시 Kakao 닉네임으로 초기 설정되며 사용자가 서비스 내에서 변경할 수 있습니다. 
이모지, 특수문자 포함 가능합니다. |
| acct_create_at | 사용자 가입 시각입니다. TIMESTAMP 타입입니다. |
| acct_delete_at | 사용자 탈퇴 시각입니다. 기본값은 NULL입니다. |

### 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (acct_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. 
모든 사용자 조회의 기준이 되며 외래 키 참조 시 빠른 조인을 보장합니다. |
| idx_status (acct_status_cd, acct_delete_at) | **계정 상태 기반 조회 최적화**를 위한 복합 인덱스입니다. 
활성 계정 조회 휴면 계정 목록 조회 등 가장 빈번한 쿼리 패턴을 커버합니다. 
탈퇴 여부(acct_delete_at)와 함께 사용되어 효율적인 필터링을 제공합니다. |
| idx_file_id (file_id) | 파일 테이블과의 조인 성능을 최적화합니다. 
프로필 이미지를 포함한 사용자 정보 조회 시 사용되며 특정 파일을 참조하는 사용자를 역으로 찾을 때도 활용됩니다. |
| idx_created_at (acct_create_at) | 가입 날짜 기준 조회를 최적화합니다. 특정 기간 신규 가입자 통계, 일별/월별 가입 추이 분석 등에 사용됩니다. |

# USER_OAUTH 테이블

## 기준 엔티티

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
- 사용자가 여러 OAuth를 연동한 경우, 어느 경로로 주로 로그인하는지 분석 가능합니다.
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
| oauth_id | OAuth 연동을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다.
한 사용자가 여러 OAuth 제공자를 연동할 경우 각각 별도의 oauth_id를 가집니다. |
| acct_id | 이 OAuth 연동이 속한 계정의 ID입니다.
USER_ACCT 테이블을 참조하는 외래 키(FK)로 계정 삭제 시 연동 정보도 함께 삭제가 필요합니다.
한 사용자가 여러 OAuth를 연동할 수 있으므로 NOT NULL이지만 UNIQUE는 아닙니다. |
| oauth_provider_nm | **OAuth 제공자의 이름**입니다.
현재는 'KAKAO'만 사용하며 향후 'GOOGLE', 'NAVER', 'GITHUB' 등으로 확장됩니다. 
대문자로 통일하여 저장하며 Application에서 Enum으로 관리할 수 있습니다.
최대 30자로 대부분의 OAuth 제공자 이름을 수용 가능합니다. 
 |
| oauth_provider_user_id | **OAuth 제공자가 부여한 고유 사용자 식별자**입니다. 
Google의 경우 'sub' 클레임 값, Kakao는 'id' 값이 저장됩니다.
제공자마다 형식이 다르므로 VARCHAR(255)로 충분한 공간을 확보했습니다.
이 값으로 OAuth 로그인 시 기존 연동을 찾아 USER_ACCT와 매핑합니다. |
| oauth_connected_at | **OAuth를 최초로 연동한 일시**입니다. 기본값으로 현재 시각(CURRENT_TIMESTAMP)이 자동 설정됩니다.
사용자가 언제 어떤 OAuth를 추가했는지 추적할 수 있으며 연동 순서를 파악하는 데 활용됩니다.
재연동 시에도 이 값은 변경되지 않고 최초 연동 시각을 유지합니다. |
| oauth_last_login_at | **이 OAuth 제공자를 통해 마지막으로 로그인한 일시**입니다. NULL 허용이며 OAuth 로그인 성공 시마다 현재 시각으로 업데이트됩니다.
사용자가 여러 OAuth를 연동한 경우 어느 경로를 주로 사용하는지 분석할 수 있습니다. |
| oauth_unlinked_at | **OAuth 연동을 해제한 일시**입니다. 기본값은 NULL이며 연동 해제 시 현재 시각이 저장됩니다.
Soft Unlink 방식으로 물리적 삭제 대신 논리적 연동 해제를 구현하여 연동 이력을 보존합니다.
재연동 시 이 값을 NULL로 되돌려 기존 레코드를 재활성화할 수 있습니다.
NULL이 아닌 경우 연동 해제 상태로 간주되어 해당 OAuth로 로그인이 불가능합니다. |

## 인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (oauth_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. |
| UNIQUE KEY uk_oauth_provider_user (oauth_provider_nm, oauth_provider_user_id) | **OAuth 제공자별 사용자 중복 연동 방지**를 위한 복합 유니크 인덱스입니다. 
같은 제공자의 같은 사용자 ID로 여러 번 연동되는 것을 방지합니다. 
OAuth 로그인 시 기존 연동을 찾는 가장 중요한 조회 경로입니다. 예: ('KAKAO', '123456789')는 하나만 존재 가능합니다. |
| idx_acct_id (acct_id) | 계정별 OAuth 연동 조회를 최적화합니다. 
특정 사용자가 어떤 OAuth를 연동했는지 확인하거나 계정 삭제 시 관련 연동을 찾을 때 사용됩니다. |
| idx_provider (oauth_provider_nm) | 제공자별 연동 현황 조회를 최적화합니다. Kakao 사용자 수, Google 사용자 수 등 통계 분석에 활용됩니다. |
| idx_last_login (oauth_last_login_at) | 마지막 로그인 시점 기준 조회를 최적화합니다. 제공자별 활성 사용자 분석, 장기 미사용 OAuth 연동 파악 등에 사용됩니다. |
| idx_unlinked (oauth_unlinked_at) | 연동 해제 상태 필터링을 최적화합니다. 활성 연동과 해제된 연동을 빠르게 구분합니다. |
| idx_acct_provider (acct_id, oauth_provider_nm) | **계정별 특정 제공자 연동 확인**을 위한 복합 인덱스입니다. 
"이 사용자가 Kakao를 연동했는가?" 같은 쿼리를 최적화합니다. 
연동 상태 확인, 추가 연동 가능 여부 판단 등에 활용됩니다. |
| idx_acct_active (acct_id, oauth_unlinked_at) | **계정의 활성 연동 조회**를 위한 복합 인덱스입니다. 
특정 사용자의 현재 활성화된 OAuth 목록을 빠르게 조회합니다. 
프로필 페이지에서 "연동된 계정" 목록 표시 등에 사용됩니다. |

# USER_OAUTH_REFRESH 테이블

### 기준 엔티티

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

- `used_at`, `created_at`을 통해 토큰의 전체 생명주기를 추적하고 비정상적인 사용 패턴을 탐지한다.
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
| 생성 일시 | created_at | TIMESTAMP | USER_OAUTH_REFRESH | Y | CURRENT_TIMESTAMP | - | - |  |

### 컬럼 설명

| 항목 | 설명 |
| --- | --- |
| refresh_id | Refresh Token을 식별하는 고유 번호입니다.
BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. 토큰 체인의 각 단계를 구분하고 감사 로그에서 특정 토큰을 참조할 때 사용됩니다. |
| token_hash | **보안 필수**: 클라이언트에 발급한 Refresh Token의 SHA-256 해시값입니다. 
평문 토큰을 절대 저장하지 않으며, DB 탈취 시에도 원본 토큰을 알아낼 수 없습니다. 
64자 고정 길이로 UNIQUE 제약이 있어 중복 발급을 방지합니다. 
클라이언트로부터 받은 토큰을 해싱한 후 이 컬럼과 비교하여 검증합니다. |
| family_id | 이 토큰이 속한 Token Family의 ID입니다. 
RTR의 핵심으로, 같은 로그인 세션에서 발급된 모든 토큰이 동일한 Family에 속합니다. 재사용 방지 시 이 Family ID를 기준으로 모든 관련 토큰을 무효화합니다. 
Family가 삭제되면 CASCADE로 토큰도 함께 삭제가 필요합니다 |
| acct_id | 이 토큰의 소유자인 계정 ID입니다. **비정규화 설계**로 `USER_OAUTH_RTR_FAMILY`를 거치지 않고 직접 계정을 참조합니다. 
토큰 검증 시 JOIN 횟수를 줄여 성능을 향상시키고 사용자별 토큰 조회/무효화를 빠르게 처리합니다. 
계정 삭제 시 CASCADE로 토큰도 함께 삭제가 필요합니다. |
| used | **RTR의 핵심**: 이 토큰이 사용되었는지 여부를 나타냅니다. 기본값은 FALSE이며 토큰 갱신 시 TRUE로 변경됩니다.
`used=TRUE`인 토큰이 재사용되면 재사용 방지가 발동되어 보안 위협을 감지하고 Family 전체를 무효화합니다. 
토큰은 1회만 사용 가능하며 이를 통해 탈취된 토큰의 재사용을 즉시 차단합니다. |
| used_at | 토큰이 사용된 정확한 일시를 기록합니다. 
`used=FALSE`인 경우 NULL이며, `used=TRUE`로 변경될 때 현재 시각이 저장됩니다. 
감사 추적 보안 분석(비정상적으로 빠른 사용 패턴 탐지), 사용자 행동 패턴 분석에 활용됩니다.
`created_at`과의 차이를 계산하여 토큰의 실제 수명을 파악할 수 있습니다. |
| expires_at | 토큰의 만료 일시입니다. 이 시각 이후에는 토큰을 사용할 수 없습니다. 
보안상 필수적으로 공격 윈도우를 제한하며 만료된 토큰은 배치 작업으로 자동 정리됩니다. NOT NULL로 모든 토큰이 반드시 만료 시간을 가지도록 강제합니다. |
| created_at | 토큰이 생성된 일시입니다. 기본값으로 현재 시각이 자동 설정됩니다. 
토큰 체인의 순서를 추적하고 Family 내에서 토큰 발급 이력을 시간순으로 조회할 때 사용됩니다. 
감사 로그 타임라인 구성, 시간대별 토큰 발급 패턴 분석에도 활용됩니다. |

인덱스

| 항목 | 설명 |
| --- | --- |
| PRIMARY KEY (refresh_id) | 기본 키로 클러스터드 인덱스입니다. AUTO_INCREMENT와 함께 사용되어 순차적 삽입 성능을 최적화합니다. |
| UNIQUE KEY (token_hash) | 토큰 해시의 고유성을 보장합니다. 
동일한 토큰이 중복 저장되는 것을 방지하며 토큰 검증 시 가장 빈번하게 사용되는 조회 경로입니다. 
VARCHAR(64) 문자열 인덱스이므로 빠른 조회를 위해 UNIQUE 제약과 함께 인덱스가 자동 생성됩니다. |
| idx_family_id (family_id) | Family별 토큰 체인 조회를 최적화합니다. 
특정 Family의 모든 토큰을 시간순으로 조회하거나 Family 무효화 시 관련 토큰을 찾을 때 사용됩니다. |
| idx_acct_id (acct_id) | 계정별 토큰 조회를 최적화합니다. 특정 사용자의 모든 토큰 조회, 사용자별 토큰 무효화 등에 사용됩니다. |
| idx_used (used) | 사용 여부 기준 조회를 최적화합니다. 미사용 토큰 조회, 사용된 토큰 정리 배치 등에 활용됩니다. |
| idx_expires_at (expires_at) | 만료 시간 기준 조회를 최적화합니다. 만료된 토큰 필터링, 배치 정리 작업에서 사용됩니다. |
| idx_family_created (family_id, created_at DESC) | Family 내 토큰을 생성 시간 역순으로 조회할 때 사용됩니다. 
토큰 체인의 최신 토큰을 빠르게 찾거나 발급 이력을 시간순으로 추적할 때 최적화됩니다. |
| idx_cleanup (expires_at, used) | 배치 정리 작업 전용 인덱스입니다. 만료되고 사용된 토큰을 효율적으로 찾아 삭제할 때 사용됩니다. 대량 삭제 시 성능을 크게 향상시킵니다. |
| idx_acct_unused (acct_id, used, expires_at) | **가장 빈번한 쿼리 패턴 최적화**: 특정 사용자의 미사용 활성 토큰을 조회할 때 사용됩니다. 
세 컬럼이 모두 WHERE 절에 사용되므로 복합 인덱스로 최적의 성능을 제공합니다. 토큰 검증 사용자 세션 관리 등 핵심 기능에서 활용됩니다. |
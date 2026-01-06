# 인덱스

### 프로젝트(Project) 테이블

- 복합 인덱스 ( User Id, Potfolio Id )
    - 유저별 프로젝트 현황을 조회하기에 조건의 순서를 생각하여 복합 인덱스로 생성

### 문제(Question) 테이블

- 복합 인덱스( Question Id, Question Category)
    - 유저별 푼 문제를 문제 카테고리별 정렬 조회하는 요구사항 존재하여 인덱스 채택
    - 답변에서 Join으로 문제를 확인하여 Join 순서를 고려하여 복합 인덱스로 지정

### 답변(Answer) 테이블

- 복합 인덱스 ( User Id, Question Id)
    - 유저별 내가 푼 문제의 답변을 확인하는 요구사항 존재하여 인덱스 채택
- 복합 인덱스 ( User Id, Create At)
    - 내가 푼 문제 중 푼 날짜 별로 정렬하여 조회하는 요구사항 존재하여 인덱스 채택

### 꼬리질문 계층(Question Hierarchy) 테이블

- 아직 Nested Sets 구현에 대하여 공부가 부족하여 인덱스는 추후 개인 공부 이후 지정할 예정입니다.

# 테이블 설명(수정 중)
아래 내용을 mark down 형태로 변경해줘

## 유저 도메인

### 유저 테이블

- 실체 엔티티

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 계정 인조 식별자 | acct_id | BIGINT | USER_ACCT | Y |  | Y |  | AUTO_INCREMENT |
| 상태 코드 | status_cd | Number | COMMON_STATUS | Y |  |  | Y |  |
| 파일 식별자 | file_id | BIGINT | FILE | Y |  |  | Y |  |
| 닉네임 | acct_nick_nm | VARCHAR(600) | USER_ACCT | Y |  |  |  |  |
| 생성일자 | acct_create_at | TIMESTAMP | USER_ACCT |  |  |  |  |  |
| 삭제일자 | acct_delete_at | TIMESTAMP | USER_ACCT |  |  |  |  |  |

설명

| 항목 | 설명 |
| --- | --- |
| acct_id | 사용자를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK)입니다. |
| status_cd |  |
| file_id | 사용자 프로필 이미지 고유 번호입니다. BIGINT 타입으로 외래 키(FK)입니다. |
| acct_nick_nm | 카카오 인증 후 사용하는 서비스 내부 닉네임입니다. 최대 200글자까지 입력됩니다. |
| acct_create_at | 사용자 가입 시각입니다. TIMESTAMP 타입입니다. |
| acct_delete_at | 사용자 탈퇴 시각입니다. 기본값은 NULL입니다. |

## 공통 도메인

### 해시 태그 테이블

- 기준 엔티티

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 해시 태그 인조 식별자 | tag_id | BIGINT | HASHTAG | Y |  | Y |  | AUTO_INCREMENT |
| 해시 태그 이름 | tag_nm | VARCHAR(100) | HASHTAG | Y |  |  |  | UNIQUE |
| 태그 상세 설명 | tag_desc | VARCHAR(255) | HASHTAG |  |  |  |  |  |

설명

| 항목 | 설명 |
| --- | --- |
| tag_id | 해시 태그를 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK) 입니다. |
| tag_nm | 해시 태그의 이름입니다. 최대 약 30 글자까지 가능합니다. |
| tag_desc | 해당 태그가 어떤 의미인지 상세 설명입니다. 최대 약 80 글자까지 가능합니다. |

### 메트릭 테이블

- 기준 엔티티

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 메트릭 인조 식별자 | metric_id | BIGINT | METRIC | Y |  | Y |  | AUTO_INCREMENT |
| 메트릭 이름 | metric_nm | VARCHAR(100) | METRIC | Y |  |  |  | UNIQUE |
| 메트릭 상세 설명 | metric_desc | VARCHAR(255) | METRIC |  |  |  |  |  |
| 사용 여부 | use_yn | CHAR(1) | METRIC | Y | ‘Y’ |  |  |  |
| 생성 일자 | create_at | TIMESTAMP | METRIC |  | ‘now()’ |  |  |  |
| 변경 일자 | update_at | TIMESTAMP | METRIC |  |  |  |  |  |

설명

| 항목 | 설명 |
| --- | --- |
| metric_id | 메트릭을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK) 입니다. |
| metric_nm | 메트릭 이름입니다. 최대 약 30 글자까지 가능합니다. |
| metric_desc | 메트릭이 어떤 의미인지 상세 설명입니다. 최대 약 80 글자까지 가능합니다. |
| use_yn | 메트릭의 사용 여부를 확인하는  플래그입니다. 논리적 비활성 처리용입니다. |
| create_at | 메트릭 메타 정보 최초 생성 시간입니다. 날짜와 시간을 포함합니다. |
| update_at | 메트락 메타 정보 최종 수정 시간입니다. 날짜와 시간을 포함합니다. |

### 상태 정보 테이블

- 기준 엔티티

### 파일 테이블

- 실체 엔티티

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 파일 식별자 | file_id | BIGINT | FILE | Y |  | Y |  | AUTO_INCREMENT |
| 상태 코드 | status_cd | INT | COMMON_STATUS | Y |  |  | Y |  |
| 파일 이름 | file_nm | VARCHAR(255) | FILE | Y |  |  |  |  |
| 파일 확장자 | file_ext | VARCHAR(20) | FILE | Y |  |  |  |  |
| 파일 크기(Byte) | file_size | INT | FILE | Y |  |  |  |  |
| 파일 해시값 | file_hash | CHAR(64) | FILE | Y |  |  |  |  |
| 생성일자 | file_create_at | TIMESTAMP | FILE | Y |  |  |  |  |
| 삭제일자 | file_delete_at | TIMESTAMP | FILE | Y |  |  |  |  |

설명

| 항목 | 설명 |
| --- | --- |
| file_id | 파일을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK) 입니다. |
| status_cd | 파일의 상태를 확인하는 코드입니다. 상태 정보는 COMMON_STATUS 테이블 정의에 따라 결정됩니다. |
| file_nm | 확장자를 제외한 원본 파일 이름입니다. 사용자에게 노출되는 사용자 명입니다. |
| file_ext | 파일의 확장자 이름입니다. 파일 유형 판별 및 보안 정책에 활용됩니다. |
| file_size | 파일의 Byte 기준 크기입니다. 용량 제한 및 과금 기준에 사용됩니다. |
| file_hash | 파일의 무결성 검증용 해시 값입니다. (SHA-256) |
| file_create_at | 파일 메타 정보 최초 생성시간입니다. 날짜와 시간을 포함합니다. |
| file_delete_at | 파일 메타 정보 논리적 삭제 시간입니다. 날짜와 시간을 포함합니다. |

## 문제 도메인

### 문제 테이블

- 실체 엔티티

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 문제 식별자 | ques_id | BIGINT | QUES | Y |  | Y |  | AUTO_INCREMENT |
| 문제 내용 | ques_content | VARCHAR(60) | QUES | Y |  |  |  |  |
| 문제 타입 코드 | ques_type_cd | VARCHAR(50) | QUES | Y |  |  |  |  |
| 문제 카테고리 | ques_ctg | VARCHAR(50) | QUES | Y |  |  |  |  |
| 생성일자 | ques_create_at | TIMESTAMP | QUES |  |  |  |  |  |
| 수정일자 | ques_update_at | TIMESTAMP | QUES |  |  |  |  |  |
| 삭제일자 | ques_delete_at | TIMESTAMP | QUES |  |  |  |  |  |
| 문제 사용 여부 | use_yn | CHAR(1) | QUES |  |  |  |  |  |

설명

| 항목 | 설명 |
| --- | --- |
| ques_id | 문제을 식별하는 고유 번호입니다. BIGINT 타입으로 자동 증가하며 기본 키(PK) 입니다. |
| ques_content |  |

### 꼬리 문제 계층 테이블

- 행위 엔티티
- Nested Sets
    - 계층이 5단계 이상 생길 수 있는 요구사항
    - 한번 Insert 이후 Update는 이뤄지지 않음

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 문제 계층 식별자 | ques_tree_id | BIGINT | QUES_HIER | Y |  | Y |  | AUTO_INCREMENT |

설명

| 항목 | 설명 |
| --- | --- |

### 문제 해시 태그 테이블

- 종속 엔티티
- 3NF

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 문제 계층 식별자 | ques_tree_id | BIGINT | QUES_HIER | Y |  | Y |  | AUTO_INCREMENT |

설명

| 항목 | 설명 |
| --- | --- |

## 답변 도메인

### 답변 테이블

- 행위 엔티티

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

설명

| 항목 | 설명 |
| --- | --- |

### 답변 별 메트릭 테이블

- 종속 엔티티
- 3NF

---

| **컬럼명** | **컬럼ID** | **타입 및 길이** | **Domain** | **Not Null** | **Default** | **PK** | **FK** | **제약 조건** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

설명

| 항목 | 설명 |
| --- | --- |
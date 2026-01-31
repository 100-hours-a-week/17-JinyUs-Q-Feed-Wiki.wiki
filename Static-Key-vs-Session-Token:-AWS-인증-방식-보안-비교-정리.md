> Session 기반(IAM Role/STS) vs 정적 AccessKey/SecretKey
어떤 것이 더 안전하고, 단점은 무엇인지?
> 

---

# 한 줄 결론

**→ Session(임시 자격증명)은 “노출돼도 피해가 제한”된다**

**→ 정적 키는 “노출되면 끝” 구조**

```
StaticKey = 영구 패스포트
Session =1시간짜리 임시 출입증
```

---

# 먼저 개념 그림부터

## 정적 키 (AccessKey/SecretKey)

```
서버(or .env)
   ↓
영구 자격증명
   ↓
어디서든 AWS API 호출 가능
```

## 세션 기반 (IAM Role / STS)

```
EC2
   ↓
IAM Role
   ↓
STS 임시 토큰 (1시간)
   ↓
만료 후 자동 폐기
```

여기서 사용하는 기술:

- AWS IAM
- Amazon EC2
- AWS Security Token Service

---

# 왜 Session 방식이 더 안전한가 (보안 원리)

## 핵심 4가지

### 만료(Expiration)

- Session → 15분~1시간 자동 만료
- Static → 영구

→ 탈취돼도 시간 제한

---

### 외부 재사용 차단

- Session → EC2 내부 IMDS 경유
- Static → 어디서든 사용 가능

→ 탈취 후 해외 서버에서 재사용 불가

---

### 서버에 키가 존재하지 않음

- Session → 파일/환경변수 없음
- Static → .env / credentials 파일 존재

→ “읽을 대상 자체가 없음”

---

### 자동 Rotation

- Session → AWS 자동 갱신
- Static → 수동 변경

→ 운영 실수 제거

---

# 공격 시나리오 비교 (실전 관점)

## 정적 키

```
RCE
 → .env 읽기
 → 키 복사
 → 집/해외/봇넷에서 무한 호출
 → 비용 폭탄
```

→ 피해 반경 = 무한

---

## Session

```
RCE
 → IMDS 토큰 사용
 → EC2 내부에서만 호출 가능
 →1시간 후 만료

```

→ 피해 반경 = 인스턴스 1대 + 시간 제한

---

# 보안 용어로 설명하면

### Blast Radius (피해 확산 범위)

| 방식 | 피해 범위 |
| --- | --- |
| Static | 전체 AWS 계정 |
| Session | 해당 인스턴스 |

Session의 목적은 **침해 “방지”가 아니라 “확산 차단”**

---

# 장단점 정리 (현업용 표)

## Session (IAM Role / STS)

### 장점

- 키 저장 불필요
- 만료 존재
- 자동 rotation
- 외부 재사용 거의 불가
- 감사(ISMS-P/ISO) 대응 쉬움
- 최소 권한 정책 쉬움

### 단점

- 로컬 개발 귀찮음
- Presigned URL 등 추가 로직 필요
- IMDS/STS 장애 의존성
- IAM 정책 설계 복잡
- 멀티 계정/멀티 Role 관리 어려움

---

## Static Key

### 장점

- 설정 매우 간단
- 로컬/CI 쉬움
- 의존성 없음

### 단점 (치명적)

- 유출 시 영구 사용 가능
- 외부 재사용 가능
- rotation 수동
- .env/Git 유출 빈번
- 최소권한 관리 어려움
- 감사 시 취약점 판정 가능성 큼

---

# 보안 레벨 체감 비교

| 항목 | Static | Session |
| --- | --- | --- |
| 키 유출 지속성 | ∞ | 1시간 |
| 외부 공격 가능 | O | 거의 X |
| 서버 저장 | O | X |
| 자동 만료 | X | O |
| 자동 회전 | X | O |
| AWS 권장 | X | O |
| ISMS-P 대응 | 취약 가능 | 안전 |

---

# 언제 Static이 “어쩔 수 없이” 쓰이나?

현실적으로:

### 예외 케이스

- 로컬 개발
- 개인 스크립트
- 단기 테스트
- GitHub Actions 임시

→ 이 경우도 **short-lived 키 or profile 사용 권장**

운영(prod)에서는 거의 금지

---

# 결론

### 운영 서버

```
IAM Role + Session + Presigned URL
```

### 로컬/개발

```
AWS profile / SSO
```

### 절대 금지

```
.env AccessKey
root 파일 키
하드코딩
Docker 이미지 포함
```

---

# 최종 한 문장 요약

> Static Key는 “비밀번호”
> 
> 
> Session은 “OTP”
> 

그래서 보안 설계는 무조건 Session.

---
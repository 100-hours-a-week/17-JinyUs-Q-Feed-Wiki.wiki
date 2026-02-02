# 성능 최적화 결과

- 쿼리 성능 최적화

> Partial Index 추가로 서브쿼리의 min/max까지 Index Only Scan으로 처리
> 

## 인덱스 미 생성

<img width="1210" height="993" alt="image" src="https://github.com/user-attachments/assets/8b735e5f-dc45-488d-a5d7-96c1ee690814" />

```java
Limit  (rows=1)
->  Sort  (sort key: question_id)
->  Seq Scan on question
Filter: (use_yn = true AND deleted_at IS NULL
AND question_id >= $SubPlan)
SubPlan 1
->  Aggregate
->  Seq Scan on question question_1
Filter: (use_yn = true AND deleted_at IS NULL)
```

문제점:

- 외부 쿼리: Seq Scan — 전체 테이블 스캔 후 필터
- 서브쿼리: Seq Scan + Aggregate — min/max 계산에도 전체 스캔
- 총 2번의 Full Table Scan

## 인덱스 생성

```sql
  CREATE INDEX idx_question_active_id
  ON question (question_id)
  WHERE use_yn = true AND deleted_at IS null
```

<img width="912" height="1061" alt="image" src="https://github.com/user-attachments/assets/7c271b88-5b50-4029-a7c9-a3a4b3b091de" />

```java
  Limit  (cost=0.58..0.62 rows=1)                                                                                                                                                                                                                                                                                   
    ->  Index Only Scan using idx_question_active_id on question                                                                                                                                                                                                                                                    
          Index Cond: (question_id >= $SubPlan)                                                                                                                                                                                                                                                                     
          SubPlan 1                                                                                                                                                                                                                                                                                                 
            InitPlan 1 (returns $0, $1)                                                                                                                                                                                                                                                                             
              ->  Result                                                                                                                                                                                                                                                                                            
                    InitPlan 2 (returns $0)                                                                                                                                                                                                                                                                         
                      ->  Limit                                                                                                                                                                                                                                                                                     
                            ->  Index Only Scan using idx_question_active_id                                                                                                                                                                                                                                        
                                  Index Cond: (question_id IS NOT NULL)                                                                                                                                                                                                                                             
                                  Scan Direction: Forward   -- min                                                                                                                                                                                                                                                  
                    InitPlan 3 (returns $1)                                                                                                                                                                                                                                                                         
                      ->  Limit                                                                                                                                                                                                                                                                                     
                            ->  Index Only Scan using idx_question_active_id                                                                                                                                                                                                                                        
                                  Index Cond: (question_id IS NOT NULL)                                                                                                                                                                                                                                             
                                  Scan Direction: Backward  -- max   
```

### 최적화 효과

| 구간 | 동작 | 비용 |
| --- | --- | --- |
| 서브쿼리 min(question_id |  Index Only Scan Forward LIMIT 1 |  O(1) — 1 page read |
| 서브쿼리 max(question_id) |  Index Only Scan Backward LIMIT 1 | O(1) — 1 page read |
|  random() 계산 |  CPU에서 산술 연산 |  |
| 외부 >= randomId |  Index Only Scan from randomId | O(1) — 1 page read |
| LIMIT 1 | 첫 번째 매칭 행에서 즉시 중단 |  |

# 의사 결정

## Random 1건 조회 방식 기술 검토 및 의사결정 기록

## 배경

비즈니스 요구사항 중 **“테이블에서 임의(Random) 레코드 1건을 조회”** 해야 하는 케이스가 발생했다.

초기 구현은 다음과 같은 방식이었다.

```
1. 전체 ID 조회 (List<Long>)
2. 애플리케이션에서 랜덤 선택
3. 선택된 ID로 재조회
```

이 방식은 구현은 단순하지만 다음 문제가 있었다.

- 네트워크 I/O 증가 (ID 전체 전송)
- JVM 메모리 낭비
- 데이터 증가 시 선형 비용 증가
- DB가 아닌 애플리케이션에서 랜덤 처리

즉, **데이터가 커질수록 비효율이 기하급수적으로 증가하는 구조**였다.

따라서 **DB 레벨에서 단일 쿼리로 랜덤 1건을 조회하는 방식**으로 개선 방향을 잡고 여러 대안을 검토하였다.

---

# 검토한 선택지

## 1. ORDER BY random() LIMIT 1

### 방식

```sql
SELECT *
FROM foo
ORDER BY random()
LIMIT 1;

```

### 동작 원리

- 모든 행에 대해 random() 값 생성
- 전체 정렬 수행
- 상위 1건 반환

### 실행계획 특성

일반적으로 다음 플랜이 생성된다.

```
SeqScan →Sort(Top-Nheapsort) →Limit
```

### 결과/영향

- 테이블 전체 스캔 발생
- 모든 행에 random() 계산
- 정렬 비용 발생
- 테이블 커질수록 급격히 느려짐

### 평가

| 항목 | 평가 |
| --- | --- |
| 구현 난이도 | 매우 쉬움 |
| 랜덤 정확도 | 매우 높음 |
| 성능 | 낮음 (O(N)) |
| 대용량 적합성 | 부적합 |

### 결론

“정확한 랜덤”은 만족하지만 **운영 환경(대용량 데이터)에서는 비용이 과도**함.

---

## 2. ID 범위 점프 + PK Index Scan (선택)

### 방식

```sql
SELECT *
FROM foo
WHERE id>= random_id
ORDERBY id
LIMIT1;

```

### 동작 원리

1. min/max ID 범위 계산
2. 랜덤 ID 생성
3. PK 인덱스로 해당 위치부터 탐색
4. 첫 행 반환

### 실행계획 특성

```
Index Scanusing foo_pkey →Limit
```

### 결과/영향

- 전체 스캔 없음
- 정렬 없음
- 인덱스 기반 점프 접근
- 매우 적은 페이지 읽기

### 평가

| 항목 | 평가 |
| --- | --- |
| 구현 난이도 | 보통 |
| 랜덤 정확도 | 근사치 (ID gap 영향) |
| 성능 | 매우 높음 (O(log N)) |
| 대용량 적합성 | 매우 적합 |

### 결론

**실행계획 상 가장 효율적인 접근 방식**

운영 환경에서 안정적인 응답 시간 확보 가능

---

## 3. PK 전체 조회 후 단건 조회

### 방식

```
1.SELECT id FROM foo (전체 스캔)
2. 애플리케이션 랜덤 선택
3.SELECT * WHERE id= ?
```

### 실행계획 특성

```
SeqScan 또는 IndexOnlyScan(전체) + IndexScan(단건)
```

### 결과/영향

- 전체 PK 인덱스/테이블 읽기 발생
- 네트워크 전송 발생
- 애플리케이션 메모리 사용 증가

### 평가

| 항목 | 평가 |
| --- | --- |
| 구현 난이도 | 쉬움 |
| 랜덤 정확도 | 높음 |
| 성능 | 매우 낮음 |
| 대용량 적합성 | 부적합 |

### 결론

단건 조회는 빠르지만 **“전체 스캔 비용이 지배”**

사실상 가장 비효율적

---

# 의사결정 흐름

### 1단계 — 단순성

가장 단순한 random() 방식 고려

→ 실행계획에서 Seq Scan + Sort 확인

→ 대용량 환경에서 성능 문제 예상

### 2단계 — 애플리케이션 랜덤

PK 전체 조회 방식 고려

→ 네트워크/메모리 낭비 확인

→ DB 중심 설계 원칙에 맞지 않음

### 3단계 — 인덱스 활용 방식 탐색

PK는 이미 존재

→ “Index Scan + Limit” 구조 만들 수 있는 방법 검토

→ ID 범위 점프 방식 발견

### 4단계 — 실행계획 비교

실측 결과

- random(): 전체 스캔 + 정렬
- PK full: 전체 스캔
- ID 점프: 인덱스 스캔 소량

→ 읽는 페이지 수와 버퍼 수에서 압도적 차이 확인

### 5단계 — 최종 판단

요구사항은 “완전한 통계적 랜덤”이 아닌 “충분히 랜덤 + 빠른 응답”이 목적

따라서 **성능 > 완벽한 균등성** 기준으로 선택

---

# 최종 결정

## 채택

ID 범위 점프 + PK Index Scan 방식

## 선택 이유

- 실행계획 상 최소 I/O
- 정렬 비용 없음
- 인덱스 활용 극대화
- 대용량 데이터에서 안정적인 성능
- DB에서 단일 쿼리 처리 가능

## 트레이드오프 수용

- ID gap에 따른 약간의 랜덤 편향 발생 가능
- 그러나 비즈니스 요구상 문제 없음
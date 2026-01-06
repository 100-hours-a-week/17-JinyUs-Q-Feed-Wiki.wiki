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
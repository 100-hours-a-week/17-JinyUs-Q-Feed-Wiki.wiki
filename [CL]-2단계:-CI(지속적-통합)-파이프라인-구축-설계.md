# Part 1. 현황 분석

## 1. 서비스 및 개발 환경 개요

### 1.1 서비스 개요

Q-Feed(큐피드)는 개발 직군 면접 준비생을 위한 AI 피드백 플랫폼이다. 서비스 상세 소개는 [1단계 배포 설계 문서](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-Wiki/wiki/%5BCL%5D-1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84#1-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B0%9C%EC%9A%94)를 참조한다.

### 1.2 기술 스택

**서비스별 기술 스택**

서비스 | 언어 | 프레임워크 | 빌드/패키지 관리 | 테스트 도구 | 정적 분석
-- | -- | -- | -- | -- | --
Frontend | TypeScript | React | npm | Jest | ESLint
Backend | Java 21 | Spring Boot | Gradle | JUnit 5 | Checkstyle
AI Server | Python 3.12 | FastAPI | uv | pytest | -

### 1.3 저장소 및 코드 관리 계획

**저장소 구조**

Q-Feed는 3개의 독립적인 서비스와 1개의 통합 관리 저장소로 구성된 GitHub 기반 멀티레포 구조를 가지며, 모두 Public으로 운영한다.

용도 | 저장소
| --- | --- |
| Frontend | [17-JinyUs-Q-Feed-FE](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-FE)|
| Backend | [17-JinyUs-Q-Feed-BE](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-BE)|
| AI Server | [17-JinyUs-Q-Feed-AI](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-AI)|
| 통합 CI 워크플로우 | [17-JinyUs-Q-Feed-cloud](https://github.com/100-hours-a-week/17-JinyUs-Q-Feed-cloud)|

**브랜치 전략**

GitHub Flow 기반의 브랜치 전략을 사용한다.

브랜치 | 역할 | 보호 정책
-- | -- | --
main | 항상 배포 가능한 상태 유지 | PR 필수, CI 통과 필수
feature/* | 기능 개발 브랜치 | -

**코드 리뷰/머지 정책**

정책 | 내용
-- | --
PR 필수 | main, develop 브랜치에 직접 push 금지
CI 통과 필수 | PR의 모든 CI 검사 통과 후 머지 가능
리뷰 승인 | 최소 1명 이상 승인 권장

### 1.4 빌드 및 테스트 계획

**서비스별 계획**

서비스 | 빌드 명령어 | 테스트 도구 | 테스트 범위 | 산출물
-- | -- | -- | -- | --
Frontend | npm run build | Jest | 단위 테스트 | .next/
Backend | ./gradlew build | JUnit 5 | 단위 + 통합 테스트 | app.jar
AI Server | uv sync | pytest | 단위 테스트 | ai.tar.gz

**테스트 전략**

테스트 유형 | 실행 시점 | 범위 | 실행 위치
-- | -- | -- | --
단위 테스트 | 서비스별 CI | 각 서비스 내부 로직 | 각 서비스 레포
통합 테스트 | 서비스별 CI (Backend) | DB 연동 테스트 | Backend 레포
서비스 간 통합 | 통합 CI | 3개 서비스 artifact 통합 검증 | qfeed-cloud 레포


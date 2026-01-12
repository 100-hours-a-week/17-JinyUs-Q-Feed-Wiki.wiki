# 현황 분석

## 1. 현재 배포 환경 분석

### 1.1 인프라 현황

- AWS EC2 단일 서버
    - FE/BE/AI 프로세스가 동일 인스턴스에서 실행
- 아키텍처:
    - Nginx (Reverse Proxy): 80/443 포트 수신 후 내부 라우팅
    - FE (Next.js): Node.js 프로세스, Port 3000
    - BE (Spring Boot): Java 프로세스, Port 8080
    - AI (FastAPI): Python Uvicorn 프로세스, Port 8000
    - DB (MySQL): RDS, Port 3306

### 1.2 현재 배포 프로세스

- 수동 배포 절차(요약)
    1. 점검 페이지 ON
    2. FE/BE/AI 서비스 stop
    3. 새 버전 배치(파일 복사/교체)
    4. 서비스 start
    5. health check / 스모크 테스트
    6. 점검 페이지 OFF
- 배포 예상 소요 시간
    - 점검/stop/start/health 중심 다운타임 5~10분 목표
    - 전체 점검 윈도우(검증 포함) 10~20분 목표
    - 서버에서 빌드 수행 시 변동성이 커져 점검 윈도우가 길어질 수 있음

### 1.3 CI 파이프라인 연계 현황

- CI에서 생성되는 아티팩트
    - FE: `next build` 결과 패키지
    - BE: Spring Boot `app.jar`
    - AI: FastAPI 패키지(소스 + requirements)
    - 메타 정보: 버전(tag/commit), 빌드 시각, 변경 요약(manifest)
- CI → 배포 간 현재 갭
    - CI 결과물이 있어도 운영 배포는 여전히 수동 절차로 진행됨
    - “검증된 아티팩트가 운영에 적용되는 과정”이 자동화되어 있지 않아
        - 배포 과정의 표준화 부족
        - 배포 이력 추적/재현성 부족
        - 실패 대응(롤백) 시간 증가 가능

---

# 문제 분석 및 CD 도입 필요성

## 2. 현재 배포 방식의 문제점

현재는 개발자가 로컬에서 빌드하거나 서버에 접속해 git pull 후 빌드하는 방식을 혼용하고 있다.

- **다운타임 발생**
    
    배포 중 서비스 중단 시간이 불규칙하며, 점검 페이지 전환이 수동이라 사용자가 에러 페이지(502 Bad Gateway)를 볼 확률이 높음.
    
- **서버 리소스 부족**
    
    운영 서버에서 npm run build나 ./gradlew build 실행 시 CPU가 100% 치솟아 기존 접속자의 요청 처리가 지연됨.
    
- **검증 누락**
    
    배포 직후 헬스체크를 개발자가 직접 URL에 접속해 확인하므로, 심야 배포 시 장애 인지가 늦어질 수 있음.
    
- **롤백의 어려움**
    
    이전 버전 복원 절차가 명확히 표준화되지 않으면 “어떤 버전이 마지막 정상인지” 확인에 시간이 걸림
    
    **→ 복원 소요 시간 증가**
    
    - 수동으로 파일 되돌리기/재배치 시 실수가 겹칠 수 있음
- 배포 이력 관리 부재
    - 누가 언제 어떤 버전을 배포했는지 추적이 느림
    - 문제 발생 시 원인 파악(어느 커밋/태그 때문인지) 지연

---

## 3. CD 도입 필요성

### 3.1 CD가 해결하는 문제들

| 현재 문제 | CD로 해결 방식 |
| --- | --- |
| 배포 절차 복잡/수작업 | 배포 스크립트 + 파이프라인으로 표준화 |
| 휴먼 에러 | 자동화된 순서 고정 + 성공 조건 강제 |
| 배포 시간 편차 | CI 아티팩트 기반으로 서버 빌드 제거/축소 |
| 롤백 지연 | 이전 릴리즈 기반 자동 롤백/원클릭 수동 롤백 |
| 배포 이력/추적 부족 | tag/manifest 기반 배포 기록 자동 생성 |

### 기대효과

- “배포 가능한 상태”를 지속 유지 + 배포 실패 확률 감소
- 장애 발생 시 복구 시간 단축(자동 롤백)
- 운영 배포의 리스크를 승인 게이트로 통제

# CD 전략 수립

## 4. CD 방식 결정

### 4.1 Continuous Delivery vs Continuous Deployment 비교

### 개념 정의

- **Continuous Deployment(지속적 배포)**: main 변경이 자동으로 운영까지 배포
- **Continuous Delivery(지속적 제공)**: 운영 배포는 승인/버튼을 통해 실행(준비는 자동)

### 장단점 비교

| 구분 | 장점 | 단점 |
| --- | --- | --- |
| Continuous Deployment | 배포 속도 극대화, 사용자 피드백 빠름 | 운영 장애 전파 리스크 큼(초기 서비스에 부담) |
| Continuous Delivery | 운영 리스크 통제(승인/시간대/공지), 안정성 강화 | 운영 배포 속도는 승인 절차만큼 느려짐 |

### 4.2 Q-Feed에 적합한 방식 선정

- **선정 결과**:
    - **Production 환경**: **Continuous Delivery** (수동 승인 후 배포)
    - **Staging 환경**: **사용하지 않음**
- **선정 근거**:
    - **Staging 환경을 사용하지 않음**: Q-Feed는 스테이징 환경을 따로 운영하지 않고, 통합 CI 를 패스하면 바로 운영 환경에 배포하는 방식입니다. 자동 배포는 `main` 브랜치에 푸시될 때마다 진행되며, 그 이후 사용자가 실제 서비스를 사용할 수 있도록 배포가 이루어집니다.
    - **단일 서버 환경에서 안정성을 높이기 위한 배포 방식**: 운영 환경은 **단일 EC2 인스턴스**로 구성되어 있기 때문에, 자동 배포로 인해 장애가 발생할 위험이 크므로, **Continuous Delivery 방식**으로 승인을 받는 절차를 두는 것이 안정성을 보장할 수 있습니다. 운영 배포는 **git tag** 또는 **release.yml**을 기준으로 승인된 배포만 진행됩니다.

---

## 5. 배포 전략 선정

### 5.1 **배포 전략 개요**

- **In-place 배포**
    - 기존 서버에서 새로운 버전으로 교체하는 방식입니다. 다운타임은 발생하지만, 배포가 간단하고 빠르며, 서버 자원을 효율적으로 사용할 수 있습니다.
- **Rolling Update**
    - 서비스 중단 없이, 서버를 점진적으로 업데이트하는 방식입니다. 로드 밸런서가 필요하고, Q-Feed는 단일 EC2 환경이므로 **적용이 불가능**합니다.
- **Blue-Green 배포**
    - 두 환경(Blue와 Green)을 운영하여, 한 환경에서 현재 서비스를 실행하고 다른 환경에서 새로운 버전의 서비스를 실행합니다. 이후 로드밸런서를 통해 트래픽을 새로운 버전으로 전환합니다. 하지만 Q-Feed는 단일 서버 환경에서 운영되므로 적용할 수 없습니다.
- **Canary 배포**
    - 새로운 버전을 일부 사용자에게만 배포한 후, 점진적으로 배포 범위를 확대하는 방식입니다. 로드밸런서가 필요한 방식이므로, Q-Feed의 단일 EC2 인스턴스 환경에서는 사용할 수 없습니다.

### 5.2 **Q-Feed 인프라 제약 분석**

- **단일 EC2 인스턴스**
    - 로드밸런서나 다중 서버를 활용할 수 없으므로, 모든 서비스가 하나의 서버에서 실행됩니다. 이로 인해 배포 도중에 발생할 수 있는 다운타임을 최소화하는 방법이 필요합니다.
- **서버 리소스 한계**
    - EC2 인스턴스의 CPU, 메모리 리소스가 제한적입니다. 동시에 여러 개의 프로세스나 서비스를 실행하면 리소스가 부족할 수 있으므로, 배포 중에도 서버 자원을 효율적으로 사용해야 합니다.
- **무중단 배포 불가**
    - EC2 서버에서 모든 서비스를 실행하고 있기 때문에, 무중단 배포가 불가능합니다. 대신, 배포 후 발생할 수 있는 다운타임을 최소화하는 방식으로 배포 전략을 세워야 합니다.

### 5.3 **Q-Feed 배포 전략 선정**

- **선정: In-place 배포** (다운타임 감수)
- **선정 근거**:
    - Q-Feed는 **단일 EC2 인스턴스**에서 운영되고 있기 때문에 **Blue-Green**이나 **Rolling Update** 방식은 적합하지 않습니다.
    - **Canary 배포** 역시 로드밸런서가 필요하므로, **In-place 배포** 방식을 선택했습니다. 이는 다운타임을 감수하고 서버를 한 번에 교체하는 방식으로, 간단하고 빠르게 배포할 수 있습니다.
    - **In-place 배포** 방식은 서버 자원을 효율적으로 사용하며, 배포 후 발생할 수 있는 다운타임을 최소화하기 위한 방법입니다.
- **다운타임 최소화 방안**:
    1. **배포 스크립트 최적화**
        - 배포 중 서비스 종료 및 시작에 걸리는 시간을 최소화하도록 배포 스크립트를 최적화합니다. 이를 통해 서비스의 다운타임을 빠르게 종료하고 새 버전을 실행할 수 있습니다.
        - Nginx 유지보수 페이지(maintenance 모드)를 활용하여, 서비스가 준비될 때까지 사용자에게 알림을 제공하고, 배포 중 발생할 수 있는 장애를 감지합니다.
    2. **배포 전 점검**
        - 배포 전에 EC2 서버에서 **디스크 공간**, **SSH 접속 가능 여부**, **기존 서비스 상태** 등 주요 점검 항목을 확인하여 배포 실패의 리스크를 줄입니다.
    3. **서비스별 종료 및 시작 순서 최적화**
        - **FE → BE → AI** 순서로 종료 및 시작하여, 의존성 있는 서비스가 먼저 시작되도록 합니다. 각 서비스의 헬스 체크가 정상으로 반환되면 그 다음 서비스가 시작될 수 있도록 설계합니다.

# CD 파이프라인 설계

## 6. 파이프라인 아키텍처

### 6.1 전체 CD 흐름

- 개별 CI → 통합 CI 파이프라인 다이어그램
    
    
    ```mermaid
    flowchart TB
        %% Flow 1: Individual Repo CI -> workflow_dispatch -> Integrated CI
        subgraph IndCI["개별 레포 CI<br/>(배경)"]
            DevPush["main 브랜치<br/>push/PR"]
            EachCI["Build → Test →<br/>Artifacts 업로드"]
        end
        
        WorkflowDispatch["workflow_dispatch<br/>(직접 실행)"]
        
        subgraph IntCI1["통합 CI<br/>(workflow_dispatch)"]
            LoadVersions1["각 레포 별 최신 아티팩트 확인"]
            Download1["아티팩트 다운로드"]
            IntTest1["통합 테스트"]
            IntTest1Split{성공?}
            Notify1["알림<br/>(실패)"]
            IntCISuccess1["통합 CI 완료"]
        end
        
        DevPush -.-> EachCI
        EachCI -.-> WorkflowDispatch
        WorkflowDispatch --> LoadVersions1
        LoadVersions1 --> Download1
        Download1 --> IntTest1
        IntTest1 --> IntTest1Split
        IntTest1Split -->|실패| Notify1
        IntTest1Split -->|성공| IntCISuccess1
    
        %% Styling for Flow 1
        classDef ci fill:#e3f2fd,stroke:#2196f3,stroke-width:2px
        classDef trigger fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
        classDef intci fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px
        classDef success fill:#c8e6c9,stroke:#4caf50,stroke-width:2px
        classDef fail fill:#ffcdd2,stroke:#f44336,stroke-width:2px
        classDef decision fill:#ffe0b2,stroke:#ff9800,stroke-width:2px
    
        class DevPush,EachCI ci
        class WorkflowDispatch trigger
        class LoadVersions1,Download1,IntTest1,Notify1,IntCISuccess1 intci
        class IntCISuccess1 success
        class Notify1 fail
        class IntTest1Split decision
    
    ```
    
- 통합 CI → CD 파이프라인 다이어그램
    
    ```mermaid
    flowchart TB
        %% Flow 2: release.yml -> Integrated CI -> CD -> EC2
        ReleasePush2["release.yml<br/>git tag && git push<br/>(관리자)"]
        
        subgraph IntCI2["통합 CI<br/>(release.yml)"]
            LoadVersions2["release.yml 파싱"]
            Download2["아티팩트 다운로드"]
            IntTest2["통합 테스트"]
            IntTest2Split{성공?}
            Notify2["알림<br/>(실패)"]
        end
        
        ReleasePush2 --> LoadVersions2
        LoadVersions2 --> Download2
        Download2 --> IntTest2
        IntTest2 --> IntTest2Split
        IntTest2Split -->|실패| Notify2
        IntTest2Split -->|성공| Trigger
    
        %% Integrated CD
        Trigger["통합 CI 성공<br/>트리거"] --> DownloadCD
        
        subgraph IntCD["통합 CD"]
            DownloadCD["github release<br/>아티팩트 다운로드"]
            SCP["아티팩트 전송<br/>scp"]
            SSH["SSH 접속"]
        end
        
        DownloadCD --> SCP
        SCP --> SSH
    
        %% EC2 Internal Deployment
        SSH --> PreCheck
        
        subgraph EC2["EC2 내부<br/>nginx + BE + FE + AI"]
            PreCheck["사전 점검"]
            PreCheckSplit{성공?}
            NotifyPreFail["알림<br/>(PreCheck 실패)"]
            
            Backup["백업 생성"]
            Stop["서비스 중지"]
            Deploy["배포"]
            Start["서비스 시작"]
            
            Health["헬스체크"]
            HealthSplit{성공?}
            
            Smoke["스모크 테스트"]
            SmokeSplit{성공?}
            
            Success["배포 완료"]
            Rollback["롤백"]
        end
        
        PreCheck --> PreCheckSplit
        PreCheckSplit -->|실패| NotifyPreFail
        PreCheckSplit -->|성공| Backup
        Backup --> Stop
        Stop --> Deploy
        Deploy --> Start
        Start --> Health
        Health --> HealthSplit
        HealthSplit -->|실패| Rollback
        HealthSplit -->|성공| Smoke
        Smoke --> SmokeSplit
        SmokeSplit -->|PASS| Success
        SmokeSplit -->|FAIL| Rollback
    
        %% Styling for Flow 2
        classDef trigger fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
        classDef intci fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px
        classDef cd fill:#e8f5e9,stroke:#4caf50,stroke-width:2px
        classDef ec2 fill:#fff3e0,stroke:#ff9800,stroke-width:2px
        classDef success fill:#c8e6c9,stroke:#4caf50,stroke-width:2px
        classDef fail fill:#ffcdd2,stroke:#f44336,stroke-width:2px
        classDef decision fill:#ffe0b2,stroke:#ff9800,stroke-width:2px
    
        class ReleasePush2,Trigger trigger
        class LoadVersions2,Download2,IntTest2,Notify2 intci
        class DownloadCD,SCP,SSH cd
        class PreCheck,Backup,Stop,Deploy,Start,Health,Smoke ec2
        class Success success
        class Rollback,NotifyPreFail fail
        class IntTest2Split,PreCheckSplit,HealthSplit,SmokeSplit decision
    
    ```
    

### 6.2 CI-CD 연계 구조

### 아티팩트 전달 방식

개별 레포(FE, BE, AI)의 CI 과정에서 생성된 빌드 결과물을 GitHub Artifacts에 업로드(**`actions/upload-artifact`**)

**아티팩트 저장 구조**:

- **FE**: **`fe-${version}.tar.gz`** - Next.js 빌드 결과
- **BE**: **`be-${version}.tar.gz`** - Spring Boot 실행 가능 JAR
- **AI**: **`ai-${version}.tar.gz`** - FastAPI 소스 코드 + requirements.txt

### 통합 레포의 release.yml을 통한 버전 관리

관리자는 정기 배포 시기(예: 주 1회, 월 1회) 통합 레포의 **`release.yml`** 파일에 각 서비스의 배포 버전 조합을 명시한 후 푸시 또는 PR을 생성

### GitHub Artifacts → GitHub Releases

**개별 CI 단계**: GitHub Artifacts (기본 90일 보관)

- 개별 레포의 CI 완료 후 생성된 빌드 결과물을 자동 저장

**통합 CD 단계**: GitHub Releases (배포 단위)

- 통합 CI 성공한 아티팩트 조합을 Release로 저장
- CD 배포 시 이 Release에서 다운로드
- 배포 이력 추적 및 롤백 시 필요

### 6.3 트리거 연결

### 통합 레포 CI만 진행

트리거를 workflow_dispatch로 설정해 github action에서 직접 실행

### 통합 레포 CI → 통합 CD

통합 레포에서 관리자가 **`release.yml`**에 대한 commit을 git tag && git push할 때 다음 워크플로우가 실행

1. **release.yml 파싱**: 각 서비스의 버전 정보 추출
2. **아티팩트 다운로드**: 개별 레포의 GitHub Artifacts에서 지정된 버전의 아티팩트 다운로드(**`actions/download-artifact`**)
3. **통합 테스트 실행**: 다운로드한 아티팩트들로 FE-BE, BE-AI 통신 테스트
4. **테스트 결과 분기**:
    - **실패**: Discord/Email 알림 발송 후 워크플로우 중단
    - **성공**: GitHub Release 생성 및 CD 트리거

### 통합 CD 트리거 조건

통합 CI 워크플로우의 성공 완료가 CD 워크플로우의 트리거가 됨
## 7. 배포 파이프라인 상세

### 7.1 배포 전 단계

### 아티팩트 전송

GitHub Release에서 다운로드한 아티팩트를 EC2 서버로 scp(Secure Copy Protocol)를 이용해 전송

**배포 준비 방식 선택:** 

- **scp**(통합 CI에서 생성된 아티팩트 전송) vs **git pull**(통합 CI를 통과한 레포(FE/BE/AI)를 pull해서 빌드)

**Spring Boot 백엔드 빌드 파일 (100MB JAR) 기준 측정값**:

| **메트릭** | **scp 방식** | **git pull + 빌드 방식** |
| --- | --- | --- |
| 전송/배포 시간 | 5.95초 | 4.46초 (pull만) |
| 추가 빌드 시간 | - | 71초 |
| **총 배포 시간** | **5.95초** | **75.46초** |
| CPU 최대 점유율 | 12.4% | 92.7% (빌드 중) |
| 메모리 최대 점유율 | 0.2% | 15.8% (빌드 중) |

**scp 방식 선택 근거**:

1. **배포 속도**: scp 방식이 더 빠름 (5.95초 vs 75.46초)
    - git pull 방식은 통합 CI에서도 진행하는 빌드 과정이 한 번 더 필요해 비효율적
    - 일일 다중 배포 용이
2. **서버 자원 효율성**: 배포 중 CPU/메모리 점유율 대폭 낮음
    - CPU 최대 12.4% (vs 92.7%)
    - 메모리 최대 0.2% (vs 15.8%)
    - 빌드 도구 설치 불필요
3. **신뢰성**: 사전 테스트된 빌드 결과물 배포
    - 통합 CI에서 이미 테스트 완료
    - 서버 빌드 중 예상치 못한 오류 가능성 제거

**결론**: 단일 EC2 환경에서 자원 제약도 있고, 시간 비용도 절약할 수 있어 scp 방식을 선택

**scp 전송 과정**:

1. **GitHub Actions 러너에서 아티팩트 준비**: 통합 CI에서 생성한 GitHub Release의 아티팩트 다운로드
    - **`fe-1.2.3.tar.gz`**
    - **`be-2.1.4.tar.gz`**
    - **`ai-0.5.1.tar.gz`**
2. **병렬 scp 전송**: 3개 아티팩트를 동시에 EC2로 전송
    
    ```bash
    scp -i deploy_key fe-1.2.3.tar.gz user@ec2:~/app/fe/
    scp -i deploy_key be-2.1.4.tar.gz user@ec2:~/app/be/
    scp -i deploy_key ai-0.5.1.tar.gz user@ec2:~/app/ai/
    ```
    
    - FE 전송: 2-3초 (20-50MB)
    - BE 전송: 4-6초 (100MB)
    - AI 전송: 0-1초 (0.1MB)
    - **예상 시간**: 4-6초 (병렬 전송) / 6-10초 (순차 전송)
3. **전송 검증**: 각 파일 크기 및 체크섬 확인
    - 파일 손상 감지
    - 네트워크 전송 오류 조기 발견
4. **전송 실패 처리**: 자동 재시도
    - 네트워크 불안정성 대응
    - 일시적 연결 오류 극복

### 환경 준비 (사전 점검)

EC2 서버로 아티팩트를 전송하기 전에 배포 가능 상태인지 확인한다.

**점검 항목**:

1. **SSH 접속 가능 여부**: EC2 공개키 기반 SSH 인증 가능 확인
2. **디스크 공간**: 최소 500MB 여유 공간 필요 (아티팩트 압축 해제 + 백업용)
3. **포트 상태**: 8080(BE), 8001(AI), 3000(FE), 80(Nginx) 점유 상황 확인
4. **기존 프로세스 상태**: 현재 실행 중인 BE/AI/FE 프로세스 확인
5. **백업 디렉토리**: 생성 및 쓰기 권한 확인

**점검 실패 처리**: 조건을 만족하지 않으면 배포를 중단하고 Discord/Email로 알림 발송

### 7.2 배포 단계

### 기존 프로세스 종료

새 버전 배포 전 현재 실행 중인 애플리케이션을 안전하게 중지하고 백업한다.

**백업 생성**:

- 현재 배포된 BE/FE/AI 디렉토리를 백업 경로에 복사
- 별도의 메타데이터 파일에 프로세스 정보, 타임스탬프, 버전 정보 저장
- 저장 공간 관련 문제 발생 시 오래된 버전 삭제 전략 수립

**서비스 중지 순서** (의존성 역순):

1. **FE 중지** (포트 3000): Node.js/Next.js 프로세스 **`SIGTERM`** 후 2초 대기, 미응답 시 **`SIGKILL`**
2. **BE 중지** (포트 8080): Java 프로세스 **`SIGTERM`** 후 5초 대기 (Java 종료 지연), 미응답 시 **`SIGKILL`**
3. **AI 중지** (포트 8001): Python/Uvicorn 프로세스 **`SIGTERM`** 후 2초 대기, 미응답 시 **`SIGKILL`**

**중지 검증**: 각 프로세스가 완전히 종료되었는지 확인 (포트 점유 상태 체크)

### 새 버전 실행

아티팩트를 추출하고 새 버전으로 교체한 후 서비스를 시작한다.

**FE 배포**:

- **`fe-1.2.3.tar.gz`** → fe 배포 디렉토리에 추출
- 이전 버전 제거, 새 빌드 결과 배치

**BE 배포**:

- **`fe-2.1.4.tar.gz`** → be 배포 디렉토리에 jar 파일 추출
- 실행 권한 확인 (**`chmod +x spring-boot.jar`**)

**AI 배포**:

- **`ai-0.5.1.tar.gz`** → ai 배포 디렉토리에 추출
- Python 가상환경 생성 (**`python -m venv venv`**)
- **`requirements.txt`** 기반 pip 의존성 설치

### 서비스별 배포 순서 및 의존성

**시작 순서: BE → AI → FE** (의존성 고려)

1. **BE 시작** (3초):
    - 명령: **`java -jar ~/be/spring-boot.jar`**
    - 목적: 데이터베이스 연결, 상태 저장소 초기화
    - 포트: 8080
    - 확인: **`/actuator/health`** 엔드포인트 응답 대기
2. **AI 시작** (2초 후):
    - 명령: **`source ~/ai/venv/bin/activate && uvicorn main:app --host 0.0.0.0 --port 8001`**
    - 목적: 외부 AI API 초기화, BE 헬스 체크
    - 포트: 8001
    - 확인: **`/health`** 엔드포인트 응답 대기
    - 의존성: BE 시작 완료 후에만 시작
3. **FE 시작** (2초 후):
    - 명령: **`cd ~/fe && npm start`** 또는 **`node server.js`**
    - 목적: Nginx 리버스 프록시 수신 시작, 클라이언트 요청 처리
    - 포트: 3000 (Nginx를 통해 80/443에 노출)
    - 확인: **`GET /`** 응답 대기

**선정 근거**:

- BE 우선: 모든 요청의 백엔드이며, 데이터베이스 상태 확인이 우선순위
- AI 차순: BE와의 통신을 시도하므로 BE 준비 필수
- FE 최후: 사용자 요청을 받을 준비가 되는 마지막 단계, 모든 백엔드 준비 필수

### 7.3 검증 단계

### 헬스체크

배포 후 각 서비스가 정상 상태인지 확인한다.

**헬스체크 대상 및 엔드포인트**:

1. **BE 헬스체크**:
    - 엔드포인트: **`GET http://localhost:8080/actuator/health`**
    - 예상 응답: **`{"status":"UP"}`**
    - 재시도: 최대 30회, 2초 간격 (총 60초)
    - 타임아웃: 개별 요청당 3초
2. **AI 헬스체크**:
    - 엔드포인트: **`GET http://localhost:8001/health`**
    - 예상 응답: **`{"status":"ok"}`** (FastAPI 커스텀)
    - 재시도: 최대 30회, 2초 간격
    - 타임아웃: 개별 요청당 3초
3. **FE 헬스체크**:
    - 엔드포인트: **`GET http://localhost:3000/`**
    - 예상 응답: HTML 콘텐츠 포함
    - 재시도: 최대 30회, 2초 간격
    - 타임아웃: 개별 요청당 3초
4. **Nginx 헬스체크**:
    - 엔드포인트: **`GET http://localhost/`** (포트 80)
    - 예상 응답: FE로 프록시된 응답
    - 재시도: 최대 30회, 2초 간격
    - 타임아웃: 개별 요청당 3초

**헬스체크 실패 처리**: 하나라도 실패 시 배포 중단 → 롤백 실행

### 스모크 테스트

헬스체크 통과 후 핵심 기능이 정상 작동하는지 확인한다.

**테스트 항목**:

1. **FE 렌더링 테스트**:
    - 확인: **`GET http://${EC2_HOST}/`** → HTML **`<head>`** 또는 **`<html>`** 태그 포함 여부
    - 목적: FE 페이지가 정상 로드되는지 확인
    - 실패 시나리오: 번들 파일 손상, 빌드 결과 불완전
2. **BE API 기본 응답 테스트**:
    - 확인: **`GET http://${EC2_HOST}/api/health`** → HTTP 200 상태
    - 목적: BE API 엔드포인트 응답성 확인
    - 실패 시나리오: 데이터베이스 미연결, 포트 충돌
3. **FE-BE 통신 테스트**:
    - 확인: **`GET http://${EC2_HOST}/api/users/me`** → 사용자 데이터 또는 **`{}`**
    - 목적: 역방향 프록시 설정 및 API 라우팅 정상 작동
    - 실패 시나리오: Nginx 프록시 규칙 오류, BE 라우팅 문제
4. **AI API 응답 테스트**:
    - 확인: **`POST http://${EC2_HOST}/api/ai/predict`** (JSON 요청) → HTTP 200 또는 422
    - 목적: AI 서비스 정상 작동 및 FE-AI 통신 확인
    - 실패 시나리오: AI 의존성 미설치, 외부 API 미연결
5. **리소스 사용량 테스트**:
    - 목적: 메모리 누수, 과다 CPU 점유 사전 감지
    - 실패 시나리오: 의존성 버전 변경으로 메모리 증가, 무한 루프

---

## 8. 롤백 전략

### 8.1 자동 롤백

배포 과정 중 헬스체크 또는 스모크 테스트에서 실패 시 자동으로 이전 버전으로 복구한다.

### 트리거 조건 (자동 롤백 실행)

1. **헬스체크 실패**: 4개 서비스 중 1개 이상 응답 불가
    - 최대 60초 재시도 후에도 응답 없음
    - 서비스 프로세스 확인 결과 실행 중이지만 응답 없음 (데드락 상태)
2. **스모크 테스트 실패**: 5개 테스트 항목 중 1개 이상 실패
    - FE 렌더링 불가 (HTML 콘텐츠 없음)
    - BE API 대량 503 에러
    - FE-BE 통신 끊김
    - AI API 예측 실패
    - 메모리 폭증

### 롤백 절차

1. **기존 프로세스 종료** (현재 배포된 버전):
    - FE/BE/AI 프로세스 즉시 강제 종료
2. **백업 복구**:
    - 가장 최근 백업(**`~/backups/backup_${LATEST_TIMESTAMP}`**)에서 FE/BE/AI 디렉토리 복사
    - 메타데이터 파일에서 이전 버전 정보 로드
3. **이전 버전 시작**:
    - BE → AI → FE 순차 시작
    - 헬스체크 재실행 (롤백 검증)
4. **알림 발송**:
    - Discord/Email로 롤백 발생 알림
    - 배포 담당자, DevOps 팀에 긴급 알림
    - 실패 사유 및 로그 포함

**소요 시간**: 30-60초 (정지, 복구, 시작, 헬스체크)

### 8.2 수동 롤백

관리자가 필요 시 수동으로 이전 버전으로 복구할 수 있다.

### 이전 버전 아티팩트로 복원

1. **백업 목록 확인**:
    
    `~/backups/
    ├── backup_20260112_140000/
    ├── backup_20260111_150000/
    └── backup_20260110_100000/`
    
2. **특정 백업 선택** (관리자 판단):
    - **`backup_20260111_150000`** 선택 (이전날 정상 배포)
3. **복구 실행**:
    - 현재 실행 중인 프로세스 중지
    - 백업에서 FE/BE/AI 디렉토리 복사
    - 서비스 재시작

**소요 시간**: 1-2분 (정지, 파일 복사, 시작, 검증)

### 완전한 버전 재배포

이전 버전 아티팩트로 재배포하는 경우:

1. **release.yml 수정**:
    - 이전 배포 버전 조합으로 변경 (예: FE v1.2.2, BE v2.1.3, AI v0.5.0)
2. **통합 CI 재실행**:
    - 아티팩트 다운로드
    - 통합 테스트
3. **통합 CD 재배포**:
    - 정상 배포 프로세스로 진행

## 9. 모니터링 및 알림

### 9.1 배포 상태 모니터링

### 배포 진행 상황 추적

GitHub Actions 워크플로우 대시보드에서 실시간 모니터링:

- 각 워크플로우 스텝의 실행 시간
- 통과/실패 상태
- 에러 로그 확인

### 배포 후 서비스 상태

배포 완료 후 1시간 동안의 서비스 상태 모니터링:

- **메모리 사용량**: 초기 스파이크 후 안정화 여부
- **에러율**: API 5XX 에러 증가 여부
- **응답 시간**: 평균 응답 시간 변화
- **데이터베이스 연결**: 연결 풀 상태
- **외부 API 호출**: AI API, 타사 서비스 정상성

### 모니터링 도구

- 애플리케이션 로그 (**`~/app/*/logs/`**) 확인

### 9.2 알림 설정

### 배포 단계별 알림

**통합 CI 완료 알림**:

예시

```
채널: #deployment
메시지: "통합 CI 성공 - FE v1.2.3, BE v2.1.4, AI v0.5.1"
```

**통합 CI 실패 알림** (중요):

예시

```
채널: #deployment-alerts (긴급 채널)
메시지: "통합 CI 실패 - 통합 테스트 실패
  실패 이유: FE-BE API 호출 타임아웃
  관리자 확인 필요
```

**배포 시작 알림**:

예시

```
채널: #deployment
메시지: "배포 시작 - EC2 인스턴스
  배포자: admin@company.com
  예상 소요 시간: 2분"
```

**배포 성공 알림**:

예시

```
채널: #deployment
메시지: "배포 완료 - 2분 23초 소요
  FE v1.2.3 | BE v2.1.4 | AI v0.5.1
  모든 헬스체크 및 스모크 테스트 통과"
```

**배포 실패/롤백 알림** (중요):

예시

```
채널: #deployment-alerts
메시지: "배포 실패 - 자동 롤백 실행
  실패 단계: 스모크 테스트
  실패 세부 단계: FE 렌더링 테스트
  복구: v1.2.2로 롤백
```

### 알림 채널 및 수신자

| **이벤트** | **채널** | **우선순위** |
| --- | --- | --- |
| 배포 시작/완료 | #deployment | 낮음 |
| 통합 CI 실패 | #deployment-alerts | 높음 |
| 배포 실패/롤백 | #deployment-alerts | 긴급 |
| 배포 후 에러 증가 | #alerts | 높음 |
| 헬스체크 장시간 실패 | #alerts | 중간 |

### 알림 전송 방식

- **Discord**: 주 알림 채널 (실시간, 빠른 대응)
- **Email**: 배포 완료 보고서 (기록용, 감사 추적)

---

# 파이프라인 구성 명세

## 10. 트리거 조건

### 서비스별 CI

- 트리거: `push` to `main` (PR merge 결과)
- 결과:
    - 품질 통과 시, 통합 repo의 manifest 파일에서 해당 서비스 ref를 최신 sha로 갱신하는 PR 생성
- 통합CI/CD 자동 연계: **없음**

### 통합 CI - 수동

- 트리거: `workflow_dispatch`
- 입력 옵션:
    - `use_latest=true/false` (true면 각 repo main 최신 sha를 가져와 테스트)
    - 또는 manifest를 그대로 사용
- 결과: 통합 검증 결과만 제공 (배포 없음)

### 통합 CI + CD - 배포용

- 트리거: `push tags: v*`
- 절차:
    - manifest 기준 체크아웃/빌드/번들 생성
    - EC2 배포
    - 실패 시 롤백

---
## 11. 배포 스크립트 명세

### 11.1 **FE/BE/AI CI워크플로우**

**목표:**

- `feature` 브랜치에서 작업 후, `main`에 PR을 보내면 **CI**가 실행됩니다.
- `ref` 수정 없이, 코드 품질 검사 및 빌드를 진행하고, 아티팩트만 저장합니다.

<details>
<summary>Frontend CI</summary>

```yaml
name: Frontend CI

on:
  push:
    branches: ["main"]  # main 브랜치에 푸시될 때 CI 실행
  pull_request:
    branches: ["main"]  # PR이 main에 merge될 때 CI 실행

jobs:
  build-test:
    runs-on: ubuntu-latest  # 우분투 최신 버전에서 실행

    steps:
      # 1. 저장소 체크아웃
      - uses: actions/checkout@v4

      # 2. Node.js 환경 설정 + npm 캐시
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"  # npm 캐시 사용

      # 3. 의존성 설치
      - run: npm ci  # 의존성 설치

      # 4. 코드 품질 검사 (Lint)
      - run: npm run lint  # 코드 품질 검사 (ESLint 등)

      # 5. 테스트 + 커버리지
      - run: npm test --coverage  # 테스트 실행 및 커버리지 리포트 생성

      # 6. 빌드
      - run: npm run build  # 프로덕션 빌드 실행

      # 7. 빌드 아티팩트 패키징 및 업로드 (PR 제외)
      - name: Upload artifact
        if: github.event_name != 'pull_request'
        run: |
          # 아티팩트 압축
          tar -czf fe-${{ github.sha }}.tar.gz .next public package.json next.config.* coverage/
          
          # 아티팩트 업로드
          uses: actions/upload-artifact@v4
          with:
            name: fe-${{ github.sha }}
            path: fe-${{ github.sha }}.tar.gz
```
</details>

<details>
<summary>Backend CI</summary>

```yaml
name: Backend CI

on:
  push:
    branches: ["main"]  # main 브랜치에 푸시될 때 CI 실행
  pull_request:
    branches: ["main"]  # PR이 main에 merge될 때 CI 실행

jobs:
  build-test:
    runs-on: ubuntu-latest  # 우분투 최신 버전에서 실행

    services:
      mysql:
        image: mysql:8  # MySQL 컨테이너 실행
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: qfeed_test
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h127.0.0.1 -uroot -proot"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=10

    steps:
      # 1. 저장소 체크아웃
      - uses: actions/checkout@v4

      # 2. Java 환경 설정 + Gradle 캐시
      - uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: "17"
          cache: "gradle"  # Gradle 캐시 사용

      # 3. Checkstyle 코드 스타일 검사
      - name: Checkstyle Code Style
        run: |
          ./gradlew checkstyleMain checkstyleTest

      # 4. 테스트 + JaCoCo 커버리지
      - run: ./gradlew test jacocoTestReport

      # 5. JAR 빌드
      - run: ./gradlew bootJar -x test

      # 6. 빌드 아티팩트 패키징 및 업로드 (PR 제외)
      - name: Upload JAR artifact
        if: github.event_name != 'pull_request'
        run: |
          # 아티팩트 압축
          tar -czf be-${{ github.sha }}.tar.gz build/libs/*.jar build/reports/jacoco/test/html/ build/reports/checkstyle/
          
          # 아티팩트 업로드
          uses: actions/upload-artifact@v4
          with:
            name: be-${{ github.sha }}
            path: be-${{ github.sha }}.tar.gz
```
</details>

<details>
<summary>AI CI</summary>

```yaml
name: AI Server CI

on:
  push:
    branches: ["main"]  # main 브랜치에 푸시될 때 CI 실행
  pull_request:
    branches: ["main"]  # PR이 main에 merge될 때 CI 실행

jobs:
  lint-test:
    runs-on: ubuntu-latest  # 우분투 최신 버전에서 실행

    services:
      mysql:
        image: mysql:8  # MySQL 컨테이너 실행
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: qfeed_test
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h127.0.0.1 -uroot -proot"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=10

    steps:
      # 1. 저장소 체크아웃
      - uses: actions/checkout@v4

      # 2. Python 환경 설정 + pip 캐시
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"  # pip 캐시 사용

      # 3. pip 업그레이드
      - run: python -m pip install --upgrade pip

      # 4. 의존성 설치
      - run: pip install -r requirements.txt

      # 5. 코드 품질 검사 (Ruff)
      - run: ruff check .

      # 6. 테스트 + 커버리지
      - run: pytest

      # 7. 빌드 아티팩트 패키징 및 업로드 (PR 제외)
      - name: Upload AI artifact
        if: github.event_name != 'pull_request'
        run: |
          # 아티팩트 압축
          tar -czf ai-${{ github.sha }}.tar.gz ai/ requirements.txt htmlcov/
          
          # 아티팩트 업로드
          uses: actions/upload-artifact@v4
          with:
            name: ai-${{ github.sha }}
            path: ai-${{ github.sha }}.tar.gz
```
</details>

### 11.2 **통합 CI 워크플로우 (수동 실행)**

**목표:**

- **통합 CI**는 **수동으로** 실행됩니다. 최신 **서비스 버전**을 가져와서 연동 테스트만 진행합니다.

<details>
<summary>통합 CI 워크플로우</summary>
    
    ```yaml
    name: Integration CI
    
    on:
      workflow_dispatch:  # 수동 실행을 위한 트리거
    
    jobs:
      integration:
        runs-on: ubuntu-latest  # 우분투 최신 버전에서 실행
    
        steps:
          # 1. 저장소 체크아웃 (통합 레포지토리)
          - uses: actions/checkout@v4
    
          # 2. 각 서비스의 최신 아티팩트 다운로드 (FE, BE, AI)
          - name: Download FE Artifact
            uses: actions/download-artifact@v4
            with:
              name: fe-latest
              path: frontend
    
          - name: Download BE Artifact
            uses: actions/download-artifact@v4
            with:
              name: be-latest
              path: backend
    
          - name: Download AI Artifact
            uses: actions/download-artifact@v4
            with:
              name: ai-latest
              path: ai
    
          # 3. 통합 테스트 (연동 테스트)
          - name: Run minimal integration smoke tests
            run: |
              echo "1. BE -> DB connection check"
              echo "2. BE -> AI contract check"
              echo "3. Verify that all services are up and responsive"
    
    ```
</details>

### 11.3. **통합 CI/CD 워크플로우 (배포 포함)**

**목표:**

- `v*` 태그 push 시 **통합 CI+CD**가 실행되어 **빌드, 번들 생성, EC2 배포**까지 자동화됩니다.
- 배포는 반드시 **tag push**를 통해서만 이루어집니다.

<details>
<summary>통합 CI/CD 워크플로우</summary>
    
    ```yaml
    name: CI + CD (Release Deploy)
    
    on:
      push:
        tags:
          - "v*"  # v1.0.0, v1.1.0 등의 버전 태그가 push될 때 트리거
    
    jobs:
      build-deploy:
        runs-on: ubuntu-latest  # 최신 우분투 환경에서 실행
    
        steps:
          # 1. 저장소 체크아웃 (통합 레포지토리)
          - uses: actions/checkout@v4
    
          # 2. release.yml 파일을 파싱하여 서비스별 repo와 version 정보 가져오기
          - name: Read release.yml
            id: rel
            run: |
              python - <<'PY'
              import yaml, os
              d = yaml.safe_load(open("release.yml", "r", encoding="utf-8"))
              def out(k, v):
                with open(os.environ["GITHUB_OUTPUT"], "a", encoding="utf-8") as f:
                  f.write(f"{k}={v}\n")
              out("fe_repo", d["frontend"]["repository"])
              out("fe_version",  d["frontend"]["version"])
              out("be_repo", d["backend"]["repository"])
              out("be_version",  d["backend"]["version"])
              out("ai_repo", d["ai"]["repository"])
              out("ai_version",  d["ai"]["version"])
              PY
    
          # 3. 각 서비스의 아티팩트 다운로드 (release.yml 기준 버전)
          - name: Download FE Artifact
            uses: actions/download-artifact@v4
            with:
              name: fe-${{ steps.rel.outputs.fe_version }}
              path: frontend
    
          - name: Download BE Artifact
            uses: actions/download-artifact@v4
            with:
              name: be-${{ steps.rel.outputs.be_version }}
              path: backend
    
          - name: Download AI Artifact
            uses: actions/download-artifact@v4
            with:
              name: ai-${{ steps.rel.outputs.ai_version }}
              path: ai
    
          # 4. 배포용 번들 생성
          - name: Create release bundle
            run: |
              mkdir -p dist/bundle/frontend dist/bundle/backend dist/bundle/ai
              
              # FE 파일들
              rsync -a frontend/.next dist/bundle/frontend/
              rsync -a frontend/public dist/bundle/frontend/ || true
              cp frontend/package.json dist/bundle/frontend/ || true
    
              # BE JAR 파일
              cp backend/build/libs/*.jar dist/bundle/backend/app.jar
    
              # AI 파일들
              rsync -a ai/ dist/bundle/ai/ --exclude ".venv" --exclude "__pycache__" --exclude ".git"
    
              # manifest.json 작성
              cat > dist/bundle/manifest.json <<EOF
              {
                "release_id": "${{ github.ref }}",
                "frontend": { "repo": "${{ steps.rel.outputs.fe_repo }}", "ref": "${{ steps.rel.outputs.fe_version }}" },
                "backend":  { "repo": "${{ steps.rel.outputs.be_repo }}", "ref": "${{ steps.rel.outputs.be_version }}" },
                "ai":       { "repo": "${{ steps.rel.outputs.ai_repo }}", "ref": "${{ steps.rel.outputs.ai_version }}" }
              }
              EOF
    
              # 아티팩트 번들 생성
              tar -czf dist/release-bundle.tgz -C dist/bundle .
    
          # 5. 아티팩트 업로드
          - uses: actions/upload-artifact@v4
            with:
              name: release-bundle
              path: dist/release-bundle.tgz
    
      deploy:
        needs: build-deploy
        runs-on: ubuntu-latest
        environment: production
    
        steps:
          - uses: actions/download-artifact@v4
            with:
              name: release-bundle
              path: ./bundle
    
          - name: Prepare SSH key
            run: |
              mkdir -p ~/.ssh
              echo "${{ secrets.PROD_SSH_KEY }}" > ~/.ssh/id_rsa
              chmod 600 ~/.ssh/id_rsa
    
          - name: Upload bundle to EC2
            run: |
              ssh -o StrictHostKeyChecking=no ${{ secrets.PROD_USER }}@${{ secrets.PROD_HOST }} "mkdir -p /srv/qfeed/incoming/${{ needs.build-deploy.outputs.release_id }}"
              scp -o StrictHostKeyChecking=no ./bundle/release-bundle.tgz ${{ secrets.PROD_USER }}@${{ secrets.PROD_HOST }}:/srv/qfeed/incoming/${{ needs.build-deploy.outputs.release_id }}/release-bundle.tgz
    
          - name: Deploy on EC2
            run: |
              ssh -o StrictHostKeyChecking=no ${{ secrets.PROD_USER }}@${{ secrets.PROD_HOST }} "sudo /srv/qfeed/bin/deploy.sh deploy ${{ needs.build-deploy.outputs.release_id }}"
    
    ```
</details>

### 11.4 배포 스크립트

- 표준 경로
    
    ```bash
    /srv/qfeed/
      incoming/<release_id>/release-bundle.tgz
      releases/<release_id>/
      current -> /srv/qfeed/releases/<release_id>
    ```
    
- 공통 스크립트 `/srv/qfeed/bin/deploy.sh`
    - 포함 기능:
        - 프로세스 종료(stop)
        - 새 버전 실행(current 스위치 + start)
        - 헬스체크(실패 시 자동 롤백)
    <details>
    <summary>스크립트</summary>
        
        ```bash

        set -euo pipefail
        
        # 애플리케이션 디렉토리 설정
        APP_DIR="/srv/qfeed"
        RELEASES_DIR="$APP_DIR/releases"
        CURRENT_LINK="$APP_DIR/current"
        
        # 서비스 이름
        SVC_WEB="qfeed-web"
        SVC_API="qfeed-api"
        SVC_AI="qfeed-ai"
        
        # Nginx 설정 파일 경로
        NGINX_MAINT="/etc/nginx/sites-available/qfeed_maintenance.conf"
        NGINX_PROD="/etc/nginx/sites-available/qfeed_prod.conf"
        NGINX_ENABLED="/etc/nginx/sites-enabled/qfeed.conf"
        
        # 서비스 헬스 체크 URL
        WEB_URL="http://127.0.0.1:3000/"
        API_URL="http://127.0.0.1:8080/health"
        AI_URL="http://127.0.0.1:8000/health"
        
        # 최대 헬스 체크 시도 횟수
        HEALTH_RETRIES=45
        HEALTH_INTERVAL=2
        
        # 배포 시 명령어 오류 및 잘못된 인수 처리
        usage() { echo "Usage: $0 deploy <release_id> | rollback <release_id>"; exit 1; }
        
        # 점검 페이지 활성화 (유지보수 모드)
        maint_on() {
          sudo ln -sf "$NGINX_MAINT" "$NGINX_ENABLED"
          sudo nginx -t
          sudo systemctl reload nginx
        }
        
        # 점검 페이지 비활성화
        maint_off() {
          sudo ln -sf "$NGINX_PROD" "$NGINX_ENABLED"
          sudo nginx -t
          sudo systemctl reload nginx
        }
        
        # 모든 서비스 중지
        stop_all() {
          sudo systemctl stop "$SVC_WEB" || true
          sudo systemctl stop "$SVC_API" || true
          sudo systemctl stop "$SVC_AI" || true
        }
        
        # 모든 서비스 시작
        start_all() {
          sudo systemctl start "$SVC_API"
          sudo systemctl start "$SVC_AI"
          sudo systemctl start "$SVC_WEB"
        }
        
        # 헬스 체크 (서비스가 정상 동작하는지 확인)
        health_check() {
          local i
          for ((i=1; i<=HEALTH_RETRIES; i++)); do
            if curl -fsS "$API_URL" >/dev/null && curl -fsS "$AI_URL" >/dev/null && curl -fsS "$WEB_URL" >/dev/null; then
              return 0
            fi
            sleep "$HEALTH_INTERVAL"
          done
          return 1
        }
        
        # 현재 배포된 버전 확인
        current_release_id() {
          local target
          target="$(readlink -f "$CURRENT_LINK" 2>/dev/null || true)"
          [[ -n "$target" ]] && basename "$target" || echo ""
        }
        
        # 새로운 릴리즈 파일을 지정된 디렉토리로 압축 해제
        unpack_bundle() {
          local release_id="$1"
          local src="/srv/qfeed/incoming/$release_id/release-bundle.tgz"
          local dst="$RELEASES_DIR/$release_id"
        
          [[ -f "$src" ]] || { echo "Missing: $src"; exit 1; }
          mkdir -p "$dst"
          tar -xzf "$src" -C "$dst"
        
          # 파일 검증
          [[ -f "$dst/manifest.json" ]] || { echo "Missing manifest.json"; exit 1; }
          [[ -d "$dst/frontend" ]] || { echo "Missing frontend/"; exit 1; }
          [[ -f "$dst/backend/app.jar" ]] || { echo "Missing backend/app.jar"; exit 1; }
          [[ -d "$dst/ai" ]] || { echo "Missing ai/"; exit 1; }
        }
        
        # 현재 버전에서 새로운 버전으로 스위치
        switch_current() {
          local release_id="$1"
          ln -sfn "$RELEASES_DIR/$release_id" "$CURRENT_LINK"
        }
        
        # 롤백: 이전 버전으로 돌아가기
        rollback_to() {
          local prev="$1"
          stop_all
          switch_current "$prev"
          start_all
          health_check || true
        }
        
        # 새로운 배포 실행
        deploy() {
          local release_id="${1:-}"
          [[ -n "$release_id" ]] || usage
        
          local prev
          prev="$(current_release_id)"
          echo "prev=${prev:-none} target=$release_id"
        
          echo "1) unpack bundle (no downtime)"
          unpack_bundle "$release_id"
        
          echo "2) maintenance ON"
          maint_on
        
          echo "3) stop services (downtime start)"
          stop_all
        
          echo "4) switch current"
          switch_current "$release_id"
        
          echo "5) start services"
          start_all
        
          echo "6) health check (downtime end if OK)"
          if ! health_check; then
            echo "health failed -> rollback"
            [[ -n "${prev:-}" ]] && rollback_to "$prev"
            echo "maintenance stays ON"
            exit 1
          fi
        
          echo "7) maintenance OFF"
          maint_off
          echo "deploy success: $release_id"
        }
        
        # 롤백 (배포 실패시 롤백)
        rollback() {
          local release_id="${1:-}"
          [[ -n "$release_id" ]] || usage
          [[ -d "$RELEASES_DIR/$release_id" ]] || { echo "Release not found: $release_id"; exit 1; }
        
          maint_on
          stop_all
          switch_current "$release_id"
          start_all
          health_check || { echo "rollback health fail (maintenance stays ON)"; exit 1; }
          maint_off
          echo "rollback success: $release_id"
        }
        
        # 배포와 롤백 실행
        case "${1:-}" in
          deploy) shift; deploy "${1:-}" ;;
          rollback) shift; rollback "${1:-}" ;;
          *) usage ;;
        esac
        
        ```
    </details>


---

## 12. 시크릿 관리

### 12.1 GitHub Secrets 구성

- 통합 repo:
    - `PROD_HOST`, `PROD_USER`, `PROD_SSH_KEY`
    - 알림용 webhook

### 12.2 SSH 키 관리

- 개인 키 사용 금지, **배포 전용 키** 발급
- 배포 전용 계정은 최소 권한 원칙 적용
    - `systemctl start/stop/status`, `nginx reload`, `ln -sf` 정도만 sudo 허용

### 12.3 환경변수 관리 (런타임 시크릿)

- 런타임 환경변수(DB 비밀번호, LLM API 키 등)는 GitHub Secrets가 아니라 **서버의 env 파일**로 관리
- 예:
    - `/srv/qfeed/shared/env/backend.env`
    - `/srv/qfeed/shared/env/ai.env`
    - `/srv/qfeed/shared/env/frontend.env`

---

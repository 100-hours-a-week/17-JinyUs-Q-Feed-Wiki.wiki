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

예시
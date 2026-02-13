# GitHub 핵심 기능 정리  


## Issue
> 프로젝트 진행 상황을 체계적으로 관리하는 중심 도구

### 정의
Issue는 프로젝트에서 발생하는 작업, 버그, 기능 제안, 논의 사항 등을 등록하고 관리하는 기능이다.  
하나의 작업 단위를 기록하고 진행 상황을 추적하는 데 사용된다.

### 활용 방식

- 버그 리포트 작성  
- 새로운 기능이나 아이디어 제안 및 기록  
- 작업(To-do) 단위 관리  
- 논의가 필요한 사항 기록  
- 변경 요청 관리  

### 주요 기능 요소

- Label: `bug`, `enhancement`, `documentation` 등 작업 분류  
- Assignee: 담당자 지정  
- Issue Template: 작성 형식 표준화  
- Pull Request와 연결 가능: Issue 해결 코드와 연계  

### ISO26262 연계  
- 요구사항 Traceability 확보  
- 변경 이력 기록  
- Safety 관련 이슈 추적 가능  

## Pull Request (PR)
> 협업에서 가장 중요한 품질 관리 장치

### 정의
Pull Request는 브랜치에서 수정한 코드를 메인 브랜치에 병합하기 전에 검토를 요청하는 기능이다.

### 기본 사용 흐름

1. 새로운 브랜치 생성  
2. 코드 수정 후 커밋  
3. Pull Request 생성  
4. 코드 리뷰 진행  
5. 승인 후 Merge  
6. 작업 브랜치 삭제  

### 활용 방식

- 코드 변경 전 동료 검토 수행  
- 논리 오류, 스타일 문제 점검  
- 팀 내 코드 품질 유지  
- Issue와 연결하여 작업 이력 관리  
- 병합 전 토론 및 수정 가능  

### ISO26262 연계  
- Change Management 수행  
- 형상 변경 승인 기록 확보  
- Code Review Evidence 확보  

## Wiki
> README에 담기 어려운 상세 문서를 체계적으로 관리하는 공간

### 정의
Wiki는 저장소 내에서 프로젝트 문서를 작성하고 관리하는 공간이다.  
Markdown 기반으로 문서를 작성할 수 있다.

### 활용 방식

- 요구사항 문서 정리  
- 설계 문서 관리  
- 코딩 가이드라인 공유  
- 테스트 전략 정리  
- 회의록 및 분석 자료 저장  
- 팀 지식 저장소(Knowledge Base) 운영  

### ISO26262 연계  
- Work Product 문서화  
- Safety Audit 대응 문서 저장소  

## GitHub Actions
> 사람이 직접 하지 않아도 되는 검증 및 테스트를 자동으로 수행

### 정의
GitHub Actions는 Push, Pull Request 등 특정 이벤트가 발생했을 때 자동으로 작업을 실행하는 CI/CD 기능이다.

### 기본 구성 요소

- Workflow: 전체 자동 실행 프로세스 (YAML 파일)  
  - 여러 Job으로 구성되고, Event에 의해 트리거 될 수 있는 자동화된 프로세스  
  - YAML 파일로 작성되고, `.github/workflows` 폴더 아래에 저장됨  
- Event: 실행 트리거 (ex. Push, Pull Request, Cron, Webhook)  
- Job: 실행 단위  
  - 여러 Step으로 구성되고, 가상 환경의 인스턴스에서 실행됨  
  - 다른 Job에 의존 관계를 가질 수 있고, Workflow 안에서 병렬 혹은 순차적으로 실행 가능  
- Step: Job 내부에서 순차적으로 실행되는 명령  
- Action: 재사용 가능한 실행 모듈  
  - Workflow의 가장 작은 빌드 단위 (Smallest portable building block)  
  - Custom Action 작성 혹은 마켓플레이스에서 양식을 다운로드 받아 사용할 수 있음  

### 사용 방법  
1. Workflow 생성  
  a. 저장소 루트에 `.github/workflows` 폴더 생성  
  b. 양식이 있는 YAML 파일 생성 및 편집  
2. Workflow 실행  
3. 실행 결과 확인  

### 활용 방식  

- 코드 Push 시 자동 빌드  
- Pull Request 시 자동 테스트 실행  
- 정적 분석 자동 수행  
- 테스트 결과 자동 기록  
- 반복 작업 자동화  

### ISO26262 연계  
- Verification Evidence 자동 생성
- 반복 검증 자동화
- 품질 지표 관리 가능
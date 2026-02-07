# Github 기능 조사
<br>

# Issue


## Issue란?

- 버그 리포트
- 새로운 기능이나 아이디어 제안 및 기록
- 논의가 필요한 사항
- 프로젝트 작업 계획(To-do 단위)

위와 같은 프로젝트 관련 내용을 등록하고, 진행 상황을 추적·관리하는 것

참고) Issue Template를 사용해서 형식 지정 가능

<br>


# Wiki

## Wiki란?

- GitHub 저장소에서 간단한 문서를 작성하고 관리할 수 있는 기능
- Markdown 형식을 사용하여 문서 작성
    
<br>


# PR(Pull Request)


## Pull Request란?

- 새로운 코드 변경사항을 원본 소스 코드에 병합하기 위해 제안하는 것

## Pull Request

1. 새로운 브랜치 생성
2. 코드 수정 후 커밋
3. Compare&pull request 
4. Create pull request
5. merge
6. 사용했던 branch 삭제

<br>


# Action

## Action이란?

- github에서 제공하는 CI/CD
- 특정 이벤트에 맞춰 자동으로 작업 실행 가능

## 기본 구성

### Workflow

- GitHub Action의 전체 실행 과정
    - 여러 Job으로 구성되고, Event에 의해 트리거될 수 있는 자동화된 프로세스
    - 최상위 개념
- YAML 파일로 작성되고 `.github/workflows` 폴더 아래에 저장됨

### Event

- 실행하는 특정 활동 or 규칙
- ex) Push, Pull Request, Cron, Webhook

### Job

- 여러 Step으로 구성되고, 가상 환경의 인스턴스에서 실행됨
- 다른 Job에 의존 관계를 가질 수 있고, Workflow 안에서 병렬 or 순차적으로 실행 가능

### Step

- Job 내부에서 순차적으로 실행되는 명령

### Action

- Workflow의 가장 작은 빌드 단위 (smallest portable building block)
- 재사용 가능한 컴포넌트
- custom action 작성 or 마켓 플레이스에서 다운로드 가능

## Action

1. Workflow 생성
    1. 저장소 루트에  `.github/workflows` 폴더 생성
    2. YAML 파일 작성
2. Workflow 실행
3. 실행 결과 확인
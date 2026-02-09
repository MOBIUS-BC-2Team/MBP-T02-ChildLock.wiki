# ISO 26262 기반 Automotive SW 개발에서 GitHub 기능 활용 방안
## 1. 목적

본 문서는 ISO 26262 기반 자동차 소프트웨어 개발 프로젝트 수행 시 요구되는
형상 관리(Configuration Management), 변경 관리(Change Management), 추적성(Traceability), 검증 증적 관리(Verification Evidence) 를 만족하기 위해
형상 관리 및 협업 도구인 GitHub 의 핵심 기능(Issue, Wiki, Pull Request, Actions)을 어떻게 활용할 것인지 정의한다.
---
## 2. ISO 26262 관점에서 GitHub 활용 개요
ISO 26262 요구 영역 | GitHub 기능 | 활용 목적
-- | -- | --
Requirement Traceability | Issue | 요구사항, 결함, 변경요청 관리
Configuration Management | Pull Request | 코드 변경 승인 및 형상 통제
Work Product Documentation | Wiki | 설계문서, 프로세스 문서 관리
Verification Evidence | Actions | 테스트 자동화 및 검증 기록
Change Impact Analysis | Issue + PR Link | 변경 영향 분석 및 기록 유지
---
## 3. GitHub 기능별 활용 방안
### 3.1 Issue 활용

Issue는 요구사항 관리, 결함 관리, 변경 요청(Change Request) 관리의 핵심 수단으로 활용한다.

**활용 방식**

- Requirement Issue : 기능 요구사항 등록
- Defect Issue : 결함 관리
- Change Request Issue : 변경 요청 관리
- Risk Issue : Safety Risk 관리

**ISO 26262 연계**

* 요구사항 Traceability 확보
* 변경 이력 기록
* Safety 관련 이슈 추적 가능

### 3.2 Wiki 활용

Wiki는 프로젝트의 공식 개발 문서(Work Product) 관리 저장소로 활용한다.

**관리 대상**

* Software Architecture Document
* Design Specification
* Coding Guideline
* Safety Concept
* Test Strategy
* 개발 프로세스 문서

**ISO 26262 연계**

* Work Product 문서화
* Safety Audit 대응 문서 저장소

### 3.3 Pull Request(PR) 활용

PR은 모든 소프트웨어 변경에 대해 필수적으로 사용한다.

**활용 방식**

* 모든 코드 변경은 PR을 통해 수행
* 최소 1인 이상의 Reviewer 승인 필요
* Issue 번호 연동하여 Traceability 확보
* 변경 영향 분석 기록

**ISO 26262 연계**

* Change Management 수행
* 형상 변경 승인 기록 확보
* Code Review Evidence 확보

### 3.4 GitHub Actions 활용

Actions는 자동화된 검증 및 품질 확보를 위해 활용한다.

**활용 방식**

* Build 자동 수행
* Unit Test 자동 실행
* Static Analysis 수행
* Test Result 저장

**ISO 26262 연계**

* Verification Evidence 자동 생성
* 반복 검증 자동화
* 품질 지표 관리 가능

---
4. Traceability 구조 예시
```
Requirement Issue
        ↓
 Change Request Issue
        ↓
 Pull Request (코드 변경)
        ↓
 GitHub Actions (Test 실행)
        ↓
 Test Report (Verification Evidence)
```

---
## 5. 기대 효과

* ISO 26262 요구사항 기반 개발 프로세스 체계화
* 변경 관리 및 형상 관리 자동화
* 요구사항 → 코드 → 테스트 간 추적성 확보
* Audit 대응 자료 자동 축적
* 협업 효율 향상

---
## 6. 결론

GitHub의 Issue, Wiki, Pull Request, Actions 기능을 체계적으로 활용하면
ISO 26262에서 요구하는 Configuration Management, Change Management, Traceability, Verification Evidence 관리를 효과적으로 수행할 수 있으며,
자동차 기능 안전 개발 프로세스를 지원하는 통합 개발 환경을 구축할 수 있다.
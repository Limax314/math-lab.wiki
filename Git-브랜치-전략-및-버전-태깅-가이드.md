# Git 브랜치 전략 및 버전 태깅 가이드

본 문서는 프로젝트의 안정적인 버전 관리와 원활한 협업을 위한 Git 브랜치 운용 규칙 및 시맨틱 버저닝(Semantic Versioning) 가이드를 정리한 문서입니다.

---

## 1. 브랜치 구조 및 역할

```mermaid
gitGraph
   commit id: "v1.0.0" tag: "v1.0.0"
   branch develop
   checkout develop
   commit id: "init-develop"
   branch feature/problem-01
   checkout feature/problem-01
   commit id: "add solution"
   commit id: "add proof"
   checkout develop
   merge feature/problem-01
   checkout main
   merge develop tag: "v1.1.0"
```

| 브랜치명    | 기본 권한                   | 대상/역할                                                  | 머지 방식                                      |
| :---------- | :-------------------------- | :--------------------------------------------------------- | :--------------------------------------------- |
| `main`      | **보호 브랜치 (Protected)** | 상용/안정화 브랜치. 언제든 빌드 및 배포가 가능한 상태 유지 | `develop` 또는 `hotfix/*`의 PR을 통해서만 머지 |
| `develop`   | 개발 통합 브랜치            | 다음 릴리스를 위해 개발 중인 내용이 모이는 중심 브랜치     | `feature/*`, `bugfix/*`의 PR을 통해 머지       |
| `feature/*` | 작업 브랜치                 | 새로운 기능, 수학 문제 풀이 및 정리 추가                   | 작업 완료 후 `develop`으로 PR 생성             |
| `bugfix/*`  | 작업 브랜치                 | 개발 도중 발견된 버그 및 오류 수정                         | 작업 완료 후 `develop`으로 PR 생성             |
| `hotfix/*`  | 긴급 수정 브랜치            | `main` 브랜치에 배포된 버전의 긴급 오류 수정               | `main`과 `develop` 양쪽에 머지                 |

---

## 2. 브랜치 상세 운영 규칙

### 2.1. `main`

- 제품(또는 공식 연구 결과물)의 **최종 릴리스 버전**이 보관되는 브랜치입니다.
- **직접 푸시(`git push origin main`)는 엄격히 금지**되며, GitHub Ruleset 또는 Branch Protection Rule에 의해 보호됩니다.
- 머지가 이루어질 때마다 버전 태그(`vX.Y.Z` 또는 필요 시 프리릴리스 태그)를 생성합니다.

### 2.2. `develop`

- 일상적인 개발 작업이 통합되는 기본 개발 브랜치입니다.
- 기능 개발 브랜치들이 분기되는 출발점이자, 검증을 거쳐 합쳐지는 도착점입니다.

### 2.3. 작업 브랜치 네이밍 및 수명 주기

- 브랜치는 목적에 맞는 접두사를 사용하고 영문 소문자와 하이픈(`-`)을 권장합니다.
  - 문제 풀이 및 기능 추가: `feature/이슈번호-내용` (예: `feature/prob-101-lean-proof`)
  - 오류 수정: `bugfix/이슈번호-내용` (예: `bugfix/fix-latex-build`)
  - 문서/환경 설정: `docs/readme-update`, `chore/setup-ci`
- **수명 주기**:
  1. `develop` 최신 상태에서 브랜치 생성 (`git checkout -b feature/... develop`)
  2. 작업 후 커밋 및 원격 저장소 푸시
  3. GitHub에서 `develop` 브랜치를 베이스로 Pull Request(PR) 생성
  4. 코드 리뷰 및 CI 통과 후 머지
  5. 머지 완료 후 로컬 및 원격 작업 브랜치 삭제

---

## 3. 시맨틱 버저닝 (Semantic Versioning)

버전 태그는 [SemVer 2.0.0](https://semver.org/lang/ko/) 표준을 따르며 `v<Major>.<Minor>.<Patch>[-<Pre-release>]` 형식으로 지정합니다.

```
v1.2.3-alpha.1
│ │ │ └─ Pre-release : 사전 릴리스 식별자 (alpha, beta, rc 등)
│ │ └─── Patch       : 하위 호환되는 버그 수정, 문서 보완, 오탈자 교정
│ └───── Minor       : 하위 호환성을 유지하는 신규 기능/문제 추가
└─────── Major       : 하위 호환되지 않는 대규모 구조 개편 및 핵심 변경 사항
```

### 3.1. 정식 버전 번호 증가 기준

- **Major (X.0.0)**:
  - Lean 4 메이저 버전 업그레이드로 인한 기존 코드의 대규모 호환성 단절
  - 프로젝트 폴더 구조 및 코어 빌드 파이프라인 전면 개편
- **Minor (1.X.0)**:
  - 새로운 문제 카테고리나 다수의 문제 풀이/정리 세트 추가
  - 기존 코드의 호환성을 해치지 않는 새로운 유틸리티/검증 툴 도입
- **Patch (1.0.X)**:
  - 기존 풀이 코드의 리팩토링, 오탈자 및 주석 수정
  - LaTeX 문서 조판 서식 개선 또는 린트 오류 수정

### 3.2. 프리버전(Pre-release) 태그 규칙

정식 버전 배포 전 사전 테스트, 실험적 기능 검증, 피드백 수집을 위해 프리버전 태그를 발행합니다.  
하이픈(`-`) 뒤에 단계별 식별자(`alpha`, `beta`, `rc`)를 붙이고, 버그 수정이나 변경 사항이 누적되면 점(`.`)과 순번(예: `.1`, `.2`)을 추가하여 버전을 갱신합니다.

| 식별자  | 단계                          | 네이밍 예시                        | 설명 및 전환 기준                                                                                                  |
| :------ | :---------------------------- | :--------------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| `alpha` | 초기 개발 및 프로토타입       | `v1.0.0-alpha`<br>`v1.0.0-alpha.1` | 기능 개발 진행 중이거나 실험적 검증 단계. 인터페이스, 빌드 구성, 증명 코드가 불안정하며 언제든 변경될 수 있음      |
| `beta`  | 기능 동결 및 안정화           | `v1.0.0-beta`<br>`v1.0.0-beta.1`   | 목표한 기능 구현 완료(Feature Freeze) 후 버그 수정, 문서 보강 및 전반적인 안정성 테스트에 집중하는 단계            |
| `rc`    | 출시 후보 (Release Candidate) | `v1.0.0-rc.1`<br>`v1.0.0-rc.2`     | 정식 릴리스 직전 최종 점검 버전. 치명적인 결함이 발견되지 않으면 해당 빌드가 그대로 정식 릴리스(`v1.0.0`)로 승격됨 |

#### 버전 우선순위 (Precedence)

SemVer 표준에 따라 동일한 `Major.Minor.Patch` 번호 내에서 프리버전은 항상 정식 버전보다 낮은 우선순위를 갖습니다:

```
1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-beta < 1.0.0-beta.1 < 1.0.0-rc.1 < 1.0.0 (정식)
```

---

## 4. Git 태그 생성 및 관리 명령어

`main` 브랜치에 릴리스를 반영할 때 다음 명령어로 태그를 생성하고 푸시합니다.

### 4.1. 태그 생성 (Annotated Tag 권장)

태그 생성자, 날짜, 릴리스 메시지를 기록하는 주석부(Annotated) 태그를 사용합니다.

```bash
# 최신 main 브랜치로 이동
git checkout main
git pull origin main

# 1) 정식 릴리스 태그 생성
git tag -a v1.0.0 -m "Release v1.0.0: Initial problem set and Lean proof setup"

# 2) 프리버전(사전 릴리스) 태그 생성 예시
git tag -a v1.0.0-alpha.1 -m "Pre-release v1.0.0-alpha.1: Prototype problem set"
git tag -a v1.0.0-rc.1 -m "Release Candidate v1.0.0-rc.1: Final testing before v1.0.0"
```

### 4.2. 태그 확인 및 원격 푸시

```bash
# 태그 목록 확인
git tag -n

# 특정 태그만 원격 저장소로 푸시
git push origin v1.0.0
# 프리버전 태그 푸시
git push origin v1.0.0-alpha.1

# (선택) 로컬의 모든 태그 일괄 푸시
# git push origin --tags
```

### 4.3. 태그 삭제 (실수로 잘못 생성한 경우)

```bash
# 로컬 태그 삭제
git tag -d v1.0.0-alpha.1

# 원격 태그 삭제
git push origin --delete v1.0.0-alpha.1
```

---

## 5. GitHub Releases 연동

`vX.Y.Z` 또는 프리버전(`vX.Y.Z-alpha.*`, `vX.Y.Z-rc.*` 등) 태그가 푸시되면 GitHub 저장소의 **Releases** 페이지에서 해당 태그를 선택하여 릴리스를 발행할 수 있습니다.

- **Generate release notes**: PR 및 커밋 내역을 자동으로 수집하여 변경점 목록을 생성합니다.
- **Set as a pre-release**: `alpha`, `beta`, `rc` 등의 프리버전 태그인 경우 이 옵션을 체크하여 사용자에게 사전 검증용 빌드임을 명시합니다.
- **Set as the latest release**: 프리버전 태그는 체크를 해제하고, 안정화된 정식 릴리스(`vX.Y.Z`) 배포 시에만 최신 릴리스로 설정합니다.

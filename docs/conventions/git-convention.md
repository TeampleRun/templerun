# Git Convention

> 팀 프로젝트의 브랜치, 커밋, 이슈, PR 흐름을 통일하기 위한 규칙 문서입니다.
> 프로젝트 주제가 확정되기 전까지도 공통 협업 규칙으로 사용합니다.

---

## Git Flow

```txt
main <- develop <- feature/*
main <- release/*
develop <- hotfix/*
```

| 브랜치 | 용도 |
| --- | --- |
| `main` | 배포 브랜치 |
| `develop` | 개발 브랜치. feature 브랜치가 merge되는 통합 브랜치 |
| `feature/*` | 기능 개발 브랜치 |
| `hotfix/*` | 긴급 수정 브랜치 |
| `release/*` | 배포 준비 브랜치 |

### 기본 흐름

1. 이슈를 생성한다.
2. 이슈 번호에 맞춰 `develop` 브랜치에서 새 작업 브랜치를 생성한다.
3. 작업을 완료하고 커밋 컨벤션에 맞게 커밋한다.
4. Pull Request를 생성한다.
5. CodeRabbit 리뷰를 기본으로 확인한다.
6. 팀원 1명 이상의 승인과 코드리뷰가 있으면 `develop` 브랜치로 squash merge한다.
7. 머지는 PR 작성자가 직접 진행한다.

---

## Commit Style

| 커밋 유형 | 의미 |
| --- | --- |
| `Feat` | 새로운 기능 추가 |
| `Fix` | 버그 수정 |
| `Docs` | 문서 수정 |
| `Style` | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 |
| `Refactor` | 코드 리팩토링 |
| `Test` | 테스트 코드, 리팩토링 테스트 코드 추가 |
| `Chore` | 패키지 매니저 수정, 그 외 기타 수정 ex) `.gitignore` |
| `Design` | CSS 등 사용자 UI 디자인 변경 |
| `Comment` | 필요한 주석 추가 및 변경 |
| `Rename` | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우 |
| `Remove` | 파일을 삭제하는 작업만 수행한 경우 |
| `!BREAKING CHANGE` | 커다란 API 변경의 경우 |
| `!HOTFIX` | 급하게 치명적인 버그를 고쳐야 하는 경우 |

> 커밋 예시는 소문자 type을 사용합니다. 팀 합의에 따라 대문자 표기(`Feat`) 또는 소문자 표기(`feat`) 중 하나로 통일합니다.
> 기본 권장값은 예시와 같은 소문자 표기입니다.

---

## Commit Convention

### 형식

```txt
커밋유형: 상세설명 (#이슈번호)
```

### 예시

```txt
init: 프로젝트 초기 세팅 (#1)
feat: 메인페이지 개발 (#2)
fix: 로그인 토큰 갱신 오류 수정 (#15)
docs: Git 컨벤션 문서 작성 (#20)
```

### 작성 규칙

- 커밋 유형 뒤에는 콜론과 공백을 붙입니다.
- 상세설명은 현재형 또는 명사형으로 간결하게 작성합니다.
- 마침표는 붙이지 않습니다.
- 가능한 한 커밋 하나에는 하나의 변경 목적만 담습니다.
- 이슈가 있는 작업은 커밋 메시지 끝에 `(#이슈번호)`를 붙입니다.

---

## Branch Convention

### 형식

```txt
Type/#issue-number/description
```

### 예시

```txt
Feat/#1/project-setup
Fix/#15/token-refresh
Docs/#20/git-convention
Hotfix/#21/production-error
Release/#30/v1.0.0
```

### 작성 규칙

- 기능 개발은 `develop` 브랜치에서 새 작업 브랜치를 생성합니다.
- `description`은 kebab-case로 작성합니다.
- 한 브랜치에서는 하나의 이슈 또는 하나의 명확한 작업 단위만 처리합니다.
- `main`, `develop`에는 직접 push하지 않습니다.

---

## Pull Request Flow

1. 작업 브랜치에서 변경사항을 push합니다.
2. `develop` 브랜치를 base로 Pull Request를 생성합니다.
3. PR 템플릿의 필수 항목을 작성합니다.
4. CodeRabbit 리뷰를 확인합니다.
5. CodeRabbit 리뷰 반영 후 Discord에 공유합니다.
6. 팀원 1명 이상의 승인을 받습니다.
7. 리뷰 반영이 끝나면 본인이 squash merge합니다.

### Merge Rule

- 기본 merge 방식은 `squash merge`입니다.
- `main`, `develop` 병합은 PR을 통해서만 진행합니다.
- `main`, `develop`은 최소 1명 이상의 approve가 필요합니다.
- PR 제목은 변경 내용을 한눈에 알 수 있게 작성합니다.
- 충돌이 있으면 PR 작성자가 해결합니다.
- 리뷰 반영 커밋도 커밋 컨벤션을 따릅니다.

---

## Issue Template

이슈 제목은 다음 형식을 권장합니다.

```txt
commitTag: 이슈 이름
```

### 예시

```txt
feat: 메인페이지 개발
fix: 로그인 토큰 갱신 오류 수정
docs: 컨벤션 문서 작성
```

### 이슈 본문 기본 구조

```md
## About

해당 이슈에 대한 내용을 작성해주세요.

## To Do

- [ ] 해당 이슈와 관련된 할 일을 작성해주세요.

## Preview

작업하고자 하는 내용의 뷰를 첨부해주세요.
```

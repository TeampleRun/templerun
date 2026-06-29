# GitHub Repository Settings

이 문서는 TeampleRun 저장소 생성 후 관리자 권한으로 설정해야 하는 항목입니다.

## Branches

- Default branch: `main`
- Active development branch: `develop`
- Feature branches are created from `develop`

## Branch Protection

`main`과 `develop`에 다음 규칙을 적용합니다.

- Require a pull request before merging
- Require approvals: `1`
- Dismiss stale pull request approvals when new commits are pushed
- Require conversation resolution before merging
- Block force pushes
- Block branch deletion

## Merge Strategy

- Enable squash merge
- Disable merge commit
- Disable rebase merge
- Automatically delete head branches after merge

## CodeRabbit

1. GitHub Marketplace에서 CodeRabbit 앱을 TeampleRun 조직 또는 대상 저장소에 설치합니다.
2. CodeRabbit이 PR에 자동 리뷰를 남기는지 확인합니다.
3. PR 작성자는 CodeRabbit 1차 리뷰를 확인하고 수정 사항을 반영합니다.
4. 수정 후 Discord에 공유합니다.
5. 최소 1명 이상의 팀원 approve 후 merge합니다.

## Settings as Code

`.github/settings.yml`은 Probot Settings 앱을 사용할 때 저장소 설정을 코드로 관리하기 위한 파일입니다. Probot Settings 앱을 설치하지 않으면 이 파일은 GitHub 설정에 자동 반영되지 않습니다.


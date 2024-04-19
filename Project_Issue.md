

## 프로젝트 및 이슈 규칙


## 작업 흐름

### 마일스톤 - 이슈 - 브랜치
- **브랜치 작업**: 기능 추가와 같은 작업은 해당 브랜치에서 파생된 브랜치를 생성하여 진행합니다. <br>
중요한 작업은 별도의 이슈로 관리하고, 완료된 후에 한 번에 PR을 합니다.

### 이슈 관리
- **이슈 생성 및 프로젝트 추가**: 새로운 이슈를 생성할 때마다 해당 이슈를 프로젝트(칸반보드)에 추가합니다.
- **이슈 상태 관리**: 작업을 시작하거나 진행 중이라면 프로젝트의 상태를 "In Progress"로 변경합니다.

### 브랜치 관리
- **브랜치 생성**: 모든 작업 브랜치는 `develop` 브랜치에서 파생됩니다.
- **로컬 작업**: 로컬에서 `git remote update` 명령어로 브랜치 상태를 최신으로 유지하고, 해당 브랜치에서 작업을 진행합니다.
- **커밋 관리**: 작업이 완료되면 Commitizen을 사용하여 커밋 후 push를 진행합니다.

### PR(풀 리퀘스트) 관리
- **PR 작성**: 작업한 브랜치에서 `develop`으로 PR을 작성하면서 reviewer, assignees, projects(칸반보드), Linked Issues를 설정합니다.
- **이슈 클로징**: PR 내용에 "Closed #이슈번호"를 포함시킵니다. 이는 PR이 병합되면 연결된 이슈가 자동으로 종료됩니다.
- **리뷰 과정**: 생성한 PR에서 프로젝트의 상태를 "Review in Progress"로 변경합니다. 리뷰가 완료되고 승인되면 병합을 진행합니다.
- **작업 완료**: 프로젝트(칸반보드)에서 관련 이슈와 PR 카드를 "Done"으로 이동시킵니다.

### PR 템플릿

https://github.com/FoodShare-addinedu/FoodShare/blob/development/pull_request_template.md

## ISSUE 라벨 및 템플릿

### ISSUE 라벨
- **라벨 조정**: 기본 제공되는 9개 라벨을 필요에 따라 수정, 추가 또는 삭제합니다.

### ISSUE 템플릿 Feat, Bug, Refactor

https://github.com/FoodShare-addinedu/FoodShare/tree/development/.github/ISSUE_TEMPLATE
# 프로젝트, 이슈 규칙

이슈를 생성하고 pojects(칸반보드)를 추가합니다.

#  앞에 BE , FE 붙여서 Todo Progress 진행 ( 커밋하는 것처럼 진행)

생성한 이슈에서 pojects 를 설정합니다.
- 작업을 시작하거나 진행중이라면 pojects 의 상태를 In progress로 변경합니다.(선택)
develop에서 파생되는 브랜치를 생성합니다.

로컬에서 git remote update 명령어로 branch 상태를 업데이트합니다.

로컬에서 해당 브랜치로 작업을 진행합니다.

작업이 완료되면 commitizen 을 활용하여 push합니다.

깃헙 레포지토리에서 작업한 브랜치 → develop 으로 PR을 작성합니다.

PR을 작성하면서 reviewer, assignees, pojects(칸반보드), Linked Issues를 설정합니다.

PR 내용부분에 - Closed #이슈번호 를 작성합니다. (해당 PR이 Merge가 되면 연결된 이슈가 Closed됩니다.)

생성한 PR에서 pojects 의 상태를 Review in progress로 변경합니다.

reviewer 들의 리뷰가 완료되면 merge 를 진행합니다.

pojects(칸반보드)로 이동하여 작업한 이슈와 PR카드를 Done 으로 이동시킵니다.

# ISSUE label 규칙 

- Default 9개 에서 수정, 추가, 삭제 

# ISSUE 템플릿

### ❓ Issue 한줄 요약

이슈를 한줄로 요약해주세요.

### 🤷 Issue 세부 내용

무슨 이슈인가요?

### ✨ 기대 결과

어떤 결과물을 원하시나요?

### 📸 스크린샷

이슈에 해당하는 부분을 보여주세요.


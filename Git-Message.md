# ❗❗❗ 검토 필요  ❗❗❗

# git이 적용되어 있는 진행 중인 프로젝트 루트 디렉토리에 .gitmessage.txt 파일 생성 후 아래의 예를 보고 커스텀 

# 📋 Git message Template

my commit message template
본문과 푸터는 선택 사항입니다.

##################

type: Subject (아래에 작성)

Body(아래에 작성)

Footer(아래에 작성)

##################

feat: 새로운 기능 추가

fix: 버그 수정

docs: 문서 수정

style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우

refactor: 코드 리팩토링

test: 테스트 코드, 리팩토링 테스트 코드 추가

chore: 빌드 업무 수정, 패키지 매니저 수정, production code와 무관한 부분들 (.gitignore, build.gradle 같은)

comment: 주석 추가 및 변경

remove: 파일, 폴더 삭제

rename: 파일, 폴더명 수정

##################

영어로 Subject 작성 시

Add : 추가

Remove : 삭제

Simplify : 단순화

Update : 보완

Implement : 구현

Prevent : 방지

Move : 이동

Rename : 이름 변경

##################

예시

feat: "로그인 기능 구현"

로그인 시 JWT 발급

Resolves: #111

Ref: #122

related to: #30, #50

##################


# 사용 방법 ( 테스트 해봐야 함)

% git Commit 을 하면 위에서 지정한 템플릿이 나오게 된다 

<img src="https://github.com/FoodShare-addinedu/FoodShare/assets/148300331/3502f663-e261-41cf-809c-92ad9729cf24"/>

이때 i를 누르면 insert 모드로 들어가게 되고 커밋 메시지를 작성해 주면 된다. 

주석 처리(#)된 부분들은 커밋 메시지에 포함되지 않으니 아래 예시처럼 작성해 주면 된다.

(줄이 겹친다던지 버그가 생겼을 때는 esc를 누르면 된다.)

<img src="https://github.com/FoodShare-addinedu/FoodShare/assets/148300331/09c59ee3-b528-435f-890a-cbb17788dd64"/>

-- INSERT -- 모드에서 빠져나오려면 esc를 누르면 되고 :wq를 입력하여 저장 및 종료하면 커밋 메시지가 입력된다.

<img src="https://github.com/FoodShare-addinedu/FoodShare/assets/148300331/ef011fed-5319-4539-938f-4af388172027"/>

<img src="https://github.com/FoodShare-addinedu/FoodShare/assets/148300331/3168c472-0b4b-4adf-bcf6-5f53fda22df1"/>

<img src="https://github.com/FoodShare-addinedu/FoodShare/assets/148300331/ea9e24a3-4fbc-434b-8323-9ada0f354973"/>

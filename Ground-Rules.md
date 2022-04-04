# TODO Service - Team 10

## Commit Message

### Form
~~~
[이슈 번호] 커밋 타입(대문자로 시작) : 커밋 제목
(공백)
- 커밋 내용 1
- 커밋 내용 2
  - 커밋 내용 2-1
~~~

### Type
|타입|설명|
|---|---|
|`Feat`|새로운 기능 추가|
|`Fix`|버그 수정|
|`Docs`|문서 작업, 수정|
|`Refactor`|코드 리팩토링|
|`Style`|코드 컨벤션 수정(함수/ 변수명 변경 포함)|
|`Test`|테스트 코드 작성|
|`Chore`|소스 코드를 건들지 않는 작업(빌드 업무 수정)|

### Title
- 한글로 작성
- 한줄로 작성
- 명령형으로 작성

### Content
- 필요한 경우에만 작성
- 내용은 `-`로 구분

## Branch 구조
~~~
└── team-10
   └── dev
        ├── BE
        │    ├── feature-
        │    └── feature-
        └── iOS
             ├── feature-
             └── feature-
~~~

- `team-10` : upstream에서 rebase 받기만 하는 브랜치 (금요일에만 사용)
- `dev`: 클래스별 코드 합쳐서 에러 확인 후 main(team-10) 브랜치로 PR
- `class(BE or iOS)`: dev로 보낼 때 리뷰 받기
- `feature`: 기능 개발 후 클래스 브랜치로 pr 혹은 merge (팀원끼리 리뷰)


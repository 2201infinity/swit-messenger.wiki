

브랜치 전략: `GitHub-Flow`

소규모 개발에 `Git-Flow` 전략보다는 흐름이 <b>단순한</b> `Github-Flow` 전략을 선택했습니다.   
`Github-Flow` 전략의 규칙을 다음과 같이 정했습니다.

- <b>main 브랜치는 어떤 때든 배포가 가능하다.</b>
  - main 브랜치는 항상 최신 상태며, stable 상태로 product에 배포되는 브랜치

- <b>main 브랜치에서 새로운 기능을 시작하기 위해 브랜치를 만든다면, 이름을 명확히 작성하자 ex) feat/Toggle-Button </b>
  - 브랜치는 항상 main 브랜치에서 만든다.
  - 커밋메세지를 명확하게 작성해야 한다.

- <b>피드백이나 도움이 필요할 때, 그리고 merge 준비가 완료되었을 때는 pull request를 생성한다. </b>
  - pull request는 코드 리뷰를 도와주는 시스템
  - 이것을 이용해 자신의 코드를 공유하고, 리뷰 받자
  - merge 준비가 완료되었다면 main 브랜치로 반영을 요구하자


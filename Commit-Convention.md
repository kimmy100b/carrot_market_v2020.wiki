
커밋 메시지를 작성할 때는 원칙을 정하고 일관성 있게 작성해야한다. <br> 아래 내용은 Udacity Git Commit Message Style Guide에 따라 작성된 내용입니다.<br>

## git 커밋 메시지를 잘 쓰려고 노력해야 하는 이유

-   더 좋은 커밋 로그 가독성
-   더 나은 협업과 리뷰 프로세스
-   더 쉬운 코드 유지보수

<br>

## Commit Message Structure

기본적으로 커밋 메시지는 아래와 같이 제목/본문/꼬리말로 구성한다.

```
type : subject

body

footer
```

## Commit Type(유형)

- feat : 새로운 기능 추가
- fix : 버그 수정
- docs : 문서 작성, 수정, 삭제
- style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- refactor : 코드 리팩토링
- test : 테스트 코드, 리팩토링 테스트 코드 추가
- chore : 빌드 업무 수정, 패키지 매니저 수정

## Subject(제목)

- 제목은 50자를 넘기지 않고, 첫문자는 대문자로 작성하고 마침표를 붙이지 않는다.
- 제목 줄은 `유형 : 제목`의 형식으로 작성한다.
- 명령어로 작성한다.
  - "Fixed" -> "Fix"
  - "Added" -> "Add"

## Body(본문)
- 가능한 한글로 작성한다.
- 선택사항이기 때문에 모든 커밋에 본문 내용을 작성할 필요는 없다.
   - 예) `세미콜론 누락` 같은 경우, 본문 없이 한줄로 작성하는 것이 깔끔하다.
- 부연설명이 필요하거나 커밋의 이유를 설명할 경우 작성해준다.
- 한 줄에 72자를 넘기지 않고 제목과 구분되기 위해 한칸을 띄워 작성한다.
- 본문 내용은 `어떻게` 변경했는지보다 `무엇을 변경했는지` 또는 `왜 변경했는지`를 설명한다.

## Footer(꼬리말)

- 선택사항이기 때문에 모든 커밋에 꼬리말을 작성할 필요는 없다.
- issue tracker id를 작성할 때 사용한다."유형 : #이슈번호"형식으로 작성한다.
- 이슈 트래커 유형은 다음 중 하나를 사용한다.
    - issue : 커밋과 관련된 기능에 대한 이슈([개발 규칙](https://github.com/kimmy100b/carrot_market_v2020/wiki/Dev-Rule) 참고)
    - Solution : 이슈 문제 해결 시 사용
    - Reference : 참고할 이슈가 있을 때 사용

## 참고

- <https://udacity.github.io/git-styleguide/>
- <https://doublesprogramming.tistory.com/256>
- <https://djkeh.github.io/articles/How-to-write-a-git-commit-message-kor/>

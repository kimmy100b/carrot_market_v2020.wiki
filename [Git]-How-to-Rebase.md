# Rebase 하는 방법

1. Rebase 할 브랜치로 이동 후 터미널 열기
2. `git rebase -i master` 입력
3. 두 번째 줄 맨 앞에 커서를 놓고 `cw`를 입력
4. 그 상태에서 `f`를 입력 후 `esc키` 누르기
5. 방향키 아래를 누르고 `.`을 입력하기(다른 줄에도 f가 생기게 만들어주기)
6. 다른 줄도 f가 다 생겼으면 `shift키 + ;` 누르기
7. 밑에 :표시 뒤에 `wq`를 입력 후 `enter키`를 누르면 리베이스 시작!
8. 소스트리로 이동하면 pull과 push에 둘 다 떠있는 것을 확인할 수 있다. 확인 후 터미널 창 열기
9. `git push --force-with-lease`를 입력

<br/>

# Rebase를 하다가 충돌이 난 경우

1. 이클립스에서 CONFLICT(충돌)을 해결한다.
  - 인텔리제이와 마찬가지로 이클립스도 git Conflict 를 해결하는 도구를 지원한다.
2. 터미널을 보면 아직 rebase가 끝나지 않은 채로 있을 것이다.
  - rebase가 끝나지 않은 상태에서 터미널을 닫으려고하면 경고창이 발생한다.
3. 그 상태에서 `git rebase --continue` 를 입력하면 rebase가 다시 시작된다.

<br/>

# Rebase를 중도 포기하고 싶은 경우

1. `git rebase --abort`를 입력한다.
  - rebase를 시도하기 전 상태로 돌아가게된다.

<br/>

# Rebase를 사용해야하는 이유

- 리베이스는 **정렬**의 개념이다.
- "합친다" 라는 개념이 Merge와 헷갈리게 느껴질 수도 있지만 다르다.
  - Merge
    - 두가지 브랜치를 합쳐 새로운 브랜치 상태를 만드는 것.
    - 예를들면, `master` 브랜치에 `feat/login` 브랜치를 머지 시킨다고 하면, `master` 와 `feat/login` 이 합쳐져서 이전의 `master`와는 다른 소스코드의 `master`가 된다. 
  - rebase
    - 정렬의 개념
    - 예를 들면 `feat/login` 브랜치를 생성했던 `master` 시점과 현재 `master` 상태가 다를때(예. `master`에 다른 브랜치가 병합되어 `master` 소스코드가 변경되었을 때), 리베이스를 진행한다.
    - 브랜치의 커밋들을 합치면서 현 `master` 시점에 맞게 브랜치를 정렬시킨다.
- 리베이스를 해야 현 `master`의 상태에서 이어서 작업을 한것처럼 돼 충돌이 나지 않는다.
- squash merge(merge와 rebase를 합한 개념)를 사용하면 rebase를 굳이 해줄 필요는 없지만, 우린 rebase를 사용해서 진행하도록한다.

<br/>

# 참고

<https://im-developer.tistory.com/182>

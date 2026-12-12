# 깃과 깃허브 실습

Git과 GitHub를 처음 배우면서 연습하는 저장소입니다.
아래 계획을 따라 한 단계씩 해 보고, 끝낸 항목은 `[ ]`를 `[x]`로 바꿔 체크해 보세요.

## 먼저 알아둘 말

| 용어 | 쉬운 설명 |
| --- | --- |
| Git | 내 컴퓨터에서 파일의 변경 기록을 저장해 주는 프로그램 |
| GitHub | Git 기록을 인터넷에 올려 두고 다른 사람과 함께 쓰는 사이트 |
| 저장소 (repository) | 프로젝트 폴더 하나와 그 변경 기록 전체 |
| 커밋 (commit) | "지금 상태를 저장" 하는 것. 게임의 세이브 포인트와 비슷해요 |
| 푸시 (push) | 내 컴퓨터의 커밋을 GitHub에 올리기 |
| 풀 (pull) | GitHub에 있는 새 커밋을 내 컴퓨터로 받아오기 |
| 브랜치 (branch) | 원본을 건드리지 않고 따로 작업하는 갈래길 |
| PR (Pull Request) | "내 브랜치의 변경을 원본(main)에 합쳐 주세요" 하는 요청 |

## 공부 계획 (4주)

### 1주차: 혼자서 기록 남기기

- [x] Git 설치하고 이름과 이메일 설정하기
  ```bash
  git config --global user.name "내 이름"
  git config --global user.email "내 이메일"
  ```
- [x] 파일을 만들고 첫 커밋 하기 (`README.md`, `memo.txt`)
- [ ] 아래 명령어를 직접 쳐 보며 뜻 익히기
  ```bash
  git status          # 지금 어떤 파일이 바뀌었는지 보기
  git add memo.txt    # 커밋할 파일 고르기
  git commit -m "메모 수정"   # 고른 파일을 저장(커밋)
  git log --oneline   # 지금까지의 커밋 목록 보기
  git diff            # 무엇이 바뀌었는지 자세히 보기
  ```
- [ ] 하루에 한 번 `memo.txt`에 배운 점을 적고 커밋하기

### 2주차: GitHub와 주고받기

- [x] GitHub에 저장소 만들고 처음 올리기 (`git push`)
- [ ] GitHub 웹사이트에서 파일을 고친 뒤, 내 컴퓨터로 받아오기 (`git pull`)
- [ ] 다른 폴더에 저장소를 통째로 복사해 보기 (`git clone 주소`)
- [ ] `.gitignore` 파일을 만들어 올리고 싶지 않은 파일 빼기

### 3주차: 브랜치와 PR

- [ ] 새 브랜치 만들고 이동하기
  ```bash
  git switch -c 연습-브랜치   # 브랜치 만들고 이동
  git switch main            # main으로 돌아오기
  git branch                 # 브랜치 목록 보기
  ```
- [ ] 브랜치에서 커밋하고 GitHub에 올리기 (`git push -u origin 연습-브랜치`)
- [ ] GitHub에서 PR을 열고, 변경 내용을 읽어 본 뒤 합치기(Merge)
- [ ] 이 README를 고친 PR을 직접 읽어 보고 합쳐 보기

### 4주차: 실수했을 때 되돌리기

- [ ] 일부러 두 브랜치에서 같은 줄을 고쳐 **충돌(conflict)** 을 만들고 해결해 보기
- [ ] 커밋하기 전의 변경 취소하기 (`git restore 파일이름`)
- [ ] 이미 한 커밋을 안전하게 되돌리기 (`git revert 커밋번호`)
- [ ] GitHub의 Issues에 할 일을 적고 PR과 연결해 보기

## 매일 쓰는 기본 흐름

```bash
git pull                     # 1. 최신 내용 받아오기
# 2. 파일 고치기
git add .                    # 3. 바뀐 파일 모두 고르기
git commit -m "무엇을 했는지"  # 4. 저장
git push                     # 5. GitHub에 올리기
```

## 참고 자료

- [Pro Git 한국어판 (무료 책)](https://git-scm.com/book/ko/v2)
- [GitHub Docs 한국어](https://docs.github.com/ko)
- [Learn Git Branching (게임처럼 배우기, 한국어 지원)](https://learngitbranching.js.org/?locale=ko)

## 공부 기록

| 날짜 | 한 일 | 느낀 점 |
| --- | --- | --- |
|  |  |  |

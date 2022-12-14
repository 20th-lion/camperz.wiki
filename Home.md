Welcome to the camperz wiki!

# 한번의 사이클이 돌아가기까지

### 1. 이슈 생성 
* 기능 구현에 앞서 이슈템플릿을 이용해 무엇을 어떻게 만들 예정이며 예상 결과가 어떨지 작성.
* 어사인/라벨을 지정하여 등록합니다.

### 2. 브랜치 생성
로컬 터미널에서 
1. `git pull` // 풀을 생활화!
1. `git checkout -b {브랜치이름}` // 신규 브랜치 생성 후 해당 브랜치로 이동

```
- feat/새로운 기능 구현
- fix/오류 수정
- docs/readme.md, json 파일 등 수정, 라이브러리 설치 (문서 관련)
- refactor/코드 리팩토링
- style/코드에 변화가 없는 수정 (세미콜론 등)
- chore/빌드 부분 혹은 패키지 매니저 수정 사항
- rename/파일 혹은 폴더명 수정, 옮기기
- remove/파일 삭제
```

### 3. 기능 구현
1. 코드 작성 후 `add`하고 커밋컨벤션에 맞게 `commit` 합니다.
1. `git push origin {브랜치이름}` 

### 4. PR + 이슈 close
* PR템플릿을 이용해 PR을 보냅니다. 이때 이슈 넘버를 적어 자동 close합니다.
* 리뷰어/어사이니/라벨을 지정하여 등록합니다.
![image](https://user-images.githubusercontent.com/108520997/207485700-606f5244-b250-4fee-96c8-ea98223f451c.png)


### 5. merge + 원격 브랜치 삭제
1. 코드리뷰를 받은 뒤엔 merge 합니다. 
2. merge 하고 바로 나오는 브랜치 삭제 버튼을 눌러줍니다.

### 6. 로컬 브랜치 삭제
로컬 터미널에서
1. `git checkout main` // 삭제하려는 브랜치를 빠져나옴
2. `git branch -D {브랜치이름}`
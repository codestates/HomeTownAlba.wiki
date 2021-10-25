### 평일 작업 루틴
- 09:30 AM ~ 10:00 AM (회의) - 필요 시 전날 공지하기
- 10:00 AM ~ 05:00 PM (코드 작업)
- 05:00 PM ~ 06:00 PM (회의 : 작업 결과 공유 및 Merge)
- 09:30 PM ~ 12:00 AM (코드 작성) - 금요일 제외

### 필요시 주말 작업 루틴
- 10:00 AM ~ 4:00 PM (코드 작업 또는 회의)

### 커뮤니케이션 규칙
- 팀 내 갈등 발생 시 다수결에 의한 의견 채택하여, 서로 동의를 구한 후 진행
- 정해진 회의 시간을 최대한 활용하여 원하는 의견을 말하기
- 혼자 해결하기 어려운 에러는 이슈카드를 작성하여 도움 요청하기

***

## 깃 사용 규칙

### PR 메세지 형식

- 제목 : client 또는 server 여부 / 파일명 / 작업 개요

- 본문 (선택사항) : 변경사항 자세히 적기

```
client / app.js / 기능 추가
로그인 시, 구글 소셜 로그인 기능을 추가했습니다.
```

### 커밋 메시지 규칙

- 제목 : ```이니셜:변경 내용```

  - 김지윤:K, 김명현:M, 장동혁:D, 홍민혁:H

- 본문 (선택사항) : ```무엇을 왜 변경했는지 기재```

```
K: User.js 컨트롤러 기능 추가
월급을 계산하기 위해 관련 함수를 추가
```

### Git Flow

![gitFlow](https://user-images.githubusercontent.com/80403988/138027186-fedb6fa9-1f2f-4f5c-a573-536c2a8331fb.png)

- upstream 저장소를 개인 깃허브에 folk 후 clone 하기

- upstream의 dev 브랜치 정보를 pull로 내려받기
  - ```git remote add upstream``` (내 PC에서 upstream remote 저장소 등록)
  - ```git checkout dev``` (내 PC에서 dev 브랜치로 이동)
  - ```git pull upstream dev``` (upstream dev 브랜치 pull 하기)

- feature 브랜치로 작업 후 개인 깃허브에 push하기
  - ```git checkout dev``` (내 PC에서 dev 브랜치로 이동하기)
  - ```git branch featureN``` (dev에서 브랜치 파생시키기)
  - ```git checkout featureN``` (featureN 브랜치로 이동 후 작업하기)
  - ```git commit -m '커밋메시지'``` (커밋)
  - ```git push origin featureN``` (개인 깃허브에 featureN 브랜치 push하기)

- 개인 깃허브 feature 브랜치를 upstream dev 브랜치와 merge 하기
  - merge pull request : upstream dev ← 개인 featureN
  - 팀원이 모두 모였을 때에만 merge 진행


### 브랜치
|종류|작명 방식|특징|
|---|---|---|
|main|main|프로덕션 스냅샷 <br/> 가장 최신의 배포된 버전|
|dev|dev|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|feature|feature숫자 <br/> feature:문자|dev에 병합|

***

## 코드 작성 규칙

### 1. 주요 규칙
- space는 두 칸을 띄우며, 탭 사용하지 않기
- var 는 사용하지 않기

### 2. 네이밍 규칙
- CamelCase 사용하기
- 이해하지 못하는 짧은 변수명 피하기 (u → user)
- 함수 명은 동사 사용하기 (UserData → LoadUserData)
- 이벤트핸들러 명은 ‘명사+Handler' 형태로 짓기 (userDataHandler)

### 3. 리액트 문서 작성 순서
- useState 선언
- 이벤트핸들러 작성 및 setState 사용
- AJAX 요청
- 리턴문

### 4. Node & npm 버전 통일 
- Node v 14.xx.x
- npm v 7.xx.x
## 업무 규칙

### 생활 루틴

>>>

### 회의록 작성
- 회의 후 1명이 issue 게시판에 회의록 작성하기

***

## 깃 사용 규칙

### 커밋 메시지 규칙
1. 제목 : ```이니셜:변경 내용```
  - 김지윤:K, 김명현:M, 장동혁:J, 홍민혁:H
  - 제목에 충분한 내용을 기재할 수 있다면 본문을 작성하지 않아도 됨
2. 본문 : ```변경 내용 상세하게 설명 (무엇을 왜 변경했는지)```
3. 한글로 적기

```
K: User.js 컨트롤러 기능 추가
```

### PR 형식
- PR 제목 : Client 또는 Server 여부 / 파일명 / 작업 종류 (기능 추가, 기능 삭제, 버그 수정, 기타)
- PR 본문 (선택사항) : 변경사항 자세히 적기
```
Client / app.js / 기능 추가
로그인 시, 구글 소셜 로그인 기능을 추가했습니다.
```

### 브랜치 이름 형식
|종류|사용패턴|특징|
|---|---|---|
|main|main|프로덕션 스냅샷 <br/> 가장 최신의 배포된 버전|
|dev|dev|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|feature|feature/이슈번호-이름 <br/> feature/1-branch-name|dev에 병합|
|hotfix|hotfix/이슈번호 <br/> hotfix/#911|메인에 병합|

![](https://user-images.githubusercontent.com/61301574/131607944-412f6d1e-b851-4d0a-9e2b-2eff09bc9e5e.jpeg)

***

## 코드 작성 규칙

### 주요 규칙
- space는 두 칸을 띄우며, 탭 사용하지 않기
- 오직 single quote(작은 따옴표)만 사용
- var 는 사용하지 않기

### 네이밍 규칙
- CamelCase 사용하기
- 이해하지 못하는 짧은 변수명 피하기 (u → user)
- 함수 명은 동사 사용하기 (UserData → LoadUserData)
- 이벤트핸들러 명은 ‘명사+Handler' 형태로 짓기 (userDataHandler)

### 리액트 문서 작성 순서
- useState 선언
- 이벤트핸들러 작성 및 setState 사용
- AJAX 요청
- 리턴문

### node & npm 버전 통일 
- Node v12.18.2 
- NPM v6.14.5

![TechStack](https://user-images.githubusercontent.com/80403988/138034439-6cc1a208-7c93-4701-84a1-9ffc86517a0e.png)

**[프론트엔드]**

지도 API 사용

- DB의 정보를 지도 위에 **오버레이**로 표시 후 **클릭이벤트** 할당
- 위치의 기반 **데이터 필터링**으로 현재 위치의 데이터만 지도에 표시
- 문제해결 관련 **기술발표 영상 :** [**React에서 지도 API 사용하기**](https://www.youtube.com/watch?v=73BPjRKCBBs)

마이페이지

- 일자리, 지원자, 경력, 회원정보에 대한 CRUD 기능 구현
- Geocoder API를 사용하여 주소 검색 기능 제공
- Nodemailer를 사용하여 지원 결과를 이메일로 전달
- React의 Hook 관련 에러핸들링 (📎 [setState](https://jacobgrowthstory.tistory.com/47?category=950812) | [이벤트](https://jacobgrowthstory.tistory.com/48?category=950812) | [useEffect](https://jacobgrowthstory.tistory.com/51?category=950812) | [setTimeout](https://jacobgrowthstory.tistory.com/55?category=950812) )

**[백엔드/배포]**

- Sequelize로 MVC 패턴 사용 - 일자리, 경력, 지원자(Join) 테이블과 API 제작
- AWS(S3, CouldFront) 통한 HTTPS 배포
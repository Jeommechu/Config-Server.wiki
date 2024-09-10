## ✅도메인 분류
1. 회원 - 회원가입(관심지역 설정), 로그인, 이메일 전송(회원가입 인증, 비밀번호 초기화)
마이페이지 - 회원정보 수정, 찜한 내역, 리뷰 작성
2. 메인 페이지 - 상단 메뉴, 관심지역, 검색, 배너, 음식 카테고리
매장 목록 페이지
3. 매장 정보 - 지도 API, 메뉴, 리뷰 조회(사진 업로드), 찜하기
4. 예약, 결제 페이지 - 예약내역

5. 메뉴 추천(AI) 페이지
/ 5-2. 관리자 - 회원 관리, 리뷰 관리

### 도메인 이름 결정
   
    - 메인 페이지 - main
    - 회원 - member
    - 관리자 - admin
    - 예약/결제 - reserve
    - 매장 상세 - detail

## ✅서버 별 할당값
접속 도메인 : jeommechu.xyz

- 민혁
   - ADMIN 서버 
   - 13.125.102.94:3002

   - ORACLE 서버
   - 13.125.102.94:1521
     - system/oracle
     - JMT/oracle


- 정인

  - API 서버 : 43.202.80.182:3001


- 수민

  - 젠킨스 서버(http://jenkins.jeommechu.xyz:8080/login?from=%2F) : 54.180.14.104:8080
    - 아이디 : admin
    - 비밀번호 : _aA123456

- 혜진

  - 컨피그 서버(3100), 유레카 서버(3101), 게이트웨이(3000)
  - 엔진엑스

  - 13.124.204.160

- 재은

  - 이메일 서버
  - 리액트 서버


## ✅환경 변수
- gateway 서버 환경변수
```text
configServerUrl=http://jeommechu.xyz:3100;eurekaHost=http://localhost:3101;hostname=localhost;java.net.preferlp4Stack=true;spring.profiles.active=dev```
- eureka 서버 환경변수
```text
configServerUrl=http://jeommechu.xyz:3100
```
- admin 서버 환경변수
```text
configServerUrl=http://jeommechu.xyz:3100;db.host=localhost;db.password=oracle;db.port=1521;db.username=JMT;ddl.auto=update;eurekaHost=http://localhost:3101;file.path=D:/uploads;hostname=localhost;redis.host=13.125.102.94;redis.port=6379;secret=1234;spring.profiles.active=dev
```
- api 서버 환경변수
```text
configServerUrl=http://localhost:3100;db.host=localhost;db.password=oracle;db.port=1521;db.username=JMT;ddl.auto=update;eurekaHost=http://localhost:3101;fileUpload.path=D:/uploads;hostname=localhost;jwtSecret=YWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFhYWFiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJiYmJjY2NjY2NjY2NjY2NjY2NjY2NjY2NjY2MxMTExMTExMTExMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMTQ0NDQ0NDQ0NDQ0NDQ0NDQ0NDQ0NA==;jwtValidSeconds=3600;redis.host=13.125.102.94;redis.port=6379;secret=1234;spring.profiles.active=dev
```
- ai 서버 환경변수
```text
configServerUrl=http://jeommechu.xyz:3100;eurekaHost=http://localhost:3101;gemini.projectId=reliable-mender-432102-g8;hostname=localhost;openAiKey=개인이 발급받은 키
```

- email 서버 환경변수
```text
configServerUrl=http://localhost:3100;db.host=localhost;db.password=oracle;db.port=1521;db.username=JMT;eurekaHost=http://localhost:3101;hostname=localhost;mail.password=본인이메일비밀번호;mail.username=본인이메일@gmail.com;redis.host=13.125.102.94;redis.port=6379;secretKey=1234
```

## ✅각 서버 localhost 연결
- eureka 
   - http://localhost:3101/

- admin 페이지 확인
   - http://localhost:3000(게이트웨이)/admin?token=로그인 토큰값입력
   - http://localhost:3000/admin/config/api


# 한번 본 사람은 잊어도, 한번 먹은 음식은 못 잊는다

- 이 프로젝트는 코로나로 인한 사회적거리두기/비대면 업무가 증가함에 따라 집에서 보내는 시간이 늘어남으로서 직접 요리를 만들어 먹는 수요가 증가 할 것으로 판단되어 레시피 공유 플랫폼을 구상하게 되었습니다.
회원 가입을 통해 레시피를 등록하고 공유 할 수 있으며, 다른사람의 레시피에 평점을 주거나 댓글을 작성 하여 소통할 수 있습니다.
또한 메인 화면에서 금주의 인기 레시피를 선별적으로 보여줌으로서 타인으로 부터 좋은 평가를 받은 음식의 레시피를 노출시켜 맛있는 음식을 공유 할 수있습니다.

<br/>

**GIT HUB repository**

|구별|저장소 링크|
|:---:|:---:|
|Client|[Client repository](https://github.com/codestates/Homemade-client)|
|Server|[Server repository](https://github.com/codestates/im25Homemade-server)|



<br/>

**PROJECT Information**

|구별|저장소 링크|
|:---:|:---:|
|Project Link |[Project Link (Our Website)](homemade21.cf)|
|Project Info |[Project Info (Information)](https://docs.google.com/presentation/d/1KDDAyge6P0j-1uQk9EI7u2H50AmYkYkNjlG4pjy09Xs/edit#slide=id.p)|



---

## 우리들의 시크릿 레시피 Homemade

### 기능별 담당자

**Front End : 김남인, 김지운**

|이름|담당|설명|
|:---:|:---:|:---:|
|김남인|UX/UI, 디자인, recipe 상태관리 |recipe list, recipe 등록, 메인화면 구성|
|김지운|UX/UI, 디자인, 유저 상태관리 |유저 회원가입, 로그인 , 회원정보 변경 화면 구성|

<br/>
<br/>

**Back End : 김용재, 송정현**

|이름|담당|설명|
|:---:|:---:|:---:|
|김용재|유저정보 API, 배포 |AWS 서비스들을 이용한 배포, 유저 정보 암호화, 토큰 인증|
|송정현|레시피정보 API, 데이터 |multer를 이용한 S3버킷 이미지 업로드, DB생성 및 관리|

---

## 시스템 아키텍쳐

[시스템 아키텍쳐](https://www.figma.com/file/pKy73fdwvQqtCzldYu7JhA/HomeMade?node-id=0%3A1&viewport=584%2C335%2C0.07139255106449127)

### 인트로화면
<img width="855" alt="스크린샷 2021-02-13 오후 4 56 51" src="https://user-images.githubusercontent.com/58800945/107901901-46438e80-6f88-11eb-81c7-eee9738d218e.png">

### 메인화면
- 메인화면에서 확인 할 수 있는 정보 : 최근 등록된 레시피, 이번달 최고의 레시피, 금주의 탑 4 레시피
- 메인화면에서 사용할 수 있는 기능 :  카테고리별 레시피 목록 page이동, 검색어별 레시피 목록 page이동, 회원정보 버튼, 회원가입 버튼
<img width="855" alt="스크린샷 2021-02-13 오후 4 56 57" src="https://user-images.githubusercontent.com/58800945/107901966-78ed8700-6f88-11eb-90f0-0d1850a7bdbb.png">


1 . 최근등록된 레시피 확인

<img width="855" alt="스크린샷 2021-02-13 오후 4 56 57" src="https://user-images.githubusercontent.com/58800945/107902337-78092500-6f89-11eb-8762-c3b40b9e2a9c.png">

2 . 이번달 최고의 레시피

<img width="855" alt="스크린샷 2021-02-13 오후 4 56 57" src="https://user-images.githubusercontent.com/58800945/107902437-c74f5580-6f89-11eb-9486-04ba26aa7f95.png">

3 . 금주의 탑 4레시피

<img width="855" alt="스크린샷 2021-02-13 오후 4 56 57" src="https://user-images.githubusercontent.com/58800945/107902513-0087c580-6f8a-11eb-89d0-e5919ea45aba.png">


 ### 회원가입/로그인/비밀번호찾기
- 사용자의 잘못된입력(email 형식, passord 8자이상, 전화번호 형식)을 유효성 검사를 통해 예외처리함.

<img width="550" height="400" alt="스크린샷 2021-02-13 오후 4 56 57" src="https://user-images.githubusercontent.com/58800945/107902870-ffa36380-6f8a-11eb-9a07-b44e011c3d0f.png">
<img width="300" height="400" alt="스크린샷 2021-02-13 오후 4 56 57" src="https://user-images.githubusercontent.com/58800945/107902691-81df5800-6f8a-11eb-85ac-0458d971bb5b.png">
<img width="300" height="400" alt="스크린샷 2021-02-13 오후 4 57 19" src="https://user-images.githubusercontent.com/58800945/107902715-902d7400-6f8a-11eb-9c5d-9fef50aff1e1.png">

 ### 회원정보/myrecipe

#### 회원정보
- 프로필등록 / 변경 , 비밀번호 변경, 전화번호 변경, 회원탈퇴기능

<img width="700" alt="스크린샷 2021-02-13 오후 4 57 41" src="https://user-images.githubusercontent.com/58800945/107903809-7e999b80-6f8d-11eb-88d0-c08fc2e7d7e6.png">

#### myrecipe
- 유저가 등록한 recipe list 확인 , carousel로 화면 recipe list 전환기능, recipe 클릭시 recipe 상세 page전환

<img width="700" alt="스크린샷 2021-02-13 오후 4 57 41" src="https://user-images.githubusercontent.com/58800945/107903843-9b35d380-6f8d-11eb-97b8-ec1a54f40350.png">


<br/>
<br/> 

### 레시피 작성
 1. 레시피 정보 작성 , 순서(step)별 이미지 & 설명 등록 , 필수입력사항 미입력시 예외처리

<img width="855" alt="스크린샷 2021-02-13 오후 4 59 09" src="https://user-images.githubusercontent.com/58800945/108011269-11980b80-704a-11eb-899a-83ffcd3e090f.png">


### 카테고리별, 검색어별 레시피 목록확인
- 유저가 레시피를 등록할때 카테고리를 정할 수 있으며, 검색은 제목의 필터링을 통해 레시피를 검색한다

<img width="855" alt="스크린샷 2021-02-13 오후 4 59 09" src="https://user-images.githubusercontent.com/58800945/108011032-8fa7e280-7049-11eb-8dcf-4cf564be912f.png">

<img width="855" alt="스크린샷 2021-02-13 오후 4 59 09" src="https://user-images.githubusercontent.com/58800945/108011201-ed3c2f00-7049-11eb-9a0f-e160c952703e.png">
<br/>
<br/>


<br/>
<br/>

---
## 스키마

[스키마 dbdiagram 링크](https://dbdiagram.io/d/601bc54e80d742080a3925bd)

<img width="855" alt="스크린샷 2021-02-13 오후 4 38 35" src="https://user-images.githubusercontent.com/66257825/107844796-f6df5000-6e19-11eb-9975-5dd777a74fc6.png">

|1 (hasMany)| N (belongsTo)|
|:---:|:---:|
| users |contents|
| users |comments|
| users |labals |
| contents |comments|
| contents |images|
| categories | contents|

|N (belongsToMany)| N (belongsToMany)|
|:---:|:---:|
| users |labels|
| labels |users|


|N (belongsTo)| N |
|:---:|:---:|
| user_label |users|
| user_label |label|

---
API 
[API 문서](https://bon-appetit.gitbook.io/homemade-api-docs/)


<img width="216" alt="스크린샷 2021-02-13 오후 6 31 10" src="https://user-images.githubusercontent.com/66257825/107846799-f2229800-6e29-11eb-8f7a-ffcc9a03d85f.png">

<br/>
<br/>

|GET|API명|설명|엔드포인트|
|:---:|:---:|:---:|:---:|
|GET|user info|유저 정보 GET, 마이페이지 데이터 전달용|users/userinfo|
|GET|my recipes|내가 작성한 레시피 보기|users/myrecipes|
|GET|recipes|검색어 & 카테고리별 레시피 분류, 결과얻기|recipes/recipes|
|GET|recipe|레시피 클릭했을 때의 레시피 정보(상세정보 GET)|recipes/recipe|
|GET|check email|email 중복 여부 판단|users/checkemail|

<br/>

|POST|API명|설명|엔드포인트|
|:---:|:---:|:---:|:---:|
|POST|sign in|로그인, 엑세스 토큰 발급|users/singin|
|POST|sign out|로그아웃|users/singout|
|POST|sign up|회원가입|users/signup|
|POST|content|레시피 글 작성|recipes/content|
|POST|comment|레시피 글의 댓글 작성|recipes/comment|

<br/>

|PATCH|API명|설명|엔드포인트|
|:---:|:---:|:---:|:---:|
|PATCH|update userinfo|회원 정보 변경|users/uuserinfo|
|PATCH|update content|레시피 글 수정|users/ucontent|
|PATCH|update comment|회원가입|users/ucomment|
|PATCH|update password|레시피 글 작성|users/upassword|

<br/>

|DELETE|API명|설명|엔드포인트|
|:---:|:---:|:---:|:---:|
|DELETE|delete user|회원 탈퇴|users/duser|
|DELETE|delete content|레시피 글 삭제|recipes/dcontent|
|DELETE|delete comment|레시피 댓글 삭제|recipes/dcomment|

<br/>

---
## Workflow

![Selection_999(512)](https://user-images.githubusercontent.com/66257825/108030065-e32e2680-7071-11eb-9c95-8490f787281d.png)



---

## 기술 스택

### Front End

<br/>

- Framework
<img src="https://user-images.githubusercontent.com/66257825/107843979-ff805800-6e12-11eb-8ee9-a77791e2212d.png" width="200" height="200">

<img src="https://user-images.githubusercontent.com/58800945/108009761-b7497b80-7046-11eb-89b7-7e24037fd61d.png" width="200" height="200">

|이름|내용|
|:---:|:---:|
|리액트 | 컴포넌트기반으로 재사용성이 용이, 컴포넌트별 상태관리가 용이  |
|hooks| 상태관리 코드의 단순화, 컴포넌트간 데이터 공유시 편의성|

<br/>
<br/>

- Library

<img width="200" src="https://user-images.githubusercontent.com/66257825/107845653-753ef080-6e20-11eb-9e7c-d13c6f6229c2.png" width="200" height="200">

<img width="200" src="https://user-images.githubusercontent.com/58800945/108009578-6043a680-7046-11eb-9d20-0f67521b6347.png">

|이름|내용|
|:---:|:---:|
|axios | 서버 비동기 통신 |
|styled_componets | javascript 파일 내에서 CSS를 사용하여 별도의 CSS 파일 생성 불필요, 스타일컴포넌트에 props를 전달수있다|

<br/>
<br/>

- Tools

<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846310-17150c00-6e26-11eb-9529-8056c2d15f56.png">

<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/58800945/107853647-8b69a280-6e5a-11eb-8d88-996fdc211da4.png">

<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/58800945/107853759-1fd40500-6e5b-11eb-8277-dac7c368c80f.png">

<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/58800945/107853831-80634200-6e5b-11eb-9a1b-36db9303506a.png">

|이름|내용|
|:---:|:---:|
|figma |시스템아키텍쳐 설계 | 
|git|버전관리|
|ESlint| 협업간 코드style의 통일 목적|
|prettier| 협업간 코드style의 통일 목적 (airbnb)|

- Deploy
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846118-a02b4380-6e24-11eb-8018-bc4461c52981.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846115-9dc8e980-6e24-11eb-99f0-d54678c01aea.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/108028010-76655d00-706e-11eb-810a-627c79fbc1ca.png">

|:---:|:---:|
|AWS S3 | 클라이언트 HTTPS 배포 목적 | 
|AWS Route 53|Homemade 서버 도메인 연결 목적|
|AWS Cloudfront| SSL 등록, 캐싱을 통한 빠른 데이터 전송속도 제공 목적|




### Back End

- Framework

<img src="https://user-images.githubusercontent.com/66257825/107846523-c1d9fa00-6e27-11eb-8b08-b6e060605f17.jpg" width="200" height="200">
<img src="https://user-images.githubusercontent.com/66257825/107846524-c30b2700-6e27-11eb-99a1-06e33423cbfa.png" width="200" height="200">


|이름|내용|
|:---:|:---:|
|Node js| 비동기 활용 퍼포먼스 증가 목적 |
|Express| 라우팅, Node js 효율적인 사용 목적 |

<br/>
<br/>

- Database

<img src="https://user-images.githubusercontent.com/66257825/107845928-bdf7a900-6e22-11eb-958e-48322bfdd014.png" width="200" height="200">



|이름|사용 이유|
|:---:|:---:|
|Mysql| 무료로 사용가능하기 때문 |
|Mysql| 널리 알려진 표준 SQL 형식을 사용 |

<br/>
<br/>

- Library

<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107845930-be903f80-6e22-11eb-82bd-5582e25fb7ff.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107845979-63ab1800-6e23-11eb-9a86-847cdb9a7fb7.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846001-9228f300-6e23-11eb-84af-b21ad49c7cc3.png">


|이름|내용|
|:---:|:---:|
|Sequelize| database 관계 설정, ORM형식으로 DB CRUD 목적 |
|Multer S3| 레시피 이미지 S3 이미지 버켓에 저장목적 |
|crypto|유저 비밀번호 암호화 저장 목적|




<br/>
<br/>

- Deploy

<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846118-a02b4380-6e24-11eb-8018-bc4461c52981.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846119-a0c3da00-6e24-11eb-9b23-487101e6e072.jpg">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846120-a15c7080-6e24-11eb-9eee-7224786b4f2b.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846115-9dc8e980-6e24-11eb-99f0-d54678c01aea.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107866939-580a3080-6eb9-11eb-800a-1cd68c9a4aec.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107866978-fe563600-6eb9-11eb-870d-3550ec2f2dc5.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107866829-36f51000-6eb8-11eb-9154-64b22a6bc5c0.jpg">



|이름|내용|
|:---:|:---:|
|AWS S3| 이미지 전용 버킷 / 레시피, 유저 아바타 사진 관리 목적 |
|AWS EC2|가상 서버를 구축, 보안 및 네트워크 구성, 스토리지 관리 목적 |
|AWS RDS|배포용 DB / 데이터베이스 저장 목적|
|AWS ROUTE 53| Homemade 서버 도메인 연결 목적 |
|AWS ELB|네트워크 트래픽 분산을 통한 애플리케이션 확장성 개선 목적|
|AWS certificate manager|HTTPS 제공, 보안 콘텐츠 제공 목적|
|PM2|NodeJS 프로세서 관리, 무중단 서비스 운영 목적 |

 
<br/>
<br/>

- Tools


<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846180-0912bb80-6e25-11eb-8c92-a9ea5660fbf4.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846183-0adc7f00-6e25-11eb-96f1-a7a91ac601f1.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/66257825/107846713-1336b900-6e29-11eb-9517-5da9df523a73.jpg">

<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/58800945/107853647-8b69a280-6e5a-11eb-8d88-996fdc211da4.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/58800945/107853759-1fd40500-6e5b-11eb-8277-dac7c368c80f.png">
<img width="200" height="200" alt="스크린샷 2020-03-09 오후 5 33 39" src="https://user-images.githubusercontent.com/58800945/107853831-80634200-6e5b-11eb-9a1b-36db9303506a.png">



|이름|내용|
|:---:|:---:|
|gitbook| API 문서 작성 목적 |
|dbdiagram| 스키마 테이블 기획, 관계구성 표현 목적 |
|postman| API 작동 테스트 목적 |
|git|버전관리|
|ESlint| 협업간 코드style의 통일 목적|
|prettier| 협업간 코드style의 통일 목적 (airbnb)|

<br/>
<br/>


---


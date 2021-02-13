# 한번 본 사람은 잊어도, 한번 먹은 음식은 못 잊는다

- 이 프로젝트는 ~~~~~~~ 해서 ~~~~~~ 한 계기로 시작되었습니다.
레시피 글 작성자는 사진과 조리에 필요한 순서들을 step에 맞게 기록하고, 
Homemade 서비스를 이용하는 유저는 레시피들을 참고하여 맛있는 집밥을 먹을 수 있습니다.


---

## 우리들의 시크릿 레시피 Homemade

### 기능별 담당자

**Front End : 김남인, 김지운**

|이름|담당|설명|
|:---:|:---:|:---:|
|김남인|UX/UI / 레시피 정보|설명설명설명설명|
|김지운|디자인 / 유저 정보|설명설명설명설명|

<br/>
<br/>

**Back End : 김용재, 송정현**

|이름|담당|설명|
|:---:|:---:|:---:|
|김용재|유저정보 API, 배포 |설명설명설명설명|
|송정현|레시피정보 API, 데이터 |설명설명설명설명|

---

## 시스템 아키텍쳐
[https://www.figma.com/file/aUgEHT7VDa7wplHAZmxlNi/Homemade-pages?node-id=0%3A1](figma)

- 메인화면 
<img width="1422" alt="스크린샷 2021-02-13 오후 4 56 51" src="https://user-images.githubusercontent.com/66257825/107845188-03b17300-6e1d-11eb-976c-e6ed31d1a744.png">


 1. 금주의 인기레시피 확인

<img width="1429" alt="스크린샷 2021-02-13 오후 4 56 57" src="https://user-images.githubusercontent.com/66257825/107845198-1a57ca00-6e1d-11eb-9d8c-75f03540d5ce.png">


 2. 로그인 / 로그아웃



<img width="1427" alt="스크린샷 2021-02-13 오후 4 57 19" src="https://user-images.githubusercontent.com/66257825/107845214-4a06d200-6e1d-11eb-9878-9c27b750ed2e.png">


 3. 카테고리 네비게이션 바

<img width="1427" alt="스크린샷 2021-02-13 오후 4 57 19" src="https://user-images.githubusercontent.com/66257825/107845241-70c50880-6e1d-11eb-80fd-323a382f31d1.png">


<br/>
<br/> 

- 레시피 작성
 1. 순서(step)대로 작성
 2. 기타

<br/>
<br/>

- 마이페이지
 1. 내 정보 보기
 2. 내 정보 수정
 3. 아바타 이미지 변경

<br/>
<br/>

---
## 스키마
[https://dbdiagram.io/d/601bc54e80d742080a3925bd](dbdiagram)

<img width="802" alt="스크린샷 2021-02-13 오후 4 38 35" src="https://user-images.githubusercontent.com/66257825/107844796-f6df5000-6e19-11eb-9975-5dd777a74fc6.png">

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

## 기술 스택

### Front End

<br/>

- Framework
<img src="https://user-images.githubusercontent.com/66257825/107843979-ff805800-6e12-11eb-8ee9-a77791e2212d.png" width="200" height="200">
<img src="https://user-images.githubusercontent.com/66257825/107843990-1626af00-6e13-11eb-828e-5f5d673b4521.png" width="200" height="200">

|이름|내용|
|:---:|:---:|
|리액트 | ~~~~ 에 사용|
|리액트 훅스 | ~~~~ 에 사용|

<br/>
<br/>

- Library

[ 여기에 사진]
[ 여기에 사진]

|이름|내용|
|:---:|:---:|
|axios | ~~~~ 에 사용|
|styled_componets | ~~~~ 에 사용|

<br/>
<br/>

- Tools
 1. figma 

[ 여기에 사진]

|이름|내용|
|:---:|:---:|
|figma | ~~~~ 에 사용|


- Deploy
 1. AWS S3
 2. AWS ROUTE 53


### Back End
**Database**
<img src="https://drive.google.com/file/d/1S-GVqYGfkOq7rkAUegP4BgKK7RjhOGPK/view?usp=sharing" width="200" height="200">
<img src="https://drive.google.com/file/d/1w6O91zeOVAY7WPHOyqXKUxDpe-HfOOWb/view?usp=sharing" width="200" height="200">

<br/>

- Library
 1. Multer, Mutlter S3
 2. Sequelize
 3. crypto

<br/>
<br/>

- Deploy
 1. AWS EC2
 2. AWS ROUTE 53
 3. AWS S3 (image_bucket)
 4. AWS RDS
 
<br/>
<br/>

- Tools
 1. dbdiagram
 2. gitbook

<br/>
<br/>

---


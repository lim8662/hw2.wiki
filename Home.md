# hw1
***

## 1.Controller

### 1.1 HomeController
요청이 /면 view name으로 home을 보냄

### 1.2 LoginController
요청이 /login면 로그인 실패나 로그아웃 시 출력할 메세지를 설정하고
view name으로 login을 보냄

### 1.3 OfferController
1. 요청이 /offers면 OfferService를 이용해 년도/학기별 이수 총 학점 리스트를 불러와 
model에 저장하고 view name으로 offers을 보냄

2. 요청이 /suboffers면 OfferService를 이용해 년도, 학기 변수에 맞는 과목들을 불러와
model에 저장하고 view name으로 suboffers을 보냄

3. 요청이 /createoffer면 model에 Offer 객체를 만들어 저장하고 
view name으로 createoffer를 보냄

4. 요청이 /docreate면 Data Binding에 의해 만들어진 Offer 객체를 검증하여
오류가 있다면 출력후 view name으로 createoffer를 보내고, 오류가 없다면 OfferService를 이용해
DB에 insert를 한다음에 view name으로 offercreated 보냄 

## 2.DAO

### 2.1 OfferDAO
OfferService에서 호출할 crud 구현

## 3.Filter

## 3.1 TestFilter
요청 url을 모두 filtering하여 출력

## 4.Model

### 4.1 Offer
하나의 교과목 정보를 가지는 model로 각 필드의 Validation을 체크함

## 5.Service

### 5.1 OfferService
OfferDAO를 이용해서 각종 서비스 처리

## 6.View

## 6.1 createoffer.jsp
form으로 새로운 교과목을 수강 신청 받아서 /docreate 요청

## 6.2 home.jsp
메뉴화면 구성

## 6.3 login.jsp
로그인 화면. Form으로 id와 password 입력받아 로그인 성공시 메뉴화면,
실패시 에러 메세지와 다시 로그인 화면

## 6.4 offercreated.jsp
수강신청 완료시 화면. 완료 메세지와 메뉴화면 링크로 구성 

## 6.5 offer.jsp
년도/학기 별 총 이수 학점 리스트를 보여줌. 년도/학기 별 교과목 리스트를 보여주는 링크 첨부

## 6.6 suboffers.jsp
교과목 정보를 모두 출력
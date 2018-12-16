# hw1
***

## 1.Controller

### 1.1 HomeController
1. 요청이 /면 view name으로 home을 보냄

### 1.2 LoginController
1. 요청이 /login면 로그인 실패나 로그아웃 시 출력할 메세지를 설정하고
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
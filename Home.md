# API List

## 회원가입

**endpoint**  

`POST /users`  

**data params**
  
|key|type|required|
|---|-----|:----:|
|userId|string|O|
|userPw|string|O|
|nickName|string|O|
|phone|||
|address|||
|cardNum|||
|validDate|||
|cardPw|||

## 로그인
`POST /auth`

### 전체 식당 리스트
`GET /restaurants`

### 카테고리별 식당 리스트
`GET /category/:id`

### 식당 상세데이터
`GET /restaurants/:id`

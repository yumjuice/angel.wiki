# API List

- [회원가입](#회원가입)
- [로그인](#로그인)
- [전체-식당-리스트](#전체-식당-리스트)
- [카테고리별-식당-리스트](#카테고리별-식당-리스트)
- [식당-상세데이터](#식당-상세데이터)

---

### 회원가입

`POST /users`  

**데이터 파라미터**  
|key|type|required|
|---|-----|:----:|
|userId|string?|O|
|userPw||O|
|nickName||O|
|phone||O|
|address||O|
|cardNum||O|
|validDate||O|
|cardPw||O|

**성공 응답**  
```
{  
  success: true,  
  message: '회원가입성공',
  errors: null,
  data: null  
}
```

---

### 로그인

`POST /auth`

**데이터 파라미터**  
|key|type|required|
|---|-----|:----:|
|userId|string?|O|
|userPw||O|

**성공 응답**  
```
{  
  success: true,  
  message: '로그인 성공',
  errors: null,
  data: {
    token: 'eyJhBwpdjBAWo...'
  }  
}
```

---

### 전체 식당 리스트

`GET /restaurants`

**성공 응답**  
```
{  
}
```

---

### 카테고리별 식당 리스트

`GET /category/:id`

**성공 응답**  
```
{  
}
```

---

### 식당 상세데이터

`GET /restaurants/:id`

**성공 응답**  
```
{  
}
```


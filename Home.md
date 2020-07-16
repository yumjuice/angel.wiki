# API List

- [회원가입](#회원가입)
- [로그인](#로그인)
- [카테고리-리스트](#카테고리-리스트)
- [식당-리스트](#식당-리스트)
- [카테고리별-식당-리스트](#카테고리별-식당-리스트)
- [식당-상세데이터](#식당-상세데이터)
- [유저-데이터](#유저-데이터)

---

### 회원가입

`POST /users`  

**데이터 파라미터**  
|key|type|required|
|---|-----|:----:|
|userId|string|O|
|userPw|string|O|
|nickName|string|O|
|phone|string|O|
|address|string|O|
|cardNum|string|O|
|validDate|YYMM01|O|
|cardPw|string|O|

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
|userId|string|O|
|userPw|string|O|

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

**실패 응답**  
```
{  
  success: false,  
  message: '해당 아이디가 존재하지 않습니다.',
  errors: null,
  data: null
}
```
```
{  
  success: false,  
  message: '비밀번호가 틀렸습니다.',
  errors: null,
  data: null
}
```

---

### 카테고리 리스트

`GET /categories`

**성공 응답**  
```
{  
}
```

---

### 식당 리스트

`GET /restaurants`

**성공 응답**  
```
{  
}
```

---

### 카테고리별 식당 리스트

`GET /categories/:id`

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

---

### 유저 데이터

`GET /users`

**데이터 파라미터**  
header
|key|type|required|
|---|-----|:----:|
|token|string토큰값|O|


**성공 응답**  
```
{  
    "success": true,
    "message": "유저 정보",
    "errors": null,
    "data": {
        "userId": "5",
        "nickName": "ssss",
        "phone": "12",
        "address": "wn"
    }
}
```


# Domain
https://angel-mkit.herokuapp.com

# API List

- [회원가입](#회원가입)
- [로그인](#로그인)
- [지역-카테고리-리스트](#지역-카테고리-리스트)
- [식당-리스트](#식당-리스트)
- [지역별-식당-리스트](#지역별-식당-리스트)
- [식당-상세데이터](#식당-상세데이터)
- [유저-데이터](#유저-데이터)
- [주문-주문추가](#주문-추가)
- [주문-주문내역조회](#주문내역-조회)
- [식당-좋아요-추가](#식당-좋아요-추가)

---

### 회원가입

`POST /user`  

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

### 지역 카테고리 리스트

`GET /categories`

**성공 응답**  
```
{
  success: true,  
  message: '',
  errors: null,
  data: {
    categories: [
      { id:001, category: '양식', img: 'https://image01.png' },
      { id:001, category: '중식', img: 'https://image02.png' },
      { id:001, category: '한식', img: 'https://image03.png' },
      ...
    ]
  }  
}
```

---

### 식당 리스트

`GET /restaurants`

**성공 응답**  
```
{ 
  success: true,  
  message: '',
  errors: null,
  data: {
    restaurants: [
      { 
        id:001, 
        name: '맛있는 피자집', 
        phone: '021231234',  
        address: '서울 무슨구 무슨동 123', 
        img: 'https://img100.jpg', //거리 이미지 
        description: '제일 맛있는 집', //한 줄 소개
        category: 001 /* category id  */
        isOpen : 0 false / 1 true
        foodImg : //식당대표 이미지 .jpg
        detailDescription : 긴 소개,
        likeNum : 1 //좋아요 수,
      },
      { ... },
      { ... },
    ]
  }  
}
```

---

### 지역별 식당 리스트

`GET /categories/:id`

**성공 응답**  
```
{ 
  success: true,  
  message: '',
  errors: null,
  data: {
    category: '양식',
    restaurants: [
      { 
        id:001, 
        name: '맛있는 피자집', 
        phone: '021231234',  
        address: '서울 무슨구 무슨동 123', 
        img: 'https://img100.jpg',
        description: '제일 맛있는 집',
        category: 001 /* category id  */
        isOpen : 0 false / 1 true
        foodImg : //식당대표 이미지 .jpg
        detailDescription : 긴 소개,
        likeNum : 1 //좋아요 수,
      },
      { ... },
      { ... },
    ]
  }  
}
```

---

### 식당 상세데이터

`GET /restaurants/:id`

**성공 응답**  
```
{ 
  success: true,  
  message: '',
  errors: null,
  data: {
    id:001, 
    name: '맛있는 피자집', 
    phone: '021231234',  
    address: '서울 무슨구 무슨동 123', 
    img: 'https://img100.jpg',
    description: '제일 맛있는 집',
    category: 001 /* category id  */
    isOpen : 0 false / 1 true
    foodImg : //식당대표 이미지 .jpg
    detailDescription : 긴 소개,
    likeNum : 1 //좋아요 수,
    items: [
       { id:001, name: '고구마피자', price: 10000, img: 'https://img200.png' recipe: 'https://img201.png', description:'고구마가 가득' },
       { id:001, name: '감자피자', price: 20000, img: 'https://img300.png' recipe: 'https://img301.png',description:'감자가 가득' },
       { id:001, name: '콤비네이션', price: 30000, img: ''https://img400.png', recipe: 'https://img401.png', description:'이것저것 가득' }
    ],
  }  
}
```

---

### 유저 데이터

`GET /user`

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

---

### 주문 추가

`POST /orderlist`

**데이터 파라미터**  
*header*
|key|type|required|
|---|-----|:----:|
|token|string(토큰값)|O|

*body*
|key|type|required|
|---|-----|:----:|
|itemList|[|O|
| |  {itemKey:001 , count:1 },| |
| |  {itemKey:002 , count:2 },| |
| |  ]| |



**성공 응답**  
```
{  
    "success": true,
    "message": "주문 성공",
    "errors": null,
    "data": null
}
```


---

### 주문내역 조회

`GET /orderlist`

**데이터 파라미터**  
*header*
|key|type|required|
|---|-----|:----:|
|token|string(토큰값)|O|


**성공 응답**  
```
{
    "success": true,
    "message": "주문내역",
    "errors": null,
    "data": {
        "orderList": [
            {
                "companyKey": 1,
                "companyName": "홍콩반점",
                "companyImg": "http://blogfiles.naver.net/20110416_125/zizibaek_1302937897840M5dm3_JPEG/%C8%AB%C4%E1%B9%DD%C1%A1.jpg",
                "orderlistKey": 231,
                "orderDate": "2020-07-17T14:54:29.000Z",
                "arrivalDate": "2020-07-18T14:54:29.000Z",
                "state": "배송중",
                "itemList": [
                    {
                        "itemKey": 1,
                        "name": "짜장면",
                        "img": null,
                        "price": 5000,
                        "count": 6,
                        "description": "맛있는 짜장면"
                    }
                ]
            },
            {
                "companyKey": 1,
                "companyName": "홍콩반점",
                "companyImg": "http://blogfiles.naver.net/20110416_125/zizibaek_1302937897840M5dm3_JPEG/%C8%AB%C4%E1%B9%DD%C1%A1.jpg",
                "orderlistKey": 221,
                "orderDate": "2020-07-17T14:23:38.000Z",
                "arrivalDate": "2020-07-18T14:23:38.000Z",
                "state": "배송중",
                "itemList": [
                    {
                        "itemKey": 2,
                        "name": "짬뽕",
                        "img": null,
                        "price": 6000,
                        "count": 2,
                        "description": "얼큰한 짬뽕"
                    },
                    {
                        "itemKey": 1,
                        "name": "짜장면",
                        "img": null,
                        "price": 5000,
                        "count": 1,
                        "description": "맛있는 짜장면"
                    }
                ]
            }
        ]
    }
}
```

---

### 식당 좋아요 추가

`PATCH /restaurants/:id/likenum`

**데이터 파라미터**  
*header*
|key|type|required|
|---|-----|:----:|
|token|string(토큰값)|O|

**성공 응답**
```
{
    "success": true,
    "message": "좋아요 추가",
    "errors": null,
    "data": null
}
```

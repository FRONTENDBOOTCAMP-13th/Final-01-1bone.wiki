
# API 명세서
## 1. 회원가입
- URL: /users/
- Method: POST
- 요청 예시
``` json
{
  "email": "gd@market.com",
  "password": "12345678",
  "name": "GD",
  "phone": "01011112222",
  "address": "서울시 강남구 역삼동 123",
  "type": "user",
  "image": "files/openmarket/profile.jpg"
}
```
- 응답 예시
```
{
  "ok": 1,
  "item": {
    "email": "gd@market.com",
    "name": "GD",
    "type": "user",
    "phone": "01011112222",
    "address": "서울시 강남구 역삼동 123",
    "_id": 5,
    "createdAt": "2025.07.22 19:51:05",
    "updatedAt": "2025.07.17 19:51:05"
  }
}
```
## 2. 로그인
- URL: /users/login
- Method: POST
- 요청 예시
``` json
{
  "email": "u1@market.com",
  "password": "11111111"
}
```
- 응답 예시
```
{
  "ok": 1,
  "item": {
    "_id": 5,
    "email": "gd@market.com",
    "name": "GD",
    "type": "user",
    "loginType": "email",
    "phone": "01011112222",
    "address": "서울시 강남구 역삼동 123",
    "createdAt": "2025.07.16 17:51:05",
    "updatedAt": "2025.07.16 23:51:05",
    "notifications": 2,
    "token": {
      "accessToken": "eyJhb...",
      "refreshToken": "eyJhbG..."
    }
  }
}
```

## 3. 상품 목록 조회(축약본)
- URL: /products/
- Method: GET
- 응답 예시
``` json
{
  "ok": 1,
  "item": [
    {
      "_id": 4,
      "seller_id": 3,
      "price": 45000,
      "shippingFees": 3500,
      "name": "레고 테크닉 42151 부가티 볼리드",
      "mainImages": [
        {
          "path": "files/openmarket/sample-bugatti.png",
          "name": "sample-bugatti.png",
          "originalname": "부가티.png"
        }
      ],
      "extra": {
        // ...
      },
  "pagination": {
    "page": 1,
    "limit": 0,
    "total": 1,
    "totalPages": 1
  }
}
```


## 4. 상품 상세 조회
- URL: /products/{_id}
- Method: GET
- 응답 예시
``` json
{
  "ok": 1,
  "item": {
    "_id": 4,
    "price": 45000,
    "shippingFees": 3500,
    "name": "레고 테크닉 42151 부가티 볼리드",
    "mainImages": [
      {
        "path": "files/openmarket/sample-bugatti.png",
        "name": "sample-bugatti.png",
        "originalname": "부가티.png"
      }
    ],
    "content": [
      {
        "path": "files/febc13-final01-emjf/doll-15-detail.webp",
        "name": "doll-15-detail.webp",
        "originalname": "doll-15-detail.webp"
      }
    ],
    "extra": {
      "isNew": false,
      "isBest": false,
      "sort": 1,
      "category": [
      "DOLL"
      ],
      "recommendedBy": "ayoung",
      "isLiveSpecial": false,
      "discountRate": 20,
      "discountedPrice": 5600
    },
  }
}
```



## 5. 게시글 등록
- URL: /posts/
- Method: POST
- 요청 예시
``` json
{
  "type": "community",
  "title": "여행 후기 입니다.",
  "content": "주말에 다녀온 여행지 입니다. 날씨가 맑아서 좋았어요.",
  "image": "sample-bugatti.png",
  "tag": "혼자,떠나요,제주도"
}
```
- 응답 예시
``` json
{
  "ok": 1,
  "item": {
    "type": "community",
    "title": "여행 후기 입니다.",
    "content": "주말에 다녀온 여행지 입니다. 날씨가 맑아서 좋았어요.",
    "image": "sample-bugatti.png",
    "tag": "혼자,떠나요,제주도",
    "views": 0,
    "user": {
      "_id": 4,
      "name": "제이지"
    },
    "_id": 6,
    "createdAt": "2025.07.17 10:51:05",
    "updatedAt": "2025.07.17 13:51:05"
  }
}
```

## 6. 전체 게시물 목록
- URL: /posts/
- Method: GET
- 응답 예시
``` json
{
  "ok": 1,
  "item": [
    {
      "_id": 1,
      "type": "qna",
      "product_id": 1,
      // ....
  ],
  "pagination": {
    "page": 1,
    "limit": 0,
    "total": 3,
    "totalPages": 1
  }
}
```


## 7. 게시글 상세
- URL: /posts/{_id}
- Method: GET
- 응답 예시(축약본)
``` json
{
  "ok": 1,
  "item": {
    "_id": 1,
    "type": "qna",
    "product_id": 1,
    "user": {
        // ...
    },
    "title": "크기가 얼만만한가요?",
    "content": "아이가 6살인데 가지고 놀기 적당한 크기인가요?",
    "replies": [
      {
        "_id": 1,
        "user_id": 2,
        "user": {
          // ...
        },
        "content": "크기는 상품 상세정보에 나와 있습니다.",
        "like": 5,
      },
      {
        "_id": 2,
        "user_id": 4,
        "user": {
         // ...
        },
        "content": "어디있나 모르겠어요.",
        "like": 7,
        "createdAt": "2025.07.16 01:51:05",
        "updatedAt": "2025.07.21 01:51:05"
      }
    ],
    "createdAt": "2025.07.18 20:51:05",
    "updatedAt": "2025.07.18 14:51:05"
  }
}
```


## 8. 내가 작성한 게시글 목록
- URL: /posts/users
- Method: GET
- 응답 예시(축약본)
``` json
{
  "ok": 1,
  "item": [
    {
      "_id": 1,
      "type": "qna",
      "product_id": 1,
      "seller_id": 2,
      "user": {
        "_id": 4,
        "name": "제이지"
      },
      "title": "크기가 얼만만한가요?",
      "content": "아이가 6살인데 가지고 놀기 적당한 크기인가요?",
      "image": "robot.png",
      "createdAt": "2025.07.22 11:51:05",
      "updatedAt": "2025.07.22 17:51:05",
      "product": {
        "name": "캥거루 스턴트 독 로봇완구",
        "image": {
          "url": "files/sample-dog.jpg",
          "fileName": "sample-dog.jpg",
          "orgName": "스턴트 독.jpg"
        }
      },
      "bookmarks": 2,
      "myBookmarkId": 23,
      "repliesCount": 3
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 0,
    "total": 3,
    "totalPages": 1
  }
}
```

## 9. 댓글 목록
- URL: /posts/{_id}/replies
- Method: GET
- 응답 예시
``` json
{
  "ok": 1,
  "item": [
    {
      "_id": 3,
      "user": {
        "_id": 2,
        "name": "네오"
      },
      "content": "높이 60cm 입니다.",
      "createdAt": "2025.07.20 17:51:05",
      "updatedAt": "2025.07.16 05:51:05"
    }
  ],
  "pagination": {
    "page": 2,
    "limit": 2,
    "total": 3,
    "totalPages": 2
  }
}
```


## 10. 댓글 등록
- URL: /posts/{_id}/replies
- Method: POST
- 요청 예시
``` json
{
  "content": "크기는 상품 상세정보에 나와 있습니다."
}
```
- 응답 예시
``` json
{
  "ok": 1,
  "item": {
    "content": "크기는 상품 상세정보에 나와 있습니다.",
    "user": {
      "_id": 4,
      "name": "제이지",
      "image": "files/openmarket/user-jayg.webp"
    },
    "_id": 10,
    "createdAt": "2025.07.19 11:51:05",
    "updatedAt": "2025.07.21 11:51:05"
  }
}
```

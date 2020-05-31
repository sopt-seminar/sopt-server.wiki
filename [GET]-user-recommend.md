## 메인 뷰 추천할 만한 사람


| 메소드 | 경로                 | 설명             |
| ------ | -------------------- | ---------------- |
| GET    | /user/recommend/:uid | 추천할 만한 사람 |



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
| uid  | 유저 id | String | NOT-NULL |



## Response

| key          | 설명           | 타입   | 비고     |
| ------------ | -------------- | ------ | -------- |
| user_name    | 유저 이름      | String | NOT-NULL |
| user_company | 유저 소속 회사 | String | NOT-NULL |
| user_img     | 유저 이미지    | String | NOT-NULL |

### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "유저 정보 조회 성공",
    "data":[
        {
            "user_name": "김유나",
            "user_company": "네이버",
            "user_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60"
        },
        {
            "user_name": "해랑",
            "user_company": "우아한 형제들",
            "user_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60"
        }
    ]
}
```

#### ㅤ

### < Fail >


- 입력값이 null value인 경우 

```json
{
    "status": 400,
    "success": false,
    "message": "파라미터 값이 잘못되었습니다"
}
```

### ㅤ

### ㅤ
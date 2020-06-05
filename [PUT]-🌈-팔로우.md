

| 메소드 | 경로                     | 설명           |
| ------ | ------------------------ | -------------- |
| PUT    | company/following/:company_idx/:company_follow | 회사의 팔로잉 유무 정보 업데이트 |

## Request Header

```
{
    "Content-Type": "application/json"
}
```



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
|:company_idx | 각 회사의 id값 | INT | NOT NULL |
|:company_follow| 각 회사의 팔로우유무(0이면 언팔로우상태, 다른 숫자값: 팔로우 상태) | INT | NOT NULL|



## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "회사 팔로우 유무 업데이트 성공 (1이면 팔로우, 0이면 언팔로우)",
    "data": [
        {
            "company_name": "카카오",
            "company_follow": 1
        }
    ]
}
```

+ company_name: 회사 이름
+ company_follow: 팔로우 유무 

#### ㅤ

### < Fail >


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

- 업데이트 에러 

```json
{
    "status": 500,
    "success": false,
    "message": "팔로우 정보 업데이트 실패"
}
```

### ㅤ

### ㅤ
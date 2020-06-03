

| 메소드 | 경로                     | 설명           |
| ------ | ------------------------ | -------------- |
| PUT    | /company/hearts/:company_idx/:company_hearts | 회사의 좋아요 개수 정보 업데이트 |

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
|:company_hearts| 각 회사의 좋아요 수 | INT | NOT NULL|



## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "회사 좋아요 개수 업데이트 성공",
    "data": [
        {
            "company_name": "카카오",
            "company_hearts": 2
        }
    ]
}
```

+ company_name: 회사 이름
+ company_hearts:좋아요 개수 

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
    "message": "회사 좋아요 개수 업데이트 실패"
}
```

### ㅤ

### ㅤ
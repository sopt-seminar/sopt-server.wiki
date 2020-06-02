## 관심있는 회사의 하트(좋아요) 개수 업데이트 



| 메소드 | 경로                 | 설명           |
| ------ | -------------------- | -------------- |
| PUT    | /company/hearts/:company_idx/:company_hearts | 회사의 하트(좋아요) 개수 |
| |:company_idx - 회사 아이디, :company_hearts -업데이트 하려는 회사의 좋아요 개수 | |


## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
|  :company_idx | 회사 id | INT | NOT-NULL |
|:company_hearts| 회사 좋아요 개수 | INT | NOT-NULL|



## Response

| key              | 설명        | 타입     | 비고     |
| ---------------- | ----------- | -------- | -------- |
| 회사 이름        | String      | NOT-NULL |          |
| company_name | 회사 이름 | String   | NOT-NULL |
| company_hearts   | 회사 좋아요 개수 | INT      | NOT-NULL |

### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "회사 하트개수 업데이트 성공",
    "data":[
        {
            "company_name": "왓챠",
            "company_industry": "It, 컨텐츠",
            "company_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60",
            "company_hearts": 0
        },
        {
            "company_name": "카카오",
            "company_industry": "IT, 웹, 통신",
            "company_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60",
            "company_hearts": 0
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
    "message": "회사 하트개수 업데이트 실패"
}
```

### ㅤ

### ㅤ
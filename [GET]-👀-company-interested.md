## 메인 뷰 
# 관심 있는 회사



| 메소드 | 경로                     | 설명           |
| ------ | ------------------------ | -------------- |
| GET    | /company/interested/:uid | 관심 있는 회사 |



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
| uid  | uid | String | NOT-NULL |



## Response

| key              | 설명        | 타입   | 비고     |
| ---------------- | ----------- | ------ | -------- |
| company_idx   | 회사 인덱스 | Int      | NOT-NULL |
| company_name        | 회사 이름   | String | NOT-NULL |
| company_location | 회사 위치   | String | NOT-NULL |
| company_img      | 회사 이미지 | String | NOT-NULL |
| recruit_position | 채용 분야   | String | NOT-NULL |
| company_hearts   | 회사 좋아요 | Int      | NOT-NULL |


### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "관심 있는 회사 조회 성공",
    "data":[
        {
            "company_idx": 0,
            "company_name": "카카오",
            "company_location": "판교",
            "company_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60",
            "recruit_position": "Front-End 개발자",
            "company_hearts": 0
        },
        {
            "company_idx": 1,
            "company_name": "라인",
            "company_location": "판교",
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
    "message": "파라미터 값이 잘못되었습니다"
}
```

### ㅤ

### ㅤ
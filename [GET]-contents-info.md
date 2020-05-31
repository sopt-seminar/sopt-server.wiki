## 검색 뷰 콘텐츠 정보



| 메소드 | 경로                | 설명        |
| ------ | ------------------- | ----------- |
| GET    | /contents/info/:uid | 콘텐츠 정보 |



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
| uid  | 유저 id | String | NOT-NULL |



## Response

| key               | 설명             | 타입     | 비고     |
| ----------------- | ---------------- | -------- | -------- |
| contents_position | 콘텐츠 직무 분야 | String   | NOT-NULL |
| contents_title    | 콘텐츠 제목      | String   | NOT-NULL |
| contents_img      | 콘텐츠 이미지    | String   | NOT-NULL |
| 콘텐츠 URL        | String           | NOT-NULL |          |

### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "콘텐츠 정보 조회 성공",
    "data":[
        {
            "contents_position": "프론트엔드",
            "contents_title": "이직할 때 고려할 점",
            "contents_url": "https://www.wanted.co.kr/wd/34852",
            "contents_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60"
        },
        {
            "contents_position": "iOS 개발자",
            "contents_title": "가장 중요하게 생각하는 건?",
            "contents_url": "https://www.wanted.co.kr/wd/34852",
            "contents_img": "https://images.unsplash.com/photo-1503249023995-51b0f3778ccf?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=60"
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
## 메인 뷰 인기 있는 회사



| 메소드 | 경로                 | 설명           |
| ------ | -------------------- | -------------- |
| GET    | /company/popular/:uid | 인기 있는 회사 |



## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
| uid  | 유저 id | String | NOT-NULL |



## Response

| key              | 설명        | 타입     | 비고     |
| ---------------- | ----------- | -------- | -------- |
| 회사 이름        | String      | NOT-NULL |          |
| company_industry | 회사 산업군 | String   | NOT-NULL |
| company_img      | 회사 이미지 | String   | NOT-NULL |
| company_follow   | 회사 팔로우 | Int    | NOT-NULL |
| company_hearts   | 회사 좋아요 | Int      | NOT-NULL |

### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "인기 회사 조회 성공",
    "data": [
        {
            "company_name": "카카오",
            "company_industry": "it, 웹, 통신",
            "company_img": "https://lh3.googleusercontent.com/proxy/mK1BenZulNsiw-uH71WwBQanIFLr26QtAhHwY4NdAn4ifeejWGPF-7cW55i4duIM9gEPs_Q2i4HiK8h4sgtEpOOEIODXUB6sqGdRzK_TUoURZ9V0MSpZz7rCDBhxJiHUcpNv_YW36ZHQmaOEmbR7YpI4pKUSq3LwfNSP0jc8FWN89BOsjD7Tpkq0hwA4QYiCTJMDgWMl4edntYB23CmW_jd2iyEU7V0HPkYq6fmkO5XyCDfugx2hhXLXPNf9Ad-zPh4ksFOKrdD9OS08uTn6Pa02QdDMDHAHEG5UV8URnRwVmj1AS9cqEHsTJ5i9p-ekPUQ9cqk",
            "company_follow": 2,
            "carousel_view_title": "라이언이 좋다면 우리 회사로 오라"
        },
        {
            "company_name": "라인",
            "company_industry": "it, 웹, 통신",
            "company_img": "https://snaptime.edaily.co.kr/wp-content/uploads/2018/04/DSCF1224-700x467.jpg",
            "company_follow": 0,
            "carousel_view_title": "모두가 가고 싶어하는 라인"
        },
        {
            "company_name": "왓챠",
            "company_industry": "it, 컨텐츠",
            "company_img": "https://team.watcha.com/wp-content/uploads/2018/11/27276-1.jpg",
            "company_follow": 0,
            "carousel_view_title": "자네 왓챠로 오지 않겠는가"
        },
        {
            "company_name": "삼성",
            "company_industry": "it, 생산",
            "company_img": "https://image.ajunews.com/content/image/2016/11/29/20161129112144885704.jpg",
            "company_follow": 0,
            "carousel_view_title": "삼성맨이 되어 세계1위가 되자"
        },
        {
            "company_name": "쿠팡",
            "company_industry": "it, 물류",
            "company_img": "https://lh3.googleusercontent.com/proxy/CELDY4R0DX-13l2VwpwcJrR1T48OShjb1RAoDAZc1cTZvp_Kb3i3Vl5BXlUUn4kIX7zPUhCiPc8r_9X2760uv6D21v-GMIK8BBcY3hjSwnxvzEn8qIXHjRxdzMU",
            "company_follow": 0,
            "carousel_view_title": "당신이 바로 우리의 베스트 직원"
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
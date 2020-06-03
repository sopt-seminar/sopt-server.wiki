🖍 합동 세미나 C조🖍


http://52.79.151.21:3000

## 인기회사 정보조회
+ /company/popular/:uid(임시 모든 숫자값 허용)

## 관심회사 정보조회
+ /company/interested/:uid (임시 모든 숫자값 허용)

## 각 회사 좋아요(하트) 개수 수정/입력
+ /company/hearts/:company_idx/:company_hearts (:company_idx - 회사id, :company_hearts- 회사 좋아요개수)

## 각 회사 팔로우 유무 수정/입력
+ /company/following/:company_idx/:company_follow (:company_follow 1로 파라미터값을 준 경우 :company_idx에 해당하는 회사를 팔로우한 상태, 0으로 경우 언팔로우한 상태) 





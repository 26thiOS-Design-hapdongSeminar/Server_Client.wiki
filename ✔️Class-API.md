# API 명세

### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /class/recommand| 추천클래스|


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "추천 클래스 조회 성공",
    "data": [
        {
            "classIdx": "1",
            "name": "나만의 미니멀한 도자기 컵",
            "img" : "https://previews.123rf.com/images/picsfive/picsfive1402/picsfive140200177/26001533-%ED%9D%B0%EC%83%89-%EB%B0%B0%EA%B2%BD%EC%97%90-%ED%9D%B0%EC%83%89-%EC%BB%B5%EC%9D%98-%EB%8B%AB%EC%8A%B5%EB%8B%88%EB%8B%A4.jpg",
            "price": "41600",
            "difficulty": "중",
            "term": "5개월",
            "remain" : "32일",
            "category": "공예/도자",
            "Like" : "200",
        },
        {
            "classIdx": "2",
            "name": "손끝으로 표현하는 은공예, 클래스",
            "img" : " ",
            "price": "30500",
            "difficulty": "하",
            "term": "2개월",
            "remain" : "14일",
            "category": "공예/반지",
            "Like" : "143",
        },
    ]
}
```

* classIdx : 클래스 인덱스
* name : 클래스 이름
* img : 이미지 주소
* price : 가격
* difficulty : 난이도
* term : 기간
* remain : 남은기간
* category : 카테고리
* Like : 좋아요
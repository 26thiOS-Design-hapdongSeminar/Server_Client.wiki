# API 명세

### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /product/recommand| 추천작품|


 ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "추천 작품 조회 성공",
    "data": [
        {
            "recommandIdx": "1",
            "name": "베리베리 미니멀 파우치",
            "img" : " ",
            "price": "6200",
            "explain": "브라이트 컨셉",
            "Like" : "695",
        },
        {
            "recommandIdx": "2",
            "name": "찹싸루니 6종 선물 센트",
            "img" : " ",
            "price": "15000",
            "explain" : "찹싸루니", 
            "Like" : "143",
        },
    ]
}
```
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
            "img" : "data:image/jpeg;base64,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",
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
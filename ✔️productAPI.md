# API 명세

### 추천 작품

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /product/recommend| 추천작품|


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
            "name": "예쁜꽃 긴사각접시 소",
            "img" : "https://image.idus.com/image/files/957b8ceeeb2649b5b819f6217aed8fec_1440.jpg",
            "price": "17000",
            "explain": "예나도예",
            "Like" : "695",
        },
        {
            "recommandIdx": "2",
            "name": "고양이 숨숨집 카펫 스크래쳐 방석",
            "img" : "https://image.idus.com/image/files/53679b0aecdd43bcb62244999da88d5e_1440.jpg",
            "price": "7400",
            "explain" : "코쿠모노", 
            "Like" : "143",
        },    
    ]
}
```

* recommandIdx : 인덱스
* name : 추천작품 이름
* img : 이미지 주소
* price : 가격
* explain : 설명
* Like : 좋아요

---

### 실시간 판매작품
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /product/live| 실시간 판매작품|


 ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "실시간 조회 성공",
    "data": [
        {
            "liveIdx": "1",
            "name": "제주귤 키링+에어팟케이스 세트",
            "img" : "https://image.idus.com/image/files/8ce0263b5024406481e9b1b6957d026e_1440.png",
            "price": "9900",
            "explain": "어바웃 푸켓",
            "Like" : "200",
        },
        {
            "liveIdx": "2",
            "name": "골드링 로즈 유리컵",
            "img" : "https://image.idus.com/image/files/819a349db83d4667990b63d3667f6c43_1440.png",
            "price": "15000",
            "explain": "오키프스튜디오",
            "Like" : "300",
        },
    ]
}
```

* liveIdx : 인덱스
* name : 실시간 구매 작품이름
* img : 이미지 주소
* price : 가격
* explain : 설명
* Like : 좋아요


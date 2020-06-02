# API 명세


### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /popular/write| 인기작가|


 ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "인기 작가 조회 성공",
    "data": [
       {
            "idx": 1,
            "name": "321팩토리",
            "info": "2019아이디어스 핸드메이드어워즈 인기 작가상 수상",
            "img": "https://image.idus.com/image/files/ea8004af62834c28b97766f536792623_1440.jpg"
        },
        {
            "idx": 2,
            "name": "치악산금동(장성훈명인)",
            "info": "대한민국이 공인한 한동명인은 전국에 단, 4명뿐",
            "img": "https://image.idus.com/image/files/c4af4bb3f4a144529ebc49c58db3777f_1440.png"
        },
        {
            "idx": 3,
            "name": "3대를 이어온 농장",
            "info": "건강한 토양에서 안전한 식재료 생산 정직한 농장!",
            "img": "https://image.idus.com/image/files/8ac846f7438c44549aae7dde44787df6_320.jpg"
        },
        {
            "idx": 4,
            "name": "nokchabang",
            "info": "우릴 화사하게 비출 수 있는 것들로 채워나가고 싶은 자매입니다!",
            "img": "https://image.idus.com/image/files/cfe13d884b3c402ea4e50827d157afcc_320.jpg"
        },
        {
            "idx": 5,
            "name": "모어티엡",
            "info": "주문량이 많이 여유로은 주문 부탁드립니다.",
            "img": "https://image.idus.com/image/files/86ba993ccd0d467db9c98906f5335c6d_320.jpg"
        },
        {
            "idx": 6,
            "name": "소유템",
            "info": "소유하고 싶은 아이템 직접 디자인하고 만드는 감각적인 쇼핑몰",
            "img": "https://image.idus.com/image/files/566950c4a2804ac7b30a9521be781f4f_320.jpg"
        }
    ]
}
```

* writeIdx : 인덱스
* explain : 설명
* Like : 좋아요
* img : 이미지 주소

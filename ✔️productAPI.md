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


---
### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /product/review| 구매 후기|


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "진행중인 클래스 조회 성공",
    "data": [
        {
            "reviewIdx" : "1",
            "classIdx" : "1",
            "nickName" : "다 괜찮을거야",
            "img" : "https://image.idus.com/image/files/7591d39c8f4742eebbb251185dfa340d_1440.jpg",
            "className" : "여름용 쿨~ 청정마스크",
            "mainText" : "작가님 작업도 빠르게 요청사항도 다 반영해주셔서 감사합니다 애들 꺼 사이즈 안 맞음 어쩌나 햇는데 아주 딱이네요.더운 여름에 에어메쉬로 된 마스크 쓰니 시원합니다.",
        },
        {
            "reviewIdx" : "2",
            "classIdx" : "2",
            "nickName" : "김성엽",
            "img" : "https://image.idus.com/image/files/03f47335b7b84fdba3a5a37ff911c01c_1440.jpg",
            "className" : "라이트 스마트폰 장지갑",
            "mainText" : "블랙 색상 구매해서 사용하고 있는데 안에 수납공간도 넉넉해서 영수증 잔뜩 넣고도 인감도장이나 핸드폰도 잘 들어가요.",
        },
    ]
}
```

* reviewIdx : 리뷰인덱스
* classIdx : 클래스인덱스
* nickName : 작성자 닉네임
* mainText : 후기 본문
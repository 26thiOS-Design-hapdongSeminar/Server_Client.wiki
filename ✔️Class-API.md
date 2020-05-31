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
            "name": "나만의 세안/바디 비누만들기",
            "img" : "https://image.idus.com/image/files/325e2056c0d3414e938844f3d1ab7fca_1440.jpg",
            "price": "24000",
            "difficulty": "하",
            "term" : "2개월",
            "remain": "10일",
            "category": "뷰티",
            "Like" : "113"
        },
        {
            "classIdx": "2",
            "name": "강아지 수제간식 케이크만들기",
            "img" : "https://image.idus.com/image/files/194c225c8d714a388e84188a6dc857ab_1440.jpg",
            "price": "52000",
            "difficulty": "하",
            "term" : "3개월",
            "remain": "15일",
            "category": "체험 및 기타",
            "Like" : "521"
        },
        {
            "classIdx": "3",
            "name": "꽃다발or꽃바구니 원데이클래스",
            "img" : "https://image.idus.com/image/files/79d3bb1e67af485eac0356729fd49887_1440.jpg",
            "price": "65000",
            "difficulty": "중",
            "term" : "4개월",
            "remain": "19일",
            "category": "플라워",
            "Like" : "124"
        },
        {
            "classIdx": "4",
            "name": "공예",
            "img" : "https://image.idus.com/image/files/d088163684114de4afd89d6e67ac3957_1440.jpg",
            "price": "36000",
            "difficulty": "중",
            "term" : "2개월",
            "remain": "8일",
            "category": "공예",
            "Like" : "90"
        },
        {
            "classIdx": "5",
            "name": "레고 토이비누",
            "img" : "https://image.idus.com/image/files/81c5801dd1f0478faa6845b2d848bbaf_1440.png",
            "price": "29000",
            "difficulty": "하",
            "term" : "3개월",
            "remain": "23일",
            "category": "체험 및 기타",
            "Like" : "332"
        },
        {
            "classIdx": "6",
            "name": "리얼 감자빵 원데이 클래스",
            "img" : "https://image.idus.com/image/files/b3f30dbf770740f38fcf9823c1da8239_1440.jpg",
            "price": "47000",
            "difficulty": "중",
            "term" : "2개월",
            "remain": "5일",
            "category": "요리",
            "Like" : "412"
        },
        {
            "classIdx": "7",
            "name": "여행 풍경 인생사진 수채화 클래스",
            "img" : "https://image.idus.com/image/files/71de40b38f024655bb9e17d5237b4324_1440.jpg",
            "price": "32000",
            "difficulty": "중",
            "term" : "4개월",
            "remain": "32일",
            "category": "미술",
            "Like" : "355"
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

---
### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /class/progress| 진행중인 클래스|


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
            "classIdx": "1",
            "name": "빈 종이를 채워가는 아날로그 취미, 딥펜캘리그래피",
            "img" : "https://image.idus.com/image/files/3a5fcb5c261c4c73b4c1323acc9059f3_1080.jpg",
            "price": "37000",
            "difficulty": "하",
            "term" : "3개월",
            "remain": "15일",
            "category": "캘리그라피/레터링",
            "Like" : "926"
        },
        {
            "classIdx": "2",
            "name": "나만의 속도에 맞춰 즐기는 따뜻한 취미, 뜨개질 클래스",
            "img" : "https://image.idus.com/image/files/194c225c8d714a388e84188a6dc857ab_1440.jpg",
            "price": "41500",
            "difficulty": "중",
            "term" : "3개월",
            "remain": "18일",
            "category": "뜨개/퀼트/재봉",
            "Like" : "565"
        },
        {
            "classIdx": "3",
            "name": "나의 손끝으로 직접 표현하는 반지, 은공예 클래스",
            "img" : "https://image.idus.com/image/files/ff2e8a71c3994c0a9b1a9a2e8cdf0ea2_1080.jpg",
            "price": "65000",
            "difficulty": "하",
            "term" : "6개월",
            "remain": "24일",
            "category": "레진/점토/글라스",
            "Like" : "1058"
        },
        {
            "classIdx": "4",
            "name": "문지르면 피어나는 풍경화, 오일파스텔 클래스",
            "img" : "https://image.idus.com/image/files/2177f7657904449caf619de4e6e5f5ac_1080.jpg",
            "price": "38333",
            "difficulty": "중",
            "term" : "6개월",
            "remain": "8일",
            "category": "스케치/드로잉",
            "Like" : "1119"
        },
        {
            "classIdx": "5",
            "name": "레고",
            "img" : "https://image.idus.com/image/files/81c5801dd1f0478faa6845b2d848bbaf_1440.png",
            "price": "29000",
            "difficulty": "하",
            "term" : "4개월",
            "remain": "23일",
            "category": "체험 및 기타",
            "Like" : "332"
        },
        {
            "classIdx": "6",
            "name": "내 손으로 직접 피워내는 꽃, 페이퍼 플라워 클래스",
            "img" : "https://image.idus.com/image/files/4c232e23b8f5439499b01b44a0583fd4_1080.jpg",
            "price": "36667",
            "difficulty": "하",
            "term" : "3개월",
            "remain": "10일",
            "category": "종이/페이퍼",
            "Like" : "252"
        },
        {
            "classIdx": "7",
            "name": "꽃 향기가 느껴지는 특별함, 초콜릿크림 플라워 케이크",
            "img" : "https://image.idus.com/image/files/750996c288ac44af9994558b9c741033_1080.jpg",
            "price": "46667",
            "difficulty": "하",
            "term" : "3개월",
            "remain": "4일",
            "category": "쿠킹/디저트",
            "Like" : "549"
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


---
### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /class/progress| 진행중인 클래스|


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
        {
            "reviewIdx" : "3",
            "classIdx" : "4",
            "nickName" : "이효정",
            "img" : "https://image.idus.com/image/files/bcf2d249d7e1401cb8f5a185829d81a8_1440.jpg",
            "className" : "반짝반짝 빛이나는 캘리골프공",
            "mainText" : "너무 예쁘게 잘 만들어 주셔서 감사합니다. 엄빠가 받으시고 넘 예쁘다고 좋아하셨어요~월요일에 골프 가시는데 이공으로 쳐야겠대요.",
        },
        {
            "reviewIdx" : "4",
            "classIdx" : "6",
            "nickName" : "차지예",
            "img" : "https://image.idus.com/image/files/1a4a33ccdd5b4536bd433494d360d27d_1440.jpg",
            "className" : "컬러자수 스크런치 곱창끈",
            "mainText" : "스크런치의 자수 부분에 엉성한 느낌이 없이 화사하고 탄성 또한 적절합니다 증정으로 보내주신 키링도 좋아하는 색감에다 앙증맞아서 아주아주 만족스럽습니다",
        },
    ]
}
```

* reviewIdx : 리뷰인덱스
* classIdx : 클래스인덱스
* nickName : 작성자 닉네임
* mainText : 후기 본문
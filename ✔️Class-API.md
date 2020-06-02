# API 명세

### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /class/recommend| 추천클래스|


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
| GET    | /class/progress/popular| 진행중인 클래스 중에서 인기있는 클래스|


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "클래스 조회 성공",
    "data": [
        {
            "classIdx": 2,
            "name": "강아지 수제간식 케이크만들기",
            "img": "https://image.idus.com/image/files/194c225c8d714a388e84188a6dc857ab_1440.jpg",
            "price": 52000,
            "difficulty": "하",
            "term": 3,
            "remain": 15,
            "category": "체험 및 기타",
            "progressIdx": 1,
            "status": "p"
        },
        {
            "classIdx": 1,
            "name": "나만의 세안/바디 비누만들기",
            "img": "https://image.idus.com/image/files/325e2056c0d3414e938844f3d1ab7fca_1440.jpg",
            "price": 24000,
            "difficulty": "하",
            "term": 2,
            "remain": 10,
            "category": "뷰티",
            "progressIdx": 2,
            "status": "p"
        },
        {
            "classIdx": 3,
            "name": "꽃다발or꽃바구니 원데이클래스",
            "img": "https://image.idus.com/image/files/79d3bb1e67af485eac0356729fd49887_1440.jpg",
            "price": 65000,
            "difficulty": "중",
            "term": 4,
            "remain": 19,
            "category": "플라워",
            "progressIdx": 3,
            "status": "p"
        },
    ]
}
```

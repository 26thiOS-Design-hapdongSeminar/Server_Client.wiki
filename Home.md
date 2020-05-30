# API 명세

### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | class/recommand| 추천클래스|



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
            "img" : " ",
            "price": "41600",
            "difficulty": "중",
            "term": "5개월",
            "period" : "32일",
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
            "period" : "14일",
            "category": "공예/반지",
            "Like" : "143",
        },
    ]
}   


```

#### ㅤ
### < Fail >

- 아이디 중복

```json
{
    "status": 200,
    "success": false,
    "message": "존재하는 ID 입니다."
}
```


- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. phone"
}
```
### ㅤ
###
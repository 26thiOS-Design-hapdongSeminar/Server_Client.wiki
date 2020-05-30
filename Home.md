# API 명세

### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | class/recommand| 추천클래스|


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "추천클래스 보여주기" 
    "data": {
        "classIdx": "1",
        "name": "나만의 미니멀한 도자기 컵",
        "img" : " ",
        "price": "41600",
        "difficulty": "중",
        "term": "32일",
        "category": 공예/도자
    }
}      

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
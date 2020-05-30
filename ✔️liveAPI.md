# API 명세

✔️ BASE URL : 13.209.144.115:3002/

### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /live| 실시간|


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
            "name": "비치 수제 핸드백",
            "img" : " ",
            "price": "41600",
            "explain": "하늬하늬",
            "Like" : "200",
        },
        {
            "liveIdx": "2",
            "name": "천연 핸드크림 & 바디로션",
            "img" : " ",
            "price": "18000",
            "explain": "려을팩토리",
            "Like" : "300",
        },
    ]
}
```
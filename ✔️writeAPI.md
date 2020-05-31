# API 명세


### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | popular/write| 인기작가|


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
            "writeIdx": "1",
            "explain" : "321팩토리",
            "Like" : "234",
            "img" : "",
        },
        {
            "writeIdx": "2",
            "explain" : "김보람 초콜릿",
            "Like" : "123",
            "img" : "",
        },
        {
            "writeIdx": "3",
            "explain" : "소유템",
            "Like" : "99",
            "img" : "",
        },
    ]
}
```

* wirteIdx : 인덱스
* explain : 회사이름
* Like : 좋아요
* img : 이미지 주소

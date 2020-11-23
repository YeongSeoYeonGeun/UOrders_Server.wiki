## 장바구니 메뉴 조회

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET | /users/cart | 장바구니 메뉴 조회 |

### 요청 헤더

```json
{
    "Content-Type": "application/json",
    "userIndex": 1
}
```

#### 응답 성공
```json
{
    "status": 200,
    "message": "장바구니 메뉴 조회 성공",
    "data": {
        "cafeName": "남산학사 cafe",
        "cartInfo": [
            {
                    "menuIndex": 1,
                    "menuName": "아메리카노",
                    "menuTemperature": "ICED",
                    "menuSize": "REGULAR",
                    "menuTakeType": "HERE",
                    "menuCount": 2,
                    "menuPrice": 3000,

            },     
            {
                    "menuIndex": 5,
                    "menuName": "딸기케이크",
                    "menuTemperature": "",
                    "menuSize": "",
                    "menuTakeType": "HERE",
                    "menuCount": 1,
                    "menuPrice": 12000,
            },
        ], 
        "totalPrice": 15000
    }
}
```

#### 응답 실패

```json
{
    "status": 400,
    "message": "userIndex에 해당하는 값이 유효하지 않습니다. userIndex 값을 확인해주세요."
}
```

```json
{
    "status": 500,
    "message": "INTERNAL_SERVER_ERROR"
}
```
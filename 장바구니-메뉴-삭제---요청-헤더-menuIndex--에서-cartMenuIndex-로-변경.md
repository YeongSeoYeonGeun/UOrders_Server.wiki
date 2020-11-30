## 장바구니 메뉴 삭제

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| DELETE | /users/cartMenu | 장바구니 메뉴 삭제 |

### 요청 헤더

```json
{
    "Content-Type": "application/json",
    "userIndex": 1,
    "cartMenuIndex": 1
}
```

#### 응답 성공
```json
{
    "status": 200,
    "message": "장바구니 메뉴 삭제 성공"
}
```

#### 응답 실패

```json
{
    "status": 400,
    "message": "userIndex 혹은 menuIndex 에 해당하는 값이 유효하지 않습니다. userIndex 혹은 menuIndex 값을 확인해주세요."
}
```

```json
{
    "status": 500,
    "message": "INTERNAL_SERVER_ERROR"
}
```
Welcome to the UOrders_Server wiki!

Base URL : http://ec2-13-209-110-63.ap-northeast-2.compute.amazonaws.com:8080

API 명세서


***

### 유학생용

**홈**
* [/home - 홈 화면 매장 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%ED%99%88-%ED%99%94%EB%A9%B4-%EC%A1%B0%ED%9A%8C)



**유저**

* [/users/login - 로그인](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8---%5B%EC%9C%A0%ED%95%99%EC%83%9D%EC%9A%A9%5D)
* [/users/language - 언어 코드 변경](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%96%B8%EC%96%B4-%EB%B3%80%EA%B2%BD)
* [/users/favorite - 즐겨찾는 매장 등록](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A6%90%EA%B2%A8%EC%B0%BE%EB%8A%94-%EB%A7%A4%EC%9E%A5-%EB%93%B1%EB%A1%9D)
* [/users/favorite - 즐겨찾는 매장 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A6%90%EA%B2%A8%EC%B0%BE%EB%8A%94-%EB%A7%A4%EC%9E%A5-%EC%A1%B0%ED%9A%8C)
* [/users/favorite - 즐겨찾는 매장 등록 해제(삭제)](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A6%90%EA%B2%A8%EC%B0%BE%EB%8A%94-%EB%A7%A4%EC%9E%A5-%EB%93%B1%EB%A1%9D-%ED%95%B4%EC%A0%9C)
* [/users/cart - 장바구니 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EC%A1%B0%ED%9A%8C)
* [/users/cart - 장바구니 비우기](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EB%B9%84%EC%9A%B0%EA%B8%B0)
* [/users/cartMenu - 장바구니 메뉴 추가](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EB%A9%94%EB%89%B4-%EC%B6%94%EA%B0%80)
* [/users/cartMenu - 장바구니 메뉴 삭제](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EB%A9%94%EB%89%B4-%EC%82%AD%EC%A0%9C)

**카페**
* [/cafe/{cafeIndex} - 매장 상세 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A7%A4%EC%9E%A5-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)

**메뉴** 
* [/menu/cafeIndex={cafeIndex}&menuIndex={menuIndex} - 메뉴 상세 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A9%94%EB%89%B4-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C)


**주문**
* [/orders - 주문 추가](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A3%BC%EB%AC%B8-%EC%B6%94%EA%B0%80)
* [/orders - 주문 내역 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A3%BC%EB%AC%B8-%EB%82%B4%EC%97%AD-%EC%A1%B0%ED%9A%8C-%5B%EC%9C%A0%ED%95%99%EC%83%9D%5D)

**결제**
* [/orders/pay - 결제](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EA%B2%B0%EC%A0%9C)

***

### 점주용

**점주**
* [/owner/login - 로그인](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)

* [/owner/cafe/{cafeIndex} - 메장 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A7%A4%EC%9E%A5-%EC%A1%B0%ED%9A%8C)

* [/owner/{ownerIndex} - 매장 정보 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A7%A4%EC%9E%A5-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)


**주문 관리**
* [/orders/main - 주문 관리 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A3%BC%EB%AC%B8-%EA%B4%80%EB%A6%AC-%EC%A1%B0%ED%9A%8C)
* [/orders/complete - 주문 완료 처리](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A3%BC%EB%AC%B8-%EC%99%84%EB%A3%8C-%EC%B2%98%EB%A6%AC)

**메뉴**
* [/owner/menu - 메뉴 추가](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A9%94%EB%89%B4-%EC%B6%94%EA%B0%80)
* [/owner/menu - 메뉴 수정](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A9%94%EB%89%B4-%EC%88%98%EC%A0%95)
* [/owner/menu - 메뉴 삭제](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A9%94%EB%89%B4-%EC%82%AD%EC%A0%9C)

**주문**
* [/owner/alarm - 주문 도착 알람](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A3%BC%EB%AC%B8-%EB%8F%84%EC%B0%A9-%EC%95%8C%EB%9E%8C)
* [/order/{orderIndex} - 주문 접수](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EC%A3%BC%EB%AC%B8-%EC%A0%91%EC%88%98)

**마이페이지**
* [/mypage - 마이페이지 (매장 정보, 오늘의 주문 조회)](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A1%B0%ED%9A%8C)
* [/mypage/cafe - 매장 정보 변경](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A7%A4%EC%9E%A5-%EC%A0%95%EB%B3%B4-%EB%B3%80%EA%B2%BD)
* [/mypage/order - 매장 수익 내역 조회](https://github.com/YeongSeoYeonGeun/UOrders_Server/wiki/%EB%A7%A4%EC%9E%A5-%EC%88%98%EC%9D%B5-%EB%82%B4%EC%97%AD-%EC%A1%B0%ED%9A%8C)

***
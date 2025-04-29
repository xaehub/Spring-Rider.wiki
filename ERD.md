### 다이어그램
![spring_rider](https://github.com/user-attachments/assets/b8e91258-6a30-4b28-8b0c-2f95e1da7ef7)

---

### 1. `user` 테이블

|컬럼명 | 타입 | NULL 허용 | 기본값 | 설명|
|-|-|-|-|-
id | Long | NOT NULL | AUTO_INCREMENT | 회원 고유 식별자
email | VARCHAR(100) | NOT NULL | - | 회원 이메일
password | VARCHAR(255) | NOT NULL | - | 회원 비밀번호
name | VARCHAR(35) | NOT NULL | - | 회원 이름
nickname | VARCHAR(35) | NOT NULL | - | 회원 닉네임
phone | VARCHAR(11) | NOT NULL | - | 회원 전화번호
role | VARCHAR(50) | NOT NULL | USER | 회원 역할 (USER, OWNER)
is_withdraw | BOOL | NOT NULL | false | 회원 탈퇴 여부
store_count | INTEGER | NOT NULL | 0 | 사장일 때 가게 수
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 회원 생성일
updated_at | TIMESTAMP | NOT NULL | ON UPDATE CURRENT_TIMESTAMP | 회원 수정일

### 2. `store` 테이블
컬럼명 | 타입 | NULL 허용 | 기본값 | 설명
|-|-|-|-|-|
id | Long | NOT NULL | AUTO_INCREMENT | 가게 고유식별자
user_id | Long | NOT NULL | - | 회원 고유식별자
name | VARCHAR(100) | NOT NULL | - | 가게 이름
address | VARCHAR(100) | NOT NULL | - | 가게 주소
category | VARCHAR(35) | NOT NULL | - | 가게 음식 타입
open_time | TIMESTAMP | NOT NULL | - | 가게 오픈 시간
close_time | TIMESTAMP | NOT NULL | - | 가게 마감 시간
min_order_price | INTEGER | NOT NULL | - | 최소 주문 금액
status | VARCHAR(30) | NOT NULL | ACTIVE | 가게 상태 (영업, 폐업)
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 가게 생성일
updated_at | TIMESTAMP | NOT NULL | ON UPDATE CURRENT_TIMESTAMP | 가게 수정일

### 3. `cart_item` 테이블
컬럼명 | 타입 | NULL 허용 | 기본값 | 설명
|-|-|-|-|-
id | Long | NOT NULL | AUTO_INCREMENT | 장바구니 고유식별자
user_id | Long | NOT NULL | - | 회원 고유 식별자
menu_id | Long | NOT NULL | - | 메뉴 고유식별자
store_id | Long | NOT NULL | - | 가게 고유식별자
quantity | TinyInt | NOT NULL | - | 메뉴 수량
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 장바구니 생성일
updated_at | TIMESTAMP | NOT NULL | ON UPDATE CURRENT_TIMESTAMP | 장바구니 수정일
active | BOOL | NOT NULL | true | 장바구니 활성화 상태

### 4. `menu` 테이블
컬럼명 | 타입 | NULL 허용 | 기본값 | 설명
|-|-|-|-|-
id | Long | NOT NULL | AUTO_INCREMENT | 메뉴 고유식별자
store_id | Long | NOT NULL | - | 가게 고유 식별자
name | VARCHAR(50) | NOT NULL | - | 메뉴 이름
price | INTEGER | NOT NULL | - | 메뉴 가격
contents | VARCHAR(20) | NOT NULL | - | 메뉴 설명
category | VARCHAR(35) | NOT NULL | - | 메뉴 카테고리 (메인/사이드 등)
is_deleted | BOOL | NOT NULL | false | 메뉴 삭제 여부
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 메뉴 생성일
updated_at | TIMESTAMP | NOT NULL | ON UPDATE CURRENT_TIMESTAMP | 메뉴 수정일

### 5. `order_item` 테이블
컬럼명 | 타입 | NULL 허용 | 기본값 | 설명
|-|-|-|-|-
id | Long | NOT NULL | AUTO_INCREMENT | 주문목록 고유식별자
order_id | Long | NOT NULL | - | 주문 고유식별자
menu_id | Long | NOT NULL | - | 메뉴 고유식별자
quantity | TinyInt | NOT NULL | - | 메뉴 수량

### 6. `order` 테이블
컬럼명 | 타입 | NULL 허용 | 기본값 | 설명
|-|-|-|-|-
id | Long | NOT NULL | AUTO_INCREMENT | 주문 고유식별자
store_id | Long | NOT NULL | - | 가게 고유 식별자
user_id | Long | NOT NULL | - | 회원 고유 식별자
total_price | INTEGER | NULL | - | 주문 가격
delivery_address | VARCHAR(100) | NOT NULL | - | 배달 주소
status | VARCHAR(20) | NOT NULL | - | 주문 상태 (배달중, 완료 등)
cancel_reason | VARCHAR(20) | NULL | - | 주문 취소 이유
cancel_message | VARCHAR(20) | NULL | - | 주문 취소 메세지
created_at | TIMESTAMP | NOT NULL | CURRENT_TIMESTAMP | 주문 생성일
updated_at | TIMESTAMP | NOT NULL | ON UPDATE CURRENT_TIMESTAMP | 주문 수정일

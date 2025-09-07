
# 1. Description

## 1) order (주문 테이블)

| Field                         | Type       | Description                  |
|------------------------------|------------|------------------------------|
| order_id                     | STRING     | 주문 ID                      |
| customer_id                  | STRING     | 고객 ID                      |
| order_status                 | STRING     | 주문 상태                    |
| order_purchase_timestamp     | TIMESTAMP  | 구매 시각                    |
| order_approved_at            | TIMESTAMP  | 결제 승인 시각               |
| order_delivered_carrier_date | TIMESTAMP  | 물류사에 인계된 시각         |
| order_delivered_customer_date| TIMESTAMP  | 고객에게 실제 배송된 시각    |
| order_estimated_delivery_date| DATE       | 예상 배송일                  |


## 2) customer (고객 테이블)

| Field                    | Type   | Description                               |
|--------------------------|--------|-------------------------------------------|
| customer_id              | STRING | 주문 단위 고객 ID (주문마다 다를 수 있음) |
| customer_unique_id       | STRING | 시스템 내 고유 고객 ID (재구매 식별용)    |
| customer_zip_code_prefix | STRING | 고객 우편번호 앞 5자리                    |
| customer_city            | STRING | 고객 도시                                  |
| customer_state           | STRING | 고객 주(State)                             |


## 3) geolocation (위치 테이블)

| Field                        | Type          | Description       |
|-----------------------------|---------------|-------------------|
| geolocation_zip_code_prefix | STRING        | 우편번호 앞 5자리 |
| geolocation_lat             | DECIMAL(9,6)  | 위도              |
| geolocation_lng             | DECIMAL(9,6)  | 경도              |
| geolocation_city            | STRING        | 도시              |
| geolocation_state           | STRING        | 주(State)         |


## 4) order_item (주문 상세 테이블)

| Field               | Type           | Description                         |
|---------------------|----------------|-------------------------------------|
| order_id            | STRING         | 주문 ID                              |
| order_item_id       | INT            | 주문 항목 ID                         |
| product_id          | STRING         | 상품 ID                              |
| seller_id           | STRING         | 판매자 ID                            |
| seller_ship_by_at   | TIMESTAMP      | 판매자가 물류사에 넘겨야 하는 마감일 |
| product_price       | DECIMAL(10,2)  | 상품 가격                             |
| shipping_fee_amount | DECIMAL(10,2)  | 배송비 (여러 상품 포함 시 분배됨)    |


## 5) order_payment (결제 테이블)

| Field             | Type           | Description                                      |
|-------------------|----------------|--------------------------------------------------|
| order_id          | STRING         | 주문 ID                                          |
| payment_sequence  | INT            | 결제 순번 (여러 번 결제한 경우)                  |
| payment_type      | STRING         | 결제 방식 (credit_card, debit_card, voucher, boleto) |
| installment_month | INT            | 할부 개월 수                                     |
| payment_value     | DECIMAL(10,2)  | 결제 금액                                        |


## 6) order_review (리뷰 테이블)

| Field             | Type      | Description         |
|-------------------|-----------|---------------------|
| review_id         | STRING    | 리뷰 ID             |
| order_id          | STRING    | 주문 ID             |
| review_score      | SMALLINT  | 리뷰 점수 (1~5)     |
| review_title      | STRING    | 리뷰 제목           |
| review_text       | STRING    | 리뷰 텍스트         |
| review_created_at | TIMESTAMP | 리뷰 작성일         |
| review_replied_at | TIMESTAMP | 리뷰 답변일         |


## 7) product (상품 테이블)

| Field                       | Type   | Description     |
|----------------------------|--------|-----------------|
| product_id                 | STRING | 상품 ID         |
| product_category_name      | STRING | 상품 카테고리   |
| product_name_length        | INT    | 상품명 길이     |
| product_description_length | INT    | 상품 설명 길이  |
| product_photos_count       | INT    | 상품 사진 개수  |
| product_weight_g           | INT    | 상품 무게 (g)   |
| product_length_cm          | INT    | 상품 길이 (cm)  |
| product_height_cm          | INT    | 상품 높이 (cm)  |
| product_width_cm           | INT    | 상품 폭 (cm)    |


## 8) seller (판매자 테이블)

| Field                   | Type   | Description              |
|-------------------------|--------|--------------------------|
| seller_id               | STRING | 판매자 ID                |
| seller_zip_code_prefix  | STRING | 판매자 우편번호 앞 5자리 |
| seller_city             | STRING | 판매자 도시              |
| seller_state            | STRING | 판매자 주(State)         |


## 9) product_category_name (카테고리 매핑 테이블)

| Field                    | Type   | Description                |
|--------------------------|--------|----------------------------|
| product_category_name    | STRING | 상품 카테고리 (포르투갈어) |
| product_category_name_en | STRING | 상품 카테고리 (영어 번역)  |




# 2.처리 전략

1) 소스 데이터 개요(9개 CSV)
- 주문 헤더 데이터 CSV 파일
- 주문 라인 데이터 CSV 파일
- 고객 데이터 CSV 파일
- 상품 데이터 CSV 파일
- 판매자 CSV 파일
- 결제 CSV 파일
- 리뷰 CSV 파일
- geolocation CSV 파일
- 카테고리 이름 번역 CSV 파일



```mermaid
graph LR
  subgraph Sources
    O["주문 헤더 테이블(고객 주문)"] --> B1["bronze/sales/order"]
    OI["주문 상세 테이블(상품 라인)"] --> B2["bronze/sales/order_item"]
    C["고객 테이블"] --> B3["bronze/sales/customer"]
    P["상품 테이블"] --> B4["bronze/catalog/product"]
    S["판매자 테이블"] --> B5["bronze/ops/seller"]
    PM["결제 테이블"] --> B6["bronze/fin/payment"]
    R["리뷰 테이블"] --> B7["bronze/cx/review"]
    G["지오로케이션 테이블"] --> B8["bronze/geo/geolocation"]
    T["상품 카테고리 번역 테이블"] --> B9["bronze/catalog/product_category_name_translation"]
  end
```

Bronze 표준 경로(Parquet+Snappy)
<mark><code>bronze/{sales|catalog|ops|fin|cx|geo}/{entity}/…</code></mark>


2) 데이터 품질 점검
- 필수 컬럼 존재(order_id, customer_id, order_purchase_timestamp 등)
- 타입 파싱(날짜/숫자) 성공 확인
- 음수/형식 불량값 필터
- CSV 파싱 오류(행/컬럼 불일치) → bronze/quarantine/



# Star Schema 정의
```mermaid
graph LR
  F["fact_order_item"]

  DC["dim_customer"]

  DP["dim_product<br/>"]

  DS["dim_seller"]

  DD["dim_date"]

  FP["fact_payment"]

  DPT["dim_payment_type"]

  FR["fact_review"]

  DC -- customer --> F
  DP -- product --> F
  DS -- seller --> F
  DD -- order_date --> F
  DD -- delivery_date --> F

  F -- order --> FP
  DPT -- type --> FP
  F -- order --> FR
```
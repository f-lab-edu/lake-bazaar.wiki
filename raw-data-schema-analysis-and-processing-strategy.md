
# 1. Description
## 1) order (주문 테이블)

| Field                         | Description            |
|------------------------------|------------------------|
| order_id                     | 주문 ID                |
| customer_id                  | 고객 ID                |
| order_status                 | 주문 상태              |
| order_purchase_timestamp     | 구매 시각              |
| order_approved_at            | 결제 승인 시각         |
| order_delivered_carrier_date | 물류사에 인계된 시각   |
| order_delivered_customer_date| 고객에게 실제 배송된 시각 |
| order_estimated_delivery_date| 예상 배송일            |


## 2) customer (고객 테이블)

| Field                  | Description                               |
|-----------------------|-------------------------------------------|
| customer_id           | 주문 단위 고객 ID (주문마다 다를 수 있음) |
| customer_unique_id    | 시스템 내 고유 고객 ID (재구매 식별용)    |
| customer_zip_code_prefix | 고객 우편번호 앞 5자리                |
| customer_city         | 고객 도시                                  |
| customer_state        | 고객 주(State)                             |


## 3) geolocation (위치 테이블)

| Field                        | Description        |
|-----------------------------|--------------------|
| geolocation_zip_code_prefix | 우편번호 앞 5자리  |
| geolocation_lat             | 위도               |
| geolocation_lng             | 경도               |
| geolocation_city            | 도시               |
| geolocation_state           | 주(State)          |


## 4) order_item (주문 상세 테이블)

| Field              | Description                                 |
|-------------------|---------------------------------------------|
| order_id          | 주문 ID                                      |
| order_item_id     | 주문 항목 ID                                 |
| product_id        | 상품 ID                                      |
| seller_id         | 판매자 ID                                    |
| seller_ship_by_at | 판매자가 물류사에 넘겨야 하는 마감일         |
| product_price     | 상품 가격                                    |
| shipping_fee_amount | 배송비 (여러 상품 포함 시 분배됨)          |


## 5) order_payment (결제 테이블)

| Field            | Description                                           |
|-----------------|-------------------------------------------------------|
| order_id        | 주문 ID                                               |
| payment_sequence| 결제 순번 (여러 번 결제한 경우)                       |
| payment_type    | 결제 방식 (credit_card, debit_card, voucher, boleto) |
| installment_month| 할부 개월 수                                         |
| payment_value   | 결제 금액                                             |


## 6) order_review (리뷰 테이블)

| Field            | Description          |
|-----------------|----------------------|
| review_id       | 리뷰 ID              |
| order_id        | 주문 ID              |
| review_score    | 리뷰 점수 (1~5)      |
| review_title    | 리뷰 제목            |
| review_text     | 리뷰 텍스트          |
| review_created_at| 리뷰 작성일         |
| review_replied_at| 리뷰 답변일         |


## 7) product (상품 테이블)

| Field                     | Description        |
|--------------------------|--------------------|
| product_id               | 상품 ID            |
| product_category_name    | 상품 카테고리      |
| product_name_length      | 상품명 길이        |
| product_description_length| 상품 설명 길이    |
| product_photos_count     | 상품 사진 개수     |
| product_weight_g         | 상품 무게 (g)      |
| product_length_cm        | 상품 길이 (cm)     |
| product_height_cm        | 상품 높이 (cm)     |
| product_width_cm         | 상품 폭 (cm)       |


## 8) seller (판매자 테이블)

| Field                 | Description           |
|----------------------|-----------------------|
| seller_id            | 판매자 ID             |
| seller_zip_code_prefix | 판매자 우편번호 앞 5자리 |
| seller_city          | 판매자 도시           |
| seller_state         | 판매자 주(State)      |


## 9) product_category_name (카테고리 매핑 테이블)

| Field                   | Description                  |
|------------------------|------------------------------|
| product_category_name  | 상품 카테고리 (포르투갈어)   |
| product_category_name_en | 상품 카테고리 (영어 번역)  |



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



```Mermaid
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
```Mermaid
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
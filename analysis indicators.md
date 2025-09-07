
| 주요 분석 지표         | 정의                 | 사용 테이블                     |
|-----------------------|----------------------|---------------------------------|
| 총 매출(GMV)          | 판매 금액 합         | fact_order_item                 |
| 총 주문 수            | 고유 주문 건수       | fact_order_item                 |
| 총 판매 수량          | 라인 건수            | fact_order_item                 |
| 평균 주문금액(AOV)    | 주문당 평균 매출     | fact_order_item                 |
| 배송비 총액           | 배송비 합            | fact_order_item                 |
| 결제유형별 매출       | 결제수단별 합        | fact_payment                    |
| 평균 리뷰 점수        | 리뷰 평균            | fact_review                     |
| 낮은 평점 비율        | 1~2점 비중           | fact_review                     |
| 재구매율              | 2회 이상 구매 고객 비율 | fact_order_item, dim_customer |

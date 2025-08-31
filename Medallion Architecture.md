

# Medallion Architecture

```mermaid
graph LR

  %% ---- Sources (raw files) ----
  subgraph Sources
    O["olist_orders_dataset.csv"]
    OI["olist_order_items_dataset.csv"]
    C["olist_customers_dataset.csv"]
    P["olist_products_dataset.csv"]
    S["olist_sellers_dataset.csv"]
    PM["olist_order_payments_dataset.csv"]
    R["olist_order_reviews_dataset.csv"]
    G["olist_geolocation_dataset.csv"]
    T["product_category_name_translation.csv"]
  end

  %% ---- Bronze (raw→parquet) ----
  subgraph Bronze
    B1["bronze/order"]
    B2["bronze/order_item"]
    B3["bronze/customer"]
    B4["bronze/product"]
    B5["bronze/seller"]
    B6["bronze/payment"]
    B7["bronze/review"]
    B8["bronze/geolocation"]
    B9["bronze/product_category_name_translation"]
  end

  %% ---- Silver ----
  subgraph Silver
    D_C["dim_customer"]
    D_P["dim_product"]
    D_S["dim_seller"]
    D_D["dim_date"]
    F_OI["fact_order_item"]
    F_PM["fact_payment"]
    F_RV["fact_review"]
  end

  %% ---- Gold ----
  subgraph Gold
    M1["sales_daily"]
    M2["category_daily"]
    M3["geo_state_daily"]
    M4["customer_rfm"]
    M5["delivery_sla"]
  end

  %% Sources -> Bronze
  O  --> B1
  OI --> B2
  C  --> B3
  P  --> B4
  S  --> B5
  PM --> B6
  R  --> B7
  G  --> B8
  T  --> B9

  %% Bronze -> Silver
  B1 --> F_OI
  B2 --> F_OI
  B3 --> D_C
  B4 --> D_P
  B5 --> D_S
  B6 --> F_PM
  B7 --> F_RV
  B8 --> D_C
  B8 --> D_S

  %% Silver internal deps
  D_C --> F_OI
  D_P --> F_OI
  D_S --> F_OI
  D_D --> F_OI

  %% Silver -> Gold
  F_OI --> M1
  F_OI --> M2
  F_OI --> M3
  D_C  --> M4
  F_OI --> M4
  F_OI --> M5

```
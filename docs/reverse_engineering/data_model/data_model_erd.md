# ER図

## 概要

yugastore-javaは2種類のデータベースAPIを使用している：
- **YCQL（Cassandra互換）**: 商品カタログ、注文、在庫管理
- **YSQL（PostgreSQL互換）**: ショッピングカート、ユーザー認証

Cassandraはリレーショナルモデルではないため、厳密なER図ではなくデータモデル図として表現する。

## YCQL データモデル図（キースペース: cronos）

```mermaid
erDiagram
    products {
        text asin PK
        text title
        text description
        text price
        text imUrl
        text category
        map also_bought
        int num_stars
        int num_reviews
        float avg_stars
    }

    product_rankings {
        text category PK
        int overall_rank PK
        text asin
        float avg_stars
        text title
        text price
        text imUrl
        int num_reviews
        int num_stars
    }

    orders {
        text order_id PK
        text user_id PK
        text product_id
        text product_name
        float product_price
        timestamp order_time
        text order_subtotal
        text order_total
    }

    product_inventory {
        text asin PK
        int quantity
    }

    products ||--o{ product_rankings : "asinで関連"
    products ||--o{ orders : "product_idで参照"
    products ||--o{ product_inventory : "asinで関連"
```

## YSQL データモデル図

```mermaid
erDiagram
    shopping_cart {
        varchar cart_key PK
        varchar user_id
        varchar asin
        timestamp time_added
        int quantity
    }

    users {
        bigint id PK
        varchar username
        varchar password
    }

    roles {
        bigint id PK
        varchar name
    }

    user_roles {
        bigint user_id FK
        bigint role_id FK
    }

    users ||--o{ user_roles : "has"
    roles ||--o{ user_roles : "assigned_to"
```

## テーブル間の論理的関係

### YCQL テーブル関連

```mermaid
graph LR
    PR[product_rankings] -->|asin| P[products]
    O[orders] -->|product_id = asin| P
    PI[product_inventory] -->|asin| P
```

- `product_rankings.asin` → `products.asin`（論理的な参照、外部キー制約なし）
- `orders.product_id` → `products.asin`（論理的な参照）
- `product_inventory.asin` → `products.asin`（論理的な参照）

### YSQL テーブル関連

- `user_roles.user_id` → `users.id`（JPA自動生成の外部キー）
- `user_roles.role_id` → `roles.id`（JPA自動生成の外部キー）
- `shopping_cart`は他テーブルとの外部キー制約なし（`user_id`はアプリケーション層で管理）

### YCQL - YSQL 間の論理的関係

- `shopping_cart.asin` → `products.asin`（異なるDB API間の論理的参照、制約なし）
- `orders.user_id` → `users`テーブルとの関連（現在は統合されていない）

## 注記

1. **YCQL（Cassandra）には外部キー制約が存在しない**: テーブル間の参照整合性はアプリケーション層で担保する必要がある
2. **YCQL のプライマリキーは複合キー**: `product_rankings`は`(category, overall_rank)`の複合パーティションキー
3. **users/roles テーブルはJPA自動生成**: `login-microservice`の`spring.jpa.hibernate.ddl-auto=create-drop`により起動ごとに再作成される
4. **shopping_cart のcart_key**: `user_id + asin` の組み合わせで生成される複合キー

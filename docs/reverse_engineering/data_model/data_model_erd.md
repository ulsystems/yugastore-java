# ER図 (Entity Relationship Diagram)

## 概要

Yugastore-javaは、YugabyteDBの2つのAPI（YCQL: Cassandra互換、YSQL: PostgreSQL互換）を使用している。YCQL側は商品カタログ・在庫・注文データを管理し、YSQL側はショッピングカートとユーザー認証データを管理する。

YCQLテーブルはCassandraのデータモデルに従っているため、外部キー制約は存在しない。YSQL側も外部キー制約は定義されていない。テーブル間の関連はアプリケーションロジックで管理されている。

## 全体ER図

```mermaid
erDiagram
    products {
        text asin PK "商品識別子 (Amazon Standard Identification Number)"
        text title "商品名"
        text description "商品説明"
        double price "価格"
        text imurl "画像URL"
        list also_bought "一緒に購入された商品リスト"
        list also_viewed "一緒に閲覧された商品リスト"
        list bought_together "セット購入された商品リスト"
        list buy_after_viewing "閲覧後に購入された商品リスト"
        text brand "ブランド"
        set categories "カテゴリ集合"
        int num_reviews "レビュー数"
        int num_stars "星の総数"
        double avg_stars "平均星数"
    }

    product_rankings {
        text category PK "カテゴリ名 (パーティションキー)"
        int overall_rank PK "全体ランク (クラスタリングキー)"
        text asin "商品識別子"
        double avg_stars "平均星数"
        text title "商品名"
        double price "価格"
        text imurl "画像URL"
    }

    product_inventory {
        text asin PK "商品識別子"
        int num_in_stock "在庫数"
    }

    orders {
        text order_id PK "注文ID"
        timestamp order_time "注文日時"
        text order_subtotal "注文小計"
        text order_tax "注文税額"
        text order_shipping "送料"
        text order_total "注文合計"
        text user_id "ユーザーID"
    }

    shopping_cart {
        text cart_key PK "カートキー (user_id-asin)"
        text user_id "ユーザーID"
        text asin "商品識別子"
        text time_added "追加日時"
        int quantity "数量"
    }

    username {
        bigint id PK "ユーザーID (自動採番)"
        text username "ユーザー名"
        text password "パスワード (BCryptハッシュ)"
    }

    role {
        bigint id PK "ロールID (自動採番)"
        text name "ロール名"
    }

    username_roles {
        bigint user_id FK "ユーザーID"
        bigint roles_id FK "ロールID"
    }

    products ||--o{ product_rankings : "asinで論理的に関連"
    products ||--o| product_inventory : "asinで論理的に関連"
    shopping_cart }o--|| products : "asinで論理的に関連"
    orders }o--|| username : "user_idで論理的に関連"
    username ||--o{ username_roles : "ManyToMany関連"
    role ||--o{ username_roles : "ManyToMany関連"
```

## データベース別テーブル配置

### YCQL (Cassandra互換) - Keyspace: cronos

| テーブル | 使用サービス | 主な用途 |
|---------|------------|---------|
| products | products-microservice | 商品カタログ |
| product_rankings | products-microservice | カテゴリ別商品ランキング |
| product_inventory | checkout-microservice | 商品在庫管理 |
| orders | checkout-microservice | 注文データ |

### YSQL (PostgreSQL互換) - Database: postgres

| テーブル | 使用サービス | 主な用途 |
|---------|------------|---------|
| shopping_cart | cart-microservice | ショッピングカート |
| username | login-microservice | ユーザーアカウント |
| role | login-microservice | ユーザーロール |
| username_roles | login-microservice | ユーザー・ロール関連 (JPA自動生成) |

## テーブル間の論理的関連

外部キー制約はデータベースレベルでは定義されていないが、以下の論理的関連がアプリケーションコード上で存在する:

1. **products.asin ↔ product_rankings.asin**: 商品カタログとランキングの関連
2. **products.asin ↔ product_inventory.asin**: 商品と在庫の関連
3. **products.asin ↔ shopping_cart.asin**: 商品とカート内商品の関連
4. **username.id ↔ username_roles.user_id**: ユーザーとロールの多対多関連（JPA @ManyToMany）
5. **role.id ↔ username_roles.roles_id**: ロールとユーザーの多対多関連
6. **orders.user_id ↔ username (論理)**: 注文とユーザーの関連（ただし異なるDB API間のため直接結合不可）

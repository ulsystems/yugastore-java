# ER図（Entity-Relationship Diagram）

## 概要

本ドキュメントは、yugastore-javaで使用されるYugabyteDBのデータモデルをER図として記録したものである。YugabyteDBは2つのAPIを提供しており、YCQL（Cassandra互換）とYSQL（PostgreSQL互換）でそれぞれ異なるテーブル群が管理されている。

## 全体ER図

```mermaid
erDiagram
    products {
        text asin PK "商品識別子（Amazon Standard Identification Number）"
        text title "商品タイトル"
        text description "商品説明"
        double price "価格"
        text imurl "商品画像URL"
        list also_bought "一緒に購入された商品リスト"
        list also_viewed "一緒に閲覧された商品リスト"
        list bought_together "一緒に購入された商品リスト"
        list buy_after_viewing "閲覧後に購入された商品リスト"
        text brand "ブランド"
        set categories "カテゴリセット"
        int num_reviews "レビュー数"
        int num_stars "スター合計"
        double avg_stars "平均スター"
    }

    product_rankings {
        text category PK "カテゴリ名（パーティションキー）"
        int overall_ranking CK "総合ランキング（クラスタリングキー）"
        text asin "商品識別子"
        double avg_stars "平均スター"
        text title "商品タイトル"
        double price "価格"
        text imurl "商品画像URL"
        int num_reviews "レビュー数"
        int num_stars "スター合計"
    }

    orders {
        text order_id PK "注文ID"
        text user_id "ユーザーID"
        text product_id "商品ID"
        text product_name "商品名"
        double product_price "商品価格"
        text order_time "注文日時"
    }

    product_inventory {
        text asin PK "商品識別子"
        int quantity "在庫数量"
    }

    shopping_cart {
        text cart_key PK "カートキー"
        text user_id "ユーザーID"
        text asin "商品識別子"
        text time_added "追加日時"
        int quantity "数量"
    }

    users {
        bigint id PK "ユーザーID"
        text username "ユーザー名"
        text password "パスワード（ハッシュ化）"
    }

    roles {
        bigint id PK "ロールID"
        text name "ロール名"
    }

    user_roles {
        bigint user_id FK "ユーザーID"
        bigint role_id FK "ロールID"
    }

    products ||--o{ product_rankings : "ランキングに含まれる"
    products ||--o{ orders : "注文される"
    products ||--o| product_inventory : "在庫を持つ"
    products ||--o{ shopping_cart : "カートに追加される"
    users ||--o{ user_roles : "ロールを持つ"
    roles ||--o{ user_roles : "ユーザーに付与される"
    users ||--o{ shopping_cart : "カートを持つ"
    users ||--o{ orders : "注文する"
```

## YCQL（Cassandra互換）テーブル関連図

```mermaid
erDiagram
    products ||--o{ product_rankings : "asinで参照"
    products ||--o| product_inventory : "asinで参照"
    products ||--o{ orders : "product_idで参照"

    products {
        text asin PK
        text title
        text description
        double price
        text imurl
    }

    product_rankings {
        text category PK
        int overall_ranking CK
        text asin
    }

    product_inventory {
        text asin PK
        int quantity
    }

    orders {
        text order_id PK
        text product_id
    }
```

**備考:** YCQL（Cassandra互換）では外部キー制約はサポートされない。上記のリレーションはアプリケーションレベルで管理されている。

## YSQL（PostgreSQL互換）テーブル関連図

```mermaid
erDiagram
    shopping_cart {
        text cart_key PK
        text user_id
        text asin
        text time_added
        int quantity
    }
```

**備考:** shopping_cartテーブルには外部キー制約が設定されていない。user_idおよびasinはアプリケーションレベルで管理されている。

## Login サービス テーブル関連図

```mermaid
erDiagram
    users ||--o{ user_roles : "has"
    roles ||--o{ user_roles : "assigned_to"

    users {
        bigint id PK
        text username
        text password
    }

    roles {
        bigint id PK
        text name
    }

    user_roles {
        bigint user_id FK
        bigint role_id FK
    }
```

## データベースAPI別テーブル分類

| API | キースペース/DB | テーブル | 使用サービス |
|-----|---------------|---------|-------------|
| YCQL | cronos | products | products-microservice |
| YCQL | cronos | product_rankings | products-microservice |
| YCQL | cronos | orders | checkout-microservice |
| YCQL | cronos | product_inventory | products-microservice, checkout-microservice |
| YSQL | yugabyte | shopping_cart | cart-microservice |
| YSQL | yugabyte | users | login-microservice |
| YSQL | yugabyte | roles | login-microservice |
| YSQL | yugabyte | user_roles | login-microservice |

## 備考

- YCQL（Cassandra互換）テーブルは外部キー制約をサポートしないため、テーブル間の関連はアプリケーションコードで管理されている
- `product_rankings`テーブルは非正規化されたデータを持ち、`products`テーブルの一部カラム（title, price, imurl等）を複製している
- `orders`テーブルも同様に非正規化されており、商品名・価格を注文時点の値として保持している
- `users`および`roles`テーブルはJPA/Hibernateの`ddl-auto=update`により自動生成される
- `shopping_cart`テーブルはDDLスクリプト（`resources/schema.sql`）で定義されているが、JPA/Hibernateの`ddl-auto=update`でも管理可能

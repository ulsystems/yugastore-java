# テーブル定義書

## 概要

本ドキュメントは、yugastore-javaで使用されるすべてのデータベーステーブルの詳細定義を記録する。

---

## YCQL テーブル (Keyspace: cronos)

### 1. products

**概要**: 商品カタログ情報を格納するメインテーブル。約6000件のサンプルデータが投入される。

**使用サービス**: products-microservice

**ソース**: `resources/schema.cql` (行7-23)

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| asin | text | NOT NULL | - | 商品識別子 (PRIMARY KEY) |
| title | text | - | - | 商品名 |
| description | text | - | - | 商品説明 |
| price | double | - | - | 価格 |
| imurl | text | - | - | 画像URL |
| also_bought | frozen\<list\<text\>\> | - | - | 一緒に購入された商品ASINリスト |
| also_viewed | frozen\<list\<text\>\> | - | - | 一緒に閲覧された商品ASINリスト |
| bought_together | frozen\<list\<text\>\> | - | - | セット購入された商品ASINリスト |
| buy_after_viewing | frozen\<list\<text\>\> | - | - | 閲覧後に購入された商品ASINリスト |
| brand | text | - | - | ブランド名 |
| categories | set\<text\> | - | - | カテゴリ集合 |
| num_reviews | int | - | - | レビュー数 |
| num_stars | int | - | - | 星の総数 |
| avg_stars | double | - | - | 平均星数 |

**制約**:
- PRIMARY KEY: `asin`
- `default_time_to_live = 0` (TTLなし)
- `transactions = {'enabled': 'false'}`

---

### 2. product_rankings

**概要**: カテゴリ別の商品ランキング。カテゴリをパーティションキー、全体ランクをクラスタリングキーとして使用。

**使用サービス**: products-microservice

**ソース**: `resources/schema.cql` (行25-38)

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| category | text | NOT NULL | - | カテゴリ名 (パーティションキー) |
| overall_rank | int | NOT NULL | - | 全体ランク (クラスタリングキー, ASC) |
| asin | text | - | - | 商品識別子 |
| avg_stars | double | - | - | 平均星数 |
| title | text | - | - | 商品名 |
| price | double | - | - | 価格 |
| imurl | text | - | - | 画像URL |

**制約**:
- PRIMARY KEY: `(category, overall_rank)` (複合キー)
- CLUSTERING ORDER BY: `overall_rank ASC`
- `default_time_to_live = 0`
- `transactions = {'enabled': 'false'}`

---

### 3. orders

**概要**: チェックアウト時に作成される注文データ。

**使用サービス**: checkout-microservice

**ソース**: `resources/schema.cql` (行40-53)

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| order_id | text | NOT NULL | - | 注文ID (PRIMARY KEY, UUID) |
| order_time | timestamp | - | - | 注文日時 |
| order_subtotal | text | - | - | 注文小計 |
| order_tax | text | - | - | 注文税額 |
| order_shipping | text | - | - | 送料 |
| order_total | text | - | - | 注文合計 |
| user_id | text | - | - | ユーザーID |

**制約**:
- PRIMARY KEY: `order_id`
- `default_time_to_live = 0`
- `transactions = {'enabled': 'true'}`

**備考**: 金額フィールド（order_subtotal, order_tax, order_shipping, order_total）がtext型で定義されている。数値型（decimalなど）のほうが適切と考えられる。

---

### 4. product_inventory

**概要**: 商品ごとの在庫数を管理する。

**使用サービス**: checkout-microservice

**ソース**: `resources/schema.cql` (行55-63)

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| asin | text | NOT NULL | - | 商品識別子 (PRIMARY KEY) |
| num_in_stock | int | - | - | 在庫数 |

**制約**:
- PRIMARY KEY: `asin`
- `default_time_to_live = 0`
- `transactions = {'enabled': 'true'}`

---

## YSQL テーブル (Database: postgres)

### 5. shopping_cart

**概要**: ユーザーのショッピングカートデータを格納する。

**使用サービス**: cart-microservice

**ソース**: `resources/schema.sql` (行1-8)

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| cart_key | TEXT | NOT NULL | - | カートキー (PRIMARY KEY, "userId-asin"形式) |
| user_id | TEXT | NOT NULL | - | ユーザーID |
| asin | TEXT | NOT NULL | - | 商品識別子 |
| time_added | TEXT | NOT NULL | - | 追加日時 |
| quantity | INT | NOT NULL | - | 数量 |

**制約**:
- PRIMARY KEY: `cart_key`

**備考**:
- `cart_key`は`userId-asin`の文字列連結で生成される（例: "u1001-B00123"）
- `time_added`がTEXT型で定義されている。TIMESTAMP型のほうが適切と考えられる。
- インデックスは主キーのみ。`user_id`での検索が頻繁に行われるが、`user_id`カラムへのインデックスが未定義。

---

### 6. username

**概要**: ユーザーアカウント情報を格納する。JPA `@Entity`のテーブル名が`username`となっている。

**使用サービス**: login-microservice

**ソース**: JPA Entity `com.yugabyte.app.yugastore.model.User` (DDL自動生成: `hibernate.ddl-auto: none`)

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| id | BIGINT | NOT NULL | AUTO_INCREMENT | ユーザーID (PRIMARY KEY) |
| username | VARCHAR(255) | - | - | ユーザー名 |
| password | VARCHAR(255) | - | - | パスワード (BCryptハッシュ) |

**制約**:
- PRIMARY KEY: `id` (GenerationType.IDENTITY)

**備考**: テーブル名が`username`であり、一般的な`users`ではないため混乱を招く可能性がある。`passwordConfirm`フィールドは`@Transient`でDBに保存されない。

---

### 7. role

**概要**: ユーザーロール情報を格納する。

**使用サービス**: login-microservice

**ソース**: JPA Entity `com.yugabyte.app.yugastore.model.Role`

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| id | BIGINT | NOT NULL | AUTO_INCREMENT | ロールID (PRIMARY KEY) |
| name | VARCHAR(255) | - | - | ロール名 |

**制約**:
- PRIMARY KEY: `id` (GenerationType.IDENTITY)

---

### 8. username_roles (JPA自動生成)

**概要**: ユーザーとロールの多対多関連テーブル。JPAの`@ManyToMany`により自動生成される。

**使用サービス**: login-microservice

**ソース**: JPA `@ManyToMany` on `User.roles`

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| user_id | BIGINT | NOT NULL | - | ユーザーID (外部キー → username.id) |
| roles_id | BIGINT | NOT NULL | - | ロールID (外部キー → role.id) |

**制約**:
- 複合主キー: `(user_id, roles_id)`
- 外部キー: `user_id` → `username.id`, `roles_id` → `role.id`

---

## インデックス情報

### YCQL テーブル

YCQLテーブルにはセカンダリインデックスは定義されていない。データアクセスはすべてプライマリキーベースで行われる。

### YSQL テーブル

明示的に定義されたセカンダリインデックスは存在しない。主キーインデックスのみ。

**潜在的なインデックス不足**:
- `shopping_cart.user_id`: ユーザーIDでのカート検索が頻繁に行われるが、インデックスなし
- `username.username`: ユーザー名でのログイン検索が行われるが、インデックスなし

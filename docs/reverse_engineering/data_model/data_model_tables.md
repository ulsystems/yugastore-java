# テーブル定義書

## 概要

本ドキュメントは、yugastore-javaで使用される全テーブルの定義を記録したものである。

## YCQL（Cassandra互換）テーブル

### productsテーブル

- **キースペース:** cronos
- **用途:** 商品カタログ情報の格納
- **使用サービス:** products-microservice
- **スキーマ定義:** `resources/schema.cql`

| カラム名 | 型 | NULL | キー | デフォルト | 説明 |
|---------|-----|------|------|-----------|------|
| asin | text | NOT NULL | PK | - | 商品識別子（Amazon Standard Identification Number） |
| title | text | - | - | - | 商品タイトル |
| description | text | - | - | - | 商品説明 |
| price | double | - | - | - | 価格 |
| imurl | text | - | - | - | 商品画像URL |
| also_bought | frozen\<list\<text\>\> | - | - | - | 一緒に購入された商品ASINリスト |
| also_viewed | frozen\<list\<text\>\> | - | - | - | 一緒に閲覧された商品ASINリスト |
| bought_together | frozen\<list\<text\>\> | - | - | - | 一緒に購入された商品ASINリスト |
| buy_after_viewing | frozen\<list\<text\>\> | - | - | - | 閲覧後に購入された商品ASINリスト |
| brand | text | - | - | - | ブランド名 |
| categories | set\<text\> | - | - | - | 商品カテゴリセット |
| num_reviews | int | - | - | - | レビュー数 |
| num_stars | int | - | - | - | スター合計数 |
| avg_stars | double | - | - | - | 平均スター数 |

**テーブルオプション:**
- `default_time_to_live = 0`（TTLなし）
- `transactions = {'enabled': 'false'}`（トランザクション無効）

### product_rankingsテーブル

- **キースペース:** cronos
- **用途:** カテゴリ別商品ランキングの格納
- **使用サービス:** products-microservice
- **スキーマ定義:** `resources/schema.cql`

| カラム名 | 型 | NULL | キー | デフォルト | 説明 |
|---------|-----|------|------|-----------|------|
| category | text | NOT NULL | パーティションキー | - | カテゴリ名 |
| overall_ranking | int | NOT NULL | クラスタリングキー (ASC) | - | 総合ランキング順位 |
| asin | text | - | - | - | 商品識別子 |
| avg_stars | double | - | - | - | 平均スター数 |
| title | text | - | - | - | 商品タイトル |
| price | double | - | - | - | 価格 |
| imurl | text | - | - | - | 商品画像URL |
| num_reviews | int | - | - | - | レビュー数 |
| num_stars | int | - | - | - | スター合計数 |

**テーブルオプション:**
- `CLUSTERING ORDER BY (overall_ranking ASC)`
- `default_time_to_live = 0`
- `transactions = {'enabled': 'false'}`

### ordersテーブル

- **キースペース:** cronos
- **用途:** 注文情報の格納
- **使用サービス:** checkout-microservice
- **スキーマ定義:** `resources/schema.cql`

| カラム名 | 型 | NULL | キー | デフォルト | 説明 |
|---------|-----|------|------|-----------|------|
| order_id | text | NOT NULL | PK | - | 注文ID（UUID） |
| user_id | text | - | - | - | ユーザーID |
| product_id | text | - | - | - | 商品識別子（ASIN） |
| product_name | text | - | - | - | 商品名 |
| product_price | double | - | - | - | 商品価格 |
| order_time | text | - | - | - | 注文日時 |

**テーブルオプション:**
- `default_time_to_live = 0`
- `transactions = {'enabled': 'false'}`

### product_inventoryテーブル

- **キースペース:** cronos
- **用途:** 商品在庫情報の格納
- **使用サービス:** products-microservice, checkout-microservice
- **スキーマ定義:** `resources/schema.cql`

| カラム名 | 型 | NULL | キー | デフォルト | 説明 |
|---------|-----|------|------|-----------|------|
| asin | text | NOT NULL | PK | - | 商品識別子 |
| quantity | int | - | - | - | 在庫数量 |

**テーブルオプション:**
- `default_time_to_live = 0`
- `transactions = {'enabled': 'true'}`（トランザクション有効）

**備考:** `product_inventory`テーブルのみ`transactions`が有効化されている。これはチェックアウト時の在庫減算で一貫性を保証するためと推測される。

## YSQL（PostgreSQL互換）テーブル

### shopping_cartテーブル

- **データベース:** yugabyte
- **用途:** ショッピングカート情報の格納
- **使用サービス:** cart-microservice
- **スキーマ定義:** `resources/schema.sql`

| カラム名 | 型 | NULL | キー | デフォルト | 説明 |
|---------|-----|------|------|-----------|------|
| cart_key | TEXT | NOT NULL | PK | - | カートキー（"userId-asin"形式で生成） |
| user_id | TEXT | NOT NULL | - | - | ユーザーID |
| asin | TEXT | NOT NULL | - | - | 商品識別子 |
| time_added | TEXT | NOT NULL | - | - | カートへの追加日時 |
| quantity | INT | NOT NULL | - | - | 数量 |

**備考:**
- `cart_key`は`userId + "-" + asin`の形式で生成される（`ShoppingCartImpl.java`参照）
- 外部キー制約は設定されていない
- Hibernate `ddl-auto=update` による自動スキーマ管理

### usersテーブル

- **データベース:** yugabyte
- **用途:** ユーザー情報の格納
- **使用サービス:** login-microservice
- **スキーマ定義:** JPA/Hibernate自動生成（`ddl-auto=update`）

| カラム名 | 型 | NULL | キー | デフォルト | 説明 |
|---------|-----|------|------|-----------|------|
| id | BIGINT | NOT NULL | PK | AUTO_GENERATED | ユーザーID |
| username | VARCHAR | - | - | - | ユーザー名 |
| password | VARCHAR | - | - | - | パスワード（BCryptハッシュ） |

**備考:** `@Transient`アノテーションが付与された`passwordConfirm`フィールドはDBに保存されない。

### rolesテーブル

- **データベース:** yugabyte
- **用途:** ロール情報の格納
- **使用サービス:** login-microservice
- **スキーマ定義:** JPA/Hibernate自動生成（`ddl-auto=update`）

| カラム名 | 型 | NULL | キー | デフォルト | 説明 |
|---------|-----|------|------|-----------|------|
| id | BIGINT | NOT NULL | PK | AUTO_GENERATED | ロールID |
| name | VARCHAR | - | - | - | ロール名 |

### user_rolesテーブル（結合テーブル）

- **データベース:** yugabyte
- **用途:** ユーザーとロールの多対多関連
- **使用サービス:** login-microservice
- **スキーマ定義:** JPA/Hibernate自動生成（`@ManyToMany`アノテーション由来）

| カラム名 | 型 | NULL | キー | デフォルト | 説明 |
|---------|-----|------|------|-----------|------|
| user_id | BIGINT | NOT NULL | FK → users.id | - | ユーザーID |
| role_id | BIGINT | NOT NULL | FK → roles.id | - | ロールID |

## インデックス情報

### YCQL テーブル

YCQLテーブルにはプライマリキーインデックスのみが自動的に作成される。追加のセカンダリインデックスは確認されなかった。

| テーブル | インデックス | 種類 |
|---------|-----------|------|
| products | asin | プライマリキー |
| product_rankings | (category, overall_ranking) | 複合プライマリキー |
| orders | order_id | プライマリキー |
| product_inventory | asin | プライマリキー |

### YSQL テーブル

| テーブル | インデックス | 種類 |
|---------|-----------|------|
| shopping_cart | cart_key | プライマリキー |
| users | id | プライマリキー |
| roles | id | プライマリキー |
| user_roles | (user_id, role_id) | 複合外部キー |

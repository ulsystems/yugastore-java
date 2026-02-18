# テーブル定義書

## 概要

yugastore-javaで使用される全テーブルの定義を記載する。YCQL（Cassandra互換）とYSQL（PostgreSQL互換）の2種類のスキーマが存在する。

## YCQL テーブル（キースペース: cronos）

### 1. cronos.products

**概要**: 商品マスタテーブル。商品の詳細情報を格納する。

**定義元**: `resources/schema.cql`

| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| asin | text | NOT NULL | 商品識別子（主キー） |
| title | text | - | 商品タイトル |
| description | text | - | 商品説明 |
| price | text | - | 価格（文字列型） |
| imUrl | text | - | 商品画像URL |
| category | text | - | カテゴリ名 |
| also_bought | map\<text, text\> | - | 関連商品マップ |
| num_stars | int | - | 総星数 |
| num_reviews | int | - | レビュー数 |
| avg_stars | float | - | 平均星数 |

**主キー**: `PRIMARY KEY (asin)`

**Javaエンティティ**: `com.yugabyte.app.yugastore.domain.ProductMetadata`

---

### 2. cronos.product_rankings

**概要**: カテゴリ別商品ランキングテーブル。カテゴリごとの商品順位を格納する。

**定義元**: `resources/schema.cql`

| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| category | text | NOT NULL | カテゴリ名（パーティションキー） |
| overall_rank | int | NOT NULL | 総合ランキング（クラスタリングキー） |
| asin | text | - | 商品識別子 |
| avg_stars | float | - | 平均星数 |
| title | text | - | 商品タイトル |
| price | text | - | 価格 |
| imUrl | text | - | 商品画像URL |
| num_reviews | int | - | レビュー数 |
| num_stars | int | - | 総星数 |

**主キー**: `PRIMARY KEY (category, overall_rank)`
- パーティションキー: `category`
- クラスタリングキー: `overall_rank`

**Javaエンティティ**: `com.yugabyte.app.yugastore.domain.ProductRanking`

---

### 3. cronos.orders

**概要**: 注文テーブル。チェックアウト完了時に作成される注文レコード。

**定義元**: `resources/schema.cql`

| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| order_id | text | NOT NULL | 注文ID（パーティションキー） |
| user_id | text | NOT NULL | ユーザーID（クラスタリングキー） |
| product_id | text | - | 商品ID |
| product_name | text | - | 商品名 |
| product_price | float | - | 商品価格 |
| order_time | timestamp | - | 注文日時 |
| order_subtotal | text | - | 小計 |
| order_total | text | - | 合計 |

**主キー**: `PRIMARY KEY (order_id, user_id)`
- パーティションキー: `order_id`
- クラスタリングキー: `user_id`

**Javaエンティティ**: `com.yugabyte.app.yugastore.cronoscheckoutapi.domain.Order`

---

### 4. cronos.product_inventory

**概要**: 商品在庫テーブル。商品ごとの在庫数を管理する。

**定義元**: `resources/schema.cql`

| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| asin | text | NOT NULL | 商品識別子（主キー） |
| quantity | int | - | 在庫数量 |

**主キー**: `PRIMARY KEY (asin)`

**Javaエンティティ**: コード上では直接使用されていない（スキーマのみ定義）

---

## YSQL テーブル

### 5. shopping_cart

**概要**: ショッピングカートテーブル。ユーザーのカート内商品を管理する。

**定義元**: `resources/schema.sql`

| カラム名 | 型 | NULL | デフォルト | 説明 |
|---------|-----|------|-----------|------|
| cart_key | varchar(255) | NOT NULL | - | カートキー（主キー: user_id + asin） |
| user_id | varchar(255) | - | - | ユーザーID |
| asin | varchar(255) | - | - | 商品識別子 |
| time_added | timestamp | - | - | 追加日時 |
| quantity | int | - | - | 数量 |

**主キー**: `PRIMARY KEY (cart_key)`

**Javaエンティティ**: `com.yugabyte.app.yugastore.cart.domain.ShoppingCart`

**DDL**:
```sql
CREATE TABLE IF NOT EXISTS shopping_cart (
    cart_key varchar(255) NOT NULL,
    user_id varchar(255),
    asin varchar(255),
    time_added timestamp,
    quantity int,
    PRIMARY KEY (cart_key)
);
```

---

### 6. users（JPA自動生成）

**概要**: ユーザーテーブル。ログイン認証用のユーザー情報を格納する。

**定義元**: JPA `@Entity` アノテーション（`ddl-auto=create-drop`で自動生成）

| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| id | bigint | NOT NULL | ユーザーID（主キー、自動生成） |
| username | varchar(255) | - | ユーザー名 |
| password | varchar(255) | - | パスワード（BCryptハッシュ） |

**主キー**: `PRIMARY KEY (id)`

**Javaエンティティ**: `com.yugabyte.app.yugastore.model.User`

---

### 7. roles（JPA自動生成）

**概要**: ロールテーブル。ユーザーの権限ロールを定義する。

**定義元**: JPA `@Entity` アノテーション（`ddl-auto=create-drop`で自動生成）

| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| id | bigint | NOT NULL | ロールID（主キー、自動生成） |
| name | varchar(255) | - | ロール名 |

**主キー**: `PRIMARY KEY (id)`

**Javaエンティティ**: `com.yugabyte.app.yugastore.model.Role`

---

### 8. user_roles（JPA自動生成・中間テーブル）

**概要**: ユーザーとロールの多対多関連テーブル。

**定義元**: JPA `@ManyToMany` アノテーション（自動生成）

| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| user_id | bigint | NOT NULL | ユーザーID（外部キー → users.id） |
| role_id | bigint | NOT NULL | ロールID（外部キー → roles.id） |

**主キー**: 複合主キー `(user_id, role_id)`

## インデックス情報

### YCQL
- Cassandraの主キーが暗黙的にインデックスとして機能
- セカンダリインデックスは定義されていない

### YSQL
- `shopping_cart`: `cart_key`に対する主キーインデックスのみ
- `users`, `roles`: 主キーインデックスのみ
- `user_roles`: 外部キーインデックス（JPA自動生成）

# エンティティ対応表

## 概要

本ドキュメントは、Javaエンティティクラスとデータベーステーブルの対応関係、およびDTOクラスとの関連を記録する。

## エンティティ ↔ テーブル対応表

### YCQL (Cassandra) エンティティ

| エンティティクラス | テーブル名 | DB API | 使用サービス | ORM |
|-----------------|----------|--------|------------|-----|
| `com.yugabyte.app.yugastore.domain.ProductMetadata` | `cronos.products` | YCQL | products-microservice | Spring Data Cassandra |
| `com.yugabyte.app.yugastore.domain.ProductRanking` | `cronos.product_rankings` | YCQL | products-microservice | Spring Data Cassandra |
| `com.yugabyte.app.yugastore.cronoscheckoutapi.domain.ProductInventory` | `cronos.product_inventory` | YCQL | checkout-microservice | Spring Data Cassandra |

**備考**: `orders`テーブルへの書き込みは`CassandraTemplate`を直接使用しており、対応するエンティティクラスは存在しない。`CheckoutServiceImpl`内でMapとして直接操作している。

### YSQL (PostgreSQL) エンティティ

| エンティティクラス | テーブル名 | DB API | 使用サービス | ORM |
|-----------------|----------|--------|------------|-----|
| `com.yugabyte.app.yugastore.cart.domain.ShoppingCart` | `shopping_cart` | YSQL | cart-microservice | Spring Data JPA |
| `com.yugabyte.app.yugastore.model.User` | `username` | YSQL | login-microservice | Spring Data JPA |
| `com.yugabyte.app.yugastore.model.Role` | `role` | YSQL | login-microservice | Spring Data JPA |

## エンティティ詳細

### ProductMetadata (products-microservice)

**パッケージ**: `com.yugabyte.app.yugastore.domain`

| フィールド | 型 | アノテーション | カラム | 備考 |
|----------|-----|-------------|--------|------|
| asin | String | `@PrimaryKey` | asin | 商品識別子 |
| title | String | `@Column` | title | 商品名 |
| description | String | `@Column` | description | 商品説明 |
| price | double | `@Column` | price | 価格 |
| imUrl | String | `@Column("imurl")` | imurl | 画像URL |
| also_bought | List\<String\> | `@Column` | also_bought | 関連購入商品 |
| also_viewed | List\<String\> | `@Column` | also_viewed | 関連閲覧商品 |
| bought_together | List\<String\> | `@Column` | bought_together | セット購入商品 |
| buy_after_viewing | List\<String\> | `@Column` | buy_after_viewing | 閲覧後購入商品 |
| brand | String | `@Column` | brand | ブランド |
| categories | Set\<String\> | `@Column` | categories | カテゴリ集合 |
| num_reviews | int | `@Column` | num_reviews | レビュー数 |
| num_stars | int | `@Column` | num_stars | 星の総数 |
| avg_stars | double | `@Column` | avg_stars | 平均星数 |

### ProductRanking (products-microservice)

**パッケージ**: `com.yugabyte.app.yugastore.domain`

| フィールド | 型 | アノテーション | カラム | 備考 |
|----------|-----|-------------|--------|------|
| key | ProductRankingKey | `@PrimaryKey` | - | 複合主キー |
| asin | String | `@Column` | asin | 商品識別子 |
| avg_stars | double | `@Column` | avg_stars | 平均星数 |
| title | String | `@Column` | title | 商品名 |
| price | double | `@Column` | price | 価格 |
| imUrl | String | `@Column("imurl")` | imurl | 画像URL |

### ProductRankingKey (products-microservice)

**パッケージ**: `com.yugabyte.app.yugastore.domain`

| フィールド | 型 | アノテーション | カラム | 備考 |
|----------|-----|-------------|--------|------|
| category | String | `@PrimaryKeyColumn(type = PrimaryKeyType.PARTITIONED)` | category | パーティションキー |
| overall_rank | int | `@PrimaryKeyColumn(type = PrimaryKeyType.CLUSTERED, ordering = Ordering.ASCENDING)` | overall_rank | クラスタリングキー |

### ProductInventory (checkout-microservice)

**パッケージ**: `com.yugabyte.app.yugastore.cronoscheckoutapi.domain`

| フィールド | 型 | アノテーション | カラム | 備考 |
|----------|-----|-------------|--------|------|
| asin | String | `@PrimaryKey` | asin | 商品識別子 |
| num_in_stock | int | `@Column` | num_in_stock | 在庫数 |

### ShoppingCart (cart-microservice)

**パッケージ**: `com.yugabyte.app.yugastore.cart.domain`

| フィールド | 型 | アノテーション | カラム | 備考 |
|----------|-----|-------------|--------|------|
| cartKey | String | `@Id`, `@Column("cart_key")` | cart_key | 主キー ("userId-asin"形式) |
| userId | String | `@Column("user_id")` | user_id | ユーザーID |
| asin | String | `@Column("asin")` | asin | 商品識別子 |
| time_added | String | `@Column("time_added")` | time_added | 追加日時 |
| quantity | int | `@Column("quantity")` | quantity | 数量 |

### User (login-microservice)

**パッケージ**: `com.yugabyte.app.yugastore.model`

| フィールド | 型 | アノテーション | カラム | 備考 |
|----------|-----|-------------|--------|------|
| id | Long | `@Id`, `@GeneratedValue(IDENTITY)` | id | 自動採番 |
| username | String | - | username | ユーザー名 |
| password | String | - | password | BCryptハッシュ化パスワード |
| passwordConfirm | String | `@Transient` | (保存されない) | パスワード確認用 |
| roles | Set\<Role\> | `@ManyToMany` | username_roles (JoinTable) | ロール関連 |

### Role (login-microservice)

**パッケージ**: `com.yugabyte.app.yugastore.model`

| フィールド | 型 | アノテーション | カラム | 備考 |
|----------|-----|-------------|--------|------|
| id | Long | `@Id`, `@GeneratedValue(IDENTITY)` | id | 自動採番 |
| name | String | - | name | ロール名 |

**備考**: `@ManyToMany(mappedBy = "roles")` と `Set<User> users` フィールドがコメントアウトされている（双方向関連が無効化されている）。

## Repository ↔ エンティティ対応表

| Repositoryクラス | 型 | エンティティ | 主な操作 |
|-----------------|-----|-----------|---------|
| `ProductService` | `CassandraRepository<ProductMetadata, String>` | ProductMetadata | findById, findAll (ページング) |
| `ProductRankingService` | `CassandraRepository<ProductRanking, ProductRankingKey>` | ProductRanking | findByKeyCategory (ページング) |
| `ProductInventoryRepository` | `CassandraRepository<ProductInventory, String>` | ProductInventory | findById |
| `ShoppingCartRepository` | `CrudRepository<ShoppingCart, String>` | ShoppingCart | findById, save, delete, カスタムクエリ |
| `UserRepository` | `JpaRepository<User, Long>` | User | findByUsername |
| `RoleRepository` | `JpaRepository<Role, Long>` | Role | findAll |

## DTOクラス

| DTOクラス | パッケージ | 使用箇所 | 対応エンティティ |
|----------|----------|---------|---------------|
| `ProductMetadata` (api-gateway) | `com.yugabyte.app.yugastore.domain` | APIゲートウェイのリクエスト/レスポンス | ProductMetadata (products) |
| `ProductRanking` (api-gateway) | `com.yugabyte.app.yugastore.domain` | APIゲートウェイのリクエスト/レスポンス | ProductRanking (products) |
| `ProductMetadata` (react-ui) | `com.yugabyte.yugastore.ui.model` | React UIのモデル | ProductMetadata (products) |
| `Order` | `com.yugabyte.app.yugastore.cronoscheckoutapi.domain` | チェックアウト結果 | ordersテーブル (直接マッピングなし) |
| `CheckoutStatus` | `com.yugabyte.app.yugastore.cronoscheckoutapi.domain` | チェックアウトステータスDTO | なし (レスポンス用) |
| `ShoppingCartKey` | `com.yugabyte.app.yugastore.cart.domain` | カートキー生成 | なし (ヘルパークラス) |

**備考**: `ProductMetadata`と`ProductRanking`はapi-gateway-microserviceとproducts-microserviceで同名のクラスが存在するが、パッケージは同一（`com.yugabyte.app.yugastore.domain`）。Feign通信でJSON経由のシリアライズ/デシリアライズにより、クラスの同一性は不要。react-uiの`ProductMetadata`は異なるパッケージ（`com.yugabyte.yugastore.ui.model`）にある。

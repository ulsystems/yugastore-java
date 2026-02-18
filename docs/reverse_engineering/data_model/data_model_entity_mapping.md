# エンティティ対応表

## 概要

本ドキュメントは、Javaエンティティクラスとデータベーステーブルの対応関係を記載する。

## YCQL エンティティ対応（Spring Data Cassandra）

### ProductMetadata ↔ cronos.products

| Javaフィールド | 型 | DBカラム | アノテーション |
|--------------|-----|---------|--------------|
| key.asin | String | asin | `@PrimaryKey` (ProductMetadataKey) |
| title | String | title | `@Column` |
| description | String | description | `@Column` |
| price | String | price | `@Column` |
| imUrl | String | imUrl | `@Column("imUrl")` |
| category | String | category | `@Column` |
| also_bought | Map\<String, String\> | also_bought | `@Column` |
| num_stars | int | num_stars | `@Column` |
| num_reviews | int | num_reviews | `@Column` |
| avg_stars | float | avg_stars | `@Column` |

**クラス**: `com.yugabyte.app.yugastore.domain.ProductMetadata`
**キークラス**: `com.yugabyte.app.yugastore.domain.ProductMetadataKey`
**リポジトリ**: `com.yugabyte.app.yugastore.repo.ProductCatalogRepository`（extends `CassandraRepository`）

---

### ProductRanking ↔ cronos.product_rankings

| Javaフィールド | 型 | DBカラム | アノテーション |
|--------------|-----|---------|--------------|
| key.category | String | category | `@PrimaryKeyColumn(PARTITIONED)` |
| key.overallRank | int | overall_rank | `@PrimaryKeyColumn(CLUSTERED)` |
| asin | String | asin | `@Column` |
| avg_stars | float | avg_stars | `@Column` |
| title | String | title | `@Column` |
| price | String | price | `@Column` |
| imUrl | String | imUrl | `@Column("imUrl")` |
| num_reviews | int | num_reviews | `@Column` |
| num_stars | int | num_stars | `@Column` |

**クラス**: `com.yugabyte.app.yugastore.domain.ProductRanking`
**リポジトリ**: `com.yugabyte.app.yugastore.repo.ProductRankingRepository`（extends `CassandraRepository`）

---

### Order ↔ cronos.orders

| Javaフィールド | 型 | DBカラム | アノテーション |
|--------------|-----|---------|--------------|
| key.orderId | String | order_id | `@PrimaryKeyColumn(PARTITIONED)` |
| key.userId | String | user_id | `@PrimaryKeyColumn(CLUSTERED)` |
| productId | String | product_id | `@Column` |
| productName | String | product_name | `@Column` |
| productPrice | float | product_price | `@Column` |
| orderTime | Date | order_time | `@Column` |
| orderSubtotal | String | order_subtotal | `@Column` |
| orderTotal | String | order_total | `@Column` |

**クラス**: `com.yugabyte.app.yugastore.cronoscheckoutapi.domain.Order`
**キークラス**: `com.yugabyte.app.yugastore.cronoscheckoutapi.domain.OrderKey`
**リポジトリ**: `com.yugabyte.app.yugastore.cronoscheckoutapi.repo.OrderRepository`（extends `CassandraRepository`）

---

## YSQL エンティティ対応（Spring Data JPA）

### ShoppingCart ↔ shopping_cart

| Javaフィールド | 型 | DBカラム | アノテーション |
|--------------|-----|---------|--------------|
| key.cartKey | String | cart_key | `@EmbeddedId` (ShoppingCartKey) |
| userId | String | user_id | `@Column` |
| asin | String | asin | `@Column` |
| timeAdded | Date | time_added | `@Column` |
| quantity | int | quantity | `@Column` |

**クラス**: `com.yugabyte.app.yugastore.cart.domain.ShoppingCart`
**キークラス**: `com.yugabyte.app.yugastore.cart.domain.ShoppingCartKey`
**リポジトリ**: `com.yugabyte.app.yugastore.cart.repo.ShoppingCartRepository`（extends `JpaRepository`）

**カスタムクエリ**:
- `findByUserId(String userId)` - ユーザーIDでカート内容取得
- `deleteByUserId(String userId)` - ユーザーIDでカート全削除

---

### User ↔ users

| Javaフィールド | 型 | DBカラム | アノテーション |
|--------------|-----|---------|--------------|
| id | Long | id | `@Id @GeneratedValue(AUTO)` |
| username | String | username | `@Column` |
| password | String | password | `@Column` |
| passwordConfirm | String | - | `@Transient`（DB保存なし） |
| roles | Set\<Role\> | user_roles | `@ManyToMany` |

**クラス**: `com.yugabyte.app.yugastore.model.User`
**リポジトリ**: `com.yugabyte.app.yugastore.repo.UserRepository`（extends `JpaRepository`）

**カスタムクエリ**:
- `findByUsername(String username)` - ユーザー名で検索

---

### Role ↔ roles

| Javaフィールド | 型 | DBカラム | アノテーション |
|--------------|-----|---------|--------------|
| id | Long | id | `@Id @GeneratedValue(AUTO)` |
| name | String | name | `@Column` |
| users | Set\<User\> | user_roles | `@ManyToMany(mappedBy="roles")` |

**クラス**: `com.yugabyte.app.yugastore.model.Role`
**リポジトリ**: `com.yugabyte.app.yugastore.repo.RoleRepository`（extends `JpaRepository`）

---

## サービス別エンティティ・リポジトリ対応表

| サービス | エンティティ | リポジトリ | DB API | テーブル |
|---------|------------|-----------|--------|---------|
| products-microservice | ProductMetadata | ProductCatalogRepository | YCQL | cronos.products |
| products-microservice | ProductRanking | ProductRankingRepository | YCQL | cronos.product_rankings |
| cart-microservice | ShoppingCart | ShoppingCartRepository | YSQL | shopping_cart |
| checkout-microservice | Order | OrderRepository | YCQL | cronos.orders |
| login-microservice | User | UserRepository | YSQL | users |
| login-microservice | Role | RoleRepository | YSQL | roles |

## DTOクラス

本システムには明示的なDTOクラスは存在しない。エンティティクラスがそのままJSON応答として使用されるか、`String`としてJSON文字列が直接返却される。

## Feignクライアントインターフェース

| インターフェース | モジュール | 呼び出し先サービス |
|---------------|-----------|------------------|
| `ProductCatalogService` | api-gateway | products-microservice (`weightage-products`) |
| `ShoppingCartService` | api-gateway | cart-microservice (`weightage-cart`) |
| `CheckoutService` | api-gateway | checkout-microservice (`weightage-checkout`) |
| `ShoppingCartService` | checkout | cart-microservice (`weightage-cart`) |

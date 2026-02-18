# エンティティ対応表

## 概要

本ドキュメントは、Javaエンティティクラスとデータベーステーブルの対応関係、およびリポジトリインターフェースとのマッピングを記録したものである。

## エンティティ ↔ テーブル対応表

### YCQL（Cassandra互換）エンティティ

| エンティティクラス | テーブル名 | キースペース | サービス | ORM |
|------------------|-----------|------------|---------|-----|
| `ProductMetadata` | products | cronos | products-microservice | Spring Data Cassandra |
| `ProductRanking` | product_rankings | cronos | products-microservice | Spring Data Cassandra |
| `ProductInventory` | product_inventory | cronos | products-microservice | Spring Data Cassandra |
| `ProductInventory` | product_inventory | cronos | checkout-microservice | Spring Data Cassandra |
| `Order` | orders | cronos | checkout-microservice | Spring Data Cassandra |

### YSQL（PostgreSQL互換）エンティティ

| エンティティクラス | テーブル名 | データベース | サービス | ORM |
|------------------|-----------|------------|---------|-----|
| `ShoppingCart` | shopping_cart | yugabyte | cart-microservice | Spring Data JPA |
| `ShoppingCartKey` | （埋め込みキー） | - | cart-microservice | Spring Data JPA |
| `User` | users | yugabyte | login-microservice | Spring Data JPA |
| `Role` | roles | yugabyte | login-microservice | Spring Data JPA |

## エンティティ詳細

### ProductMetadata（products-microservice）

- **パス:** `products-microservice/src/main/java/com/yugabyte/app/yugastore/domain/ProductMetadata.java`
- **アノテーション:** `@Table("products")`
- **テーブル:** `cronos.products`

| フィールド | 型 | アノテーション | カラム名 | 備考 |
|----------|-----|-------------|---------|------|
| id | ProductMetadataKey | `@PrimaryKey` | asin | 複合キークラス |
| title | String | `@Column` | title | |
| description | String | `@Column` | description | |
| price | double | `@Column` | price | |
| imUrl | String | `@Column("imurl")` | imurl | カラム名マッピング |
| also_bought | List\<String\> | `@Column` | also_bought | frozen list |
| also_viewed | List\<String\> | `@Column` | also_viewed | frozen list |
| bought_together | List\<String\> | `@Column` | bought_together | frozen list |
| buy_after_viewing | List\<String\> | `@Column` | buy_after_viewing | frozen list |
| brand | String | `@Column` | brand | |
| categories | Set\<String\> | `@Column` | categories | set型 |
| num_reviews | int | `@Column` | num_reviews | |
| num_stars | int | `@Column` | num_stars | |
| avg_stars | double | `@Column` | avg_stars | |

**キークラス（ProductMetadataKey）:**

| フィールド | 型 | アノテーション | カラム名 |
|----------|-----|-------------|---------|
| asin | String | `@PrimaryKeyColumn(name="asin", type=PARTITIONED)` | asin |

### ProductRanking（products-microservice）

- **パス:** `products-microservice/src/main/java/com/yugabyte/app/yugastore/domain/ProductRanking.java`
- **アノテーション:** `@Table("product_rankings")`
- **テーブル:** `cronos.product_rankings`

| フィールド | 型 | アノテーション | カラム名 | 備考 |
|----------|-----|-------------|---------|------|
| id | ProductRankingKey | `@PrimaryKey` | (category, overall_ranking) | 複合キー |
| asin | String | `@Column` | asin | |
| avg_stars | double | `@Column` | avg_stars | |
| title | String | `@Column` | title | 非正規化 |
| price | double | `@Column` | price | 非正規化 |
| imUrl | String | `@Column("imurl")` | imurl | 非正規化 |
| num_reviews | int | `@Column` | num_reviews | 非正規化 |
| num_stars | int | `@Column` | num_stars | 非正規化 |

**キークラス（ProductRankingKey）:**

| フィールド | 型 | アノテーション | カラム名 |
|----------|-----|-------------|---------|
| category | String | `@PrimaryKeyColumn(name="category", type=PARTITIONED)` | category |
| overall_ranking | int | `@PrimaryKeyColumn(name="overall_ranking", ordinal=0, ordering=ASCENDING)` | overall_ranking |

### ProductInventory（products-microservice / checkout-microservice）

- **パス（products）:** `products-microservice/src/main/java/com/yugabyte/app/yugastore/domain/ProductInventory.java`
- **パス（checkout）:** `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/domain/ProductInventory.java`
- **アノテーション:** `@Table("product_inventory")`
- **テーブル:** `cronos.product_inventory`

| フィールド | 型 | アノテーション | カラム名 | 備考 |
|----------|-----|-------------|---------|------|
| asin | String | `@PrimaryKey` | asin | |
| quantity | int | `@Column` | quantity | |

**備考:** 同じテーブルに対するエンティティクラスが2つのサービスに重複定義されている。

### Order（checkout-microservice）

- **パス:** `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/domain/Order.java`
- **アノテーション:** `@Table("orders")`
- **テーブル:** `cronos.orders`

| フィールド | 型 | アノテーション | カラム名 | 備考 |
|----------|-----|-------------|---------|------|
| orderId | String | `@PrimaryKey("order_id")` | order_id | UUID生成 |
| userId | String | `@Column("user_id")` | user_id | |
| productId | String | `@Column("product_id")` | product_id | |
| productName | String | `@Column("product_name")` | product_name | 非正規化 |
| productPrice | double | `@Column("product_price")` | product_price | 非正規化 |
| orderTime | String | `@Column("order_time")` | order_time | |

### ShoppingCart（cart-microservice）

- **パス:** `cart-microservice/src/main/java/com/yugabyte/app/yugastore/cart/domain/ShoppingCart.java`
- **アノテーション:** `@Entity`、`@javax.persistence.Table(name="shopping_cart")`
- **テーブル:** `yugabyte.shopping_cart`

| フィールド | 型 | アノテーション | カラム名 | 備考 |
|----------|-----|-------------|---------|------|
| cartKey | String | `@Id` | cart_key | "userId-asin"形式 |
| userId | String | `@Column` | user_id | |
| asin | String | `@Column` | asin | |
| time_added | String | `@Column` | time_added | |
| quantity | int | `@Column` | quantity | |

### User（login-microservice）

- **パス:** `login-microservice/src/main/java/com/yugabyte/app/yugastore/model/User.java`
- **アノテーション:** `@Entity`、`@Table(name="users")`
- **テーブル:** `yugabyte.users`

| フィールド | 型 | アノテーション | カラム名 | 備考 |
|----------|-----|-------------|---------|------|
| id | Long | `@Id @GeneratedValue(strategy=AUTO)` | id | 自動生成 |
| username | String | - | username | |
| password | String | - | password | BCryptハッシュ |
| passwordConfirm | String | `@Transient` | （なし） | DB未保存 |
| roles | Set\<Role\> | `@ManyToMany` | user_roles（結合テーブル） | 多対多 |

### Role（login-microservice）

- **パス:** `login-microservice/src/main/java/com/yugabyte/app/yugastore/model/Role.java`
- **アノテーション:** `@Entity`、`@Table(name="roles")`
- **テーブル:** `yugabyte.roles`

| フィールド | 型 | アノテーション | カラム名 | 備考 |
|----------|-----|-------------|---------|------|
| id | Long | `@Id @GeneratedValue(strategy=AUTO)` | id | 自動生成 |
| name | String | - | name | ロール名 |
| users | Set\<User\> | `@ManyToMany(mappedBy="roles")` | user_roles（結合テーブル） | 多対多（逆方向） |

## リポジトリ ↔ エンティティ対応表

| リポジトリ | エンティティ | 基底インターフェース | サービス | カスタムクエリ |
|-----------|-----------|-------------------|---------|-------------|
| `ProductMetadataRepo` | `ProductMetadata` | `CassandraRepository` | products | `getProducts`（LIMIT/OFFSET） |
| `ProductRankingRepository` | `ProductRanking` | `CassandraRepository` | products | `findByKeyCategory`（カテゴリフィルタ） |
| `ProductInventoryRepository` | `ProductInventory` | `CassandraRepository` | products | なし |
| `ProductInventoryRepository` | `ProductInventory` | `CassandraRepository` | checkout | なし |
| `ShoppingCartRepository` | `ShoppingCart` | `CrudRepository` | cart | `updateQuantityForShoppingCart`, `findByUserIdAndAsin`, `findProductsInCartByUserId`, `deleteByUserIdAndAsin`, `deleteByUserId` |
| `UserRepository` | `User` | `JpaRepository` | login | `findByUsername` |
| `RoleRepository` | `Role` | `JpaRepository` | login | なし |

## カスタムクエリ詳細

### ShoppingCartRepository（cart-microservice）

```java
@Modifying @Transactional
@Query("UPDATE shopping_cart SET quantity = quantity + 1 WHERE user_id = ?1 AND asin =?2")
int updateQuantityForShoppingCart(String userId, String asin);

@Query("SELECT quantity FROM shopping_cart WHERE user_id = ?1 AND asin = ?2")
Optional<Integer> findByUserIdAndAsin(String userId, String asin);

@Query("SELECT sc FROM shopping_cart sc WHERE sc.userId = ?1")
Optional<List<ShoppingCart>> findProductsInCartByUserId(String userId);

@Modifying @Transactional
@Query("DELETE FROM shopping_cart WHERE user_id = ?1 AND asin = ?2")
void deleteByUserIdAndAsin(String userId, String asin);

@Modifying @Transactional
@Query("DELETE FROM shopping_cart WHERE user_id = ?1")
void deleteByUserId(String userId);
```

### ProductMetadataRepo（products-microservice）

```java
@Query("SELECT * FROM cronos.products limit ?0 offset ?1")
@RestResource(path = "products", rel = "products")
public List<ProductMetadata> getProducts(@Param("limit") int limit, @Param("offset") int offset);
```

### ProductRankingRepository（products-microservice）

```java
public List<ProductRanking> findByKeyCategory(String category);
```

## DTO・ドメインモデル対応

| モデルクラス | 用途 | サービス | 対応エンティティ |
|-----------|------|---------|---------------|
| `ProductMetadata`（api-gateway） | Feign応答DTO | api-gateway | products.ProductMetadata |
| `ProductRanking`（api-gateway） | Feign応答DTO | api-gateway | products.ProductRanking |
| `CheckoutStatus` | チェックアウト結果 | api-gateway | なし（応答専用） |

**備考:** api-gateway-microserviceは独自のドメインモデルクラス（`ProductMetadata`, `ProductRanking`）を持ち、products-microserviceのエンティティとは別のクラスとしてFeignレスポンスのデシリアライズに使用している。

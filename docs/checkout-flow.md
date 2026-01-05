# 商品注文処理フロー

## 概要

本ドキュメントでは、yugastore-javaアプリケーションにおける商品注文（チェックアウト）処理のフローを説明する。ユーザーがカートに商品を追加し、チェックアウトを実行すると、在庫確認、在庫減算、注文作成、カートクリアが行われる。

## システム構成

チェックアウト処理は以下のマイクロサービス間で連携して実行される。

| サービス | ポート | 役割 |
|---------|--------|------|
| React UI | 8080 | フロントエンド、ユーザーインターフェース |
| API Gateway | 8081 | APIルーティング、サービス間通信の仲介 |
| Checkout Microservice | 8086 | チェックアウト処理の中核ロジック |
| Cart Microservice | 8083 | カート管理（YSQL使用） |
| Products Microservice | 8082 | 商品情報管理（YCQL使用） |

## データベーススキーマ

### YCQL（Cassandra互換API）

ordersテーブルとproduct_inventoryテーブルはYCQLを使用し、トランザクション処理が有効化されている。

```sql
-- 注文テーブル
CREATE TABLE cronos.orders (
    order_id text PRIMARY KEY,
    user_id text,
    order_details text,
    order_time text,
    order_total double
) WITH transactions = {'enabled': 'true'};

-- 商品在庫テーブル
CREATE TABLE cronos.product_inventory (
    asin text PRIMARY KEY,
    quantity int
) WITH transactions = {'enabled': 'true'};
```

### YSQL（PostgreSQL互換API）

shopping_cartテーブルはYSQLを使用する。

```sql
CREATE TABLE shopping_cart(
  cart_key TEXT NOT NULL,
  user_id TEXT NOT NULL,
  asin TEXT NOT NULL,
  time_added TEXT NOT NULL,
  quantity INT NOT NULL,
  PRIMARY KEY (cart_key)
);
```

## 処理フロー詳細

### エンドポイント呼び出しチェーン

1. **React UI** (`CronosProductsController.java:47-50`)
   - エンドポイント: `POST /cart/checkout`
   - `DashboardRestConsumer.checkout()` を呼び出し

2. **DashboardRestConsumer** (`DashboardRestConsumer.java:117-132`)
   - API Gateway の `/api/v1/shoppingCart/checkout` を呼び出し

3. **API Gateway** (`ShoppingCartController.java:70-75`)
   - エンドポイント: `POST /api/v1/shoppingCart/checkout`
   - `CheckoutRestClient` (Feign Client) を使用して Checkout Microservice を呼び出し

4. **Checkout Microservice** (`CheckoutController.java:23-46`)
   - エンドポイント: `POST /checkout-microservice/shoppingCart/checkout`
   - `CheckoutServiceImpl.checkout()` を実行

## シーケンス図

### 1. 成功パス

カート内商品の在庫が十分にある場合の処理フロー。

```
┌──────────┐     ┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐     ┌──────────────────┐     ┌────────────┐
│ React UI │     │ API Gateway │     │ Checkout Service │     │ Cart Service    │     │ Products Service │     │ YugabyteDB │
└────┬─────┘     └──────┬──────┘     └────────┬─────────┘     └────────┬────────┘     └────────┬─────────┘     └─────┬──────┘
     │                  │                     │                        │                       │                     │
     │ POST /cart/      │                     │                        │                       │                     │
     │ checkout         │                     │                        │                       │                     │
     │─────────────────>│                     │                        │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │ POST /checkout-     │                        │                       │                     │
     │                  │ microservice/       │                        │                       │                     │
     │                  │ shoppingCart/       │                        │                       │                     │
     │                  │ checkout            │                        │                       │                     │
     │                  │────────────────────>│                        │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │ getProductsInCart      │                       │                     │
     │                  │                     │ (userId)               │                       │                     │
     │                  │                     │───────────────────────>│                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │                        │ SELECT FROM           │                     │
     │                  │                     │                        │ shopping_cart         │                     │
     │                  │                     │                        │ (YSQL)                │                     │
     │                  │                     │                        │──────────────────────────────────────────────>│
     │                  │                     │                        │                       │                     │
     │                  │                     │                        │<─────────────────────────────────────────────│
     │                  │                     │                        │                       │                     │
     │                  │                     │<───────────────────────│                       │                     │
     │                  │                     │ Map<asin, quantity>    │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │ [各商品に対してループ]  │                       │                     │
     │                  │                     │─────────────────────────────────────────────────────────────────────────┐
     │                  │                     │                        │                       │                     │ │
     │                  │                     │ SELECT FROM            │                       │                     │ │
     │                  │                     │ product_inventory      │                       │                     │ │
     │                  │                     │ (YCQL)                 │                       │                     │ │
     │                  │                     │──────────────────────────────────────────────────────────────────────>│ │
     │                  │                     │                        │                       │                     │ │
     │                  │                     │<─────────────────────────────────────────────────────────────────────│ │
     │                  │                     │                        │                       │                     │ │
     │                  │                     │ getProductDetails      │                       │                     │ │
     │                  │                     │ (asin)                 │                       │                     │ │
     │                  │                     │────────────────────────────────────────────────>│                     │ │
     │                  │                     │                        │                       │                     │ │
     │                  │                     │                        │                       │ SELECT FROM         │ │
     │                  │                     │                        │                       │ products (YCQL)     │ │
     │                  │                     │                        │                       │────────────────────>│ │
     │                  │                     │                        │                       │                     │ │
     │                  │                     │                        │                       │<───────────────────│ │
     │                  │                     │                        │                       │                     │ │
     │                  │                     │<───────────────────────────────────────────────│                     │ │
     │                  │                     │ ProductMetadata        │                       │                     │ │
     │                  │                     │                        │                       │                     │ │
     │                  │                     │ [在庫確認: quantity >= │                       │                     │ │
     │                  │                     │  注文数量]             │                       │                     │ │
     │                  │                     │<────────────────────────────────────────────────────────────────────────┘
     │                  │                     │                        │                       │                     │
     │                  │                     │ BEGIN TRANSACTION      │                       │                     │
     │                  │                     │ UPDATE product_        │                       │                     │
     │                  │                     │ inventory              │                       │                     │
     │                  │                     │ INSERT INTO orders     │                       │                     │
     │                  │                     │ END TRANSACTION        │                       │                     │
     │                  │                     │ (YCQL)                 │                       │                     │
     │                  │                     │──────────────────────────────────────────────────────────────────────>│
     │                  │                     │                        │                       │                     │
     │                  │                     │<─────────────────────────────────────────────────────────────────────│
     │                  │                     │                        │                       │                     │
     │                  │                     │ clearCart(userId)      │                       │                     │
     │                  │                     │───────────────────────>│                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │                        │ DELETE FROM           │                     │
     │                  │                     │                        │ shopping_cart         │                     │
     │                  │                     │                        │ (YSQL)                │                     │
     │                  │                     │                        │──────────────────────────────────────────────>│
     │                  │                     │                        │                       │                     │
     │                  │                     │                        │<─────────────────────────────────────────────│
     │                  │                     │                        │                       │                     │
     │                  │                     │<───────────────────────│                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │<────────────────────│                        │                       │                     │
     │                  │ CheckoutStatus      │                        │                       │                     │
     │                  │ (SUCCESS)           │                        │                       │                     │
     │                  │                     │                        │                       │                     │
     │<─────────────────│                     │                        │                       │                     │
     │ CheckoutStatus   │                     │                        │                       │                     │
     │ (SUCCESS)        │                     │                        │                       │                     │
     │                  │                     │                        │                       │                     │
```

### 2. 在庫不足パス

カート内商品の在庫が注文数量より少ない場合の処理フロー。

```
┌──────────┐     ┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐     ┌──────────────────┐     ┌────────────┐
│ React UI │     │ API Gateway │     │ Checkout Service │     │ Cart Service    │     │ Products Service │     │ YugabyteDB │
└────┬─────┘     └──────┬──────┘     └────────┬─────────┘     └────────┬────────┘     └────────┬─────────┘     └─────┬──────┘
     │                  │                     │                        │                       │                     │
     │ POST /cart/      │                     │                        │                       │                     │
     │ checkout         │                     │                        │                       │                     │
     │─────────────────>│                     │                        │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │ POST /checkout-     │                        │                       │                     │
     │                  │ microservice/       │                        │                       │                     │
     │                  │ shoppingCart/       │                        │                       │                     │
     │                  │ checkout            │                        │                       │                     │
     │                  │────────────────────>│                        │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │ getProductsInCart      │                       │                     │
     │                  │                     │ (userId)               │                       │                     │
     │                  │                     │───────────────────────>│                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │                        │ SELECT FROM           │                     │
     │                  │                     │                        │ shopping_cart         │                     │
     │                  │                     │                        │ (YSQL)                │                     │
     │                  │                     │                        │──────────────────────────────────────────────>│
     │                  │                     │                        │                       │                     │
     │                  │                     │                        │<─────────────────────────────────────────────│
     │                  │                     │                        │                       │                     │
     │                  │                     │<───────────────────────│                       │                     │
     │                  │                     │ Map<asin, quantity>    │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │ SELECT FROM            │                       │                     │
     │                  │                     │ product_inventory      │                       │                     │
     │                  │                     │ (YCQL)                 │                       │                     │
     │                  │                     │──────────────────────────────────────────────────────────────────────>│
     │                  │                     │                        │                       │                     │
     │                  │                     │<─────────────────────────────────────────────────────────────────────│
     │                  │                     │                        │                       │                     │
     │                  │                     │ getProductDetails      │                       │                     │
     │                  │                     │ (asin)                 │                       │                     │
     │                  │                     │────────────────────────────────────────────────>│                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │                        │                       │ SELECT FROM         │
     │                  │                     │                        │                       │ products (YCQL)     │
     │                  │                     │                        │                       │────────────────────>│
     │                  │                     │                        │                       │                     │
     │                  │                     │                        │                       │<───────────────────│
     │                  │                     │                        │                       │                     │
     │                  │                     │<───────────────────────────────────────────────│                     │
     │                  │                     │ ProductMetadata        │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │ [在庫確認: quantity <  │                       │                     │
     │                  │                     │  注文数量]             │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │                     │ throw NotEnoughProducts│                       │                     │
     │                  │                     │ InStockException       │                       │                     │
     │                  │                     │                        │                       │                     │
     │                  │<────────────────────│                        │                       │                     │
     │                  │ CheckoutStatus      │                        │                       │                     │
     │                  │ (FAILURE)           │                        │                       │                     │
     │                  │                     │                        │                       │                     │
     │<─────────────────│                     │                        │                       │                     │
     │ CheckoutStatus   │                     │                        │                       │                     │
     │ (FAILURE)        │                     │                        │                       │                     │
     │                  │                     │                        │                       │                     │
```

### 3. カート空パス

カートに商品がない場合の処理フロー。

```
┌──────────┐     ┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐     ┌────────────┐
│ React UI │     │ API Gateway │     │ Checkout Service │     │ Cart Service    │     │ YugabyteDB │
└────┬─────┘     └──────┬──────┘     └────────┬─────────┘     └────────┬────────┘     └─────┬──────┘
     │                  │                     │                        │                     │
     │ POST /cart/      │                     │                        │                     │
     │ checkout         │                     │                        │                     │
     │─────────────────>│                     │                        │                     │
     │                  │                     │                        │                     │
     │                  │ POST /checkout-     │                        │                     │
     │                  │ microservice/       │                        │                     │
     │                  │ shoppingCart/       │                        │                     │
     │                  │ checkout            │                        │                     │
     │                  │────────────────────>│                        │                     │
     │                  │                     │                        │                     │
     │                  │                     │ getProductsInCart      │                     │
     │                  │                     │ (userId)               │                     │
     │                  │                     │───────────────────────>│                     │
     │                  │                     │                        │                     │
     │                  │                     │                        │ SELECT FROM         │
     │                  │                     │                        │ shopping_cart       │
     │                  │                     │                        │ (YSQL)              │
     │                  │                     │                        │────────────────────>│
     │                  │                     │                        │                     │
     │                  │                     │                        │<───────────────────│
     │                  │                     │                        │ (空の結果)          │
     │                  │                     │                        │                     │
     │                  │                     │<───────────────────────│                     │
     │                  │                     │ 空のMap                │                     │
     │                  │                     │                        │                     │
     │                  │                     │ [products.size() == 0] │                     │
     │                  │                     │ currentOrder = null    │                     │
     │                  │                     │                        │                     │
     │                  │                     │ clearCart(userId)      │                     │
     │                  │                     │───────────────────────>│                     │
     │                  │                     │                        │                     │
     │                  │                     │                        │ DELETE FROM         │
     │                  │                     │                        │ shopping_cart       │
     │                  │                     │                        │ (YSQL)              │
     │                  │                     │                        │────────────────────>│
     │                  │                     │                        │                     │
     │                  │                     │                        │<───────────────────│
     │                  │                     │                        │                     │
     │                  │                     │<───────────────────────│                     │
     │                  │                     │                        │                     │
     │                  │<────────────────────│                        │                     │
     │                  │ CheckoutStatus      │                        │                     │
     │                  │ (FAILURE,           │                        │                     │
     │                  │ "Product is Out     │                        │                     │
     │                  │ of Stock!")         │                        │                     │
     │                  │                     │                        │                     │
     │<─────────────────│                     │                        │                     │
     │ CheckoutStatus   │                     │                        │                     │
     │ (FAILURE)        │                     │                        │                     │
     │                  │                     │                        │                     │
```

## 主要コンポーネント

### CheckoutServiceImpl

チェックアウト処理の中核ロジックを実装するサービスクラス。

**ファイル**: `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/service/CheckoutServiceImpl.java`

主要な処理:

1. **カート内商品の取得** (47-48行目): `ShoppingCartRestClient.getProductsInCart(userId)` を呼び出し、ユーザーのカート内商品を取得
2. **在庫確認** (60-64行目): 各商品について `ProductInventoryRepository.findById(asin)` で在庫数量を確認し、注文数量と比較
3. **商品詳細取得** (61行目): `ProductCatalogRestClient.getProductDetails(asin)` で商品の価格情報を取得
4. **トランザクション実行** (51-79行目): YCQLの `BEGIN TRANSACTION` / `END TRANSACTION` を使用して、在庫減算と注文作成をアトミックに実行
5. **カートクリア** (82行目): `ShoppingCartRestClient.clearCart(userId)` でカートを空にする

### Order ドメインモデル

注文情報を表すドメインモデル。

**ファイル**: `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/domain/Order.java`

| フィールド | 型 | 説明 |
|-----------|-----|------|
| order_id | String | 注文ID（UUID） |
| user_id | Integer | ユーザーID |
| order_details | String | 注文詳細（商品名、数量、合計金額） |
| order_time | String | 注文日時 |
| order_total | Double | 注文合計金額 |

### NotEnoughProductsInStockException

在庫不足時にスローされる例外クラス。

**ファイル**: `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/exception/NotEnoughProductsInStockException.java`

## サービス間通信

サービス間通信にはSpring Cloud OpenFeignを使用している。各マイクロサービスはEureka Serverに登録され、サービス名でディスカバリされる。

| Feign Client | 対象サービス | 用途 |
|--------------|-------------|------|
| CheckoutRestClient | checkout-microservice | チェックアウト処理の呼び出し |
| ShoppingCartRestClient | cart-microservice | カート情報の取得・クリア |
| ProductCatalogRestClient | products-microservice | 商品詳細・価格の取得 |

## 現在の制限事項と改善提案

### 1. ユーザーIDのハードコード

**現状**: `CheckoutController.java:25` で `userId = "u1001"` がハードコードされている。

**改善提案**: Spring Securityと連携し、認証済みユーザーのIDを取得するように変更する。

```java
// 改善例
@RequestMapping(method = RequestMethod.POST, value = "/shoppingCart/checkout", produces = "application/json")
public CheckoutStatus checkout(@AuthenticationPrincipal UserDetails userDetails) {
    String userId = userDetails.getUsername();
    // ...
}
```

### 2. 注文履歴参照機能の欠如

**現状**: `orders` テーブルへの書き込みはあるが、注文履歴を参照するAPIが存在しない。

**改善提案**: 注文履歴取得用のエンドポイントを追加する。

```java
// 改善例
@RequestMapping(method = RequestMethod.GET, value = "/orders/{userId}", produces = "application/json")
public List<Order> getOrderHistory(@PathVariable("userId") String userId) {
    return orderRepository.findByUserId(userId);
}
```

### 3. 配送先・支払い情報の欠如

**現状**: `Order` ドメインには配送先や支払い情報のフィールドがない。

**改善提案**: `Order` モデルを拡張し、配送先住所、支払い方法、配送ステータスなどのフィールドを追加する。

```java
// 改善例
@Column(value = "shipping_address")
private String shippingAddress;

@Column(value = "payment_method")
private String paymentMethod;

@Column(value = "order_status")
private String orderStatus;
```

### 4. トランザクションの分離

**現状**: 在庫減算と注文作成はYCQLトランザクションで保護されているが、カートクリア（YSQL）は別トランザクションで実行される。

**改善提案**: 分散トランザクションの導入、またはSagaパターンの実装を検討する。

### 5. エラーハンドリングの改善

**現状**: 在庫不足時のエラーメッセージが詳細でない。

**改善提案**: どの商品が在庫不足かを明示するエラーレスポンスを返す。

## 関連ソースコード参照

| ファイル | 説明 |
|---------|------|
| `react-ui/src/main/java/com/yugabyte/yugastore/ui/controller/CronosProductsController.java` | フロントエンドコントローラー |
| `react-ui/src/main/java/com/yugabyte/yugastore/ui/rest/DashboardRestConsumer.java` | API Gateway呼び出し |
| `api-gateway-microservice/src/main/java/com/yugabyte/app/yugastore/controller/ShoppingCartController.java` | API Gatewayコントローラー |
| `api-gateway-microservice/src/main/java/com/yugabyte/app/yugastore/rest/clients/CheckoutRestClient.java` | Checkout Microservice Feign Client |
| `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/controller/CheckoutController.java` | チェックアウトコントローラー |
| `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/service/CheckoutServiceImpl.java` | チェックアウトサービス実装 |
| `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/rest/clients/ShoppingCartRestClient.java` | Cart Microservice Feign Client |
| `checkout-microservice/src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/rest/clients/ProductCatalogRestClient.java` | Products Microservice Feign Client |
| `cart-microservice/src/main/java/com/yugabyte/app/yugastore/cart/service/ShoppingCartImpl.java` | カートサービス実装 |
| `resources/schema.cql` | YCQLスキーマ定義 |
| `resources/schema.sql` | YSQLスキーマ定義 |

# 商品注文処理フロー

本ドキュメントでは、yugastore-javaにおける商品注文（チェックアウト）処理の現状フローを説明する。

## 概要

ユーザーがカートに商品を追加し、チェックアウトを実行すると、以下のサービス間連携で注文処理が行われる。

**フロー概要**: React UI → API Gateway → Checkout Microservice → (Cart Microservice / Products Microservice) → YugabyteDB

## サービス構成

| サービス | 役割 | 使用DB API |
|---------|------|-----------|
| React UI | フロントエンド、ユーザーインターフェース | - |
| API Gateway | リクエストルーティング | - |
| Checkout Microservice | 注文処理の中核ロジック | YCQL |
| Cart Microservice | カート管理 | YSQL |
| Products Microservice | 商品情報管理 | YCQL |

## データベーススキーマ

### YCQL（Cassandra互換）テーブル

**ordersテーブル** (`resources/schema.cql:56-63`)
- order_id (text, PRIMARY KEY)
- user_id (text)
- order_details (text)
- order_time (text)
- order_total (double)

**product_inventoryテーブル** (`resources/schema.cql:66-70`)
- asin (text, PRIMARY KEY)
- quantity (int)

### YSQL（PostgreSQL互換）テーブル

**shopping_cartテーブル** (`resources/schema.sql:1-8`)
- cart_key (TEXT, PRIMARY KEY)
- user_id (TEXT)
- asin (TEXT)
- time_added (TEXT)
- quantity (INT)

## 処理フロー詳細

### 1. 成功パス

カート内商品の在庫が十分にある場合、在庫減算 → 注文作成 → カートクリアの順で処理が完了する。

```mermaid
sequenceDiagram
    autonumber
    participant User as ユーザー
    participant ReactUI as React UI
    participant APIGateway as API Gateway
    participant Checkout as Checkout Microservice
    participant Cart as Cart Microservice
    participant Products as Products Microservice
    participant YCQL as YugabyteDB (YCQL)
    participant YSQL as YugabyteDB (YSQL)

    User->>ReactUI: チェックアウトボタンクリック
    ReactUI->>APIGateway: POST /api/v1/shoppingCart/checkout
    Note over ReactUI: CronosProductsController.checkoutCart()
    Note over ReactUI: DashboardRestConsumer.checkout()

    APIGateway->>Checkout: POST /checkout-microservice/shoppingCart/checkout
    Note over APIGateway: ShoppingCartController.checkout()
    Note over APIGateway: CheckoutRestClient (Feign)

    Checkout->>Cart: GET /cart-microservice/shoppingCart/productsInCart
    Note over Checkout: CheckoutServiceImpl.checkout()
    Note over Checkout: ShoppingCartRestClient.getProductsInCart()

    Cart->>YSQL: SELECT FROM shopping_cart WHERE user_id = ?
    Note over Cart: ShoppingCartImpl.getProductsInCart()
    YSQL-->>Cart: カート内商品リスト

    Cart-->>Checkout: Map<String, Integer> (asin, quantity)

    loop カート内の各商品
        Checkout->>YCQL: SELECT FROM product_inventory WHERE asin = ?
        Note over Checkout: ProductInventoryRepository.findById()
        YCQL-->>Checkout: 在庫数量

        Checkout->>Products: GET /products-microservice/product/{asin}
        Note over Checkout: ProductCatalogRestClient.getProductDetails()
        Products->>YCQL: SELECT FROM products WHERE asin = ?
        YCQL-->>Products: 商品詳細
        Products-->>Checkout: ProductMetadata (価格等)

        Note over Checkout: 在庫確認: quantity >= 注文数量
    end

    Note over Checkout: BEGIN TRANSACTION (YCQL)

    Checkout->>YCQL: UPDATE product_inventory SET quantity = quantity - N
    Note over Checkout: 在庫減算

    Checkout->>YCQL: INSERT INTO orders (order_id, user_id, order_details, order_time, order_total)
    Note over Checkout: 注文作成

    Note over Checkout: END TRANSACTION (YCQL)

    Checkout->>Cart: GET /cart-microservice/shoppingCart/clearCart
    Note over Checkout: ShoppingCartRestClient.clearCart()

    Cart->>YSQL: DELETE FROM shopping_cart WHERE user_id = ?
    Note over Cart: ShoppingCartImpl.clearCart()
    YSQL-->>Cart: 削除完了

    Cart-->>Checkout: カートクリア完了

    Checkout-->>APIGateway: CheckoutStatus(SUCCESS, orderNumber, orderDetails)
    APIGateway-->>ReactUI: CheckoutStatus
    ReactUI-->>User: 注文完了画面
```

### 2. 在庫不足パス

在庫確認で不足が検出された場合、NotEnoughProductsInStockExceptionがスローされ、処理が中断される。

```mermaid
sequenceDiagram
    autonumber
    participant User as ユーザー
    participant ReactUI as React UI
    participant APIGateway as API Gateway
    participant Checkout as Checkout Microservice
    participant Cart as Cart Microservice
    participant Products as Products Microservice
    participant YCQL as YugabyteDB (YCQL)
    participant YSQL as YugabyteDB (YSQL)

    User->>ReactUI: チェックアウトボタンクリック
    ReactUI->>APIGateway: POST /api/v1/shoppingCart/checkout
    APIGateway->>Checkout: POST /checkout-microservice/shoppingCart/checkout

    Checkout->>Cart: GET /cart-microservice/shoppingCart/productsInCart
    Cart->>YSQL: SELECT FROM shopping_cart WHERE user_id = ?
    YSQL-->>Cart: カート内商品リスト
    Cart-->>Checkout: Map<String, Integer> (asin, quantity)

    Checkout->>YCQL: SELECT FROM product_inventory WHERE asin = ?
    Note over Checkout: ProductInventoryRepository.findById()
    YCQL-->>Checkout: 在庫数量 (不足)

    Checkout->>Products: GET /products-microservice/product/{asin}
    Products->>YCQL: SELECT FROM products WHERE asin = ?
    YCQL-->>Products: 商品詳細
    Products-->>Checkout: ProductMetadata (商品名等)

    Note over Checkout: 在庫確認: quantity < 注文数量
    Note over Checkout: throw NotEnoughProductsInStockException

    Checkout-->>APIGateway: CheckoutStatus(FAILURE)
    Note over Checkout: CheckoutController catch block
    APIGateway-->>ReactUI: CheckoutStatus(FAILURE)
    ReactUI-->>User: エラー表示
```

### 3. カート空パス

カート内に商品がない場合、currentOrderがnullとなり、失敗ステータスが返される。

```mermaid
sequenceDiagram
    autonumber
    participant User as ユーザー
    participant ReactUI as React UI
    participant APIGateway as API Gateway
    participant Checkout as Checkout Microservice
    participant Cart as Cart Microservice
    participant YSQL as YugabyteDB (YSQL)

    User->>ReactUI: チェックアウトボタンクリック
    ReactUI->>APIGateway: POST /api/v1/shoppingCart/checkout
    APIGateway->>Checkout: POST /checkout-microservice/shoppingCart/checkout

    Checkout->>Cart: GET /cart-microservice/shoppingCart/productsInCart
    Cart->>YSQL: SELECT FROM shopping_cart WHERE user_id = ?
    YSQL-->>Cart: 空のリスト
    Cart-->>Checkout: 空のMap

    Note over Checkout: products.size() == 0
    Note over Checkout: currentOrder = null

    Checkout->>Cart: GET /cart-microservice/shoppingCart/clearCart
    Cart->>YSQL: DELETE FROM shopping_cart WHERE user_id = ?
    Note over Cart: 該当レコードなし（何も削除されない）
    YSQL-->>Cart: 完了
    Cart-->>Checkout: カートクリア完了

    Checkout-->>APIGateway: currentOrder = null
    Note over APIGateway: CheckoutController: currentOrder == null

    APIGateway-->>ReactUI: CheckoutStatus(FAILURE, "Product is Out of Stock!")
    ReactUI-->>User: エラー表示
```

## 主要コンポーネントの参照

### フロントエンド（React UI）

| ファイル | 行番号 | 説明 |
|---------|--------|------|
| CronosProductsController.java | 47-50 | /cart/checkoutエンドポイント |
| DashboardRestConsumer.java | 117-132 | API Gatewayへのcheckout呼び出し |

### API Gateway

| ファイル | 行番号 | 説明 |
|---------|--------|------|
| ShoppingCartController.java | 70-75 | /api/v1/shoppingCart/checkoutエンドポイント |
| CheckoutRestClient.java | 9-16 | Checkout MicroserviceへのFeign Client |

### Checkout Microservice

| ファイル | 行番号 | 説明 |
|---------|--------|------|
| CheckoutController.java | 23-46 | チェックアウトコントローラー |
| CheckoutServiceImpl.java | 47-86 | チェックアウトサービス実装 |
| NotEnoughProductsInStockException.java | 3-15 | 在庫不足例外 |

### Cart Microservice

| ファイル | 行番号 | 説明 |
|---------|--------|------|
| ShoppingCartRestClient.java | 9-25 | カート情報取得・クリア用Feign Client |
| ShoppingCartImpl.java | 52-65 | カート内商品取得 |
| ShoppingCartImpl.java | 92-98 | カートクリア |

### Products Microservice

| ファイル | 行番号 | 説明 |
|---------|--------|------|
| ProductCatalogRestClient.java | 13-18 | 商品詳細取得用Feign Client |

## トランザクション処理

CheckoutServiceImpl.java（51-79行目）では、YCQLのBEGIN TRANSACTION/END TRANSACTIONを使用して、在庫減算と注文作成をアトミックに実行している。

```
BEGIN TRANSACTION
  UPDATE product_inventory SET quantity = quantity - N WHERE asin = 'xxx';
  INSERT INTO orders (order_id, user_id, order_details, order_time, order_total) VALUES (...);
END TRANSACTION;
```

## サービス間通信

サービス間通信にはSpring Cloud OpenFeignを使用している。サービスディスカバリにはEureka Serverを使用し、各マイクロサービスは論理名で相互に通信する。

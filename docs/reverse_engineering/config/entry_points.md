# エントリーポイント一覧

## 概要

本ドキュメントは、yugastore-javaの全エントリーポイント（コントローラー、リスナー等）を一覧化する。バッチ処理やスケジューラーは存在しない。

## Spring Boot メインクラス

| サービス | クラス | ポート | アノテーション |
|---------|--------|--------|--------------|
| eureka-server-local | `com.yugabyte.app.yugastore.EurekaServerLocal` | 8761 | `@SpringBootApplication`, `@EnableEurekaServer` |
| api-gateway-microservice | `com.yugabyte.app.yugastore.YugastoreApiGateway` | 8081 | `@SpringBootApplication`, `@EnableFeignClients` |
| products-microservice | `com.yugabyte.app.yugastore.ProductsMicroservice` | 8082 | `@SpringBootApplication`, `@EnableEurekaClient` |
| cart-microservice | `com.yugabyte.app.yugastore.CartMicroservice` | 8083 | `@SpringBootApplication` |
| checkout-microservice | `com.yugabyte.app.yugastore.cronoscheckoutapi.CheckoutMicroservice` | 8086 | `@SpringBootApplication`, `@EnableFeignClients` |
| login-microservice | `com.yugabyte.app.yugastore.WebApplication` | 8085 | `@SpringBootApplication` |
| react-ui | `com.yugabyte.yugastore.ui.YugastoreFrontend` | 8080 | `@SpringBootApplication` |

## REST コントローラー

### APIゲートウェイ (api-gateway-microservice)

#### ProductCatalogController
- **クラス**: `com.yugabyte.app.yugastore.controller.ProductCatalogController`
- **ベースパス**: `/api/v1`

| HTTPメソッド | URI | 概要 | パラメータ |
|------------|-----|------|----------|
| GET | `/api/v1/product/{asin}` | 商品詳細取得 | `asin` (パス変数) |
| GET | `/api/v1/products` | 商品一覧取得 | `limit`, `offset` (クエリ) |
| GET | `/api/v1/products/category/{category}` | カテゴリ別商品取得 | `category` (パス変数), `limit`, `offset` (クエリ) |

#### ShoppingCartController
- **クラス**: `com.yugabyte.app.yugastore.controller.ShoppingCartController`
- **ベースパス**: `/api/v1`

| HTTPメソッド | URI | 概要 | パラメータ |
|------------|-----|------|----------|
| POST | `/api/v1/shoppingCart` | カート内容取得 | なし (ユーザーIDはハードコード: "u1001") |
| POST | `/api/v1/shoppingCart/addProduct` | カートに商品追加 | `asin` (フォーム) |
| POST | `/api/v1/shoppingCart/removeProduct` | カートから商品削除 | `asin` (フォーム) |
| POST | `/api/v1/shoppingCart/checkout` | チェックアウト実行 | なし |

### 商品サービス (products-microservice)

#### ProductCatalogController
- **クラス**: `com.yugabyte.app.yugastore.controller.ProductCatalogController`
- **ベースパス**: `/products-microservice`

| HTTPメソッド | URI | 概要 | パラメータ |
|------------|-----|------|----------|
| GET | `/products-microservice/product/{asin}` | 商品詳細取得 | `asin` (パス変数) |
| GET | `/products-microservice/products` | 商品一覧取得 | `limit`, `offset` (クエリ) |
| GET | `/products-microservice/products/category/{category}` | カテゴリ別商品取得 | `category` (パス変数), `limit`, `offset` (クエリ) |

### カートサービス (cart-microservice)

#### ShoppingCartController
- **クラス**: `com.yugabyte.app.yugastore.cart.controller.ShoppingCartController`
- **ベースパス**: `/cart-microservice`

| HTTPメソッド | URI | 概要 | パラメータ |
|------------|-----|------|----------|
| GET | `/cart-microservice/shoppingCart/addProduct` | カートに商品追加 | `userid`, `asin` (クエリ) |
| GET | `/cart-microservice/shoppingCart/productsInCart` | カート内商品取得 | `userid` (クエリ) |
| GET | `/cart-microservice/shoppingCart/removeProduct` | カートから商品削除 | `userid`, `asin` (クエリ) |
| GET | `/cart-microservice/shoppingCart/clearCart` | カートクリア | `userid` (クエリ) |

### チェックアウトサービス (checkout-microservice)

#### CheckoutController
- **クラス**: `com.yugabyte.app.yugastore.cronoscheckoutapi.controller.CheckoutController`
- **ベースパス**: `/checkout-microservice`

| HTTPメソッド | URI | 概要 | パラメータ |
|------------|-----|------|----------|
| POST | `/checkout-microservice/shoppingCart/checkout` | チェックアウト実行 | なし (ユーザーIDはハードコード: "u1001") |

### ログインサービス (login-microservice)

#### UserController
- **クラス**: `com.yugabyte.app.yugastore.web.UserController`
- **ベースパス**: なし (ルート)
- **種類**: `@Controller` (ビューを返す、REST APIではない)

| HTTPメソッド | URI | 概要 | 戻り値 |
|------------|-----|------|--------|
| GET | `/registration` | ユーザー登録画面表示 | `registration` (JSPビュー) |
| POST | `/registration` | ユーザー登録処理 | リダイレクト → `/login` |
| GET | `/login` | ログイン画面表示 | `login` (JSPビュー) |
| GET | `/`, `/welcome` | ウェルカムページ | リダイレクト → `yugastore.redirect.url` |

### React UI (react-ui)

#### CronosProductsController
- **クラス**: `com.yugabyte.yugastore.ui.controller.CronosProductsController`
- **ベースパス**: なし (ルート)
- **役割**: ReactフロントエンドからAPIゲートウェイへのプロキシ

| HTTPメソッド | URI | 概要 | 転送先 |
|------------|-----|------|--------|
| GET | `/products` | ホームページ商品取得 | APIゲートウェイ `/api/v1/products` |
| GET | `/products/category/{category}` | カテゴリ別商品取得 | APIゲートウェイ `/api/v1/products/category/{category}` |
| GET | `/products/details` | 商品詳細取得 | APIゲートウェイ `/api/v1/product/{asin}` |
| POST | `/cart/add` | カートに商品追加 | APIゲートウェイ `/api/v1/shoppingCart/addProduct` |
| POST | `/cart/get` | カート内容取得 | APIゲートウェイ `/api/v1/shoppingCart` |
| POST | `/cart/checkout` | チェックアウト | APIゲートウェイ `/api/v1/shoppingCart/checkout` |
| POST | `/cart/remove` | カートから商品削除 | APIゲートウェイ `/api/v1/shoppingCart/removeProduct` |
| POST | `/cart/getCart` | カート取得 | APIゲートウェイ `/api/v1/shoppingCart` |

#### HelloController
- **クラス**: `com.yugabyte.yugastore.ui.HelloController`

| HTTPメソッド | URI | 概要 |
|------------|-----|------|
| GET | `/hello` | ヘルスチェック用（"hello world"を返す） |

## Feignクライアント（サービス間通信）

### APIゲートウェイのFeignクライアント

| クライアント | 接続先サービス | エンドポイント |
|-------------|-------------|-------------|
| `ProductCatalogRestClient` | products-microservice | `/products-microservice/product/{asin}`, `/products-microservice/products`, `/products-microservice/products/category/{category}` |
| `ShoppingCartRestClient` | cart-microservice | `/cart-microservice/shoppingCart/addProduct`, `/cart-microservice/shoppingCart/productsInCart`, `/cart-microservice/shoppingCart/removeProduct` |
| `CheckoutRestClient` | checkout-microservice | `/checkout-microservice/shoppingCart/checkout` |

### チェックアウトサービスのFeignクライアント

| クライアント | 接続先サービス | エンドポイント |
|-------------|-------------|-------------|
| `ShoppingCartRestClient` | cart-microservice | `/cart-microservice/shoppingCart/productsInCart`, `/cart-microservice/shoppingCart/clearCart` |
| `ProductCatalogRestClient` | products-microservice | `/products-microservice/product/{asin}` |

## バッチ処理・スケジューラー

本システムにはバッチ処理やスケジューラー（`@Scheduled`）は存在しない。

## イベントリスナー

本システムにはメッセージリスナーやイベントハンドラーは存在しない。

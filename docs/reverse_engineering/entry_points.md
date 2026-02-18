# エントリーポイント一覧

## 概要

本ドキュメントは、yugastore-javaの全エントリーポイント（コントローラー、ルーティング定義）を網羅的に記録したものである。

## コントローラー一覧

### api-gateway-microservice

#### ProductCatalogController

- クラス: `com.yugabyte.app.yugastore.controller.ProductCatalogController`
- アノテーション: `@RestController`

| HTTPメソッド | URI | メソッド名 | 概要 |
|-------------|-----|-----------|------|
| GET | `/product/{asin}` | `getProductDetails` | 商品詳細取得 |
| GET | `/products` | `getProducts` | 商品一覧取得（ページネーション） |
| GET | `/products/category/{category}` | `getProductsByCategory` | カテゴリ別商品取得 |

#### ShoppingCartController

- クラス: `com.yugabyte.app.yugastore.controller.ShoppingCartController`
- アノテーション: `@RestController`

| HTTPメソッド | URI | メソッド名 | 概要 |
|-------------|-----|-----------|------|
| POST | `/shoppingCart` | `getCart` | カート内容取得 |
| POST | `/shoppingCart/addProduct` | `addProductToCart` | 商品をカートに追加 |
| POST | `/shoppingCart/removeProduct` | `removeProductFromCart` | 商品をカートから削除 |
| POST | `/shoppingCart/checkout` | `checkout` | チェックアウト処理 |

**ベースパス:** `/api/v1`（`CustomRestMvcConfiguration`で設定）

### products-microservice

#### ProductCatalogController

- クラス: `com.yugabyte.app.yugastore.controller.ProductCatalogController`
- アノテーション: `@RestController`

| HTTPメソッド | URI | メソッド名 | 概要 |
|-------------|-----|-----------|------|
| GET | `/products-microservice/product/{asin}` | `getProductDetails` | 商品詳細取得 |
| GET | `/products-microservice/products` | `getProducts` | 商品一覧取得（ページネーション） |
| GET | `/products-microservice/products/category/{category}` | `getProductsByCategory` | カテゴリ別商品取得 |

#### ProductMetadataRestRepo

- クラス: `com.yugabyte.app.yugastore.repo.rest.ProductMetadataRestRepo`
- アノテーション: `@RestController`

| HTTPメソッド | URI | メソッド名 | 概要 |
|-------------|-----|-----------|------|
| GET | `/products-microservice/product/{asin}/related` | `getRelatedProducts` | 関連商品取得（also_bought） |

### cart-microservice

#### ShoppingCartController

- クラス: `com.yugabyte.app.yugastore.cart.controller.ShoppingCartController`
- アノテーション: `@RestController`

| HTTPメソッド | URI | メソッド名 | 概要 |
|-------------|-----|-----------|------|
| GET | `/cart-microservice/shoppingCart/addProduct` | `addProductToCart` | 商品をカートに追加 |
| GET | `/cart-microservice/shoppingCart/removeProduct` | `removeProductFromCart` | 商品をカートから削除 |
| POST | `/cart-microservice/shoppingCart` | `getProductsInCart` | カート内容取得 |
| POST | `/cart-microservice/shoppingCart/clearCart` | `clearCart` | カートクリア |

### checkout-microservice

#### CheckoutController

- クラス: `com.yugabyte.app.yugastore.cronoscheckoutapi.controller.CheckoutController`
- アノテーション: `@RestController`

| HTTPメソッド | URI | メソッド名 | 概要 |
|-------------|-----|-----------|------|
| POST | `/checkout-microservice/shoppingCart/checkout` | `checkout` | チェックアウト処理実行 |

### login-microservice

#### UserController

- クラス: `com.yugabyte.app.yugastore.web.UserController`
- アノテーション: `@Controller`

| HTTPメソッド | URI | メソッド名 | 概要 |
|-------------|-----|-----------|------|
| GET | `/registration` | `registration` | ユーザー登録画面表示 |
| POST | `/registration` | `registration` | ユーザー登録処理 |
| GET | `/login` | `login` | ログイン画面表示 |
| GET | `/` , `/welcome` | `welcome` | ウェルカム画面表示 |

### react-ui

#### CronosProductsController

- クラス: `com.yugabyte.yugastore.ui.controller.CronosProductsController`
- アノテーション: `@RestController`

| HTTPメソッド | URI | メソッド名 | 概要 |
|-------------|-----|-----------|------|
| GET | `/products` | `getProducts` | 商品一覧取得（UIプロキシ） |
| GET | `/products/category/{category}` | `getProductsByCategory` | カテゴリ別商品取得（UIプロキシ） |
| GET | `/products/details` | `getProductDetails` | 商品詳細取得（UIプロキシ） |
| POST | `/cart/add` | `addProductToCart` | カートに追加（UIプロキシ） |
| POST | `/cart/get` | `getCart` | カート内容取得（UIプロキシ） |
| POST | `/cart/checkout` | `checkout` | チェックアウト（UIプロキシ） |
| POST | `/cart/remove` | `removeProductFromCart` | カートから削除（UIプロキシ） |
| POST | `/cart/getCart` | `showCart` | カート表示（UIプロキシ） |

## Reactフロントエンドルーティング

### React Router定義（App/index.js）

| パス | コンポーネント | 概要 |
|-----|-------------|------|
| `/` | `Home` | ホームページ（カテゴリ別ベストセラー表示） |
| `/cart` | `Cart` | ショッピングカート画面 |
| `/Music` | `Products` | Music カテゴリ商品一覧 |
| `/Books` | `Products` | Books カテゴリ商品一覧 |
| `/Beauty` | `Products` | Beauty カテゴリ商品一覧 |
| `/Electronics` | `Products` | Electronics カテゴリ商品一覧 |
| `/:category` | `Products` | 動的カテゴリ商品一覧 |
| `/sort/:query` | `Products` | ソート済み商品一覧 |
| `/item/:id` | `ShowProduct` | 商品詳細ページ |

**使用ライブラリ:** React Router DOM v4.2.2（`<Switch>` / `<Route>` パターン）

## Feignクライアント一覧

### api-gateway-microservice

| クライアント | サービス名 | メソッド |
|------------|-----------|---------|
| `ProductCatalogRestClient` | `products-microservice` | `getProductDetails`, `getProducts`, `getProductsByCategory` |
| `ShoppingCartRestClient` | `cart-microservice` | `addProductToCart`, `removeProductFromCart`, `getProductsInCart` |
| `CheckoutRestClient` | `checkout-microservice` | `checkout` |

### checkout-microservice

| クライアント | サービス名 | メソッド |
|------------|-----------|---------|
| `ProductCatalogRestClient` | `products-microservice` | `getProductDetails` |
| `ShoppingCartRestClient` | `cart-microservice` | `getProductsInCart`, `clearCart` |

## バッチ処理・スケジューラー

コード内に `@Scheduled` アノテーションは確認されなかった。バッチ処理やスケジューラーは存在しない。

## イベント駆動処理

メッセージリスナーやイベントハンドラーは確認されなかった。全てのサービス間通信は同期的なHTTP/RESTで行われている。

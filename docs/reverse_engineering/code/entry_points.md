# エントリーポイント一覧

## 概要

本ドキュメントは、yugastore-javaの全エントリーポイント（コントローラー、ルーティング定義）を一覧化したものである。

## バックエンド エントリーポイント

### 1. React UIサービス（react-ui、ポート8080）

**コントローラー**: `com.yugabyte.yugastore.ui.controller.CronosProductsController`

| HTTPメソッド | URI | 概要 | 委譲先 |
|-------------|-----|------|--------|
| GET | `/products` | ホームページ商品一覧取得（limit=10, offset=0固定） | DashboardRestConsumer → APIゲートウェイ |
| GET | `/products/category/{category}` | カテゴリ別商品一覧取得 | DashboardRestConsumer → APIゲートウェイ |
| GET | `/products/details?asin={asin}` | 商品詳細取得 | DashboardRestConsumer → APIゲートウェイ |
| POST | `/cart/add?asin={asin}` | カートに商品追加 | DashboardRestConsumer → APIゲートウェイ |
| POST | `/cart/get` | カート内容取得 | DashboardRestConsumer → APIゲートウェイ |
| POST | `/cart/checkout` | チェックアウト実行 | DashboardRestConsumer → APIゲートウェイ |
| POST | `/cart/remove?asin={asin}` | カートから商品削除 | DashboardRestConsumer → APIゲートウェイ |
| POST | `/cart/getCart` | カート取得（別エンドポイント） | DashboardRestConsumer → APIゲートウェイ |

**通信方式**: `RestTemplate`でAPIゲートウェイ（デフォルト`http://localhost:8081/api/v1`）にHTTPリクエスト転送

### 2. APIゲートウェイ（api-gateway-microservice、ポート8081）

**コントローラー①**: `com.yugabyte.app.yugastore.controller.ProductCatalogController`

| HTTPメソッド | URI | 概要 | 委譲先 |
|-------------|-----|------|--------|
| GET | `/api/v1/product/{asin}` | 商品詳細取得 | ProductCatalogService → Feign → products-microservice |
| GET | `/api/v1/products` | 商品一覧取得（limit, offset） | ProductCatalogService → Feign → products-microservice |
| GET | `/api/v1/products/category/{category}` | カテゴリ別商品一覧取得 | ProductCatalogService → Feign → products-microservice |

**コントローラー②**: `com.yugabyte.app.yugastore.controller.ShoppingCartController`

| HTTPメソッド | URI | 概要 | 委譲先 |
|-------------|-----|------|--------|
| POST | `/api/v1/shoppingCart` | カート内容取得 | ShoppingCartService → Feign → cart-microservice |
| POST | `/api/v1/shoppingCart/addProduct` | カートに商品追加 | ShoppingCartService → Feign → cart-microservice |
| POST | `/api/v1/shoppingCart/removeProduct` | カートから商品削除 | ShoppingCartService → Feign → cart-microservice |
| POST | `/api/v1/shoppingCart/checkout` | チェックアウト実行 | CheckoutService → Feign → checkout-microservice |

### 3. 商品マイクロサービス（products-microservice、ポート8082）

**コントローラー**: `com.yugabyte.app.yugastore.controller.ProductCatalogController`

| HTTPメソッド | URI | 概要 | データソース |
|-------------|-----|------|-------------|
| GET | `/products-microservice/product/{asin}` | 商品詳細取得 | YCQL cronos.products |
| GET | `/products-microservice/products` | 商品一覧取得（limit, offset） | YCQL cronos.product_rankings |
| GET | `/products-microservice/products/category/{category}` | カテゴリ別商品一覧取得 | YCQL cronos.product_rankings |

### 4. カートマイクロサービス（cart-microservice、ポート8083）

**コントローラー**: `com.yugabyte.app.yugastore.cart.controller.ShoppingCartController`

| HTTPメソッド | URI | 概要 | データソース |
|-------------|-----|------|-------------|
| GET | `/cart-microservice/shoppingCart/addProduct` | カートに商品追加 | YSQL shopping_cart |
| GET | `/cart-microservice/shoppingCart/productsInCart` | カート内商品一覧取得 | YSQL shopping_cart |
| GET | `/cart-microservice/shoppingCart/removeProduct` | カートから商品削除 | YSQL shopping_cart |
| GET | `/cart-microservice/shoppingCart/clearCart` | カート全削除 | YSQL shopping_cart |

**注記**: カートサービスの内部エンドポイントはGETメソッドだが、APIゲートウェイからはPOSTでアクセスされる。HTTPメソッドの不整合がある。

### 5. ログインマイクロサービス（login-microservice、ポート8085）

**コントローラー**: `com.yugabyte.app.yugastore.web.UserController`

| HTTPメソッド | URI | 概要 | 備考 |
|-------------|-----|------|------|
| GET | `/registration` | ユーザー登録フォーム表示 | Thymeleafビュー |
| POST | `/registration` | ユーザー登録処理 | バリデーション付き |
| GET | `/login` | ログインフォーム表示 | Spring Securityフォーム |
| GET | `/` または `/welcome` | ウェルカムページ表示 | 認証済みユーザー名表示 |

### 6. チェックアウトマイクロサービス（checkout-microservice、ポート8086）

**コントローラー**: `com.yugabyte.app.yugastore.cronoscheckoutapi.controller.CheckoutController`

| HTTPメソッド | URI | 概要 | データソース |
|-------------|-----|------|-------------|
| POST | `/checkout-microservice/shoppingCart/checkout` | チェックアウト実行 | YCQL cronos.orders |

## フロントエンド ルーティング（React）

**ファイル**: `react-ui/frontend/src/components/App/index.js`

| パス | コンポーネント | 概要 |
|-----|--------------|------|
| `/` | `Home` | ホームページ（Books, Music, Beauty, Electronicsの各カテゴリ商品表示） |
| `/cart` | `Cart` | カート画面 |
| `/Music` | `Products` | Musicカテゴリ商品一覧 |
| `/Books` | `Products` | Booksカテゴリ商品一覧 |
| `/Beauty` | `Products` | Beautyカテゴリ商品一覧 |
| `/Electronics` | `Products` | Electronicsカテゴリ商品一覧 |
| `/:category` | `Products` | 任意のカテゴリ商品一覧 |
| `/sort/:query` | `Products` | ソート済み商品一覧 |
| `/item/:id` | `ShowProduct` | 商品詳細画面 |

**共通レイアウト**:
- `Navbar` - ナビゲーションバー（カート数量表示）
- `Subscribe` - サブスクリプションセクション
- `Footer` - フッター

## バッチ処理・スケジューラー

**該当なし** - 本システムにはバッチ処理やスケジューラーは存在しない。

## イベントハンドラー・メッセージリスナー

**該当なし** - 本システムにはメッセージキューやイベント駆動処理は存在しない。

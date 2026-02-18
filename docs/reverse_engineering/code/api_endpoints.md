# API仕様・エンドポイント一覧

## 概要

本ドキュメントは、yugastore-javaの全APIエンドポイントを網羅的に記録したものである。

## API構成概要

リクエストフロー:
```
ブラウザ → react-ui(:8080) → api-gateway(:8081) → 各マイクロサービス
```

- react-ui: ブラウザからのリクエストを受け、api-gatewayにプロキシする
- api-gateway: `/api/v1` プレフィックスを付与し、Feign経由で各サービスにルーティングする
- 各マイクロサービス: 実際のビジネスロジックを実行する

## react-ui エンドポイント（ブラウザ向け）

**ベースURL:** `http://localhost:8080`
**コントローラー:** `CronosProductsController`

| HTTPメソッド | URI | 概要 | パラメータ | レスポンス形式 | 認証 |
|-------------|-----|------|----------|-------------|------|
| GET | `/products` | 商品一覧取得 | `limit` (int), `offset` (int) | JSON (商品配列) | 不要 |
| GET | `/products/category/{category}` | カテゴリ別商品取得 | `category` (パス), `limit` (int), `offset` (int) | JSON (商品配列) | 不要 |
| GET | `/products/details` | 商品詳細取得 | `asin` (クエリ) | JSON (商品オブジェクト) | 不要 |
| POST | `/cart/add` | カートに商品追加 | `asin` (クエリ) | JSON (カート状態) | 不要 |
| POST | `/cart/get` | カート内容取得 | なし | JSON (カート内容) | 不要 |
| POST | `/cart/checkout` | チェックアウト | なし | JSON (注文結果) | 不要 |
| POST | `/cart/remove` | カートから商品削除 | `asin` (クエリ) | JSON (カート状態) | 不要 |
| POST | `/cart/getCart` | カート表示 | なし | JSON (カート内容) | 不要 |

## api-gateway-microservice エンドポイント

**ベースURL:** `http://localhost:8081/api/v1`
**ベースパス設定:** `CustomRestMvcConfiguration` により `/api/v1` が設定

### 商品API（ProductCatalogController）

| HTTPメソッド | URI | 概要 | パラメータ | レスポンス | 転送先 |
|-------------|-----|------|----------|----------|--------|
| GET | `/api/v1/product/{asin}` | 商品詳細取得 | `asin` (パス変数) | `ResponseEntity<ProductMetadata>` | products-microservice |
| GET | `/api/v1/products` | 商品一覧取得 | `limit` (int), `offset` (int) | `ResponseEntity<List<ProductMetadata>>` | products-microservice |
| GET | `/api/v1/products/category/{category}` | カテゴリ別商品取得 | `category` (パス変数), `limit` (int), `offset` (int) | `ResponseEntity<List<ProductRanking>>` | products-microservice |

### カート・チェックアウトAPI（ShoppingCartController）

| HTTPメソッド | URI | 概要 | パラメータ | レスポンス | 転送先 |
|-------------|-----|------|----------|----------|--------|
| POST | `/api/v1/shoppingCart` | カート内容取得 | なし | `ResponseEntity<String>` | cart-microservice |
| POST | `/api/v1/shoppingCart/addProduct` | カートに商品追加 | `asin` (フォーム) | `ResponseEntity<String>` | cart-microservice |
| POST | `/api/v1/shoppingCart/removeProduct` | カートから商品削除 | `asin` (フォーム) | `ResponseEntity<String>` | cart-microservice |
| POST | `/api/v1/shoppingCart/checkout` | チェックアウト | なし | `ResponseEntity<String>` | checkout-microservice |

## products-microservice エンドポイント

**ベースURL:** `http://localhost:8082`
**コントローラー:** `ProductCatalogController`, `ProductMetadataRestRepo`

| HTTPメソッド | URI | 概要 | パラメータ | レスポンス | DBアクセス |
|-------------|-----|------|----------|----------|-----------|
| GET | `/products-microservice/product/{asin}` | 商品詳細取得 | `asin` (パス変数) | `ResponseEntity<ProductMetadata>` | YCQL: products |
| GET | `/products-microservice/products` | 商品一覧取得 | `limit` (int), `offset` (int) | `ResponseEntity<List<ProductMetadata>>` | YCQL: products |
| GET | `/products-microservice/products/category/{category}` | カテゴリ別商品取得 | `category` (パス変数), `limit` (int, default=24), `offset` (int, default=0) | `ResponseEntity<List<ProductRanking>>` | YCQL: product_rankings |
| GET | `/products-microservice/product/{asin}/related` | 関連商品取得 | `asin` (パス変数) | `ResponseEntity<List<ProductMetadata>>` | YCQL: products |

### クエリ詳細

**商品一覧取得:**
```sql
SELECT * FROM cronos.products LIMIT ? OFFSET ?
```

**カテゴリ別商品取得:**
```java
productRankingRepository.findByKeyCategory(category)
```

**関連商品取得:**
```java
productService.findById(asin) → product.getAlso_bought() → 各ASINで findById を繰り返し
```

## cart-microservice エンドポイント

**ベースURL:** `http://localhost:8083`
**コントローラー:** `ShoppingCartController`

| HTTPメソッド | URI | 概要 | パラメータ | レスポンス | DBアクセス |
|-------------|-----|------|----------|----------|-----------|
| GET | `/cart-microservice/shoppingCart/addProduct` | カートに商品追加 | `asin` (クエリ) | `Map<String, Integer>` | YSQL: shopping_cart (INSERT/UPDATE) |
| GET | `/cart-microservice/shoppingCart/removeProduct` | カートから商品削除 | `asin` (クエリ) | `Map<String, Integer>` | YSQL: shopping_cart (DELETE) |
| POST | `/cart-microservice/shoppingCart` | カート内容取得 | なし | `Map<String, Integer>` | YSQL: shopping_cart (SELECT) |
| POST | `/cart-microservice/shoppingCart/clearCart` | カートクリア | なし | `Map<String, Integer>` | YSQL: shopping_cart (DELETE) |

### カート操作詳細

**商品追加ロジック:**
1. `findByUserIdAndAsin` で既存エントリを確認
2. 存在する場合: `updateQuantityForShoppingCart`（quantity + 1）
3. 存在しない場合: 新規 `ShoppingCart` エンティティを `save`

**カート内容取得:**
- `findProductsInCartByUserId` で全エントリを取得
- `Map<String(asin), Integer(quantity)>` 形式で返却

**備考:** ユーザーIDはセッションスコープで管理（`"anonymous"` をデフォルトとして使用）

## checkout-microservice エンドポイント

**ベースURL:** `http://localhost:8086`
**コントローラー:** `CheckoutController`

| HTTPメソッド | URI | 概要 | パラメータ | レスポンス | DBアクセス |
|-------------|-----|------|----------|----------|-----------|
| POST | `/checkout-microservice/shoppingCart/checkout` | チェックアウト処理 | なし | `CheckoutStatus` | YCQL: orders (INSERT), product_inventory (UPDATE) |

### チェックアウト処理フロー

1. `cart-microservice` からカート内容を取得（Feign）
2. 各商品の詳細を `products-microservice` から取得（Feign）
3. 在庫チェック（`product_inventory`テーブル）
4. 在庫不足の場合: `NotEnoughProductsInStockException` をスロー
5. 在庫更新: `product_inventory.quantity` を減算
6. 注文レコード作成: `orders`テーブルにINSERT
7. `cart-microservice` のカートをクリア（Feign）
8. `CheckoutStatus`（注文番号、注文詳細）を返却

## login-microservice エンドポイント

**ベースURL:** `http://localhost:8085`
**コントローラー:** `UserController`（`@Controller` - Thymeleafテンプレート使用）

| HTTPメソッド | URI | 概要 | パラメータ | レスポンス | 備考 |
|-------------|-----|------|----------|----------|------|
| GET | `/registration` | ユーザー登録画面表示 | なし | HTML (registration.html) | Thymeleaf |
| POST | `/registration` | ユーザー登録処理 | `User` (フォーム) | HTML (リダイレクト) | バリデーション付き |
| GET | `/login` | ログイン画面表示 | `error` (optional), `logout` (optional) | HTML (login.html) | Spring Security |
| GET | `/`, `/welcome` | ウェルカム画面表示 | なし | HTML (welcome.html) | Thymeleaf |

**備考:** login-microserviceは他のサービスとは独立しており、Eurekaにも登録されていない。REST APIではなくサーバーサイドレンダリング（Thymeleaf）を使用している。

## レスポンス形式

### 商品データ（ProductMetadata）

```json
{
  "id": {"asin": "B00000001"},
  "title": "商品タイトル",
  "description": "商品説明",
  "price": 19.99,
  "imUrl": "https://example.com/image.jpg",
  "also_bought": ["B00000002", "B00000003"],
  "also_viewed": ["B00000004"],
  "bought_together": ["B00000005"],
  "buy_after_viewing": ["B00000006"],
  "brand": "ブランド名",
  "categories": ["Books", "Fiction"],
  "num_reviews": 100,
  "num_stars": 450,
  "avg_stars": 4.5
}
```

### カート状態

```json
{
  "B00000001": 2,
  "B00000002": 1
}
```

### チェックアウト結果（CheckoutStatus）

```json
{
  "orderNumber": 12345,
  "orderDetails": "注文詳細テキスト"
}
```

## エラーハンドリング

明示的なグローバル例外ハンドラー（`@ControllerAdvice`）は実装されていない。各コントローラーでは以下の例外が発生する可能性がある:

| 例外 | 発生箇所 | 説明 |
|------|---------|------|
| `NotEnoughProductsInStockException` | checkout-microservice | 在庫不足時 |
| `UsernameNotFoundException` | login-microservice | ユーザー未検出時 |
| `FeignException` | api-gateway, checkout | サービス間通信失敗時 |

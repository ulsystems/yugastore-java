# API仕様書

## 概要

本ドキュメントは、yugastore-javaの全REST APIエンドポイントの詳細仕様を記録する。APIはマルチレイヤー構成であり、外部公開APIはAPIゲートウェイ（ポート8081）経由で提供される。React UIはフロントエンド用のプロキシエンドポイント（ポート8080）を提供する。

---

## 外部公開API（APIゲートウェイ: ポート8081）

### 商品カタログAPI

#### GET /api/v1/product/{asin}

**概要**: 指定ASINの商品詳細を取得する

**コントローラー**: `ProductCatalogController` (api-gateway-microservice)

| 項目 | 詳細 |
|------|------|
| HTTPメソッド | GET |
| URI | `/api/v1/product/{asin}` |
| 認証 | 不要 |
| Content-Type | application/json |

**パラメータ**:

| パラメータ | 種別 | 型 | 必須 | 説明 |
|----------|------|-----|------|------|
| asin | パス変数 | String | Yes | 商品識別子 |

**レスポンス**:

| ステータス | 説明 | ボディ |
|----------|------|--------|
| 200 OK | 成功 | ProductMetadata JSON |

**レスポンスボディ例**:
```json
{
  "asin": "B00123",
  "title": "商品名",
  "description": "商品説明",
  "price": 9.99,
  "imUrl": "https://...",
  "also_bought": ["B00456"],
  "also_viewed": ["B00789"],
  "bought_together": [],
  "buy_after_viewing": [],
  "brand": "ブランド名",
  "categories": ["カテゴリ1"],
  "num_reviews": 100,
  "num_stars": 400,
  "avg_stars": 4.0
}
```

**処理フロー**: API Gateway → (Feign) → products-microservice → YugabyteDB YCQL

---

#### GET /api/v1/products

**概要**: 商品一覧を取得する（ページング対応）

**コントローラー**: `ProductCatalogController` (api-gateway-microservice)

| 項目 | 詳細 |
|------|------|
| HTTPメソッド | GET |
| URI | `/api/v1/products` |
| 認証 | 不要 |
| Content-Type | application/json |

**パラメータ**:

| パラメータ | 種別 | 型 | 必須 | 説明 |
|----------|------|-----|------|------|
| limit | クエリ | int | Yes | 取得件数 |
| offset | クエリ | int | Yes | オフセット |

**レスポンス**:

| ステータス | 説明 | ボディ |
|----------|------|--------|
| 200 OK | 成功 | List\<ProductMetadata\> JSON |

**処理フロー**: API Gateway → (Feign) → products-microservice → YugabyteDB YCQL

**備考**: products-microserviceでは`Pageable`を使用してページング処理を行う。`CassandraPageRequest.first(limit)`で最初のページを取得する。

---

#### GET /api/v1/products/category/{category}

**概要**: 指定カテゴリの商品一覧を取得する（ランキング順）

**コントローラー**: `ProductCatalogController` (api-gateway-microservice)

| 項目 | 詳細 |
|------|------|
| HTTPメソッド | GET |
| URI | `/api/v1/products/category/{category}` |
| 認証 | 不要 |
| Content-Type | application/json |

**パラメータ**:

| パラメータ | 種別 | 型 | 必須 | 説明 |
|----------|------|-----|------|------|
| category | パス変数 | String | Yes | カテゴリ名 |
| limit | クエリ | int | Yes | 取得件数 |
| offset | クエリ | int | Yes | オフセット |

**レスポンス**:

| ステータス | 説明 | ボディ |
|----------|------|--------|
| 200 OK | 成功 | List\<ProductRanking\> JSON |

**処理フロー**: API Gateway → (Feign) → products-microservice → YugabyteDB YCQL (product_rankingsテーブル)

---

### ショッピングカートAPI

#### POST /api/v1/shoppingCart

**概要**: カート内の全商品と数量を取得する

**コントローラー**: `ShoppingCartController` (api-gateway-microservice)

| 項目 | 詳細 |
|------|------|
| HTTPメソッド | POST |
| URI | `/api/v1/shoppingCart` |
| 認証 | 不要 |
| Content-Type | application/json |

**パラメータ**: なし

**レスポンス**:

| ステータス | 説明 | ボディ |
|----------|------|--------|
| 200 OK | 成功 | Map\<String, Integer\> (asin → quantity) |
| 500 Internal Server Error | カート取得失敗 | null |

**備考**: ユーザーIDは`"u1001"`にハードコードされている。

**処理フロー**: API Gateway → (Feign) → cart-microservice → YugabyteDB YSQL

---

#### POST /api/v1/shoppingCart/addProduct

**概要**: カートに商品を追加する

**コントローラー**: `ShoppingCartController` (api-gateway-microservice)

| 項目 | 詳細 |
|------|------|
| HTTPメソッド | POST |
| URI | `/api/v1/shoppingCart/addProduct` |
| 認証 | 不要 |
| Content-Type | application/json |

**パラメータ**:

| パラメータ | 種別 | 型 | 必須 | 説明 |
|----------|------|-----|------|------|
| asin | フォームパラメータ | String | Yes | 商品識別子 |

**レスポンス**:

| ステータス | 説明 | ボディ |
|----------|------|--------|
| 200 OK | 成功 | String ("Added to Cart") |

**処理フロー**: API Gateway → (Feign) → cart-microservice → YugabyteDB YSQL

**ビジネスロジック**: 同一商品が既にカートにある場合はquantityを+1、なければ新規追加（quantity=1）。

---

#### POST /api/v1/shoppingCart/removeProduct

**概要**: カートから商品を削除する

**コントローラー**: `ShoppingCartController` (api-gateway-microservice)

| 項目 | 詳細 |
|------|------|
| HTTPメソッド | POST |
| URI | `/api/v1/shoppingCart/removeProduct` |
| 認証 | 不要 |
| Content-Type | application/json |

**パラメータ**:

| パラメータ | 種別 | 型 | 必須 | 説明 |
|----------|------|-----|------|------|
| asin | フォームパラメータ | String | Yes | 商品識別子 |

**レスポンス**:

| ステータス | 説明 | ボディ |
|----------|------|--------|
| 200 OK | 成功 | String ("Removed from Cart") |

**処理フロー**: API Gateway → (Feign) → cart-microservice → YugabyteDB YSQL

---

#### POST /api/v1/shoppingCart/checkout

**概要**: カート内商品のチェックアウト（注文確定）を実行する

**コントローラー**: `ShoppingCartController` (api-gateway-microservice)

| 項目 | 詳細 |
|------|------|
| HTTPメソッド | POST |
| URI | `/api/v1/shoppingCart/checkout` |
| 認証 | 不要 |
| Content-Type | application/json |

**パラメータ**: なし

**レスポンス**:

| ステータス | 説明 | ボディ |
|----------|------|--------|
| 200 OK | 成功 | CheckoutStatus JSON |
| 500 Internal Server Error | 在庫不足等 | CheckoutStatus JSON (status="FAILURE") |

**レスポンスボディ例**:
```json
{
  "status": "SUCCESS",
  "orderNumber": "uuid-string",
  "orderDetails": "Customer bought these Items: ..."
}
```

**処理フロー**: API Gateway → (Feign) → checkout-microservice → {cart-microservice, products-microservice, YugabyteDB YCQL}

---

## 内部API（マイクロサービス間通信）

### products-microservice (ポート8082)

| HTTPメソッド | URI | 概要 | 呼び出し元 |
|------------|-----|------|----------|
| GET | `/products-microservice/product/{asin}` | 商品詳細取得 | api-gateway, checkout |
| GET | `/products-microservice/products?limit=&offset=` | 商品一覧取得 | api-gateway |
| GET | `/products-microservice/products/category/{category}?limit=&offset=` | カテゴリ別商品取得 | api-gateway |

### cart-microservice (ポート8083)

| HTTPメソッド | URI | 概要 | 呼び出し元 |
|------------|-----|------|----------|
| GET | `/cart-microservice/shoppingCart/addProduct?userid=&asin=` | カート追加 | api-gateway |
| GET | `/cart-microservice/shoppingCart/productsInCart?userid=` | カート内商品取得 | api-gateway, checkout |
| GET | `/cart-microservice/shoppingCart/removeProduct?userid=&asin=` | カート商品削除 | api-gateway |
| GET | `/cart-microservice/shoppingCart/clearCart?userid=` | カートクリア | checkout |

**備考**: カートサービスの内部APIはすべてGETメソッドで実装されている。状態変更を伴う操作（追加・削除・クリア）もGETメソッドであり、RESTの原則に反している。

### checkout-microservice (ポート8086)

| HTTPメソッド | URI | 概要 | 呼び出し元 |
|------------|-----|------|----------|
| POST | `/checkout-microservice/shoppingCart/checkout` | チェックアウト実行 | api-gateway |

---

## フロントエンドプロキシAPI（React UI: ポート8080）

React UIのSpring Boot側コントローラー（`CronosProductsController`）が提供するエンドポイント。ReactフロントエンドからAPIゲートウェイへの橋渡しを行う。

| HTTPメソッド | URI | 概要 | 転送先 |
|------------|-----|------|--------|
| GET | `/products` | ホームページ商品取得 (limit=10, offset=0) | API GW `/api/v1/products` |
| GET | `/products/category/{category}?limit=&offset=` | カテゴリ別商品取得 | API GW `/api/v1/products/category/{category}` |
| GET | `/products/details?asin=` | 商品詳細取得 | API GW `/api/v1/product/{asin}` |
| POST | `/cart/add?asin=` | カート追加 | API GW `/api/v1/shoppingCart/addProduct` |
| POST | `/cart/get` | カート取得 | API GW `/api/v1/shoppingCart` |
| POST | `/cart/checkout` | チェックアウト | API GW `/api/v1/shoppingCart/checkout` |
| POST | `/cart/remove?asin=` | カート商品削除 | API GW `/api/v1/shoppingCart/removeProduct` |
| POST | `/cart/getCart` | カート取得 | API GW `/api/v1/shoppingCart` |
| GET | `/hello` | ヘルスチェック | - (直接"hello world"を返す) |

---

## ログインAPI（login-microservice: ポート8085）

**備考**: ログインサービスはREST APIではなく、Spring MVC（JSPビュー）ベースのWebアプリケーションである。

| HTTPメソッド | URI | 概要 | 戻り値 |
|------------|-----|------|--------|
| GET | `/registration` | ユーザー登録画面表示 | registration.jsp |
| POST | `/registration` | ユーザー登録処理 | リダイレクト → `/login` |
| GET | `/login` | ログイン画面表示 | login.jsp |
| GET | `/`, `/welcome` | ウェルカムページ | リダイレクト → `yugastore.redirect.url` |

**備考**: ログインサービスは他のマイクロサービスと統合されていない。APIゲートウェイからの呼び出しは存在しない。

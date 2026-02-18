# API仕様書

## 概要

yugastore-javaのREST APIは、3層構造で提供される：
1. **React UIサービス（:8080）**: フロントエンド向けBFF（Backend For Frontend）
2. **APIゲートウェイ（:8081）**: サービス集約・ルーティング
3. **各マイクロサービス**: 実際のビジネスロジック実行

## API一覧

### React UI BFF API（ポート: 8080）

フロントエンドのReact SPAから直接呼び出されるエンドポイント。内部的にAPIゲートウェイへRestTemplateで転送する。

| HTTPメソッド | URI | 概要 | リクエストパラメータ | レスポンス | 認証 |
|-------------|-----|------|-------------------|----------|------|
| GET | `/products` | ホームページ商品一覧 | なし（limit=10, offset=0固定） | 商品JSON配列 | 不要 |
| GET | `/products/category/{category}` | カテゴリ別商品一覧 | `limit` (int), `offset` (int) | 商品JSON配列 | 不要 |
| GET | `/products/details` | 商品詳細 | `asin` (String) | 商品JSONオブジェクト | 不要 |
| POST | `/cart/add` | カート追加 | `asin` (String) | カート内容JSON | 不要 |
| POST | `/cart/get` | カート取得 | なし | カート内容JSON | 不要 |
| POST | `/cart/checkout` | チェックアウト | なし | 注文結果JSON | 不要 |
| POST | `/cart/remove` | カートから削除 | `asin` (String) | カート内容JSON | 不要 |
| POST | `/cart/getCart` | カート取得（別経路） | なし | カート内容JSON | 不要 |

---

### APIゲートウェイ API（ポート: 8081）

#### 商品カタログAPI

**ベースパス**: `/api/v1`

| HTTPメソッド | URI | 概要 | リクエストパラメータ | レスポンス | 委譲先 |
|-------------|-----|------|-------------------|----------|--------|
| GET | `/api/v1/product/{asin}` | 商品詳細取得 | `asin` (パスパラメータ) | 商品JSON | products-microservice |
| GET | `/api/v1/products` | 商品一覧取得 | `limit` (int), `offset` (int) | 商品JSON配列 | products-microservice |
| GET | `/api/v1/products/category/{category}` | カテゴリ別商品一覧 | `category` (パスパラメータ), `limit` (int), `offset` (int) | 商品JSON配列 | products-microservice |

#### ショッピングカートAPI

| HTTPメソッド | URI | 概要 | リクエストパラメータ | レスポンス | 委譲先 |
|-------------|-----|------|-------------------|----------|--------|
| POST | `/api/v1/shoppingCart` | カート内容取得 | なし（userId=u1001固定） | カート内容JSON | cart-microservice |
| POST | `/api/v1/shoppingCart/addProduct` | カート追加 | `asin` (フォームパラメータ) | カート内容JSON | cart-microservice |
| POST | `/api/v1/shoppingCart/removeProduct` | カート削除 | `asin` (フォームパラメータ) | カート内容JSON | cart-microservice |
| POST | `/api/v1/shoppingCart/checkout` | チェックアウト | なし（userId=u1001固定） | 注文結果JSON | checkout-microservice |

---

### 商品マイクロサービス API（ポート: 8082）

**内部サービス**（APIゲートウェイ経由でのみアクセス）

| HTTPメソッド | URI | 概要 | パラメータ | データソース |
|-------------|-----|------|-----------|-------------|
| GET | `/products-microservice/product/{asin}` | 商品詳細取得 | `asin` (パス) | cronos.products |
| GET | `/products-microservice/products` | 商品一覧取得 | `limit` (int), `offset` (int) | cronos.product_rankings → cronos.products |
| GET | `/products-microservice/products/category/{category}` | カテゴリ別商品一覧 | `category` (パス), `limit` (int), `offset` (int) | cronos.product_rankings → cronos.products |

**商品一覧取得の処理フロー**:
1. `product_rankings`テーブルからカテゴリ別またはデフォルトランキングを取得
2. 各ランキングエントリの`asin`を使って`products`テーブルから詳細情報を取得
3. 結合した商品情報をJSON配列で返却

---

### カートマイクロサービス API（ポート: 8083）

**内部サービス**（APIゲートウェイ経由でのみアクセス）

| HTTPメソッド | URI | 概要 | パラメータ | データソース |
|-------------|-----|------|-----------|-------------|
| GET | `/cart-microservice/shoppingCart/addProduct` | カート追加 | `userId` (String), `asin` (String) | shopping_cart (YSQL) |
| GET | `/cart-microservice/shoppingCart/productsInCart` | カート内容取得 | `userId` (String) | shopping_cart (YSQL) |
| GET | `/cart-microservice/shoppingCart/removeProduct` | カート削除 | `userId` (String), `asin` (String) | shopping_cart (YSQL) |
| GET | `/cart-microservice/shoppingCart/clearCart` | カート全削除 | `userId` (String) | shopping_cart (YSQL) |

**レスポンス形式**: カート内容は `Map<String, Integer>`（asin → quantity）の形式でJSONとして返却

**注意**: 内部APIは全てGETメソッドだが、APIゲートウェイからはPOSTで呼び出される。HTTPメソッドの不整合がある。

---

### チェックアウトマイクロサービス API（ポート: 8086）

**内部サービス**（APIゲートウェイ経由でのみアクセス）

| HTTPメソッド | URI | 概要 | パラメータ | データソース |
|-------------|-----|------|-----------|-------------|
| POST | `/checkout-microservice/shoppingCart/checkout` | チェックアウト実行 | `userId` (String) | cronos.orders (YCQL) |

**チェックアウト処理フロー**:
1. カートサービスから現在のカート内容を取得
2. 商品サービスから各商品の詳細情報を取得
3. 注文レコードを`cronos.orders`テーブルに保存
4. カートサービスのclearCartを呼び出してカートを空にする
5. 注文番号と注文詳細を返却

---

### ログインマイクロサービス API（ポート: 8085）

**独立サービス**（他のマイクロサービスとの連携なし）

| HTTPメソッド | URI | 概要 | パラメータ | ビュー |
|-------------|-----|------|-----------|--------|
| GET | `/registration` | 登録フォーム表示 | なし | registration (Thymeleaf) |
| POST | `/registration` | ユーザー登録処理 | `username`, `password`, `passwordConfirm` | registration → redirect:/welcome |
| GET | `/login` | ログインフォーム表示 | なし | login (Thymeleaf) |
| GET | `/` or `/welcome` | ウェルカムページ | なし | welcome (Thymeleaf) |

**注意**: ログイン機能は独立しており、商品閲覧やカート機能との認証統合は実装されていない。

---

## レスポンス形式サンプル

### 商品一覧レスポンス（例）
```json
[
  {
    "id": {"asin": "B00001P4ZH"},
    "title": "商品タイトル",
    "description": "商品説明",
    "price": "9.99",
    "imUrl": "https://example.com/image.jpg",
    "category": "Books",
    "num_stars": 150,
    "num_reviews": 50,
    "avg_stars": 3.0
  }
]
```

### カート内容レスポンス（例）
```json
{
  "B00001P4ZH": 2,
  "B00002ABCD": 1
}
```

### チェックアウトレスポンス（例）
```json
{
  "orderNumber": "注文ID",
  "orderDetails": "注文詳細テキスト"
}
```

## API設計上の課題

1. **認証なし**: ほぼ全てのAPIに認証が不要。ログインサービスは独立しており、他サービスと統合されていない
2. **ユーザーIDハードコード**: カートおよびチェックアウトAPIで`userId="u1001"`がハードコードされている
3. **HTTPメソッド不整合**: カートサービスの内部APIはGETメソッドだが、状態変更操作（追加・削除）を行う
4. **RESTful設計の不備**: カート操作がPOSTのみで、GET/PUT/DELETEの適切な使い分けがない
5. **エラーハンドリング未実装**: 全般的にエラーレスポンスの定義がない
6. **OpenAPI/Swagger未導入**: API仕様の自動生成がない

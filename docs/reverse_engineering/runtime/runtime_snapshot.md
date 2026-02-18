# 実行時スナップショット

## 概要

本ドキュメントは、yugastore-javaの実行時の動作をコード解析から推定したものである。実際のアクセスログは利用できないため、コントローラーのアノテーションおよびReactフロントエンドのAPI呼び出しパターンから、実際の利用パターンを推定している。

## エンドポイント利用頻度推定

### 高頻度エンドポイント

| 優先度 | エンドポイント | 推定頻度 | 根拠 |
|--------|-------------|---------|------|
| 1 | `GET /products` | 高 | ホームページ読み込み時に呼び出される |
| 2 | `GET /products/category/{category}` | 高 | ホームページで4カテゴリ分、カテゴリページで1回 |
| 3 | `POST /cart/get` | 高 | ページ読み込みごとにApp.componentDidMount()で呼び出し |
| 4 | `GET /products/details` | 中〜高 | 商品詳細ページ、カートページで商品詳細取得 |

### 中頻度エンドポイント

| 優先度 | エンドポイント | 推定頻度 | 根拠 |
|--------|-------------|---------|------|
| 5 | `POST /cart/add` | 中 | ユーザーがカートに追加するたびに呼び出し |
| 6 | `POST /cart/remove` | 低〜中 | カートページからの商品削除時 |

### 低頻度エンドポイント

| 優先度 | エンドポイント | 推定頻度 | 根拠 |
|--------|-------------|---------|------|
| 7 | `POST /cart/checkout` | 低 | 購入完了時のみ |
| 8 | `POST /cart/getCart` | 低 | カート表示用（/cart/getと類似機能） |

## ページ別API呼び出しパターン

### ホームページ（/）

```
1. POST /cart/get                      ← App.componentDidMount()
2. GET /products/category/Books?limit=4&offset=0    ← Home.render() 内 Products
3. GET /products/category/Music?limit=4&offset=0    ← Home.render() 内 Products
4. GET /products/category/Beauty?limit=4&offset=0   ← Home.render() 内 Products
5. GET /products/category/Electronics?limit=4&offset=0 ← Home.render() 内 Products
```

**合計:** 5 API呼び出し/ページロード

### カテゴリページ（/Books, /Music等）

```
1. POST /cart/get                      ← App.componentDidMount()（初回のみ）
2. GET /products/category/{category}?limit=12&offset=0 ← Products.componentDidMount()
```

**合計:** 1〜2 API呼び出し/ページロード

### 商品詳細ページ（/item/:id）

```
1. POST /cart/get                      ← App.componentDidMount()（初回のみ）
2. GET /products/details?asin={id}     ← ShowProduct.fetchProductDetails()
3. GET /products/details?asin={also_bought[0]}  ← ShowProduct.fetchProductAlsoBought()
4. GET /products/details?asin={also_bought[1]}  ← （最大4件）
5. GET /products/details?asin={also_bought[2]}
6. GET /products/details?asin={also_bought[3]}
```

**合計:** 2〜6 API呼び出し/ページロード

### カートページ（/cart）

```
1. POST /cart/get                      ← App.componentDidMount()
2. GET /products/details?asin={item1}  ← Cart.fetchProductDetails()
3. GET /products/details?asin={item2}  ← （カート内商品数分繰り返し）
...
```

**合計:** 1 + N API呼び出し/ページロード（N = カート内商品数）

### チェックアウト処理

```
1. POST /cart/checkout                 ← Cart.submitCheckout()
2. POST /cart/get                      ← Cart → App.fetchCart()（カート再取得）
```

**合計:** 2 API呼び出し

## サービス間通信パターン

### 商品一覧表示（ブラウザ → DB）

```
ブラウザ
  → react-ui (GET /products/category/{category})
    → DashboardRestConsumer.getProductsByCategory()
      → api-gateway (GET /api/v1/products/category/{category})
        → ProductCatalogController → ProductCatalogRestClient (Feign)
          → products-microservice (GET /products-microservice/products/category/{category})
            → ProductRankingServiceImpl → ProductRankingRepository
              → YugabyteDB YCQL (SELECT FROM product_rankings)
```

**ホップ数:** 4（ブラウザ → react-ui → api-gateway → products → DB）

### カート追加（ブラウザ → DB）

```
ブラウザ
  → react-ui (POST /cart/add?asin={asin})
    → DashboardRestConsumer.addProductToCart()
      → api-gateway (POST /api/v1/shoppingCart/addProduct)
        → ShoppingCartController → ShoppingCartRestClient (Feign)
          → cart-microservice (GET /cart-microservice/shoppingCart/addProduct)
            → ShoppingCartImpl.addProductToShoppingCart()
              → YugabyteDB YSQL (INSERT/UPDATE shopping_cart)
```

**ホップ数:** 4（ブラウザ → react-ui → api-gateway → cart → DB）

### チェックアウト（ブラウザ → 複数サービス → DB）

```
ブラウザ
  → react-ui (POST /cart/checkout)
    → api-gateway (POST /api/v1/shoppingCart/checkout)
      → CheckoutRestClient (Feign)
        → checkout-microservice
          → ShoppingCartRestClient (Feign) → cart-microservice → YSQL
          → ProductCatalogRestClient (Feign) → products-microservice → YCQL (×N回)
          → ProductInventoryRepository → YCQL (在庫更新)
          → OrderRepository → YCQL (注文作成)
          → ShoppingCartRestClient.clearCart() → cart-microservice → YSQL
```

**ホップ数:** 最大6（複数サービスの連鎖呼び出し）

## 推定される負荷特性

| 指標 | 推定値 | 根拠 |
|------|--------|------|
| ホームページのAPI呼び出し数 | 5回/ページ | 4カテゴリ + カート取得 |
| 商品詳細ページのAPI呼び出し数 | 2〜6回/ページ | 商品詳細 + 関連商品 |
| チェックアウトのサービス間通信数 | 2N + 3回 | N = カート内商品数 |
| 最長リクエストチェーン | 6ホップ | チェックアウト処理 |

## 備考

- 実際のアクセスログ、メトリクスは利用できないため、上記はコード解析に基づく推定である
- デモアプリケーションのため、大量のトラフィックは想定されていない
- ページネーションは12件/ページ（Products コンポーネント）

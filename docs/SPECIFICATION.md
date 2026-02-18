# YugaStore Java - システム仕様書

## 1. プロジェクト概要

### 1.1 システム名
YugaStore Java - マイクロサービスベースのeコマースマーケットプレイスアプリケーション

### 1.2 目的
オンラインリテールマーケットプレイスとして、商品カタログの閲覧、ショッピングカート管理、チェックアウト（購入処理）機能を提供する。

### 1.3 技術スタック

| カテゴリ | 技術 | バージョン |
|---------|------|-----------|
| 言語 | Java | 17 |
| フレームワーク | Spring Boot | 2.6.3 |
| クラウドフレームワーク | Spring Cloud | 2021.0.0 |
| データベース | YugabyteDB (YCQL + YSQL) | - |
| CQLドライバ | Yugabyte Java Driver | 4.6.0-yb-10 |
| フロントエンド | React | - |
| ビルドツール | Maven | - |
| サービスディスカバリ | Netflix Eureka | - |
| サービス間通信 | OpenFeign | - |
| コンテナ | Docker | - |

---

## 2. システムアーキテクチャ

### 2.1 全体構成
本システムはマイクロサービスアーキテクチャを採用し、以下の7つのモジュールで構成される。

```
[React UI] --(HTTP)--> [API Gateway] --(Feign)--> [Products Microservice] --(YCQL)--> [YugabyteDB]
     :8080                 :8081                         :8082
                              |
                              +--(Feign)--> [Cart Microservice] --(YSQL/JPA)--> [YugabyteDB]
                              |                  :8083
                              |
                              +--(Feign)--> [Checkout Microservice] --(YCQL)--> [YugabyteDB]
                                                 :8086

[Login Microservice] --(YSQL/JPA)--> [YugabyteDB]
       :8085

[Eureka Server] (サービスディスカバリ)
     :8761
```

### 2.2 モジュール一覧

| モジュール | Mavenアーティファクト | ポート | DB API | 概要 |
|-----------|---------------------|--------|--------|------|
| eureka-server-local | eureka-server-local | 8761 | - | サービスディスカバリサーバー |
| react-ui | react-ui | 8080 | - | React UIホスティング + BFFレイヤー |
| api-gateway-microservice | api-gateway-microservice | 8081 | - | 外部APIゲートウェイ |
| products-microservice | products-microservice | 8082 | YCQL (Cassandra) | 商品カタログ管理 |
| cart-microservice | cart-microservice | 8083 | YSQL (PostgreSQL) | ショッピングカート管理 |
| login-microservice | login-microservice | 8085 | YSQL (PostgreSQL) | ユーザー認証（開発中） |
| checkout-microservice | checkout-microservice | 8086 | YCQL (Cassandra) | チェックアウト・注文処理 |

### 2.3 サービス間通信
- **React UI → API Gateway**: RestTemplate経由のHTTP通信
- **API Gateway → 各マイクロサービス**: Spring Cloud OpenFeign（宣言的RESTクライアント）
- **Checkout → Cart/Products**: Spring Cloud OpenFeign
- **サービスディスカバリ**: Netflix Eurekaによる動的サービス解決

### 2.4 セキュリティ構成
- API Gateway、Products、Cart、Checkout各マイクロサービスでSpring Securityを導入
- 現状では全リクエストを`permitAll()`で許可（認証なし）
- CSRF保護は無効化
- HTTP Basic認証は無効化
- Login Microserviceのみ本格的なSpring Security設定あり（ただし開発中）

---

## 3. データモデル

### 3.1 YCQL (Cassandra) テーブル - キースペース: `cronos`

#### 3.1.1 products テーブル
商品の静的メタデータを格納する。

| カラム名 | データ型 | 説明 |
|---------|---------|------|
| asin | text (PK) | 商品識別子 (Amazon Standard Identification Number) |
| title | text | 商品名 |
| description | text | 商品説明 |
| price | double | 価格 |
| imurl | text | 商品画像URL |
| also_bought | frozen\<list\<text\>\> | 一緒に購入された商品のASINリスト |
| also_viewed | frozen\<list\<text\>\> | 一緒に閲覧された商品のASINリスト |
| bought_together | frozen\<list\<text\>\> | セットで購入された商品のASINリスト |
| buy_after_viewing | frozen\<list\<text\>\> | 閲覧後に購入された商品のASINリスト |
| brand | text | ブランド名 |
| categories | set\<text\> | カテゴリ集合 |
| num_reviews | int | レビュー数 |
| num_stars | int | 星の合計数 |
| avg_stars | double | 平均星評価 |

トランザクション: 無効

#### 3.1.2 product_rankings テーブル
カテゴリ別の商品売上ランキングを格納する。

| カラム名 | データ型 | 説明 |
|---------|---------|------|
| asin | text (PK) | 商品識別子 |
| category | text (Clustering Key, ASC) | カテゴリ名 |
| sales_rank | int | 売上ランキング |
| title | text | 商品名 |
| price | double | 価格 |
| imurl | text | 商品画像URL |
| num_reviews | int | レビュー数 |
| num_stars | int | 星の合計数 |
| avg_stars | double | 平均星評価 |

インデックス: `top_products_in_category` (category, sales_rank)
トランザクション: 無効

#### 3.1.3 orders テーブル
注文情報を格納する。

| カラム名 | データ型 | 説明 |
|---------|---------|------|
| order_id | text (PK) | 注文ID (UUID) |
| user_id | text | ユーザーID |
| order_details | text | 注文詳細（テキスト形式） |
| order_time | text | 注文日時 |
| order_total | double | 注文合計金額 |

トランザクション: 有効

#### 3.1.4 product_inventory テーブル
商品在庫を管理する。

| カラム名 | データ型 | 説明 |
|---------|---------|------|
| asin | text (PK) | 商品識別子 |
| quantity | int | 在庫数 |

トランザクション: 有効

### 3.2 YSQL (PostgreSQL) テーブル

#### 3.2.1 shopping_cart テーブル
ショッピングカートの内容を格納する。

| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| cart_key | TEXT | PK, NOT NULL | カートキー (user_id + "-" + asin) |
| user_id | TEXT | NOT NULL | ユーザーID |
| asin | TEXT | NOT NULL | 商品識別子 |
| time_added | TEXT | NOT NULL | カート追加日時 |
| quantity | INT | NOT NULL | 数量 |

#### 3.2.2 username テーブル (Login Microservice)
ユーザー情報を格納する。

| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | ユーザーID |
| username | VARCHAR | - | ユーザー名 |
| password | VARCHAR | - | パスワード（ハッシュ化） |

#### 3.2.3 role テーブル (Login Microservice)
ロール情報を格納する。

| カラム名 | データ型 | 制約 | 説明 |
|---------|---------|------|------|
| id | BIGINT | PK, AUTO_INCREMENT | ロールID |
| name | VARCHAR | - | ロール名 |

User と Role は ManyToMany リレーション。

---

## 4. マイクロサービス詳細仕様

### 4.1 Eureka Server (eureka-server-local)

#### 概要
Netflix Eurekaベースのサービスディスカバリサーバー。全マイクロサービスがこのサーバーに登録し、サービス間の動的なアドレス解決を実現する。

#### 設定
- ポート: 8761
- 自身はレジストリに登録しない (`register-with-eureka: false`)
- レジストリのフェッチを行わない (`fetch-registry: false`)

#### メインクラス
- `YugastoreEurekaServer` - `@EnableEurekaServer`アノテーション付き

---

### 4.2 API Gateway Microservice (api-gateway-microservice)

#### 概要
外部からの全REST APIリクエストを処理するゲートウェイ。React UIからのリクエストをバックエンドの各マイクロサービスに振り分ける。

#### エンドポイントベースパス
`/api/v1`

#### コントローラー

##### ProductCatalogController

| メソッド | パス | HTTPメソッド | 説明 | 戻り値 |
|---------|------|------------|------|--------|
| getProductDetails | /api/v1/product/{asin} | GET | 商品詳細取得 | ProductMetadata |
| getProducts | /api/v1/products?limit={limit}&offset={offset} | GET | 商品一覧取得（ページネーション） | List\<ProductMetadata\> |
| getProductsByCategory | /api/v1/products/category/{category}?limit={limit}&offset={offset} | GET | カテゴリ別商品一覧取得 | List\<ProductRanking\> |

##### ShoppingCartController

| メソッド | パス | HTTPメソッド | 説明 | 戻り値 |
|---------|------|------------|------|--------|
| shoppingCart | /api/v1/shoppingCart | POST | カート内容取得 | Map\<String, Integer\> |
| addProductToCart | /api/v1/shoppingCart/addProduct?asin={asin} | POST | 商品をカートに追加 | Map\<String, Integer\> |
| removeProductFromCart | /api/v1/shoppingCart/removeProduct?asin={asin} | POST | 商品をカートから削除 | Map\<String, Integer\> |
| checkout | /api/v1/shoppingCart/checkout | POST | チェックアウト実行 | CheckoutStatus |

#### Feignクライアント

| クライアント | 接続先サービス | 用途 |
|-------------|--------------|------|
| ProductCatalogRestClient | products-microservice | 商品情報取得 |
| ShoppingCartRestClient | cart-microservice | カート操作 |
| CheckoutRestClient | checkout-microservice | チェックアウト処理 |

#### サービス層
- `ProductCatalogServiceRest` / `ProductCatalogServiceRestImpl` - セッションスコープ
- `ShoppingCartServiceRest` / `ShoppingCartServiceRestImpl` - セッションスコープ
- `CheckoutServiceRest` / `CheckoutServiceRestImpl` - セッションスコープ

#### ユーザーID
現状ハードコード: `"u1001"`（全ユーザー共通）

---

### 4.3 Products Microservice (products-microservice)

#### 概要
商品カタログ全体を管理するマイクロサービス。カテゴリ別の商品一覧、売上ランキング順の商品取得等の機能を提供。YugabyteDB YCQL (Cassandra互換API) を使用。

#### エンドポイントベースパス
`/products-microservice`

#### コントローラー: ProductCatalogController

| メソッド | パス | HTTPメソッド | 説明 |
|---------|------|------------|------|
| getProductDetails | /products-microservice/product/{asin} | GET | ASIN指定で商品詳細取得 |
| getProducts | /products-microservice/products?limit={limit}&offset={offset} | GET | 商品一覧取得 |
| getProductsByCategory | /products-microservice/products/category/{category}?limit={limit}&offset={offset} | GET | カテゴリ別商品取得 |

#### RESTリポジトリ: ProductMetadataRestRepo

| メソッド | パス | HTTPメソッド | 説明 |
|---------|------|------------|------|
| getRelatedProducts | /productmetadata/relatedproducts?asin={asin} | GET | 関連商品の画像URLリスト取得 |

#### リポジトリ層 (Spring Data Cassandra)

| リポジトリ | テーブル | 主要メソッド |
|-----------|---------|------------|
| ProductMetadataRepo | cronos.products | `findById(String)`, `getProducts(int limit, int offset)` |
| ProductRankingRepository | cronos.product_rankings | `findProductRankingById(String)`, `getProductsByCategory(String, int, int)` |
| ProductInventoryRepository | cronos.product_inventory | `findById(String)` |

#### サービス層

| インターフェース | 実装クラス | 説明 |
|----------------|-----------|------|
| ProductService | ProductServiceImpl | 商品メタデータの検索・一覧取得 |
| ProductRankingService | ProductRankingServiceImpl | カテゴリ別ランキング取得 |
| ProductInventoryService | ProductInventoryServiceImpl | 在庫情報取得 |

#### DB設定 (YugabyteYCQLConfig)
- プロファイル: `local`
- キースペース: `cronos`（デフォルト）
- 接続先: `127.0.0.1:9042`（デフォルト）
- スキーマアクション: `CREATE_IF_NOT_EXISTS`

#### 関連商品ロジック (ProductMetadataRestRepo)
1. 指定ASINの商品メタデータを取得
2. `also_bought`, `bought_together` のASINリストから各商品の画像URLを取得
3. 最大10件まで取得してImageInfoとして返却

---

### 4.4 Cart Microservice (cart-microservice)

#### 概要
ショッピングカートの管理を行うマイクロサービス。YugabyteDB YSQL (PostgreSQL互換API) とSpring Data JPAを使用。

#### エンドポイントベースパス
`/cart-microservice`

#### コントローラー: ShoppingCartController

| メソッド | パス | HTTPメソッド | パラメータ | 説明 |
|---------|------|------------|----------|------|
| addProductToCart | /cart-microservice/shoppingCart/addProduct | GET | userid, asin | 商品をカートに追加 |
| getProductsInCart | /cart-microservice/shoppingCart/productsInCart | GET | userid | カート内商品取得 |
| removeProductFromCart | /cart-microservice/shoppingCart/removeProduct | GET | userid, asin | 商品をカートから削除 |
| clearCart | /cart-microservice/shoppingCart/clearCart | GET | userid | カートをクリア |

#### ビジネスロジック (ShoppingCartImpl)

##### 商品追加 (addProductToShoppingCart)
1. カートキー = `userId + "-" + asin` を生成
2. カートキーが既に存在する場合: 数量を+1にUPDATE
3. 存在しない場合: 新規レコードをINSERT（数量=1、現在日時を記録）

##### カート取得 (getProductsInCart)
1. ユーザーIDでカート内の全商品を検索
2. `Map<asin, quantity>` 形式で返却

##### 商品削除 (removeProductFromCart)
1. カートキーで検索
2. 数量が2以上の場合: 数量を-1にUPDATE
3. 数量が1の場合: レコードを削除

##### カートクリア (clearCart)
1. ユーザーIDに紐づく全レコードを削除

#### リポジトリ (ShoppingCartRepository - Spring Data JPA)

| メソッド | クエリ | 説明 |
|---------|-------|------|
| updateQuantityForShoppingCart | UPDATE ... SET quantity = quantity + 1 | 数量インクリメント |
| findByUserIdAndAsin | SELECT quantity ... WHERE user_id AND asin | ユーザー・商品指定検索 |
| findProductsInCartByUserId | SELECT sc ... WHERE sc.userId = ? | ユーザーのカート全件取得 |
| decrementQuantityForShoppingCart | UPDATE ... SET quantity = quantity - 1 | 数量デクリメント |
| deleteProductsInCartByUserId | DELETE ... WHERE user_id = ? | ユーザーのカート全削除 |

#### DB設定
- データソース: `jdbc:postgresql://127.0.0.1:5433/postgres`
- Hibernate DDL: `update`（自動テーブル更新）
- ダイアレクト: `PostgreSQLDialect`

---

### 4.5 Checkout Microservice (checkout-microservice)

#### 概要
チェックアウト（購入処理）と注文管理を行うマイクロサービス。在庫確認、在庫減算、注文作成をYugabyteDBのトランザクション内で一括実行する。

#### エンドポイントベースパス
`/checkout-microservice`

#### コントローラー: CheckoutController

| メソッド | パス | HTTPメソッド | 説明 |
|---------|------|------------|------|
| checkout | /checkout-microservice/shoppingCart/checkout | POST | チェックアウト実行 |

#### ビジネスロジック (CheckoutServiceImpl)

##### チェックアウト処理フロー
1. **カート情報取得**: ShoppingCartRestClient経由でcart-microserviceからカート内容を取得
2. **在庫確認**: 各商品のproduct_inventoryテーブルから在庫数を取得
3. **在庫不足チェック**: 注文数が在庫数を超える場合は`NotEnoughProductsInStockException`をスロー
4. **トランザクション構築**: BEGIN TRANSACTION文を構築
   - 各商品の在庫を注文数分だけ減算するUPDATE文
   - 注文レコードのINSERT文
   - END TRANSACTION
5. **トランザクション実行**: CassandraTemplate経由でCQL文を実行
6. **カートクリア**: ShoppingCartRestClient経由でカートを空にする
7. **レスポンス**: CheckoutStatus (SUCCESS/FAILURE + 注文番号 + 注文詳細) を返却

##### 注文合計計算 (getTotal)
- 各商品の価格 × 数量の合計を算出

##### 注文作成 (createOrder)
- UUID生成による注文ID
- ユーザーID: ハードコード `1`
- 注文日時: LocalDateTime.now()
- 注文詳細: テキスト形式（商品名と数量の列挙）

#### Feignクライアント

| クライアント | 接続先 | 用途 |
|-------------|-------|------|
| ProductCatalogRestClient | products-microservice | 商品情報取得（価格・タイトル） |
| ShoppingCartRestClient | cart-microservice | カート情報取得・カートクリア |

#### DB設定
- **ローカルプロファイル**: YugabyteLocalConfig
  - キースペース: `cronos`
  - 接続先: `localhost:9042`
- **クラウドプロファイル**: CassandraCloudConfig
  - 認証情報（ユーザー名/パスワード）対応

---

### 4.6 Login Microservice (login-microservice)

#### 概要
ユーザーの登録・認証を管理するマイクロサービス。Spring SecurityとJPAを使用。**※開発中（Work in Progress）**

#### エンドポイント (UserController)

| メソッド | パス | HTTPメソッド | 説明 |
|---------|------|------------|------|
| registration (GET) | /registration | GET | ユーザー登録フォーム表示 |
| registration (POST) | /registration | POST | ユーザー登録処理 |
| login | /login | GET | ログインフォーム表示 |
| welcome | /, /welcome | GET | ウェルカムページ（リダイレクト） |

#### ビジネスロジック

##### ユーザー登録 (UserServiceImpl)
1. パスワードをPasswordEncoderでハッシュ化
2. 全ロールをユーザーに割り当て
3. ユーザー情報をDBに保存

##### バリデーション (UserValidator)
- ユーザー名: 6〜32文字、空白不可、重複不可
- パスワード: 8〜32文字、空白不可
- パスワード確認: パスワードと一致すること

##### セキュリティ (SecurityServiceImpl)
- ログイン中のユーザー名取得
- 自動ログイン機能（コメントアウト中）

#### DB設定
- データソース: `jdbc:postgresql://127.0.0.1:5433/postgres`
- Hibernate DDL: `none`
- ビュー: JSP (prefix: `/`, suffix: `.jsp`)
- リダイレクトURL: `https://yugastore-ui.cfapps.io`

---

### 4.7 React UI (react-ui)

#### 概要
Reactベースのフロントエンドアプリケーション。Spring Bootアプリケーションとしてホスティングされ、BFF (Backend for Frontend) レイヤーを含む。

#### バックエンド (Spring Boot)

##### CronosProductsController (BFFレイヤー)

| メソッド | パス | HTTPメソッド | 説明 |
|---------|------|------------|------|
| getProductDetails | /products | GET | ホームページ商品取得（10件） |
| getProductDetails | /products/category/{category}?limit&offset | GET | カテゴリ別商品取得 |
| getProductDetails | /products/details?asin={asin} | GET | 商品詳細取得 |
| addProductToCart | /cart/add?asin={asin} | POST | カートに商品追加 |
| showCart | /cart/get | POST | カート内容表示 |
| checkoutCart | /cart/checkout | POST | チェックアウト実行 |
| removeProductFromCart | /cart/remove?asin={asin} | POST | カートから商品削除 |
| getCart | /cart/getCart | POST | カート取得 |

##### DashboardRestConsumer
API Gateway (`http://localhost:8081/api/v1/`) に対してRestTemplateでHTTPリクエストを送信するコンポーネント。

##### HelloController
- `/api/hello` - ヘルスチェック用エンドポイント（現在時刻を返却）

#### フロントエンド (React)

##### コンポーネント構成

```
App (ルートコンポーネント)
├── Navbar (ナビゲーションバー、カート件数表示)
├── Home (ホームページ)
│   ├── Hero (ヒーローバナー)
│   └── Products x4 (Books, Music, Beauty, Electronics 各4件)
├── Products (商品一覧ページ)
├── ShowProduct (商品詳細ページ)
│   └── Also Bought (関連商品セクション)
├── Cart (ショッピングカートページ)
├── Subscribe (メール購読セクション)
└── Footer (フッター)
```

##### ルーティング (React Router)

| パス | コンポーネント | 説明 |
|------|-------------|------|
| / | Home | トップページ |
| /cart | Cart | ショッピングカート |
| /Music | Products (category="Music") | 音楽カテゴリ |
| /Books | Products (category="Books") | 書籍カテゴリ |
| /Beauty | Products (category="Beauty") | 美容カテゴリ |
| /Electronics | Products (category="Electronics") | 電子機器カテゴリ |
| /:category | Products (動的カテゴリ) | 任意のカテゴリ |
| /sort/:query | Products (ソート指定) | ソート付き商品一覧 |
| /item/:id | ShowProduct | 商品詳細 |

##### 状態管理 (App コンポーネント)
- `cart.data`: `Map<asin, quantity>` - カート内容
- `cart.total`: 合計アイテム数
- `scrolled`: スクロール状態

##### 主要機能

**商品一覧取得 (Products)**
- カテゴリ指定時: `/products/category/{category}?limit=12&offset=0`
- 全商品: `/products?limit=12&offset=0`
- ページネーション: Previous/Nextボタンでoffsetを増減

**カートに追加 (App.addItemToCart)**
- `/cart/add?asin={asin}` にPOSTリクエスト
- レスポンスでカート状態を更新

**カートから削除 (App.removeItemFromCart)**
- `/cart/remove/?asin={asin}` にPOSTリクエスト
- レスポンスでカート状態を更新

**チェックアウト (Cart.submitCheckout)**
- `/cart/checkout` にPOSTリクエスト
- 成功時: 注文番号と注文詳細を表示
- カートを自動更新

**商品詳細 (ShowProduct)**
- `/products/details?asin={id}` で商品情報取得
- `also_bought` のASINリストから関連商品（最大4件）を表示

**星評価表示**
- `avg_stars` に基づいて5段階の星アイコン（star, star_half, star_border）を表示

---

## 5. ドメインモデル

### 5.1 ProductMetadata
商品の基本情報を表すエンティティ。

| フィールド | 型 | 説明 |
|-----------|---|------|
| id | String | 商品ASIN |
| brand | String | ブランド名 |
| categories | Set\<String\> | カテゴリ集合 |
| imUrl | String | 画像URL |
| price | Double | 価格 |
| title | String | 商品名 |
| description | String | 商品説明 |
| also_bought | List\<String\> | 一緒に購入された商品ASINリスト |
| also_viewed | List\<String\> | 一緒に閲覧された商品ASINリスト |
| bought_together | List\<String\> | セット購入商品ASINリスト |
| buy_after_viewing | List\<String\> | 閲覧後購入商品ASINリスト |
| num_reviews | Integer | レビュー数 |
| num_stars | Double | 星の合計数 |
| avg_stars | Double | 平均星評価 |

### 5.2 ProductRanking
カテゴリ別の商品ランキング情報。

| フィールド | 型 | 説明 |
|-----------|---|------|
| asin (ProductRankingKey) | 複合キー | ASIN + カテゴリ |
| salesRank | int | 売上ランキング |
| title | String | 商品名 |
| price | Double | 価格 |
| imUrl | String | 画像URL |
| num_reviews | Integer | レビュー数 |
| num_stars | Double | 星の合計数 |
| avg_stars | Double | 平均星評価 |

### 5.3 ProductRankingKey (複合主キー)
| フィールド | 型 | 説明 |
|-----------|---|------|
| asin | String | 商品ASIN |
| category | String | カテゴリ名 |

### 5.4 ProductInventory
商品在庫情報。

| フィールド | 型 | 説明 |
|-----------|---|------|
| id | String | 商品ASIN |
| quantity | Integer | 在庫数 |

### 5.5 Order
注文情報。

| フィールド | 型 | 説明 |
|-----------|---|------|
| id | String | 注文ID (UUID) |
| user_id | Integer | ユーザーID |
| order_details | String | 注文詳細テキスト |
| order_time | String | 注文日時 |
| order_total | Double | 注文合計金額 |

### 5.6 CheckoutStatus
チェックアウト結果情報。

| フィールド | 型 | 説明 |
|-----------|---|------|
| status | String | "SUCCESS" or "FAILURE" |
| orderNumber | String | 注文番号 |
| orderDetails | String | 注文詳細 |

### 5.7 ShoppingCart (JPAエンティティ)
ショッピングカートのレコード。

| フィールド | 型 | JPA アノテーション | 説明 |
|-----------|---|------------------|------|
| cartKey | String | @Id, @Column("cart_key") | カートキー (userId-asin) |
| userId | String | @Column("user_id") | ユーザーID |
| asin | String | @Column("asin") | 商品ASIN |
| time_added | String | @Column("time_added") | 追加日時 |
| quantity | int | @Column("quantity") | 数量 |

### 5.8 ImageInfo
関連商品の画像情報（HATEOAS対応）。

### 5.9 User (JPAエンティティ - Login)
| フィールド | 型 | 説明 |
|-----------|---|------|
| id | Long | ユーザーID (自動生成) |
| username | String | ユーザー名 |
| password | String | パスワード (ハッシュ化) |
| passwordConfirm | String | パスワード確認 (@Transient) |
| roles | Set\<Role\> | ロール集合 (ManyToMany) |

### 5.10 Role (JPAエンティティ - Login)
| フィールド | 型 | 説明 |
|-----------|---|------|
| id | Long | ロールID (自動生成) |
| name | String | ロール名 |

---

## 6. API仕様一覧

### 6.1 外部API（React UIが呼び出すBFFエンドポイント）

| # | メソッド | エンドポイント | 説明 | リクエスト | レスポンス |
|---|---------|--------------|------|----------|-----------|
| 1 | GET | /products | ホームページ商品取得 | - | JSON配列（商品リスト） |
| 2 | GET | /products/category/{category}?limit&offset | カテゴリ別商品取得 | limit, offset | JSON配列（商品リスト） |
| 3 | GET | /products/details?asin={asin} | 商品詳細取得 | asin | JSON（商品詳細） |
| 4 | POST | /cart/add?asin={asin} | カートに商品追加 | asin | JSON（カート内容 Map） |
| 5 | POST | /cart/get | カート内容取得 | - | JSON（カート内容 Map） |
| 6 | POST | /cart/remove?asin={asin} | カートから商品削除 | asin | JSON（カート内容 Map） |
| 7 | POST | /cart/checkout | チェックアウト | - | JSON（CheckoutStatus） |
| 8 | POST | /cart/getCart | カート取得 | - | JSON（カート内容 Map） |
| 9 | GET | /api/hello | ヘルスチェック | - | テキスト（現在時刻） |

### 6.2 内部API（API Gateway）

| # | メソッド | エンドポイント | 転送先 |
|---|---------|--------------|-------|
| 1 | GET | /api/v1/product/{asin} | products-microservice |
| 2 | GET | /api/v1/products?limit&offset | products-microservice |
| 3 | GET | /api/v1/products/category/{category}?limit&offset | products-microservice |
| 4 | POST | /api/v1/shoppingCart | cart-microservice |
| 5 | POST | /api/v1/shoppingCart/addProduct?asin | cart-microservice |
| 6 | POST | /api/v1/shoppingCart/removeProduct?asin | cart-microservice |
| 7 | POST | /api/v1/shoppingCart/checkout | checkout-microservice |

---

## 7. デプロイメント

### 7.1 ビルド
```bash
mvn -DskipTests package
```
各モジュールのDockerイメージも同時にビルドされる。

### 7.2 Dockerイメージ

| イメージ名 | ポートマッピング |
|-----------|---------------|
| yugastore-eureka-server:v0.1 | 8761:8761 |
| yugastore-apiserver:v0.1 | 8081:8081 |
| yugastore-products:v0.1 | 8082:8082 |
| yugastore-cart:v0.1 | 8083:8083 |
| yugastore-checkout:v0.1 | 8086:8086 |
| yugastore-react:v0.1 | 8080:8080 |

### 7.3 起動順序
1. YugabyteDB のインストール・初期化
2. スキーマ作成 (`cqlsh -f schema.cql`, `schema.sql`)
3. サンプルデータ投入 (`dataload.sh`)
4. Eureka Server
5. API Gateway
6. Products Microservice
7. Checkout Microservice
8. Cart Microservice
9. React UI

### 7.4 データ投入
```bash
cd resources
cqlsh -f schema.cql                    # CQLテーブル作成
./dataload.sh                          # サンプルデータ（6K+商品）投入
# schema.sql をYSQLで実行              # PostgreSQLテーブル作成
```

`dataload.sh` の処理:
1. `parse_metadata_json.py` でJSONデータをCSVに変換
2. `cassandra-loader` で各テーブルにバルクロード
   - `cronos.products` - 商品メタデータ
   - `cronos.product_rankings` - 商品ランキング
   - `cronos.product_inventory` - 在庫情報

---

## 8. 制約事項・既知の課題

### 8.1 ハードコードされた値
- **ユーザーID**: API GatewayのShoppingCartController及びCheckoutControllerで `"u1001"` がハードコードされている
- **注文のuser_id**: CheckoutServiceImplで `1` がハードコードされている

### 8.2 Login Microservice
- 開発中（Work in Progress）
- Eureka Serverに未登録（Eurekaクライアント依存関係なし）
- 他のマイクロサービスとの統合が未完了
- JSPビューを使用（他のサービスはREST API）

### 8.3 セキュリティ
- 全マイクロサービスで認証が無効化されている（`permitAll()`）
- CSRF保護が無効化されている
- Login Microserviceの認証機能は実装途中

### 8.4 データ整合性
- Cart（YSQL）とCheckout/Products（YCQL）で異なるDBエンジンを使用しているため、分散トランザクションの一貫性に注意が必要
- チェックアウト時のトランザクションはYCQL側のみ（BEGIN TRANSACTION〜END TRANSACTION）で、カートクリアはREST呼び出しで別途実行

### 8.5 その他
- React UIのBFF層 (`DashboardRestConsumer`) でURLエンコーディングが手動実装されている
- `ProductRankingKey` の `hashCode()` メソッドで `asin` のハッシュが2回使用されている（バグの可能性）
- `ShoppingCartKey` の `equals()` メソッドに論理エラーの可能性あり（null時のチェック）

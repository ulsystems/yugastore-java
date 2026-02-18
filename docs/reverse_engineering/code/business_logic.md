# ビジネスロジック・共通処理

## 概要

本ドキュメントは、yugastore-javaのビジネスロジックパターン、共通処理、横断的関心事を記録したものである。

## ビジネスロジック

### 商品カタログ（products-microservice）

#### 商品一覧取得

- **クラス:** `ProductServiceImpl`
- **メソッド:** `findAllProductsPageable(int limit, int offset)`
- **処理:**
  1. `ProductMetadataRepo.getProducts(limit, offset)` を呼び出し
  2. CQLクエリ `SELECT * FROM cronos.products LIMIT ? OFFSET ?` を実行
  3. 結果をそのまま返却

#### カテゴリ別商品取得

- **クラス:** `ProductRankingServiceImpl`
- **メソッド:** `findProductRankingsByCategory(String category)`
- **処理:**
  1. `ProductRankingRepository.findByKeyCategory(category)` を呼び出し
  2. `product_rankings` テーブルからカテゴリでフィルタされた結果を返却
  3. `overall_ranking` の昇順でソート済み（クラスタリングキー）

#### 関連商品取得

- **クラス:** `ProductMetadataRestRepo`
- **メソッド:** `getRelatedProducts(String asin)`
- **処理:**
  1. `productService.findById(asin)` で対象商品を取得
  2. `product.getAlso_bought()` で関連商品ASINリストを取得
  3. 各ASINに対して `productService.findById()` を繰り返し呼び出し
  4. 取得できた商品をリストとして返却

**課題:** N+1クエリ問題が発生している。関連商品数に応じてクエリ回数が増加する。

### ショッピングカート（cart-microservice）

#### カートに商品追加

- **クラス:** `ShoppingCartImpl`
- **メソッド:** `addProductToShoppingCart(String userId, String asin)`
- **処理:**

```
1. findByUserIdAndAsin(userId, asin) で既存エントリ確認
2. IF 存在する THEN
     updateQuantityForShoppingCart(userId, asin)  // quantity + 1
   ELSE
     新規 ShoppingCart エンティティ作成
     cartKey = userId + "-" + asin
     quantity = 1
     save(shoppingCart)
3. getProductsInCart(userId) で更新後のカート状態を返却
```

- **トランザクション:** `@Transactional` アノテーション付き

#### カート内容取得

- **クラス:** `ShoppingCartImpl`
- **メソッド:** `getProductsInCart(String userId)`
- **処理:**
  1. `findProductsInCartByUserId(userId)` で全エントリ取得
  2. `Map<String(asin), Integer(quantity)>` に変換して返却

#### カートから商品削除

- **クラス:** `ShoppingCartImpl`
- **メソッド:** `removeProductFromCart(String userId, String asin)`
- **処理:**
  1. `deleteByUserIdAndAsin(userId, asin)` で対象エントリを削除
  2. `getProductsInCart(userId)` で更新後のカート状態を返却

#### カートクリア

- **クラス:** `ShoppingCartImpl`
- **メソッド:** `clearCart(String userId)`
- **処理:**
  1. `deleteByUserId(userId)` でユーザーの全エントリを削除

### チェックアウト処理（checkout-microservice）

#### チェックアウト実行

- **クラス:** `CheckoutServiceImpl`
- **メソッド:** `checkout(String userId)`
- **処理フロー:**

```
1. cart-microservice から getProductsInCart() でカート内容取得（Feign）
2. カート内容をJSON解析
3. FOR EACH 商品 in カート:
   a. products-microservice から商品詳細取得（Feign）
   b. product_inventory テーブルから在庫数確認
   c. IF 在庫 < 要求数量 THEN
        NotEnoughProductsInStockException をスロー
   d. 在庫数を減算して product_inventory を更新
   e. Order エンティティ作成（UUID生成）
   f. orders テーブルに INSERT
   g. 注文詳細文字列を構築
4. cart-microservice の clearCart() を呼び出し（Feign）
5. CheckoutStatus（注文番号、注文詳細）を返却
```

- **注文番号:** `order.hashCode()` で生成
- **注文ID:** `UUID.randomUUID().toString()` で生成

**課題:**
- トランザクションの一貫性: 複数サービスにまたがる処理だが、分散トランザクション（Saga等）は未実装
- 在庫チェックと更新が非アトミック: 同時実行時に競合状態が発生する可能性

### ユーザー認証（login-microservice）

#### ユーザー登録

- **クラス:** `UserServiceImpl`
- **メソッド:** `save(User user)`
- **処理:**
  1. パスワードを `BCryptPasswordEncoder` でハッシュ化
  2. 全ロール（`roleRepository.findAll()`）をユーザーに付与
  3. `userRepository.save(user)` でDB保存

#### ユーザー認証

- **クラス:** `UserDetailsServiceImpl`
- **メソッド:** `loadUserByUsername(String username)`
- **処理:**
  1. `userRepository.findByUsername(username)` でユーザー検索
  2. 存在しない場合: `UsernameNotFoundException` をスロー
  3. ユーザーのロールから `GrantedAuthority` セットを構築
  4. `UserDetails` オブジェクトを返却

#### バリデーション

- **クラス:** `UserValidator`
- **検証項目:**
  - ユーザー名: 6〜32文字
  - パスワード: 8〜32文字
  - パスワード確認: 一致確認
  - ユーザー名重複チェック

## 共通処理パターン

### セッション管理

- **cart-microservice:** `ShoppingCartImpl` が `@Scope(value = WebApplicationContext.SCOPE_SESSION, proxyMode = ScopedProxyMode.TARGET_CLASS)` で定義
- セッションスコープのBeanとしてユーザーIDを管理
- デフォルトユーザーID: `"anonymous"`
- セッション開始時に `init()` メソッドで初期化

### サービス間通信パターン

| パターン | 技術 | 使用箇所 |
|---------|------|---------|
| サービスディスカバリ | Netflix Eureka | products, cart, checkout, api-gateway |
| 宣言的REST | OpenFeign | api-gateway → products/cart/checkout |
| テンプレートREST | RestTemplate | react-ui → api-gateway |

### データベースアクセスパターン

| パターン | ORM | 使用サービス |
|---------|-----|------------|
| Spring Data Cassandra | CassandraRepository | products, checkout |
| Spring Data JPA | CrudRepository, JpaRepository | cart, login |
| カスタム@Query | JPQL / CQL | cart, products |

### トランザクション管理

| サービス | トランザクション | 範囲 | 備考 |
|---------|---------------|------|------|
| cart-microservice | `@Transactional` | メソッドレベル | JPA/PostgreSQL |
| login-microservice | `@Transactional(readOnly=true)` | loadUserByUsername | 読み取り専用 |
| checkout-microservice | なし | - | 分散トランザクション未実装 |

### 認証・認可

| サービス | セキュリティ | 詳細 |
|---------|-----------|------|
| api-gateway | Spring Security | 全リクエスト許可、CSRF無効 |
| login-microservice | Spring Security | BCrypt、フォーム認証、ロールベース |
| 他のサービス | なし | 認証なし |

### 例外ハンドリング

グローバルな例外ハンドラー（`@ControllerAdvice`）は実装されていない。

| 例外クラス | サービス | 発生条件 |
|-----------|---------|---------|
| `NotEnoughProductsInStockException` | checkout | 在庫不足 |
| `UsernameNotFoundException` | login | ユーザー未検出 |

### ロギング

明示的なロギングフレームワーク設定は確認されなかった。一部で `System.out.println()` が使用されている（react-ui の `DashboardRestConsumer`）。

## 横断的関心事

### CORS

明示的なCORS設定は確認されなかった。全サービスが同一ホストで動作する前提の設計。

### データ検証

| サービス | バリデーション | 方法 |
|---------|-------------|------|
| login-microservice | ユーザー入力 | `UserValidator`（Spring Validator） |
| 他のサービス | なし | バリデーション未実装 |

### キャッシュ

キャッシュ機構は実装されていない。全リクエストが直接データベースにアクセスする。

### ヘルスチェック

Spring Boot Actuatorは依存関係に含まれていない。ヘルスチェックエンドポイントは提供されていない。Eurekaの heartbeat がサービスの生存確認として機能している。

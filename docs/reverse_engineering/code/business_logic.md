# ビジネスロジック分析

## 概要

本ドキュメントは、yugastore-javaの主要なビジネスロジックを分析・記録する。各マイクロサービスのビジネスルール、処理フロー、例外処理を詳細に説明する。

---

## 1. 商品カタログ（products-microservice）

### 1.1 商品一覧取得

**クラス**: `ProductCatalogController` (products-microservice)

**処理フロー**:
1. `limit`と`offset`パラメータを受け取る
2. `CassandraPageRequest.first(limit)`でページング設定を作成
3. `ProductService.findAll(pageable)`でYCQLからページ分の商品を取得
4. `Slice<ProductMetadata>`の内容をリストとして返却

**ビジネスルール**:
- デフォルトのページサイズは呼び出し元に依存（React UIのHomeでは4、Productsでは12）
- ページングはCassandraのトークンベースページングを使用

### 1.2 カテゴリ別商品取得

**処理フロー**:
1. `category`、`limit`、`offset`パラメータを受け取る
2. `ProductRankingService.findByKeyCategory(category, pageable)`で該当カテゴリの商品を取得
3. `product_rankings`テーブルから`overall_rank`昇順で返却

**ビジネスルール**:
- ランキングは`overall_rank`カラムのクラスタリング順序（ASC）で決定
- カテゴリは事前定義: Books, Music, Beauty, Electronics（React UIのルーティングから確認）

### 1.3 商品詳細取得

**処理フロー**:
1. `asin`パラメータを受け取る
2. `ProductService.findById(asin)`で商品を取得
3. 関連商品情報（also_bought, also_viewed等）を含む全フィールドを返却

---

## 2. ショッピングカート（cart-microservice）

### 2.1 カートに商品追加

**クラス**: `ShoppingCartImpl` (cart-microservice)

**ソース**: `ShoppingCartImpl.java` 行38-50

**処理フロー**:
```
1. userId と asin を受け取る
2. cart_key = userId + "-" + asin を生成
3. IF 既にカートに存在する場合:
     → quantity を +1 更新 (updateQuantityForShoppingCart)
4. ELSE 新規の場合:
     → ShoppingCart オブジェクトを作成（quantity=1, time_added=現在時刻）
     → リポジトリに保存
```

**ビジネスルール**:
- `cart_key`は`userId-asin`の文字列連結で一意識別
- 同一商品の追加はquantityインクリメントで対応
- 新規追加時のデフォルト数量は1（`DEFAULT_QUANTITY = 1`）
- `time_added`は`LocalDateTime.now().toString()`で文字列として保存

### 2.2 カートから商品削除

**ソース**: `ShoppingCartImpl.java` 行67-78

**処理フロー**:
```
1. userId と asin を受け取る
2. cart_key = userId + "-" + asin で検索
3. IF カートに存在する場合:
     IF quantity > 1:
       → quantity を -1 更新 (decrementQuantityForShoppingCart)
     ELSE IF quantity == 1:
       → レコードを完全に削除 (deleteById)
4. ELSE 存在しない場合:
     → 何もしない
```

**ビジネスルール**:
- 削除はquantityのデクリメント（1ずつ減少）
- quantity=1の商品を削除するとレコード自体が削除される
- 存在しない商品の削除は無視される（エラーなし）

### 2.3 カート内商品取得

**ソース**: `ShoppingCartImpl.java` 行52-65

**処理フロー**:
1. `userId`で`findProductsInCartByUserId`を実行
2. 結果をMap<String, Integer>（asin → quantity）に変換して返却

**ビジネスルール**:
- 戻り値はasinとquantityのマップ
- カートが空の場合は空のMapを返却

### 2.4 カートクリア

**ソース**: `ShoppingCartImpl.java` 行92-98

**処理フロー**:
1. `userId`で該当ユーザーの全カートレコードを検索
2. 存在する場合、`deleteProductsInCartByUserId`で全削除

**備考**: チェックアウト完了後に呼び出される。

---

## 3. チェックアウト（checkout-microservice）

### 3.1 チェックアウト処理

**クラス**: `CheckoutServiceImpl` (checkout-microservice)

**ソース**: `CheckoutServiceImpl.java` 行47-86

**これは本システムで最も複雑なビジネスロジックである。**

**処理フロー**:
```mermaid
flowchart TD
    A[チェックアウト開始] --> B[カートサービスから商品取得]
    B --> C{カートは空か?}
    C -->|空| J[null を返却]
    C -->|空でない| D[各商品について在庫チェック]
    D --> E{在庫は十分か?}
    E -->|不足| F[NotEnoughProductsInStockException]
    E -->|十分| G[在庫更新SQLと注文INSERT文を構築]
    G --> H[BEGIN TRANSACTION ... END TRANSACTION を実行]
    H --> I[カートクリア]
    I --> J2[Order を返却]
```

**詳細ステップ**:
1. `shoppingCartRestClient.getProductsInCart(userId)`でカート内商品を取得
2. カートが空でない場合、各商品について:
   a. `productInventoryRepository.findById(asin)`で在庫情報を取得
   b. `productCatalogRestClient.getProductDetails(asin)`で商品詳細を取得
   c. 在庫数 < 注文数量の場合、`NotEnoughProductsInStockException`をスロー
   d. 在庫更新のUPDATE文を構築（`quantity = quantity - 注文数量`）
   e. 注文詳細文字列を構築
3. 合計金額を計算（`getTotal`メソッド）
4. 注文オブジェクトを作成（`createOrder`メソッド）
5. CQLトランザクションを実行:
   - `BEGIN TRANSACTION`
   - 各商品の`UPDATE product_inventory SET quantity = quantity - N WHERE asin = 'xxx'`
   - `INSERT INTO orders (order_id, user_id, order_details, order_time, order_total) VALUES (...)`
   - `END TRANSACTION;`
6. `cassandraTemplate.getCqlOperations().execute()`でCQLを実行
7. カートをクリア（`shoppingCartRestClient.clearCart(userId)`）
8. 注文オブジェクトを返却

**ビジネスルール**:
- 在庫不足の場合は例外で処理中断（部分的なチェックアウトは不可）
- `user_id`は`1`にハードコード（`createOrder`メソッド行103）
- 注文IDは`UUID.randomUUID()`で生成
- 金額計算は`price × quantity`の単純な合算（割引、税金、送料の計算なし）
- CQLのBEGIN/END TRANSACTIONでアトミック性を保証
- CQL文字列は文字列連結で構築（**SQLインジェクションリスクあり**）

### 3.2 合計金額計算

**ソース**: `CheckoutServiceImpl.java` 行88-97

**処理フロー**:
1. カート内の各商品について:
   a. 在庫情報を再取得
   b. 商品詳細を再取得
   c. `price × quantity`を累算

**問題点**:
- `getTotal`内で在庫情報と商品詳細を**再度取得**している（`checkout`メソッド内で既に取得済み）
- 冗長なFeignClient呼び出しがパフォーマンスに影響する可能性

### 3.3 注文作成

**ソース**: `CheckoutServiceImpl.java` 行99-108

**処理内容**:
- 注文ID: UUID v4で生成
- ユーザーID: `1`にハードコード
- 注文詳細: "Customer bought these Items: Product: {title}, Quantity: {qty}; ..."の文字列
- 注文時刻: `LocalDateTime.now().toString()`
- 注文合計: 計算された合計金額

---

## 4. ユーザー認証（login-microservice）

### 4.1 ユーザー登録

**クラス**: `UserController` (login-microservice)

**処理フロー**:
1. 登録フォーム（username, password, passwordConfirm）を受け取る
2. `UserValidator`でバリデーション:
   - ユーザー名が既に存在しないか確認
   - パスワードとパスワード確認の一致確認
3. `UserServiceImpl.save(user)`:
   - パスワードをBCryptでハッシュ化
   - `roleRepository.findAll()`で全ロールを取得してユーザーに割り当て
   - ユーザーを保存
4. 自動ログイン実行（`SecurityServiceImpl.autoLogin`）
5. `/login`にリダイレクト

### 4.2 ログイン

**処理フロー**:
1. Spring Securityのフォームログインを使用
2. `UserDetailsServiceImpl`がユーザー名でDBからユーザーを検索
3. BCryptでパスワードを検証
4. 認証成功時、設定されたリダイレクトURLに遷移

**ビジネスルール**:
- 新規ユーザーには全ロールが自動的に割り当てられる（`roleRepository.findAll()`）
- パスワードはBCryptでハッシュ化して保存
- `/registration`と`/login`以外のエンドポイントは認証必須

---

## 5. フロントエンド（react-ui）

### 5.1 React UIのデータフロー

**状態管理**: Appコンポーネントのstateで一元管理

```
App.state = {
  cart: {
    data: {},    // Map<asin, quantity>
    total: 0,    // カート内商品数合計
    error: false // エラーフラグ
  },
  scrolled: false,
  index: 0
}
```

### 5.2 ユーザーIDのハードコード

**重要**: ユーザーIDは複数箇所でハードコードされている。

| 箇所 | ハードコード値 | ファイル |
|------|-------------|---------|
| APIゲートウェイ ShoppingCartController | `"u1001"` | api-gateway ShoppingCartController.java |
| チェックアウトサービス createOrder | `1` (Integer) | CheckoutServiceImpl.java 行103 |
| チェックアウトサービス INSERT文 | `'1'` (String) | CheckoutServiceImpl.java 行75 |

これにより、すべてのユーザーが同じカートとユーザーIDで動作する。マルチユーザー対応は未実装。

---

## 6. 共通パターンと注意事項

### 6.1 セッションスコープ

`CheckoutServiceImpl`と`ShoppingCartImpl`は`@Scope(value = WebApplicationContext.SCOPE_SESSION)`で宣言されている。しかし、ユーザーIDがハードコードされているため、実質的にセッション分離の意味がない。

### 6.2 トランザクション管理

| サービス | トランザクション方式 | 備考 |
|---------|-----------------|------|
| cart-microservice | Spring `@Transactional` | YSQL (PostgreSQL互換) |
| checkout-microservice | CQL `BEGIN/END TRANSACTION` | YCQL (Cassandra互換) |
| login-microservice | Spring `@Transactional` | YSQL (PostgreSQL互換) |

### 6.3 エラーハンドリング

- `NotEnoughProductsInStockException`: チェックアウト時の在庫不足
- グローバルな例外ハンドラー（`@ControllerAdvice`）は実装されていない
- Feign呼び出しのエラーハンドリングは各サービスで個別に実装が必要だが、フォールバック処理は未実装

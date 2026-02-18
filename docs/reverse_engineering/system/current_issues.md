# 現行課題一覧

## 概要

本ドキュメントは、yugastore-javaのコードベースを静的解析した結果、発見された課題・問題点を分類して記録する。

---

## 1. セキュリティの問題

### 1.1 CQLインジェクション脆弱性【重大】

**箇所**: `CheckoutServiceImpl.java` 行50-77

**内容**: チェックアウト処理でCQL文を文字列連結で構築している。商品のASINやタイトルがそのままCQL文に埋め込まれるため、悪意のあるデータがデータベースに含まれている場合、CQLインジェクションが発生する可能性がある。

**コード例**:
```java
updateCartpreparedStatement.append(" UPDATE product_inventory SET quantity = quantity - "
    + entry.getValue() + " where asin = '" + entry.getKey() + "' ;");
```

**推奨対応**: PreparedStatementまたはパラメータバインディングを使用する。

### 1.2 ユーザーIDのハードコード【重大】

**箇所**: 
- `ShoppingCartController.java` (api-gateway): `userId = "u1001"`
- `CheckoutServiceImpl.java` 行75, 103: `user_id = 1 / "1"`

**内容**: ユーザーIDが固定値でハードコードされており、すべてのユーザーが同一のカートと注文データを共有する。認証情報からユーザーIDを取得する仕組みが未実装。

### 1.3 ログインサービスの未統合【中】

**内容**: login-microserviceはSpring Security認証を実装しているが、APIゲートウェイや他のマイクロサービスとの統合がない。認証トークンの発行・検証の仕組みが存在しない。

### 1.4 CSRF保護の不備【中】

**内容**: APIゲートウェイおよびReact UIにCSRF保護が実装されていない。POSTリクエスト（カート追加、チェックアウト等）がCSRF攻撃に対して脆弱である。

### 1.5 HTTPS未対応【低】

**内容**: 全サービスがHTTPのみで通信しており、TLS/SSL設定がない。デモアプリケーションとしては許容されるが、本番環境では対応が必要。

---

## 2. 設計上の問題

### 2.1 RESTful原則の違反【中】

**箇所**: cart-microservice 内部API

**内容**: カートサービスの内部APIがすべてGETメソッドで実装されている。状態変更操作（商品追加、削除、カートクリア）もGETメソッドを使用しており、RESTful設計原則に反している。

**現状**:
```
GET /cart-microservice/shoppingCart/addProduct?userid=&asin=     ← 本来POST
GET /cart-microservice/shoppingCart/removeProduct?userid=&asin=  ← 本来DELETE
GET /cart-microservice/shoppingCart/clearCart?userid=             ← 本来DELETE
```

### 2.2 セッションスコープの無意味な使用【低】

**箇所**: `CheckoutServiceImpl`, `ShoppingCartImpl`

**内容**: 両クラスが`@Scope(WebApplicationContext.SCOPE_SESSION)`で宣言されているが、ユーザーIDがハードコードされているため、セッション単位のスコープ管理の意味がない。

### 2.3 非推奨APIの使用【低】

**箇所**: login-microservice `WebSecurityConfig.java`

**内容**: `WebSecurityConfigurerAdapter`を継承しているが、Spring Security 5.7以降では非推奨。`SecurityFilterChain` Beanベースの設定に移行すべき。

### 2.4 Reactライフサイクルの非推奨メソッド使用【低】

**箇所**: `App/index.js`, `Products/index.js`

**内容**: `componentWillMount`、`componentWillReceiveProps`などの非推奨ライフサイクルメソッドが使用されている。React 16.3以降で非推奨となっている。

---

## 3. コード品質の問題

### 3.1 冗長なデータベースクエリ【中】

**箇所**: `CheckoutServiceImpl.java`

**内容**: `getTotal`メソッド内で在庫情報と商品詳細を再取得しているが、`checkout`メソッド内ですでに取得済みの情報である。冗長なFeignClient呼び出しがパフォーマンスに影響する。

### 3.2 冗長なリポジトリ呼び出し【中】

**箇所**: `ShoppingCartImpl.java` 行67-78 `removeProductFromCart`

**内容**: `findById`が同一メソッド内で最大3回呼び出される可能性がある（行69, 70, 73）。結果をローカル変数にキャッシュすべき。

### 3.3 System.out.printlnによるログ出力【低】

**箇所**: 全マイクロサービスの複数ファイル

**内容**: ログ出力に`System.out.println`が使用されている。SLF4JやLogbackなどの構造化ログフレームワークを使用すべき。

### 3.4 テストコードの欠如【中】

**内容**: リポジトリ全体でユニットテスト、統合テストが存在しない。ビジネスロジック（特にチェックアウト処理、カート操作）のテストが必要。

### 3.5 星評価ロジックの重複【低】

**箇所**: `Products/index.js`, `ShowProduct/index.js`

**内容**: 星評価の表示ロジック（avg_starsから星アイコンを決定するif文の連続）が2つのコンポーネントでほぼ同一のコードとして重複している。共通コンポーネントに抽出すべき。

---

## 4. データベースの問題

### 4.1 データ型の不適切な使用【中】

**箇所**: `shopping_cart`テーブル、`orders`テーブル

**内容**:
- `shopping_cart.time_added`: 日時データがTEXT型で格納されている。TIMESTAMP型を使用すべき。
- `orders.order_time`: 同上。
- `orders.user_id`: INTEGER型だがcart側では文字列"u1001"を使用。型の不整合。

### 4.2 外部キー制約の欠如【中】

**内容**: YCQL（Cassandra互換）テーブル間に外部キー制約が存在しない。これはCassandraの特性上仕方ないが、YSQL側でも`shopping_cart`テーブルにユーザーテーブルへの外部キーがない。

### 4.3 インデックスの不足【低】

**内容**: YSQL `shopping_cart`テーブルに`user_id`カラムのインデックスがない。`findProductsInCartByUserId`クエリのパフォーマンスに影響する可能性がある。

### 4.4 YCQL orders テーブルの user_id 型不整合【中】

**箇所**: `schema.cql` vs `Order.java`

**内容**: CQLスキーマでは`user_id`が`int`型だが、チェックアウト処理のINSERT文では`'1'`（文字列リテラル）として挿入している。CQLの暗黙的型変換に依存している。

---

## 5. 運用上の問題

### 5.1 ヘルスチェックの不足【低】

**内容**: Spring Boot Actuatorが設定されていない。サービスの死活監視、メトリクス収集が困難。

### 5.2 設定の外部化が不十分【低】

**内容**: データベース接続先がapplication.ymlにハードコードされている（`localhost`固定）。環境変数やSpring Cloud Configによる外部化が必要。

### 5.3 サービス間通信のリトライ/サーキットブレーカーの欠如【中】

**内容**: Feign Clientにリトライ設定やHystrix/Resilience4jによるサーキットブレーカーが設定されていない。サービス障害時のカスケード障害リスクがある。

---

## 課題サマリー

| 重要度 | 件数 | 主な内容 |
|--------|------|---------|
| 重大 | 2 | CQLインジェクション、ユーザーIDハードコード |
| 中 | 9 | REST原則違反、テスト欠如、データ型不整合、冗長クエリ等 |
| 低 | 7 | 非推奨API使用、ログ出力方法、HTTPS未対応等 |

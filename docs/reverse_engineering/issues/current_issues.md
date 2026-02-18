# 現行課題一覧

## 概要

yugastore-javaのコード解析で発見された設計上の問題、コード品質の問題、セキュリティの問題、およびその他の課題を記載する。

## 課題分類

### 1. 設計上の問題

#### 1.1 ユーザーIDのハードコード【重大】

**概要**: ショッピングカートおよびチェックアウト機能でユーザーID `"u1001"` がハードコードされている。

**該当箇所**:
- `api-gateway-microservice/.../domain/ShoppingCartKey.java` - セッションスコープBeanで`userId = "u1001"`
- `api-gateway-microservice/.../controller/ShoppingCartController.java` - `shoppingCartKey.setUserId("u1001")`
- `checkout-microservice/.../domain/ShoppingCartKey.java` - 同上
- `checkout-microservice/.../controller/CheckoutController.java` - `shoppingCartKey.setUserId("u1001")`
- `react-ui/.../rest/DashboardRestConsumer.java` - `params.add("userId", "1")`（さらに別のID）

**影響**: 全ユーザーが同一カートを共有する。マルチユーザー対応が不可能。

**推奨**: ログインサービスとの認証統合を行い、セッションまたはJWTトークンからユーザーIDを取得する仕組みを実装する。

---

#### 1.2 ログインサービスの未統合【重大】

**概要**: ログインマイクロサービス（:8085）はSpring Security + Thymeleafで独立動作しており、React SPAやAPIゲートウェイとの認証統合が行われていない。

**影響**: ログイン機能が実質的に機能していない。全APIが認証なしでアクセス可能。

**推奨**: JWT等のトークンベース認証を導入し、APIゲートウェイで認証を一元管理する。

---

#### 1.3 HTTPメソッドの不整合【中】

**概要**: カートマイクロサービスの内部APIはGETメソッドで定義されているが、状態変更操作（追加・削除）を含む。

**該当箇所**:
- `cart-microservice/.../controller/ShoppingCartController.java`
  - `@GetMapping("/cart-microservice/shoppingCart/addProduct")` - カート追加がGET
  - `@GetMapping("/cart-microservice/shoppingCart/removeProduct")` - カート削除がGET
  - `@GetMapping("/cart-microservice/shoppingCart/clearCart")` - カートクリアがGET

**影響**: RESTful原則に違反。ブラウザのプリフェッチやキャッシュにより意図しない状態変更が発生する可能性。

**推奨**: 状態変更操作にはPOST/PUT/DELETEメソッドを使用する。

---

#### 1.4 セッションスコープBeanの不適切な使用【中】

**概要**: `ShoppingCartKey`がセッションスコープBeanとして定義され、ユーザーIDの保持に使用されているが、値がコントローラーでハードコード上書きされるため、セッションスコープの意味がない。

**該当箇所**:
- `api-gateway-microservice/.../domain/ShoppingCartKey.java` - `@Scope(value = "session")`
- `checkout-microservice/.../domain/ShoppingCartKey.java` - 同上

**推奨**: セッションスコープを適切に活用するか、不要であれば削除する。

---

### 2. コード品質の問題

#### 2.1 重複コード【中】

**概要**: 複数のマイクロサービスで同名・類似のクラスが存在する。

**重複箇所**:
- `ShoppingCartKey`: api-gateway、cart、checkoutの3モジュールに異なる実装で存在
- `ProductCatalogController`: api-gatewayとproductsの2モジュールに存在

**推奨**: 共通ライブラリモジュールを作成し、共有可能なクラスを集約する。

---

#### 2.2 非推奨APIの使用【低】

**概要**: React フロントエンドで非推奨のライフサイクルメソッドを使用。

**該当箇所**:
- `react-ui/frontend/src/components/App/index.js` - `componentWillMount()`（React 16.3以降非推奨）
- `react-ui/frontend/src/components/Products/index.js` - `componentWillReceiveProps()`（React 16.3以降非推奨）

**推奨**: `componentDidMount()`および`getDerivedStateFromProps()`等に移行する。

---

#### 2.3 直接的なstateの変更【低】

**概要**: Reactコンポーネントでthis.stateを直接変更している箇所がある。

**該当箇所**:
- `react-ui/frontend/src/components/ShowProduct/index.js` - `this.state.product_id = "" + new_product_id;`
- `react-ui/frontend/src/components/Cart/index.js` - `this.state.product_id = "" + product_id;`

**影響**: Reactの再レンダリングが正しくトリガーされない可能性がある。

**推奨**: `this.setState()`を使用して状態を更新する。

---

#### 2.4 render内でのAPI呼び出し【低】

**概要**: `ShowProduct`コンポーネントのrender()メソッド内でfetchProductDetailsを呼び出している。

**該当箇所**:
- `react-ui/frontend/src/components/ShowProduct/index.js` (50行目)

**影響**: レンダリングのたびにAPIが呼び出される可能性があり、パフォーマンスに影響。

**推奨**: API呼び出しはライフサイクルメソッド内でのみ行う。

---

### 3. データベースの問題

#### 3.1 未使用テーブル【低】

**概要**: `cronos.product_inventory`テーブルがスキーマで定義されているが、コード上で使用されていない。

**推奨**: 不要であれば削除、将来使用予定であればドキュメント化する。

---

#### 3.2 DDL自動管理のリスク【中】

**概要**: loginサービスの`spring.jpa.hibernate.ddl-auto=create-drop`により、サービス起動ごとにユーザーデータが消失する。

**推奨**: 本番環境では`validate`または`none`に変更し、マイグレーションツール（Flyway等）を導入する。

---

#### 3.3 価格フィールドの型不整合【低】

**概要**: 商品価格が`text`型（文字列）で格納されている一方、注文テーブルでは`float`型で格納されている。

**該当箇所**:
- `cronos.products.price` - text型
- `cronos.orders.product_price` - float型

**影響**: 通貨計算での精度問題、型変換エラーの可能性。

**推奨**: `decimal`型等の精度保証型に統一する。

---

### 4. セキュリティの問題

#### 4.1 認証なしのAPI公開【重大】

**概要**: 商品閲覧、カート操作、チェックアウト等の全APIが認証なしでアクセス可能。

**推奨**: APIゲートウェイレベルで認証を実装する。

---

#### 4.2 DB認証情報のハードコード【中】

**概要**: `application.properties`にデータベースのユーザー名・パスワードが平文で記載されている。

**該当箇所**:
- `cart-microservice/src/main/resources/application.properties`
- `login-microservice/src/main/resources/application.properties`

**推奨**: 環境変数またはシークレット管理サービスを使用する。

---

### 5. インフラ・構成の問題

#### 5.1 DockerベースイメージとJavaバージョンの不整合【中】

**概要**: Dockerfileのベースイメージ（`fabric8/java-jboss-openjdk8-jdk:1.5.4`）はJava 8用だが、pom.xmlではJava 17を指定。

**推奨**: Java 17対応のベースイメージに更新する。

---

#### 5.2 古いフロントエンド依存関係【低】

**概要**: React 16.2.0、react-scripts 1.1.1等、非常に古いバージョンを使用。

**推奨**: React 18以降、最新のビルドツールに更新する。

---

## 課題サマリー

| 優先度 | カテゴリ | 課題数 |
|--------|---------|--------|
| 重大 | 設計・セキュリティ | 3件（ユーザーID固定、認証未統合、認証なしAPI） |
| 中 | 設計・コード・インフラ | 5件 |
| 低 | コード品質・データベース | 5件 |
| **合計** | | **13件** |

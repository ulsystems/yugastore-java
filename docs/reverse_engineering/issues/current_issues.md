# 現行課題一覧

## 概要

本ドキュメントは、yugastore-javaのコード解析により発見された設計上の問題、コード品質の問題、セキュリティの問題、パフォーマンスの問題を記録したものである。

## 課題サマリー

| 重大度 | カテゴリ | 件数 |
|--------|---------|------|
| 高 | セキュリティ | 4 |
| 高 | 設計 | 3 |
| 中 | コード品質 | 5 |
| 中 | パフォーマンス | 2 |
| 低 | データベース | 3 |
| 低 | その他 | 3 |

## 設計上の問題

### ISSUE-D01: login-microserviceの未統合（重大度: 高）

- **箇所:** login-microservice 全体
- **説明:** login-microserviceはEurekaに登録されておらず、他のマイクロサービスと統合されていない。README.mdにも「work in progress」と記載されている。eコマースフローにおける認証・認可が機能していない。
- **影響:** ユーザー認証なしで全操作が可能
- **推奨:** JWT認証を導入し、api-gateway経由でログイン機能を統合する

### ISSUE-D02: 分散トランザクションの未実装（重大度: 高）

- **箇所:** `CheckoutServiceImpl.checkout()`
- **説明:** チェックアウト処理が複数のマイクロサービス（products, cart, checkout）にまたがるが、分散トランザクション（Saga、TCC等）が実装されていない。処理途中で障害が発生した場合、データの一貫性が保証されない。
- **影響:**
  - 在庫が減算されたがカートがクリアされない
  - 注文が作成されたが在庫が更新されない
  - 等の不整合が発生する可能性
- **推奨:** Sagaパターンまたはイベント駆動型アーキテクチャの導入

### ISSUE-D03: ユーザー識別の固定値使用（重大度: 高）

- **箇所:** `ShoppingCartImpl.init()`, `DashboardRestConsumer.checkout()`
- **説明:** カートのユーザーIDが `"anonymous"` に固定されている。また、`DashboardRestConsumer.checkout()` では `userId` が `"1"` にハードコードされている。複数ユーザーの同時利用を想定していない。
- **影響:** 全ユーザーが同一のカートを共有する
- **推奨:** セッション管理とユーザー認証の統合

### ISSUE-D04: エンティティクラスの重複定義（重大度: 中）

- **箇所:**
  - `products-microservice/.../domain/ProductInventory.java`
  - `checkout-microservice/.../domain/ProductInventory.java`
- **説明:** `ProductInventory` エンティティが2つのサービスに重複定義されている。共通ライブラリとして抽出されていない。
- **影響:** 変更時に両方のサービスを修正する必要がある
- **推奨:** 共通ドメインモジュールの作成、またはAPIベースのアクセスに統一

## コード品質の問題

### ISSUE-C01: HTTPメソッドの不適切な使用（重大度: 中）

- **箇所:**
  - `cart-microservice/.../controller/ShoppingCartController.java`: `addProductToCart` が `@GetMapping`
  - `cart-microservice/.../controller/ShoppingCartController.java`: `removeProductFromCart` が `@GetMapping`
- **説明:** 状態を変更する操作（カート追加・削除）にGETメソッドが使用されている。RESTfulな設計原則に反する。
- **影響:** ブラウザのプリフェッチやキャッシュにより意図しない操作が実行される可能性
- **推奨:** POST/PUT/DELETEメソッドに変更

### ISSUE-C02: System.out.printlnの使用（重大度: 低）

- **箇所:** `react-ui/.../rest/DashboardRestConsumer.java` (line 47)
- **説明:** ロギングフレームワーク（SLF4J/Logback）ではなく `System.out.println()` が使用されている。
- **影響:** ログレベル制御、構造化ログができない
- **推奨:** SLF4J `Logger` の使用

### ISSUE-C03: グローバル例外ハンドラーの未実装（重大度: 中）

- **箇所:** 全サービス
- **説明:** `@ControllerAdvice` によるグローバル例外ハンドラーが実装されていない。未処理例外がスタックトレースとしてクライアントに返される可能性がある。
- **影響:** 内部情報の漏洩、不親切なエラーメッセージ
- **推奨:** `@ControllerAdvice` + `@ExceptionHandler` の実装

### ISSUE-C04: 非推奨APIの使用（重大度: 低）

- **箇所:** `react-ui/frontend/src/components/App/index.js`
- **説明:** React の `componentWillMount()` が使用されている。このライフサイクルメソッドはReact 16.3で非推奨となり、React 17で `UNSAFE_componentWillMount` にリネームされた。
- **影響:** React バージョンアップ時に動作しなくなる可能性
- **推奨:** `componentDidMount()` に移行

### ISSUE-C05: 入力バリデーションの不足（重大度: 中）

- **箇所:** products-microservice, cart-microservice, checkout-microservice, api-gateway-microservice
- **説明:** login-microservice以外のサービスで入力バリデーションが実装されていない。APIパラメータの検証が行われていない。
- **影響:** 不正な入力によるエラー、SQLインジェクション等の脆弱性
- **推奨:** Bean Validation（`@Valid`、`@NotBlank`等）の導入

### ISSUE-C06: renderメソッド内での副作用実行（重大度: 中）

- **箇所:** `react-ui/frontend/src/components/ShowProduct/index.js` (line 50)
- **説明:** `render()` メソッド内で `fetchProductDetails()` が呼び出されている。renderは頻繁に呼び出されるため、不必要なAPI呼び出しが発生する。
- **影響:** パフォーマンスの低下、不要なネットワークリクエスト
- **推奨:** `componentDidUpdate()` またはReact Hooksの `useEffect()` に移行

## パフォーマンスの問題

### ISSUE-P01: 関連商品取得のN+1問題（重大度: 中）

- **箇所:** `products-microservice/.../repo/rest/ProductMetadataRestRepo.java`
- **説明:** `getRelatedProducts()` で関連商品リスト（`also_bought`）の各ASINに対して個別にデータベースクエリを発行している。
- **影響:** 関連商品数に比例してクエリ回数が増加（N+1問題）
- **推奨:** バッチクエリ（`WHERE asin IN (...)` ）の使用

### ISSUE-P02: チェックアウト時の逐次処理（重大度: 中）

- **箇所:** `checkout-microservice/.../service/CheckoutServiceImpl.java`
- **説明:** チェックアウト処理でカート内の各商品に対して逐次的にFeignリクエストと在庫チェックを行っている。
- **影響:** カート内商品数に比例して処理時間が増加
- **推奨:** 並列処理（`CompletableFuture`）またはバッチAPIの導入

## データベースの問題

### ISSUE-DB01: 外部キー制約の未設定（重大度: 低）

- **箇所:** `shopping_cart` テーブル（YSQL）
- **説明:** `user_id` および `asin` カラムに外部キー制約が設定されていない。
- **影響:** 参照整合性が保証されない
- **備考:** YCQL（Cassandra互換）では外部キー制約がサポートされないため、YCQLテーブルについてはこの問題は該当しない

### ISSUE-DB02: product_rankingsテーブルの非正規化（重大度: 低）

- **箇所:** `product_rankings` テーブル（YCQL）
- **説明:** `products` テーブルの情報（title, price, imurl等）が `product_rankings` テーブルに複製されている。
- **影響:** データの不整合が発生する可能性（商品情報更新時にランキングテーブルが未更新）
- **備考:** Cassandraの設計パターンとして非正規化は一般的だが、同期メカニズムが必要

### ISSUE-DB03: セカンダリインデックスの未設定（重大度: 低）

- **箇所:** `shopping_cart` テーブル（YSQL）
- **説明:** `user_id` カラムでの検索が頻繁に行われるが、インデックスが設定されていない。
- **影響:** ユーザーIDによるカート検索のパフォーマンスが低下する可能性
- **推奨:** `user_id` カラムにインデックスを追加

## セキュリティの問題

### ISSUE-S01: 全APIの認証バイパス（重大度: 高）

- **箇所:** `api-gateway-microservice/.../config/SecurityConfiguration.java`
- **説明:** `antMatchers("/**").permitAll()` により全リクエストが認証なしで通過する
- **詳細:** [security_overview.md](../security/security_overview.md) 参照

### ISSUE-S02: CSRF保護の無効化（重大度: 高）

- **箇所:** `api-gateway-microservice/.../config/SecurityConfiguration.java`
- **説明:** `csrf().disable()` によりCSRF保護が無効化されている
- **詳細:** [security_overview.md](../security/security_overview.md) 参照

### ISSUE-S03: データベース認証情報の平文保存（重大度: 高）

- **箇所:** `cart-microservice/src/main/resources/application.properties`, `login-microservice/src/main/resources/application.properties`
- **説明:** データベースのユーザー名/パスワードが平文でプロパティファイルに記載されている
- **詳細:** [security_overview.md](../security/security_overview.md) 参照

### ISSUE-S04: サービス間通信の認証なし（重大度: 高）

- **箇所:** 全マイクロサービス間のFeign通信
- **説明:** マイクロサービス間のHTTP通信に認証メカニズムがない
- **詳細:** [security_overview.md](../security/security_overview.md) 参照

## その他の問題

### ISSUE-O01: CI/CDパイプラインの不在（重大度: 低）

- **箇所:** リポジトリ全体
- **説明:** GitHub Actions、Jenkinsfile等のCI/CDパイプライン設定が確認されなかった
- **推奨:** CI/CDパイプラインの構築（ビルド、テスト、デプロイの自動化）

### ISSUE-O02: テストコードの不足（重大度: 中）

- **箇所:** 全サービス
- **説明:** ユニットテスト、統合テストがほぼ存在しない
- **推奨:** テストカバレッジの向上（JUnit 5、Mockito、Spring Boot Test）

### ISSUE-O03: Spring Boot Actuatorの未導入（重大度: 低）

- **箇所:** 全サービス
- **説明:** Spring Boot Actuatorが依存関係に含まれておらず、ヘルスチェック・メトリクスエンドポイントが提供されていない
- **推奨:** Actuatorの導入による運用監視機能の強化

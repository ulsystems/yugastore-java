# セキュリティ概要

## 概要

本ドキュメントは、yugastore-javaのセキュリティに関する設計・実装状況を記録する。認証・認可、データ保護、通信セキュリティ、既知の脆弱性を分析する。

---

## 1. 認証（Authentication）

### 1.1 ログインサービスの認証

**実装**: login-microservice にて Spring Security フォームベース認証を実装。

| 項目 | 詳細 |
|------|------|
| 認証方式 | Spring Security フォームログイン |
| パスワードハッシュ | BCrypt（`BCryptPasswordEncoder`） |
| ユーザーストア | YugabyteDB YSQL `username`テーブル |
| セッション管理 | サーバーサイドHTTPセッション |
| ログアウト | セッション無効化（`invalidateHttpSession(true)`） |

**設定** (`WebSecurityConfig.java`):
```java
http
  .authorizeRequests()
    .antMatchers("/resources/**", "/registration").permitAll()
    .anyRequest().authenticated()
  .and()
    .formLogin().loginPage("/login").permitAll()
  .and()
    .logout().logoutSuccessUrl("/login").invalidateHttpSession(true);
```

### 1.2 他サービスの認証状況

| サービス | 認証 | 備考 |
|---------|------|------|
| react-ui (8080) | **なし** | 認証なしで全機能アクセス可能 |
| api-gateway (8081) | **なし** | 認証なしで全APIアクセス可能 |
| products (8082) | **なし** | Eureka経由で直接アクセス可能 |
| cart (8083) | **なし** | Eureka経由で直接アクセス可能 |
| checkout (8086) | **なし** | Eureka経由で直接アクセス可能 |
| login (8085) | **あり** | Spring Security実装 |

**問題**: login-microserviceの認証は独立しており、他のマイクロサービスとの連携がない。APIゲートウェイでの認証ゲートキーピングが未実装。

---

## 2. 認可（Authorization）

### 2.1 ロールベースアクセス制御

**テーブル構成**:
- `username`: ユーザーアカウント
- `role`: ロール定義
- `username_roles`: ユーザーとロールの多対多関連

**現状の問題**:
- ロールに基づくアクセス制御ルールが定義されていない
- 新規ユーザー登録時に`roleRepository.findAll()`で全ロールが自動割り当てされる
- エンドポイントレベルのロールベース制御（`@PreAuthorize`等）が未実装

### 2.2 APIレベルの認可

| エンドポイント | 認可チェック |
|-------------|-----------|
| 商品閲覧API | なし（公開） |
| カート操作API | なし |
| チェックアウトAPI | なし |
| ログイン/登録 | なし（公開） |

---

## 3. 入力検証とインジェクション対策

### 3.1 CQLインジェクション【重大】

**箇所**: `CheckoutServiceImpl.java`

**内容**: CQL文が文字列連結で構築されている。PreparedStatementやパラメータバインディングが使用されていない。

```java
// 脆弱なコード
updateCartpreparedStatement.append(" UPDATE product_inventory SET quantity = quantity - "
    + entry.getValue() + " where asin = '" + entry.getKey() + "' ;");
```

### 3.2 Spring Data によるSQLインジェクション対策

**YSQL側**: Spring Data JPAの`@Query`アノテーションとパラメータバインディング（`:userId`等）を使用しており、SQLインジェクションに対しては適切に保護されている。

```java
// 安全なコード例（ShoppingCartRepository）
@Query("SELECT * FROM shopping_cart WHERE user_id = :userId")
Optional<List<ShoppingCart>> findProductsInCartByUserId(@Param("userId") String userId);
```

### 3.3 入力バリデーション

| 箇所 | バリデーション | 備考 |
|------|-------------|------|
| ユーザー登録 | あり | UserValidator: ユーザー名重複、パスワード一致確認 |
| カート追加 | なし | asinパラメータの検証なし |
| チェックアウト | 部分的 | 在庫数チェックのみ |
| 商品検索 | なし | カテゴリ名の検証なし |

---

## 4. 通信セキュリティ

### 4.1 サービス間通信

| 項目 | 状態 |
|------|------|
| TLS/SSL | 未設定（HTTP平文通信） |
| サービス間認証 | なし（Eureka登録のみ） |
| APIキー | なし |
| mTLS | なし |

### 4.2 CORS設定

明示的なCORS設定は確認されていない。React UIがSpring Bootに同梱されているため、同一オリジンで動作する設計。

### 4.3 CSRF保護

| サービス | CSRF保護 |
|---------|---------|
| login-microservice | Spring Securityデフォルト（有効） |
| api-gateway | なし |
| react-ui | なし |

---

## 5. データ保護

### 5.1 個人情報（PII）

| データ | 保存場所 | 暗号化 |
|--------|---------|--------|
| ユーザー名 | YSQL `username`テーブル | なし（平文） |
| パスワード | YSQL `username`テーブル | BCryptハッシュ |
| 注文詳細 | YCQL `orders`テーブル | なし（平文） |

### 5.2 機密情報の管理

- データベース接続情報は`application.yml`に平文で記載
- シークレット管理ツール（Vault、AWS Secrets Manager等）の使用なし
- `.gitignore`にシークレットファイルの除外設定なし

---

## 6. 依存関係のセキュリティ

### 6.1 使用フレームワークのバージョン

| ライブラリ | バージョン | 備考 |
|----------|----------|------|
| Spring Boot | 2.6.3 | 2023年11月にEOL。セキュリティパッチが提供されない |
| Spring Security | 5.6.x | Spring Boot 2.6.3に含まれるバージョン |
| YugabyteDB Java Driver | 4.6.0-yb-10 | Cassandraドライバーベース |
| React | 16.2.0 | 2017年リリース。多数の既知脆弱性 |

### 6.2 EOLコンポーネント

- **Spring Boot 2.6.x**: End of Life到達済み。Spring Boot 3.xへの移行を推奨
- **React 16.2.0**: 大幅に古いバージョン。React 18.xへの移行を推奨
- **WebSecurityConfigurerAdapter**: Spring Security 5.7で非推奨化

---

## 7. セキュリティ推奨事項

### 優先度：高
1. CQLインジェクション対策としてPreparedStatementを使用する
2. APIゲートウェイに認証・認可機構を追加する（JWT等）
3. ユーザーIDのハードコードを認証情報からの取得に変更する
4. Spring Boot 3.x / Spring Security 6.xへバージョンアップする

### 優先度：中
5. 全サービス間通信をTLS化する
6. CSRF保護をAPI Gateway / React UIに追加する
7. 入力バリデーションを全エンドポイントに追加する
8. Spring Boot Actuatorのセキュリティ設定を追加する

### 優先度：低
9. Reactを最新バージョンにアップデートする
10. データベース接続情報をシークレット管理ツールで管理する
11. セキュリティヘッダー（CSP, X-Frame-Options等）を追加する

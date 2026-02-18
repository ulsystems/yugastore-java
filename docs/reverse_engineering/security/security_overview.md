# セキュリティ概要

## 概要

本ドキュメントは、yugastore-javaのセキュリティ関連の設計・実装を記録したものである。

## 認証・認可の全体像

```mermaid
graph TB
    subgraph "認証なし"
        UI[react-ui :8080]
        AG[api-gateway :8081]
        PS[products :8082]
        CS[cart :8083]
        CO[checkout :8086]
    end

    subgraph "認証あり（独立）"
        LG[login :8085<br/>Spring Security<br/>フォーム認証]
    end

    Browser[ブラウザ] -->|認証不要| UI
    Browser -->|フォーム認証| LG
    UI --> AG
    AG --> PS
    AG --> CS
    AG --> CO
```

## サービス別セキュリティ設定

### api-gateway-microservice

**クラス:** `SecurityConfiguration`

```java
@Override
protected void configure(HttpSecurity http) throws Exception {
    http
      .authorizeRequests()
        .antMatchers("/**").permitAll()
      .and()
        .csrf().disable()
      .and()
        .httpBasic().disable();
}
```

| 設定項目 | 値 | 備考 |
|---------|-----|------|
| 認証要否 | 全リクエスト許可（`permitAll()`） | 認証バイパス |
| CSRF保護 | 無効 | `csrf().disable()` |
| HTTP Basic認証 | 無効 | `httpBasic().disable()` |

**評価:** 全てのリクエストが認証なしで通過する。本番運用には不適切。

### login-microservice

**クラス:** `WebSecurityConfig`, `SecurityConfig`

| 設定項目 | 値 | 備考 |
|---------|-----|------|
| パスワードエンコーダー | BCryptPasswordEncoder | 業界標準のハッシュアルゴリズム |
| 認証方式 | フォームベース認証 | Spring Security標準 |
| セッション管理 | Spring Securityデフォルト | HttpSession |
| ロール管理 | ロールベースアクセス制御（RBAC） | `@ManyToMany` User ↔ Role |

**認証フロー:**

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant C as UserController
    participant V as UserValidator
    participant S as UserServiceImpl
    participant D as UserDetailsServiceImpl
    participant DB as YugabyteDB YSQL

    Note over U,DB: ユーザー登録フロー
    U->>C: POST /registration
    C->>V: validate(user)
    V->>DB: findByUsername(username)
    alt ユーザー名重複
        V-->>C: エラー（重複）
    else バリデーション通過
        C->>S: save(user)
        S->>S: BCrypt.encode(password)
        S->>DB: roleRepository.findAll()
        S->>DB: userRepository.save(user)
        C-->>U: リダイレクト → /welcome
    end

    Note over U,DB: ログインフロー
    U->>C: POST /login (Spring Security処理)
    C->>D: loadUserByUsername(username)
    D->>DB: findByUsername(username)
    alt ユーザー存在
        D-->>C: UserDetails（権限付き）
        C-->>U: ログイン成功 → /welcome
    else ユーザー不在
        D-->>C: UsernameNotFoundException
        C-->>U: ログイン失敗
    end
```

### 他のマイクロサービス

| サービス | セキュリティ設定 |
|---------|---------------|
| products-microservice | なし（認証・認可未実装） |
| cart-microservice | なし（認証・認可未実装） |
| checkout-microservice | なし（認証・認可未実装） |
| eureka-server-local | なし（認証・認可未実装） |

## サービス間通信のセキュリティ

| 通信経路 | 暗号化 | 認証 | 備考 |
|---------|-------|------|------|
| ブラウザ → react-ui | なし（HTTP） | なし | HTTPS未設定 |
| react-ui → api-gateway | なし（HTTP） | なし | 内部通信 |
| api-gateway → 各サービス | なし（HTTP） | なし | Feign経由 |
| checkout → products/cart | なし（HTTP） | なし | Feign経由 |
| サービス → YugabyteDB | なし | localプロファイル: 認証なし | cloudプロファイル: 認証あり |

## データベース認証

### YCQL接続

| プロファイル | クラス | 認証 |
|------------|--------|------|
| local | `YugabyteLocalConfig` | なし（デフォルト） |
| cloud | `YugabyteCloudConfig` | ユーザー名/パスワード認証 |

### YSQL接続

| 設定 | 値 | 備考 |
|------|-----|------|
| URL | `jdbc:postgresql://localhost:5433/yugabyte` | |
| ユーザー名 | （設定ファイル参照） | プロパティファイルに平文で記載されている |
| パスワード | （設定ファイル参照） | プロパティファイルに平文で記載されている |

## PII（個人情報）の取り扱い

| データ | 保存場所 | 暗号化 | 備考 |
|--------|---------|-------|------|
| ユーザー名 | users テーブル（YSQL） | なし（平文） | |
| パスワード | users テーブル（YSQL） | BCryptハッシュ | 適切に保護 |
| ユーザーID | shopping_cart, orders | なし（平文） | 現状は"anonymous"固定 |

## セキュリティ上の懸念事項

### 重大度: 高

1. **全APIエンドポイントが認証不要**
   - api-gatewayが全リクエストを `permitAll()` で許可
   - カート操作、チェックアウトが認証なしで実行可能
   - 他ユーザーのカートを操作できる可能性

2. **CSRF保護の無効化**
   - api-gatewayで `csrf().disable()` が設定
   - クロスサイトリクエストフォージェリ攻撃に対して脆弱

3. **データベース認証情報の平文保存**
   - `application.properties` にユーザー名/パスワードが平文で記載
   - 環境変数やシークレット管理ツールの使用を推奨

4. **サービス間通信の認証なし**
   - マイクロサービス間のHTTP通信に認証がない
   - 内部ネットワークからの不正アクセスが可能

### 重大度: 中

5. **HTTPS未設定**
   - 全通信がHTTPで行われている
   - 通信内容の盗聴が可能

6. **セッション管理の不備**
   - cart-microserviceでセッションスコープのBeanが使用されているが、ユーザー識別は "anonymous" 固定
   - 複数ユーザーの同時利用を想定していない

7. **入力バリデーションの不足**
   - login-microservice以外のサービスで入力バリデーションが未実装
   - SQLインジェクション、XSSなどの攻撃に対する防御が不十分

### 重大度: 低

8. **Spring Boot Actuator未導入**
   - セキュリティ監視やヘルスチェックのエンドポイントが未提供

9. **ログイン機能の未統合**
   - login-microserviceが他のサービスと統合されていない
   - README.mdにも「work in progress」と記載

## 推奨事項

1. API GatewayにJWT認証を導入し、全エンドポイントを保護する
2. CSRF保護を有効化する（SPA向けにはダブルサブミットクッキーパターンを検討）
3. データベース認証情報を環境変数またはシークレット管理ツールで管理する
4. サービス間通信にmTLSまたはサービスメッシュ（Istio等）を導入する
5. HTTPS（TLS）を全通信に適用する
6. 入力バリデーションを全サービスに実装する
7. Spring Boot Actuatorを導入し、セキュリティ監視を強化する
8. login-microserviceをメインのeコマースフローに統合する

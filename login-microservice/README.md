# Login Microservice

Yugastore の認証・認可を担当するマイクロサービスです。ユーザーの登録・ログイン機能を提供します。

> **注意**: 本モジュールは現在開発中です。

## 概要

Login Microservice は、Yugastore Eコマースアプリケーションにおけるユーザー認証・認可機能を提供するマイクロサービスです。Spring Security を利用したフォームベース認証と、YugabyteDB の YSQL (PostgreSQL互換API) によるユーザーデータ管理を行います。

## 技術スタック

| 項目 | 技術 |
|------|------|
| フレームワーク | Spring Boot 2.6.3 |
| 言語 | Java 17 |
| セキュリティ | Spring Security |
| データアクセス | Spring Data JPA |
| データベース | YugabyteDB (YSQL - PostgreSQL互換API) |
| パスワード暗号化 | BCryptPasswordEncoder |
| ビューテンプレート | JSP (JSTL) |
| ビルドツール | Maven |
| ポート | 8085 |

## プロジェクト構成

```
login-microservice/
├── pom.xml
├── src/main/java/com/yugabyte/app/yugastore/
│   ├── YugastoreLoginService.java      # アプリケーションメインクラス
│   ├── SecurityConfig.java             # パスワードエンコーダー設定
│   ├── WebSecurityConfig.java          # Webセキュリティ設定
│   ├── model/
│   │   ├── User.java                   # ユーザーエンティティ
│   │   └── Role.java                   # ロールエンティティ
│   ├── repo/
│   │   ├── UserRepository.java         # ユーザーリポジトリ
│   │   └── RoleRepository.java         # ロールリポジトリ
│   ├── service/
│   │   ├── UserService.java            # ユーザーサービスインターフェース
│   │   ├── UserServiceImpl.java        # ユーザーサービス実装
│   │   ├── SecurityService.java        # セキュリティサービスインターフェース
│   │   ├── SecurityServiceImpl.java    # セキュリティサービス実装
│   │   └── UserDetailsServiceImpl.java # Spring Security UserDetailsService実装
│   ├── validator/
│   │   └── UserValidator.java          # ユーザー入力バリデーション
│   └── web/
│       └── UserController.java         # ユーザー関連コントローラー
├── src/main/resources/
│   ├── application.yml                 # アプリケーション設定
│   └── validation.properties           # バリデーションメッセージ
└── src/main/webapp/
    ├── login.jsp                       # ログインページ
    ├── registration.jsp                # ユーザー登録ページ
    ├── welcome.jsp                     # ウェルカムページ
    └── resources/css/                  # スタイルシート
```

## 前提条件

- **Java 17** 以上がインストールされていること
- **Maven** がインストールされていること
- **YugabyteDB** が起動しており、YSQL API (ポート 5433) でアクセス可能であること
- YSQL に必要なテーブル (`username`, `role`, および関連テーブル) が作成済みであること

### データベーステーブル

本サービスは以下のテーブルを使用します（Hibernate の `ddl-auto` は `none` に設定されているため、事前にテーブルを作成する必要があります）。

- **`username`** テーブル - ユーザーアカウント情報 (id, username, password)
- **`role`** テーブル - ユーザーロール情報 (id, name)
- **`username_roles`** テーブル - ユーザーとロールの多対多リレーション

## ビルド方法

プロジェクトルートまたは `login-microservice` ディレクトリで以下のコマンドを実行します。

```bash
# login-microservice ディレクトリで実行する場合
cd login-microservice
mvn clean package

# プロジェクトルートから実行する場合（全モジュールをビルド）
mvn clean package -pl login-microservice
```

## 起動方法

```bash
cd login-microservice
mvn spring-boot:run
```

または、ビルド済みの JAR ファイルを直接実行します。

```bash
java -jar login-microservice/target/login-microservice-0.0.1-SNAPSHOT.jar
```

起動後、`http://localhost:8085` でサービスにアクセスできます。

### データベース接続設定の変更

デフォルトでは `127.0.0.1:5433` の PostgreSQL (YSQL) に接続します。接続先を変更する場合は、起動時にプロパティを指定してください。

```bash
mvn spring-boot:run \
  -Dspring-boot.run.arguments="--spring.datasource.url=jdbc:postgresql://<ホスト>:<ポート>/<データベース名>"
```

## APIエンドポイント

| メソッド | パス | 説明 | 認証 |
|----------|------|------|------|
| GET | `/login` | ログインページを表示 | 不要 |
| POST | `/login` | ログイン処理を実行（Spring Securityが処理） | 不要 |
| GET | `/registration` | ユーザー登録ページを表示 | 不要 |
| POST | `/registration` | 新規ユーザーを登録 | 不要 |
| GET | `/` , `/welcome` | ウェルカムページ（Yugastore UIへリダイレクト） | 必要 |
| POST | `/logout` | ログアウト処理（セッション無効化後、ログインページへリダイレクト） | 必要 |

## セキュリティ設定

### 認証方式

Spring Security によるフォームベース認証を採用しています。

- **パスワード暗号化**: `BCryptPasswordEncoder` を使用してパスワードをハッシュ化して保存
- **CSRF保護**: Spring Security のデフォルトCSRF保護が有効
- **セッション管理**: ログアウト時にHTTPセッションを無効化

### アクセス制御

| パス | アクセス |
|------|----------|
| `/resources/**` | 全ユーザーに許可（静的リソース） |
| `/registration` | 全ユーザーに許可 |
| `/login` | 全ユーザーに許可 |
| その他すべてのパス | 認証済みユーザーのみ |

### 主要クラス

- **`SecurityConfig`** - `BCryptPasswordEncoder` Beanの定義
- **`WebSecurityConfig`** - HTTPセキュリティ設定、認証マネージャー設定、`UserDetailsService` との連携

## 設定項目

`application.yml` で以下の設定が可能です。

| 設定キー | デフォルト値 | 説明 |
|----------|-------------|------|
| `server.port` | `8085` | サーバーのリッスンポート |
| `spring.datasource.url` | `jdbc:postgresql://127.0.0.1:5433/postgres` | YSQL データベース接続URL |
| `spring.datasource.username` | `postgres` | データベースユーザー名 |
| `spring.datasource.password` | (空文字) | データベースパスワード |
| `spring.jpa.hibernate.ddl-auto` | `none` | Hibernateのスキーマ自動生成設定 |
| `spring.jpa.show-sql` | `true` | SQLログの出力有無 |
| `yugastore.redirect.url` | `https://yugastore-ui.cfapps.io` | ログイン後のリダイレクト先URL |
| `logging.level.root` | `info` | ログレベル |

## バリデーションルール

ユーザー登録時に以下のバリデーションが適用されます。

| フィールド | ルール | エラーメッセージ |
|-----------|--------|-----------------|
| ユーザー名 | 必須入力 | This field is required. |
| ユーザー名 | 6〜32文字 | Please use between 6 and 32 characters. |
| ユーザー名 | 重複不可 | Someone already has that username. |
| パスワード | 必須入力 | This field is required. |
| パスワード | 8〜32文字 | Try one with at least 8 characters. |
| パスワード確認 | パスワードと一致 | These passwords don't match. |

## 依存ライブラリ

- **Spring Boot Starter Web** - Webアプリケーション基盤
- **Spring Boot Starter Data JPA** - データアクセス (JPA/Hibernate)
- **Spring Boot Starter Security** - 認証・認可
- **PostgreSQL Driver** - YugabyteDB YSQL 接続用
- **Spring Boot Starter Tomcat** - 組み込みサーブレットコンテナ
- **Tomcat Embed Jasper** - JSP サポート
- **JSTL** - JSP Standard Tag Library

## 関連サービス

本マイクロサービスは Yugastore アプリケーションの一部です。他のサービスについてはプロジェクトルートの [README.md](../README.md) を参照してください。

| サービス | ポート | 説明 |
|----------|--------|------|
| Eureka Server | 8761 | サービスディスカバリ |
| API Gateway | 8081 | APIゲートウェイ |
| Products Service | 8082 | 商品カタログ管理 |
| Cart Service | 8083 | ショッピングカート管理 |
| **Login Service** | **8085** | **認証・認可（本サービス）** |
| Checkout Service | 8086 | チェックアウト処理 |
| React UI | 8080 | フロントエンド |

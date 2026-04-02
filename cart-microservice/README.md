# Cart Microservice

## 概要

Cart Microservice は、[Yugastore](https://github.com/ulsystems/yugastore-java) Eコマースアプリケーションにおけるショッピングカート管理マイクロサービスです。ユーザーのショッピングカートに対する商品の追加・削除・表示・クリア機能を提供します。

データベースには [YugabyteDB](https://www.yugabyte.com/) の YSQL（PostgreSQL互換API）を使用しており、高可用性・低レイテンシ・マルチリージョン対応を実現しています。

## 技術スタック

| 項目 | 詳細 |
|------|------|
| フレームワーク | Spring Boot 2.6.3 |
| クラウド基盤 | Spring Cloud 2021.0.0 |
| 言語 | Java 17 |
| データベース | YugabyteDB（YSQL - PostgreSQL互換API） |
| ORM | Spring Data JPA（Hibernate） |
| サービスディスカバリ | Netflix Eureka Client |
| ポート | 8083 |

### 依存ライブラリ

- **Spring Boot Starter Data JPA** - データアクセス層（JPA/Hibernate）
- **Spring Boot Starter Data REST** - RESTful データリポジトリの自動公開
- **Spring Boot Starter Web** - Webアプリケーション機能
- **Spring Boot Starter Security** - セキュリティ機能
- **Spring Cloud Starter Netflix Eureka Client** - サービスディスカバリへの登録
- **PostgreSQL Driver** - YugabyteDB（YSQL）への接続ドライバ
- **Spring Boot Starter Actuator** - ヘルスチェック・メトリクス
- **Spring Boot DevTools** - 開発時のホットリロード

## プロジェクト構成

```
cart-microservice/
├── src/
│   ├── main/
│   │   ├── java/com/yugabyte/app/yugastore/cart/
│   │   │   ├── YugastoreCart.java              # メインクラス（SpringBootApplication）
│   │   │   ├── controller/
│   │   │   │   └── ShoppingCartController.java # REST APIコントローラ
│   │   │   ├── service/
│   │   │   │   └── ShoppingCartImpl.java       # ビジネスロジック実装
│   │   │   ├── domain/
│   │   │   │   ├── ShoppingCart.java           # カートエンティティ
│   │   │   │   └── ShoppingCartKey.java        # 複合キークラス
│   │   │   ├── repositories/
│   │   │   │   └── ShoppingCartRepository.java # データアクセスリポジトリ
│   │   │   └── security/
│   │   │       └── SecurityConfiguration.java  # セキュリティ設定
│   │   └── resources/
│   │       ├── application.yml                 # アプリケーション設定
│   │       └── bootstrap.yml                   # Eureka接続設定
│   └── test/
│       └── java/com/yugabyte/app/yugastore/
│           └── YugastoreCartTests.java         # テストクラス
├── Dockerfile                                   # Docker用ビルドファイル
├── pom.xml                                      # Maven設定ファイル
└── manifest.yml                                 # Cloud Foundryマニフェスト
```

## 前提条件

本サービスを起動する前に、以下が必要です。

1. **Java 17** がインストールされていること
2. **Maven** がインストールされていること（または同梱の `mvnw` を使用）
3. **YugabyteDB** が起動していること
   - デフォルト接続先: `127.0.0.1:5433`
   - データベース: `postgres`
4. **Eureka Server** が起動していること
   - デフォルト接続先: `http://localhost:8761/eureka`
5. **データベーススキーマ** が作成済みであること

### データベーススキーマ

YugabyteDB の YSQL シェル（`ysqlsh`）で以下のSQLを実行してください。

```sql
CREATE TABLE shopping_cart(
  cart_key TEXT NOT NULL,
  user_id TEXT NOT NULL,
  asin TEXT NOT NULL,
  time_added TEXT NOT NULL,
  quantity INT NOT NULL,
  PRIMARY KEY (cart_key)
);
```

> **注意:** `spring.jpa.hibernate.ddl-auto` が `update` に設定されているため、テーブルが存在しない場合は Hibernate が自動的に作成を試みます。ただし、本番環境では手動でスキーマを作成することを推奨します。

## ビルド方法

プロジェクトルート（`cart-microservice/` ディレクトリ）で以下のコマンドを実行します。

```bash
# Maven Wrapperを使用する場合
./mvnw clean package -DskipTests

# グローバルにインストールされた Maven を使用する場合
mvn clean package -DskipTests
```

ビルドが成功すると、`target/cart-microservice-0.0.1-SNAPSHOT.jar` が生成されます。

## 起動方法

### 方法1: Maven で直接起動

```bash
./mvnw spring-boot:run
```

### 方法2: JAR ファイルから起動

```bash
java -jar target/cart-microservice-0.0.1-SNAPSHOT.jar
```

### 方法3: 接続先を指定して起動

YugabyteDB や Eureka Server のアドレスがデフォルトと異なる場合、起動時にパラメータを指定できます。

```bash
java -jar target/cart-microservice-0.0.1-SNAPSHOT.jar \
  --spring.datasource.url=jdbc:postgresql://<YugabyteDB_HOST>:5433/postgres \
  --eureka.client.serviceUrl.defaultZone=http://<EUREKA_HOST>:8761/eureka
```

起動後、サービスは `http://localhost:8083` でリクエストを受け付けます。

## 主要な API エンドポイント

すべてのエンドポイントは `/cart-microservice` をベースパスとしています。

### 商品をカートに追加

```
GET /cart-microservice/shoppingCart/addProduct?userid={userId}&asin={asin}
```

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `userid` | String | ユーザーID |
| `asin` | String | 商品ID（ASIN） |

**レスポンス例:**
```
"Added to Cart"
```

カート内に同じ商品が既に存在する場合、数量が1つ増加します。

### カート内の商品一覧を取得

```
GET /cart-microservice/shoppingCart/productsInCart?userid={userId}
```

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `userid` | String | ユーザーID |

**レスポンス例:**
```json
{
  "ASIN001": 2,
  "ASIN002": 1
}
```

キーが商品ID（ASIN）、値が数量の Map を返します。

### カートから商品を削除

```
GET /cart-microservice/shoppingCart/removeProduct?userid={userId}&asin={asin}
```

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `userid` | String | ユーザーID |
| `asin` | String | 商品ID（ASIN） |

**レスポンス例:**
```
"Removing from Cart"
```

数量が2以上の場合は1つ減少し、数量が1の場合はカートから完全に削除されます。

### カートをクリア（全商品削除）

```
GET /cart-microservice/shoppingCart/clearCart?userid={userId}
```

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `userid` | String | ユーザーID |

**レスポンス例:**
```
"Clearing Cart, Checkout successful"
```

指定ユーザーのカート内のすべての商品を削除します。チェックアウト完了時に呼び出されます。

## Docker での実行方法

### Docker イメージのビルド

Maven の `package` フェーズで Docker イメージが自動的にビルドされます。

```bash
./mvnw clean package -DskipTests
```

または手動でビルドする場合:

```bash
docker build -t yugastore-cart:v0.1 .
```

### Docker コンテナの起動

```bash
docker run -d \
  --name yugastore-cart \
  -p 8083:8083 \
  -e ipaddr=<ホストIPアドレス> \
  yugastore-cart:v0.1
```

> **注意:** コンテナ内からホストの YugabyteDB や Eureka Server に接続する場合、`ipaddr` にホストマシンのIPアドレスを指定してください。

## 設定項目

### application.yml

| 設定キー | デフォルト値 | 説明 |
|----------|-------------|------|
| `server.port` | `8083` | サービスのリッスンポート |
| `spring.application.name` | `cart-microservice` | アプリケーション名（Eureka登録名） |
| `spring.jpa.database` | `postgresql` | データベースの種類 |
| `spring.jpa.hibernate.ddl-auto` | `update` | スキーマ自動更新モード |
| `spring.jpa.properties.hibernate.dialect` | `org.hibernate.dialect.PostgreSQLDialect` | Hibernateダイアレクト |
| `spring.jpa.show-sql` | `true` | SQL文をログ出力する |
| `spring.datasource.url` | `jdbc:postgresql://127.0.0.1:5433/postgres` | YSQL接続URL |
| `spring.datasource.username` | `postgres` | データベースユーザー名 |
| `spring.datasource.password` | _(空文字)_ | データベースパスワード |

### bootstrap.yml

| 設定キー | デフォルト値 | 説明 |
|----------|-------------|------|
| `eureka.instance.hostname` | `localhost` | Eurekaインスタンスのホスト名 |
| `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` | Eureka Serverの接続先URL |

### 環境変数

| 環境変数 | 説明 |
|----------|------|
| `EUREKA_URI` | Eureka Server の URL を上書きする場合に使用 |

## 関連サービス

Yugastore アプリケーション全体は以下のマイクロサービスで構成されています。

| サービス | ポート | 説明 |
|----------|--------|------|
| Eureka Server | 8761 | サービスディスカバリ |
| API Gateway | 8081 | APIゲートウェイ |
| Products Microservice | 8082 | 商品カタログ管理 |
| **Cart Microservice** | **8083** | **ショッピングカート管理（本サービス）** |
| Login Microservice | 8085 | ユーザー認証 |
| Checkout Microservice | 8086 | チェックアウト処理 |
| React UI | 8080 | フロントエンド |

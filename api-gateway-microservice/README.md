# API Gateway Microservice

## 概要

`api-gateway-microservice` は、Yugastore Eコマースアプリケーションにおける **APIゲートウェイ** です。全ての外部APIリクエストを受け付け、バックエンドの各マイクロサービスへリクエストをルーティングする役割を担います。

フロントエンド（React UI）はこのAPIゲートウェイとのみ通信し、商品カタログの取得やショッピングカート操作などの全ての機能をこのサービス経由で利用します。

## アーキテクチャ上の役割

```
┌──────────┐     ┌─────────────────────┐     ┌──────────────────────┐
│ React UI │────▶│ API Gateway (8081)  │────▶│ products-microservice│
│  (8080)  │     │                     │     │       (8082)         │
└──────────┘     │                     │     └──────────────────────┘
                 │                     │     ┌──────────────────────┐
                 │                     │────▶│  cart-microservice   │
                 │                     │     │       (8083)         │
                 │                     │     └──────────────────────┘
                 │                     │     ┌──────────────────────┐
                 │                     │────▶│checkout-microservice │
                 │                     │     │       (8086)         │
                 └─────────────────────┘     └──────────────────────┘
                          │
                          ▼
                 ┌─────────────────────┐
                 │  Eureka Server      │
                 │      (8761)         │
                 └─────────────────────┘
```

- **Eureka Client** としてサービスディスカバリに登録し、他のマイクロサービスの位置を動的に解決します
- **OpenFeign** を使用して、各マイクロサービスへの REST 通信を宣言的に定義しています
- **Spring Security** により、全エンドポイントへのアクセス制御を構成しています（現在は全リクエストを許可）

## 技術スタック

| カテゴリ | 技術 / バージョン |
|---|---|
| 言語 | Java 17 |
| フレームワーク | Spring Boot 2.6.3 |
| Spring Cloud | 2021.0.0 |
| サービス間通信 | Spring Cloud OpenFeign |
| サービスディスカバリ | Spring Cloud Netflix Eureka Client |
| セキュリティ | Spring Security |
| Web | Spring Web, Spring Data REST |
| JSON処理 | Jackson, Gson |
| バリデーション | Hibernate Validator 7.0.1 |
| 監視 | Spring Boot Actuator |
| ビルドツール | Maven |
| コンテナ | Docker (eclipse-temurin:17-jre) |

## 前提条件

- **Java 17** 以上がインストールされていること
- **Maven 3.x** がインストールされていること（または同梱の `mvnw` を使用）
- **Eureka Server** が起動していること（デフォルト: `http://localhost:8761/eureka`）
- 通信先のマイクロサービスが起動・登録されていること：
  - `products-microservice`（ポート 8082）
  - `cart-microservice`（ポート 8083）
  - `checkout-microservice`（ポート 8086）

## ビルド方法

```bash
# プロジェクトルートから
cd api-gateway-microservice

# テストをスキップしてビルド
mvn clean package -DskipTests

# Maven Wrapperを使用する場合
./mvnw clean package -DskipTests
```

ビルドが成功すると、`target/api-gateway-microservice-0.0.1-SNAPSHOT.jar` が生成されます。

> **注意**: `mvn package` 実行時に Docker ビルドも自動的に実行されます（`exec-maven-plugin` による設定）。Docker を使用しない場合は、Docker デーモンが起動していなくてもビルド自体は成功しますが、Docker イメージの作成ステップでエラーが出る場合があります。

## 起動方法

### Maven で起動

```bash
cd api-gateway-microservice
mvn spring-boot:run
```

### JAR ファイルで起動

```bash
java -jar target/api-gateway-microservice-0.0.1-SNAPSHOT.jar
```

起動後、`http://localhost:8081` でAPIリクエストを受け付けます。

### 環境変数による設定変更

```bash
# Eureka Server のURLを変更する場合
java -jar target/api-gateway-microservice-0.0.1-SNAPSHOT.jar \
  --eureka.client.serviceUrl.defaultZone=http://eureka-host:8761/eureka

# ポートを変更する場合
java -jar target/api-gateway-microservice-0.0.1-SNAPSHOT.jar \
  --server.port=9081
```

## 主要なAPIエンドポイント

全てのエンドポイントは `/api/v1` をベースパスとしています。

### 商品カタログ API

| メソッド | パス | 説明 | パラメータ |
|---|---|---|---|
| `GET` | `/api/v1/products` | 商品一覧を取得 | `limit` (件数), `offset` (開始位置) |
| `GET` | `/api/v1/product/{asin}` | 商品の詳細情報を取得 | `asin` (商品ID) |
| `GET` | `/api/v1/products/category/{category}` | カテゴリ別の商品一覧を取得 | `category` (カテゴリ名), `limit`, `offset` |

### ショッピングカート API

| メソッド | パス | 説明 | パラメータ |
|---|---|---|---|
| `POST` | `/api/v1/shoppingCart` | カート内の商品一覧を取得 | なし |
| `POST` | `/api/v1/shoppingCart/addProduct` | 商品をカートに追加 | `asin` (商品ID) |
| `POST` | `/api/v1/shoppingCart/removeProduct` | 商品をカートから削除 | `asin` (商品ID) |
| `POST` | `/api/v1/shoppingCart/checkout` | チェックアウト（注文確定） | なし |

### リクエスト例

```bash
# 商品一覧を取得（先頭10件）
curl http://localhost:8081/api/v1/products?limit=10&offset=0

# 商品の詳細情報を取得
curl http://localhost:8081/api/v1/product/B00123ABCD

# カテゴリ別の商品一覧を取得
curl http://localhost:8081/api/v1/products/category/Electronics?limit=10&offset=0

# 商品をカートに追加
curl -X POST "http://localhost:8081/api/v1/shoppingCart/addProduct?asin=B00123ABCD"

# カート内の商品一覧を取得
curl -X POST http://localhost:8081/api/v1/shoppingCart

# チェックアウト
curl -X POST http://localhost:8081/api/v1/shoppingCart/checkout
```

## Docker での実行方法

### Docker イメージのビルド

```bash
cd api-gateway-microservice
docker build -t yugastore-apiserver:v0.1 .
```

> **注意**: ビルド前に `mvn clean package -DskipTests` で JAR ファイルを生成しておく必要があります。

### Docker コンテナの起動

```bash
docker run -d \
  --name yugastore-apiserver \
  -p 8081:8081 \
  -e ipaddr=<ホストIPアドレス> \
  yugastore-apiserver:v0.1
```

`ipaddr` には、Eureka Server に登録する際のホスト名（IPアドレス）を指定します。

## 設定項目

### application.yml

| プロパティ | デフォルト値 | 説明 |
|---|---|---|
| `spring.application.name` | `api-gateway-microservice` | アプリケーション名（Eureka登録名） |
| `server.port` | `8081` | サーバーのリッスンポート |

### bootstrap.yml

| プロパティ | デフォルト値 | 説明 |
|---|---|---|
| `eureka.instance.hostname` | `localhost` | Eurekaインスタンスのホスト名 |
| `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` | Eureka Serverの接続先URL |

### セキュリティ設定

`SecurityConfiguration` クラスにより、以下のセキュリティ設定が適用されています：

- 全てのリクエストを認証なしで許可（`permitAll`）
- HTTP Basic 認証は無効
- CSRF 保護は無効

### REST 設定

`CustomRestMvcConfiguration` クラスにより、Spring Data REST のベースパスが `/api/v1` に設定されています。

## プロジェクト構成

```
api-gateway-microservice/
├── Dockerfile                          # Docker イメージ定義
├── README.md                           # このファイル
├── pom.xml                             # Maven 設定ファイル
├── mvnw / mvnw.cmd                     # Maven Wrapper
└── src/
    ├── main/
    │   ├── java/com/yugabyte/app/yugastore/
    │   │   ├── YugastoreApiGateway.java              # メインクラス
    │   │   ├── config/
    │   │   │   ├── CustomRestMvcConfiguration.java    # REST設定
    │   │   │   └── SecurityConfiguration.java         # セキュリティ設定
    │   │   ├── controller/
    │   │   │   ├── ProductCatalogController.java      # 商品カタログAPI
    │   │   │   └── ShoppingCartController.java        # ショッピングカートAPI
    │   │   ├── domain/
    │   │   │   ├── CheckoutStatus.java                # チェックアウト状態
    │   │   │   ├── ImageInfo.java                     # 画像情報
    │   │   │   ├── Order.java                         # 注文情報
    │   │   │   ├── ProductInventory.java              # 商品在庫
    │   │   │   ├── ProductMetadata.java               # 商品メタデータ
    │   │   │   ├── ProductRanking.java                # 商品ランキング
    │   │   │   └── ProductRankingKey.java             # ランキングキー
    │   │   ├── rest/clients/
    │   │   │   ├── CheckoutRestClient.java            # チェックアウトFeignクライアント
    │   │   │   ├── ProductCatalogRestClient.java      # 商品カタログFeignクライアント
    │   │   │   └── ShoppingCartRestClient.java        # カートFeignクライアント
    │   │   └── service/
    │   │       ├── CheckoutServiceRest.java           # チェックアウトサービスI/F
    │   │       ├── ProductCatalogServiceRest.java     # 商品カタログサービスI/F
    │   │       ├── ShoppingCartServiceRest.java       # カートサービスI/F
    │   │       └── impl/
    │   │           ├── CheckoutServiceRestImpl.java   # チェックアウト実装
    │   │           ├── ProductCatalogServiceRestImpl.java  # 商品カタログ実装
    │   │           └── ShoppingCartServiceRestImpl.java    # カート実装
    │   └── resources/
    │       ├── application.yml                        # アプリケーション設定
    │       └── bootstrap.yml                          # ブートストラップ設定
    └── test/
        └── java/com/example/demo/
            └── CassandraClientApplicationTests.java   # テストクラス
```

## 関連サービス

| サービス名 | ポート | 説明 |
|---|---|---|
| `eureka-server-local` | 8761 | サービスディスカバリ |
| `react-ui` | 8080 | フロントエンドUI |
| `products-microservice` | 8082 | 商品カタログ管理 |
| `cart-microservice` | 8083 | ショッピングカート管理 |
| `checkout-microservice` | 8086 | チェックアウト処理 |
| `login-microservice` | 8085 | ユーザー認証 |


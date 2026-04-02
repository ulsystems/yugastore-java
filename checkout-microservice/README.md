# Checkout Microservice

## 概要

Checkout Microservice は、[Yugastore](https://github.com/ulsystems/yugastore-java) アプリケーションにおけるチェックアウト（購入手続き）と注文処理を担当するマイクロサービスです。

ユーザーのショッピングカートに含まれる商品の在庫確認、注文の作成、在庫の更新、およびカートのクリアを一連のトランザクションとして処理します。YugabyteDB の YCQL（Cassandra 互換 API）を使用してデータアクセスを行い、分散トランザクションにより在庫の整合性を保証します。

### 主な機能

- ショッピングカート内の商品の在庫確認
- 在庫不足時のエラーハンドリング
- 注文の作成と注文合計金額の計算
- YugabyteDB のトランザクション機能を利用した在庫更新と注文登録の原子的実行
- チェックアウト完了後のカートクリア

## 技術スタック

| 項目 | 技術 |
|------|------|
| フレームワーク | Spring Boot 2.6.3 |
| クラウド基盤 | Spring Cloud 2021.0.0 |
| データベース | YugabyteDB（YCQL / Cassandra 互換 API） |
| データアクセス | Spring Data Cassandra |
| データベースドライバ | Yugabyte Java Driver 4.6.0-yb-10 |
| Java バージョン | Java 17 |
| サービス間通信 | Spring Cloud OpenFeign |
| サービスディスカバリ | Netflix Eureka Client |
| セキュリティ | Spring Security |
| バリデーション | Hibernate Validator 7.0.1.Final |
| 監視 | Spring Boot Actuator |
| ビルドツール | Maven |

### YCQL について

本サービスは YugabyteDB の **YCQL**（Yugabyte Cloud Query Language）を使用しています。YCQL は Apache Cassandra 互換の API であり、Spring Data Cassandra を通じてデータアクセスを行います。

使用するテーブル（キースペース: `cronos`）:

- **`product_inventory`** - 商品の在庫情報（ASIN, 数量）
- **`orders`** - 注文情報（注文ID, ユーザーID, 注文詳細, 注文時刻, 注文合計）

## 前提条件

本サービスを起動する前に、以下が準備されている必要があります。

1. **Java 17** がインストールされていること
2. **Maven** がインストールされていること
3. **YugabyteDB** が起動しており、YCQL ポート（デフォルト: 9042）でアクセス可能であること
4. **データベーススキーマ** が作成済みであること（`resources/schema.cql` を実行）
5. **Eureka Server**（`eureka-server-local`）がポート 8761 で起動していること
6. **Products Microservice**（`products-microservice`）が起動していること（商品詳細の取得に使用）
7. **Cart Microservice**（`cart-microservice`）が起動していること（カート情報の取得に使用）

## ビルド方法

プロジェクトルートから Maven を使用してビルドします。

```bash
# checkout-microservice ディレクトリに移動
cd checkout-microservice

# ビルド（Docker イメージのビルドをスキップする場合）
mvn clean package -DskipTests -Dexec.skip=true

# ビルド（Docker イメージも同時にビルドする場合）
mvn clean package -DskipTests
```

ビルド成果物は `target/checkout-microservice-0.0.1-SNAPSHOT.jar` に生成されます。

## 起動方法

### ローカル環境での起動

```bash
cd checkout-microservice

# Maven を使用して起動
mvn spring-boot:run

# または、JAR ファイルを直接実行
java -jar target/checkout-microservice-0.0.1-SNAPSHOT.jar
```

デフォルトでは以下の設定で起動します。

| 設定項目 | デフォルト値 |
|----------|-------------|
| サーバーポート | 8086 |
| YugabyteDB ホスト | 127.0.0.1 |
| YCQL ポート | 9042 |
| キースペース | cronos |
| Eureka Server | http://localhost:8761/eureka |
| Spring プロファイル | local |

### 起動オプションの指定

```bash
java -jar target/checkout-microservice-0.0.1-SNAPSHOT.jar \
  --server.port=8086 \
  --cronos.yugabyte.hostname=<YugabyteDBホスト> \
  --cronos.yugabyte.port=9042
```

## API エンドポイント

### チェックアウト（購入手続き）

カート内の商品の在庫を確認し、注文を作成します。

```
POST /checkout-microservice/shoppingCart/checkout
```

**レスポンス（成功時）:**

```json
{
  "status": "SUCCESS",
  "orderNumber": "<注文ID（UUID）>",
  "orderDetails": "Customer bought these Items:  Product: <商品名>, Quantity: <数量>; Order Total is : <合計金額>"
}
```

**レスポンス（失敗時 - 在庫不足）:**

```json
{
  "status": "FAILURE",
  "orderNumber": "",
  "orderDetails": "Product is Out of Stock!"
}
```

**処理フロー:**

1. Cart Microservice からカート内の商品一覧を取得
2. 各商品の在庫数を `product_inventory` テーブルから確認
3. Products Microservice から商品詳細（価格等）を取得
4. 在庫不足の場合は `NotEnoughProductsInStockException` をスロー
5. YugabyteDB のトランザクション（`BEGIN TRANSACTION ... END TRANSACTION`）で在庫更新と注文登録を原子的に実行
6. Cart Microservice を呼び出してカートをクリア

### ヘルスチェック（Actuator）

Spring Boot Actuator が有効になっているため、以下のエンドポイントも利用可能です。

```
GET /actuator/health
```

## Docker での実行方法

### Docker イメージのビルド

Maven ビルド時に自動的に Docker イメージが作成されます。

```bash
cd checkout-microservice

# ビルドと Docker イメージ作成
mvn clean package -DskipTests
```

イメージ名: `yugastore-checkout:v0.1`

手動でイメージをビルドする場合:

```bash
docker build -t yugastore-checkout:v0.1 .
```

### Docker コンテナの実行

```bash
docker run -d \
  --name yugastore-checkout \
  -p 8086:8086 \
  -e ipaddr=<YugabyteDBホストのIPアドレス> \
  yugastore-checkout:v0.1
```

`ipaddr` 環境変数は、YugabyteDB のホストアドレスおよび Eureka インスタンスのホスト名として使用されます。

### Dockerfile の内容

```dockerfile
FROM eclipse-temurin:17-jre
COPY ./target/checkout-microservice-0.0.1-SNAPSHOT.jar /
EXPOSE 8086
ARG ipaddr
CMD java -jar /checkout-microservice-0.0.1-SNAPSHOT.jar --server.port=8086 --eureka.instance.preferIpAddress=true --eureka.instance.hostname=$ipaddr --cronos.yugabyte.hostname=$ipaddr
```

## 設定項目

### application.yaml

| プロパティ | 説明 | デフォルト値 |
|-----------|------|-------------|
| `server.port` | サービスのリッスンポート | `8086` |
| `spring.application.name` | アプリケーション名（Eureka 登録名） | `checkout-microservice` |
| `spring.profiles.active` | アクティブプロファイル（`local` または `cloud`） | `local` |
| `cronos.yugabyte.hostname` | YugabyteDB のホスト名 | `127.0.0.1` |
| `cronos.yugabyte.port` | YCQL の接続ポート | `9042` |
| `cronos.yugabyte.keyspace` | 使用するキースペース名 | `cronos` |

### bootstrap.yaml（Eureka 設定）

| プロパティ | 説明 | デフォルト値 |
|-----------|------|-------------|
| `eureka.instance.hostname` | Eureka インスタンスのホスト名 | `localhost` |
| `eureka.client.serviceUrl.defaultZone` | Eureka Server の URL | `http://localhost:8761/eureka` |

### プロファイル

| プロファイル | 説明 |
|-------------|------|
| `local` | ローカル開発環境向け。YugabyteDB に認証なしで接続 |
| `cloud` | クラウド環境向け。YugabyteDB にユーザー名・パスワード認証で接続 |

`cloud` プロファイルでは、以下の追加設定が必要です。

| プロパティ | 説明 | デフォルト値 |
|-----------|------|-------------|
| `cronos.yugabyte.username` | YCQL 認証ユーザー名 | `cassandra` |
| `cronos.yugabyte.password` | YCQL 認証パスワード | `cassandra` |

## プロジェクト構成

```
checkout-microservice/
├── Dockerfile                  # Docker イメージ定義
├── application.yml             # 基本設定
├── manifest.yml                # Cloud Foundry デプロイ設定
├── mvnw / mvnw.cmd             # Maven Wrapper
├── pom.xml                     # Maven プロジェクト定義
└── src/
    ├── main/
    │   ├── java/com/yugabyte/app/yugastore/cronoscheckoutapi/
    │   │   ├── YugastoreCheckout.java          # メインクラス（アプリケーションエントリポイント）
    │   │   ├── config/
    │   │   │   ├── SecurityConfiguration.java  # Spring Security 設定（全リクエスト許可）
    │   │   │   ├── YugabyteAppProperties.java  # YugabyteDB プロパティ
    │   │   │   ├── YugabyteCloudConfig.java    # クラウド環境用 Cassandra 設定
    │   │   │   └── YugabyteLocalConfig.java    # ローカル環境用 Cassandra 設定
    │   │   ├── controller/
    │   │   │   └── CheckoutController.java     # チェックアウト REST コントローラ
    │   │   ├── domain/
    │   │   │   ├── CheckoutStatus.java         # チェックアウト結果ステータス
    │   │   │   ├── Order.java                  # 注文エンティティ（orders テーブル）
    │   │   │   ├── ProductInventory.java       # 商品在庫エンティティ（product_inventory テーブル）
    │   │   │   ├── ProductMetadata.java        # 商品メタデータ（Products Service から取得）
    │   │   │   ├── ProductRanking.java         # 商品ランキング
    │   │   │   └── ProductRankingKey.java      # 商品ランキング複合キー
    │   │   ├── exception/
    │   │   │   └── NotEnoughProductsInStockException.java  # 在庫不足例外
    │   │   ├── repositories/
    │   │   │   ├── ProductInventoryRepo.java       # CrudRepository インターフェース
    │   │   │   └── ProductInventoryRepository.java # CassandraRepository インターフェース
    │   │   ├── rest/clients/
    │   │   │   ├── ProductCatalogRestClient.java   # Products Service Feign クライアント
    │   │   │   └── ShoppingCartRestClient.java     # Cart Service Feign クライアント
    │   │   └── service/
    │   │       └── CheckoutServiceImpl.java        # チェックアウトビジネスロジック
    │   └── resources/
    │       ├── application.yaml    # アプリケーション設定
    │       └── bootstrap.yaml      # Eureka 設定
    └── test/
        └── java/com/yugabyte/app/yugastore/cronoscheckoutapi/
            └── CronosCheckoutApiApplicationTests.java  # テストクラス
```

## 他のマイクロサービスとの連携

本サービスは以下のマイクロサービスと OpenFeign を通じて連携しています。

| サービス | Eureka 登録名 | 用途 |
|---------|--------------|------|
| Products Microservice | `products-microservice` | 商品詳細情報（価格等）の取得 |
| Cart Microservice | `cart-microservice` | カート内商品の取得、カートのクリア |

## 関連リソース

- [Yugastore Java（親プロジェクト）](https://github.com/ulsystems/yugastore-java)
- [YugabyteDB ドキュメント](https://docs.yugabyte.com/)
- [YCQL リファレンス](https://docs.yugabyte.com/latest/api/ycql/)
- [Spring Data Cassandra](https://spring.io/projects/spring-data-cassandra)

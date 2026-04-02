# Products Microservice

商品カタログを管理するマイクロサービスです。Yugastore（マイクロサービスベースのEコマースアプリケーション）の一部として、カテゴリ別の商品一覧取得、商品詳細の参照、売上ランキングによる人気商品の表示などの機能を提供します。

## 技術スタック

| 項目 | 技術 |
|------|------|
| フレームワーク | Spring Boot 2.6.3 |
| クラウド基盤 | Spring Cloud 2021.0.0 |
| データベース | YugabyteDB（YCQL - Cassandra互換API） |
| データアクセス | Spring Data Cassandra |
| DBドライバ | Yugabyte Java Driver 4.6.0-yb-10 |
| Java バージョン | 17 |
| サービスディスカバリ | Netflix Eureka Client |
| サービス間通信 | OpenFeign |
| ポート | 8082 |

### データベースAPI について

本サービスは YugabyteDB の **YCQL（Yugabyte Cloud Query Language）** を使用しています。YCQL は Apache Cassandra 互換の API であり、Spring Data Cassandra を通じてデータアクセスを行います。接続先のデフォルトポートは `9042` です。

## 前提条件

- **Java 17** 以上がインストールされていること
- **Maven 3.6** 以上がインストールされていること
- **YugabyteDB** が起動しており、YCQL ポート（デフォルト: 9042）でアクセス可能であること
- **Eureka Server**（`eureka-server-local` モジュール）がポート 8761 で起動していること
- YugabyteDB に `cronos` キースペースおよび必要なテーブル（`products`, `product_rankings`）が作成済みであること

### データベースのセットアップ

プロジェクトルートの `resources/schema.cql` を使用してスキーマを作成します。

```bash
# YugabyteDB の ycqlsh で実行
ycqlsh -f resources/schema.cql
```

サンプルデータのロードには `resources/dataload.sh` スクリプトを使用します。

```bash
cd resources
./dataload.sh
```

## ビルド方法

プロジェクトルートまたは本モジュールディレクトリで Maven を使用してビルドします。

```bash
# products-microservice ディレクトリで実行
mvn clean package -DskipTests

# プロジェクトルートから本モジュールのみビルドする場合
mvn clean package -DskipTests -pl products-microservice
```

ビルドが成功すると、`target/products-microservice-0.0.1-SNAPSHOT.jar` が生成されます。

## 起動方法

### ローカル起動

Eureka Server が起動していることを確認した上で、以下のコマンドで起動します。

```bash
mvn spring-boot:run
```

または、ビルド済みの JAR ファイルから直接起動できます。

```bash
java -jar target/products-microservice-0.0.1-SNAPSHOT.jar
```

起動後、`http://localhost:8082` でサービスが利用可能になります。

### 設定のカスタマイズ

YugabyteDB の接続先やポートを変更する場合は、起動時にプロパティを指定します。

```bash
java -jar target/products-microservice-0.0.1-SNAPSHOT.jar \
  --cronos.yugabyte.hostname=<YugabyteDBのホスト> \
  --cronos.yugabyte.port=<YCQLポート> \
  --eureka.instance.hostname=<Eurekaに登録するホスト名>
```

## 主要な API エンドポイント

すべてのエンドポイントはベースパス `/products-microservice` の下に配置されています。

| メソッド | パス | 説明 | パラメータ |
|----------|------|------|------------|
| GET | `/products-microservice/product/{asin}` | 商品IDを指定して商品詳細を取得 | `asin` - 商品ID（パス） |
| GET | `/products-microservice/products` | 商品一覧をページネーション付きで取得 | `limit` - 取得件数, `offset` - オフセット |
| GET | `/products-microservice/products/category/{category}` | カテゴリ別の商品ランキング一覧を取得 | `category` - カテゴリ名（パス）, `limit` - 取得件数, `offset` - オフセット |

### Spring Data REST エンドポイント

Spring Data REST により、以下のエンドポイントも自動的に公開されます。

| メソッド | パス | 説明 |
|----------|------|------|
| GET | `/product` | 商品メタデータの REST リソース |
| GET | `/productmetadata/relatedproducts?asin={asin}` | 関連商品（一緒に購入された商品等）の画像情報を取得 |

### レスポンス例

**商品詳細（`/products-microservice/product/{asin}`）**

```json
{
  "id": "B00123ABCD",
  "brand": "SampleBrand",
  "categories": ["Electronics", "Accessories"],
  "imUrl": "https://example.com/image.jpg",
  "price": 29.99,
  "title": "Sample Product",
  "description": "商品の説明文",
  "num_reviews": 150,
  "avg_stars": 4.5
}
```

## データモデル

### ProductMetadata（`products` テーブル）

商品の静的な属性情報を格納するエンティティです。

| フィールド | 型 | CQL カラム | 説明 |
|-----------|------|------------|------|
| id | String | asin (PK) | 商品の一意識別子（ASIN） |
| title | String | title | 商品名 |
| description | String | description | 商品の説明文 |
| price | Double | price | 価格 |
| brand | String | brand | ブランド名 |
| imUrl | String | imurl | 商品画像の URL |
| categories | Set\<String\> | categories | 所属カテゴリ一覧 |
| also_bought | List\<String\> | also_bought | 一緒に購入された商品の ASIN リスト |
| also_viewed | List\<String\> | also_viewed | 一緒に閲覧された商品の ASIN リスト |
| bought_together | List\<String\> | bought_together | セットで購入された商品の ASIN リスト |
| buy_after_viewing | List\<String\> | buy_after_viewing | 閲覧後に購入された商品の ASIN リスト |
| num_reviews | Integer | num_reviews | レビュー数 |
| num_stars | Double | num_stars | 星の合計数 |
| avg_stars | Double | avg_stars | 平均星評価 |

### ProductRanking（`product_rankings` テーブル）

カテゴリごとの商品売上ランキング情報を格納するエンティティです。

| フィールド | 型 | CQL カラム | 説明 |
|-----------|------|------------|------|
| asin | String | asin (PK - パーティションキー) | 商品の一意識別子 |
| category | String | category (PK - クラスタリングキー) | カテゴリ名 |
| salesRank | int | sales_rank | 売上ランキング順位 |
| title | String | title | 商品名 |
| price | Double | price | 価格 |
| imUrl | String | imurl | 商品画像の URL |
| num_reviews | Integer | num_reviews | レビュー数 |
| num_stars | Double | num_stars | 星の合計数 |
| avg_stars | Double | avg_stars | 平均星評価 |

## Docker での実行方法

### Docker イメージのビルド

Maven のパッケージフェーズで自動的に Docker イメージがビルドされます。

```bash
mvn clean package -DskipTests
```

上記コマンドにより `yugastore-products:v0.1` というイメージが作成されます。

手動でビルドする場合：

```bash
docker build -t yugastore-products:v0.1 .
```

### Docker コンテナの起動

```bash
docker run -d \
  -p 8082:8082 \
  -e ipaddr=<YugabyteDB/Eurekaのホストアドレス> \
  yugastore-products:v0.1
```

コンテナ内では以下の設定で起動されます：
- サーバーポート: 8082
- Eureka 登録時に IP アドレスを優先使用
- YugabyteDB の接続先を `ipaddr` 環境変数で指定

## 設定項目

### application.yml

| プロパティ | デフォルト値 | 説明 |
|-----------|-------------|------|
| `spring.profiles.active` | `local` | アクティブプロファイル |
| `spring.application.name` | `products-microservice` | サービス名（Eureka 登録名） |
| `server.port` | `8082` | サーバーの待ち受けポート |
| `cronos.yugabyte.keyspace` | `cronos` | YugabyteDB のキースペース名 |
| `cronos.yugabyte.hostname` | `127.0.0.1` | YugabyteDB ホスト名 |
| `cronos.yugabyte.port` | `9042` | YugabyteDB YCQL ポート |

### bootstrap.yml

| プロパティ | デフォルト値 | 説明 |
|-----------|-------------|------|
| `eureka.instance.hostname` | `localhost` | Eureka に登録するホスト名 |
| `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` | Eureka Server の URL |

## プロジェクト構成

```
products-microservice/
├── pom.xml                          # Maven ビルド設定
├── Dockerfile                       # Docker イメージ定義
├── application.yml                  # 外部設定ファイル
├── src/
│   └── main/
│       ├── java/com/yugabyte/app/yugastore/
│       │   ├── YugastoreProducts.java              # メインクラス（エントリーポイント）
│       │   ├── config/
│       │   │   ├── YugabyteYCQLConfig.java          # YCQL 接続設定
│       │   │   └── SecurityConfiguration.java       # セキュリティ設定（全エンドポイント許可）
│       │   ├── controller/
│       │   │   └── ProductCatalogController.java    # REST コントローラー
│       │   ├── domain/
│       │   │   ├── ProductMetadata.java             # 商品メタデータエンティティ
│       │   │   ├── ProductRanking.java              # 商品ランキングエンティティ
│       │   │   ├── ProductRankingKey.java           # ランキングの複合主キー
│       │   │   ├── ProductInventory.java            # 商品在庫エンティティ
│       │   │   ├── ImageInfo.java                   # 関連商品画像情報
│       │   │   ├── Order.java                       # 注文エンティティ
│       │   │   └── CheckoutStatus.java              # チェックアウトステータス
│       │   ├── repo/
│       │   │   ├── ProductMetadataRepo.java         # 商品メタデータリポジトリ
│       │   │   ├── ProductRankingRepository.java    # 商品ランキングリポジトリ
│       │   │   ├── ProductInventoryRepository.java  # 商品在庫リポジトリ
│       │   │   └── rest/
│       │   │       └── ProductMetadataRestRepo.java # REST リソースコントローラー
│       │   ├── service/
│       │   │   ├── ProductService.java              # 商品サービスインターフェース
│       │   │   ├── ProductRankingService.java       # ランキングサービスインターフェース
│       │   │   ├── ProductInventoryService.java     # 在庫サービスインターフェース
│       │   │   └── impl/
│       │   │       ├── ProductServiceImpl.java      # 商品サービス実装
│       │   │       ├── ProductRankingServiceImpl.java # ランキングサービス実装
│       │   │       └── ProductInventoryServiceImpl.java # 在庫サービス実装
│       │   └── exception/
│       │       └── NotEnoughProductsInStockException.java # 在庫不足例外
│       └── resources/
│           ├── application.yml                      # アプリケーション設定
│           └── bootstrap.yml                        # Eureka 接続設定
└── target/                          # ビルド成果物
```

## 依存ライブラリ

| ライブラリ | 用途 |
|-----------|------|
| spring-boot-starter-data-cassandra | Cassandra（YCQL）データアクセス |
| spring-boot-starter-web | REST API の提供 |
| spring-boot-starter-data-rest | Spring Data REST による自動 REST エンドポイント |
| spring-boot-starter-security | セキュリティ設定 |
| spring-boot-starter-actuator | ヘルスチェック・メトリクス |
| spring-cloud-starter-netflix-eureka-client | サービスディスカバリ（Eureka） |
| spring-cloud-starter-openfeign | 宣言的 REST クライアント |
| yugabyte java-driver-core | YugabyteDB YCQL ドライバ |
| jackson-core / jackson-databind / jackson-annotations | JSON シリアライゼーション |
| gson | JSON ユーティリティ |
| hibernate-validator | バリデーション |

## 関連モジュール

Yugastore アプリケーション全体は以下のマイクロサービスで構成されています。

| モジュール | ポート | 説明 |
|-----------|--------|------|
| eureka-server-local | 8761 | サービスディスカバリ |
| api-gateway-microservice | 8081 | API ゲートウェイ |
| **products-microservice** | **8082** | **商品カタログ（本モジュール）** |
| cart-microservice | 8083 | ショッピングカート |
| login-microservice | 8085 | ユーザー認証 |
| checkout-microservice | 8086 | チェックアウト・注文処理 |
| react-ui | 8080 | フロントエンド（React） |

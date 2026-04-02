# Eureka Server Local

Netflix Eureka を使用したサービスディスカバリサーバーです。Yugastore アプリケーションを構成する全マイクロサービスがこの Eureka サーバーに登録し、動的にサービスの場所（ホスト名、IPアドレス、ポートなど）を発見できるようにします。

## 技術スタック

| 技術 | バージョン |
|------|-----------|
| Java | 17 |
| Spring Boot | 2.6.3 |
| Spring Cloud | 2021.0.0 |
| Spring Cloud Netflix Eureka Server | - |
| Maven | 3.x |

## 前提条件

- **Java 17** 以上がインストールされていること
- **Maven 3.x** がインストールされていること
- Docker を使用する場合は **Docker** がインストールされていること

## ビルド方法

プロジェクトルート（`eureka-server-local/`）で以下のコマンドを実行します。

```bash
mvn clean package -DskipTests
```

ビルドが成功すると、`target/eureka-server-local-0.0.1-SNAPSHOT.jar` が生成されます。

## 起動方法

### Maven を使用する場合

```bash
mvn spring-boot:run
```

### JAR ファイルを直接実行する場合

```bash
java -jar target/eureka-server-local-0.0.1-SNAPSHOT.jar
```

起動後、デフォルトではポート **8761** でサーバーが起動します。

## 動作確認方法

ブラウザで以下の URL にアクセスし、Eureka ダッシュボードが表示されることを確認します。

```
http://localhost:8761
```

ダッシュボードでは、登録済みのマイクロサービス一覧やサーバーのステータスを確認できます。

## Docker での実行方法

### イメージのビルド

`mvn clean package` を実行すると、自動的に Docker イメージ `yugastore-eureka-server:v0.1` がビルドされます。

手動でビルドする場合は以下のコマンドを実行します。

```bash
docker build -t yugastore-eureka-server:v0.1 .
```

### コンテナの起動

```bash
docker run -d -p 8761:8761 yugastore-eureka-server:v0.1
```

## 設定項目

### application.yml（デフォルト設定）

| 設定項目 | 値 | 説明 |
|---------|-----|------|
| `server.port` | `8761` | Eureka サーバーのリッスンポート |
| `eureka.client.register-with-eureka` | `false` | 自身を Eureka に登録しない（サーバー自体は登録不要） |
| `eureka.client.fetch-registry` | `false` | レジストリ情報を取得しない |
| `logging.level.root` | `info` | ルートログレベル |
| `logging.level.com.netflix.eureka` | `OFF` | Eureka 内部ログを無効化 |
| `logging.level.com.netflix.discovery` | `OFF` | ディスカバリ内部ログを無効化 |

### application-cloud.yml（Cloud Foundry 用設定）

Cloud Foundry 環境にデプロイする場合に使用される設定です。`manifest.yml` と合わせて使用します。

| 設定項目 | 説明 |
|---------|------|
| `eureka.instance.nonSecurePort` | Cloud Foundry のルーター用ポート（80） |
| `eureka.instance.hostname` | VCAP 環境変数から取得したホスト名 |
| `eureka.client.serviceUrl.defaultZone` | Eureka サーバー自身の URL |

## 主要クラス

### `YugastoreEurekaServer`

```
src/main/java/com/yugabyte/yugastore/eureka/YugastoreEurekaServer.java
```

`@EnableEurekaServer` と `@SpringBootApplication` アノテーションが付与されたメインクラスです。Spring Boot アプリケーションとして起動し、Eureka サーバー機能を有効化します。

## 親プロジェクトとの関係

このモジュールは **Yugastore** マルチモジュール Maven プロジェクトの一部です。

- **親プロジェクト**: `com.yugabyte.app.yugastore:yugastore:1.0.0`（ルートの `pom.xml`）
- **モジュール名**: `eureka-server-local`
- **グループID**: `com.yugabyte.yugastore`
- **アーティファクトID**: `eureka-server-local`
- **バージョン**: `0.0.1-SNAPSHOT`

Yugastore は以下のマイクロサービスで構成されています。

| モジュール | 説明 | ポート |
|-----------|------|--------|
| `eureka-server-local` | サービスディスカバリサーバー（本モジュール） | 8761 |
| `api-gateway-microservice` | API ゲートウェイ | 8081 |
| `products-microservice` | 商品カタログサービス | 8082 |
| `cart-microservice` | ショッピングカートサービス | 8083 |
| `login-microservice` | ログインサービス | 8085 |
| `checkout-microservice` | チェックアウトサービス | 8086 |
| `react-ui` | React フロントエンド | 8080 |

全マイクロサービスは起動時にこの Eureka サーバーに自身を登録し、他のサービスとの通信時にサービスディスカバリを利用します。

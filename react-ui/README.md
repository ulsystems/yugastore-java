# react-ui - Yugastore フロントエンドモジュール

## 概要

`react-ui` は、Yugastore Eコマースアプリケーションの **Reactベースのフロントエンド** モジュールです。  
React で構築されたSPA（シングルページアプリケーション）を Spring Boot アプリケーションとしてパッケージングし、単一の JAR ファイルとして配布します。

フロントエンドは **API Gateway (`api-gateway-microservice`)** とのみ通信し、商品一覧の表示、カート操作、チェックアウトなどの機能を提供します。

## アーキテクチャ

```
┌─────────────────────────────────────────────────┐
│                  react-ui (port 8080)            │
│                                                  │
│  ┌──────────────┐     ┌───────────────────────┐  │
│  │  React SPA   │────▶│  Spring Boot ラッパー  │  │
│  │ (frontend/)  │     │  (REST コントローラー) │  │
│  └──────────────┘     └───────────┬───────────┘  │
│                                   │              │
└───────────────────────────────────┼──────────────┘
                                    │ HTTP
                                    ▼
                        ┌───────────────────────┐
                        │  API Gateway (8081)    │
                        │  api-gateway-          │
                        │  microservice          │
                        └───────────────────────┘
```

### 主要クラス

| クラス名 | 説明 |
|---|---|
| `YugastoreFrontend` | Spring Boot アプリケーションのメインクラス（エントリーポイント） |
| `CronosProductsController` | 商品表示・カート操作の REST コントローラー。フロントエンドからのリクエストを受け付ける |
| `DashboardRestConsumer` | API Gateway との通信コンポーネント。`RestTemplate` を使用して API Gateway の REST API を呼び出す |
| `CronosConfig` | アプリケーションの設定クラス（`RestTemplate` Bean の定義など） |

### API エンドポイント

`CronosProductsController` が提供するエンドポイント一覧：

| メソッド | パス | 説明 |
|---|---|---|
| GET | `/products` | ホームページ用の商品一覧を取得 |
| GET | `/products/category/{category}` | カテゴリ別の商品一覧を取得 |
| GET | `/products/details?asin={asin}` | 商品の詳細情報を取得 |
| POST | `/cart/add?asin={asin}` | カートに商品を追加 |
| POST | `/cart/get` | カートの内容を表示 |
| POST | `/cart/getCart` | カートの内容を取得 |
| POST | `/cart/remove?asin={asin}` | カートから商品を削除 |
| POST | `/cart/checkout` | チェックアウトを実行 |

## 技術スタック

| カテゴリ | 技術 | バージョン |
|---|---|---|
| フロントエンド | React | 16.x |
| フロントエンド | React Router | 4.x |
| フロントエンド | React Bootstrap | 0.32.4 |
| フロントエンド | Axios | 0.18.x |
| サーバーサイド | Spring Boot | 2.6.3 |
| サーバーサイド | Java | 17 |
| ビルドツール | Node.js | v16.13.2 |
| ビルドツール | npm | 8.0.0 |
| ビルドツール | Maven | 3.x |
| ライブラリ | Gson | (Spring Boot 管理) |
| ライブラリ | Spring Boot DevTools | (Spring Boot 管理) |

## 前提条件

### 必須ソフトウェア

- **Java 17** 以上
- **Maven 3.x**（Node.js / npm は Maven プラグインが自動でインストールするため手動インストール不要）

### 他のマイクロサービス

`react-ui` が正常に動作するためには、以下のマイクロサービスが起動している必要があります：

| サービス | ポート | 説明 |
|---|---|---|
| `eureka-server-local` | 8761 | サービスディスカバリ |
| `api-gateway-microservice` | 8081 | API Gateway（react-ui の通信先） |
| `products-microservice` | 8082 | 商品カタログサービス |
| `cart-microservice` | 8083 | ショッピングカートサービス |
| `checkout-microservice` | 8086 | チェックアウトサービス |

## ビルド方法

### Maven によるビルド（推奨）

プロジェクトルートまたは `react-ui` ディレクトリで以下を実行します：

```bash
cd react-ui
mvn clean package
```

Maven ビルドでは以下の処理が自動的に実行されます：

1. **`frontend-maven-plugin`** により Node.js (v16.13.2) と npm (8.0.0) が `target/` ディレクトリにインストールされる
2. `frontend/` ディレクトリで `npm install` が実行され、依存パッケージがインストールされる
3. `npm run build` が実行され、React アプリケーションがビルドされる
4. **`maven-antrun-plugin`** により、`frontend/build/` の成果物が `target/classes/public/` にコピーされる
5. Spring Boot の実行可能 JAR (`react-ui-0.0.1-SNAPSHOT.jar`) が生成される

> **注意**: 初回ビルド時は Node.js / npm のダウンロードと `npm install` が実行されるため、時間がかかる場合があります。

## 起動方法

### Maven で起動

```bash
cd react-ui
mvn spring-boot:run
```

### JAR ファイルで起動

ビルド後、生成された JAR ファイルを直接実行できます：

```bash
java -jar target/react-ui-0.0.1-SNAPSHOT.jar
```

起動後、以下の URL でアプリケーションにアクセスできます：

- **アプリケーション**: [http://localhost:8080](http://localhost:8080)

## フロントエンド開発

React アプリケーションのソースコードは `frontend/` ディレクトリにあります。

### ディレクトリ構成

```
frontend/
├── public/          # 静的ファイル（index.html 等）
├── src/             # React ソースコード
├── package.json     # npm 依存関係の定義
└── package-lock.json
```

### 開発サーバーの起動

フロントエンドの開発時は、React の開発サーバーを単独で起動できます：

```bash
cd react-ui/frontend
npm install
npm start
```

開発サーバーは `http://localhost:3000` で起動します。  
`package.json` の `proxy` 設定により、API リクエストは自動的に `http://localhost:8081`（API Gateway）に転送されます。

> **注意**: 開発サーバー使用時も API Gateway (`api-gateway-microservice`) が起動している必要があります。

### 主要な npm スクリプト

| コマンド | 説明 |
|---|---|
| `npm start` | 開発サーバーを起動（ホットリロード対応） |
| `npm run build` | 本番用ビルドを生成（`build/` ディレクトリに出力） |
| `npm test` | テストを実行 |

## Docker での実行方法

### Docker イメージのビルド

Maven の `package` フェーズで Docker イメージが自動的にビルドされます：

```bash
cd react-ui
mvn clean package
```

これにより `yugastore-react:v0.1` という名前の Docker イメージが作成されます。

手動で Docker イメージをビルドする場合：

```bash
cd react-ui
docker build -t yugastore-react:v0.1 .
```

### Docker コンテナの起動

```bash
docker run -p 8080:8080 yugastore-react:v0.1
```

### Dockerfile の内容

```dockerfile
FROM eclipse-temurin:17-jre
COPY ./target/react-ui-0.0.1-SNAPSHOT.jar /
EXPOSE 8080
CMD java -jar /react-ui-0.0.1-SNAPSHOT.jar
```

ベースイメージとして `eclipse-temurin:17-jre` を使用し、ビルド済みの JAR ファイルをコンテナ内で実行します。

## 設定項目

設定ファイルは `src/main/resources/application.yml` にあります。

| プロパティ | デフォルト値 | 説明 |
|---|---|---|
| `cronos.yugabyte.api` | `http://localhost:8081/api/v1/` | API Gateway のベース URL |
| `server.port` | `8080` | アプリケーションのリッスンポート |
| `logging.level.root` | `info` | ルートログレベル |
| `logging.level.org.springframework.web` | `info` | Spring Web のログレベル |

### API Gateway の接続先変更

`application.yml` の `cronos.yugabyte.api` を変更するか、環境変数で上書きできます：

```bash
java -jar target/react-ui-0.0.1-SNAPSHOT.jar --cronos.yugabyte.api=http://<api-gateway-host>:8081/api/v1/
```

## プロジェクト構成

```
react-ui/
├── Dockerfile                  # Docker イメージ定義
├── manifest.yml                # Cloud Foundry デプロイ設定
├── pom.xml                     # Maven ビルド設定
├── frontend/                   # React アプリケーション
│   ├── public/                 #   静的ファイル
│   ├── src/                    #   React ソースコード
│   └── package.json            #   npm 依存関係
└── src/
    └── main/
        ├── java/.../.../ui/
        │   ├── YugastoreFrontend.java        # メインクラス
        │   ├── HelloController.java          # ヘルスチェック用コントローラー
        │   ├── config/
        │   │   └── CronosConfig.java         # 設定クラス
        │   ├── controller/
        │   │   └── CronosProductsController.java  # REST コントローラー
        │   ├── model/
        │   │   └── ProductMetadata.java      # 商品メタデータモデル
        │   └── rest/
        │       └── DashboardRestConsumer.java # API Gateway 通信
        └── resources/
            └── application.yml               # アプリケーション設定
```

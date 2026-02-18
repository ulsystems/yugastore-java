# 技術スタック詳細

## 概要

Yugastore-javaは、YugabyteDBを活用したマイクロサービスベースのeコマースデモアプリケーションである。Spring Boot + Spring Cloudによるマイクロサービスアーキテクチャを採用し、フロントエンドにReactを使用している。

## バックエンド

### 言語・フレームワーク

| 項目 | 技術 | バージョン | 備考 |
|------|------|-----------|------|
| 言語 | Java | 17 | `maven.compiler.source` / `maven.compiler.target` |
| フレームワーク | Spring Boot | 2.6.3 | `spring-boot-starter-parent` |
| Spring Cloud | Spring Cloud | 2021.0.0 | サービス間通信・サービスディスカバリ |
| ビルドツール | Apache Maven | 3.x | マルチモジュール構成 |

### 主要ライブラリ

| ライブラリ | バージョン | 用途 | 使用サービス |
|-----------|-----------|------|-------------|
| Spring Boot Starter Web | 2.6.3 | REST API基盤 | 全サービス |
| Spring Boot Starter Data JPA | 2.6.3 | YSQL（PostgreSQL互換）ORM | cart, login |
| Spring Boot Starter Data Cassandra | 2.6.3 | YCQL（Cassandra互換）ORM | products, checkout |
| Spring Boot Starter Data REST | 2.6.3 | RESTリポジトリ公開 | products |
| Spring Boot Starter Security | 2.6.3 | 認証・認可 | api-gateway, login |
| Spring Boot Starter Thymeleaf | 2.6.3 | サーバーサイドテンプレート | login |
| Spring Cloud Starter Netflix Eureka Server | 2021.0.0 | サービスディスカバリサーバー | eureka-server |
| Spring Cloud Starter Netflix Eureka Client | 2021.0.0 | サービスディスカバリクライアント | products, cart, checkout, api-gateway |
| Spring Cloud Starter OpenFeign | 2021.0.0 | 宣言的RESTクライアント | api-gateway, checkout |
| YugabyteDB Java Driver | 4.6.0-yb-10 | YugabyteDB YCQL接続 | products, checkout |
| Gson | 2.8.2 | JSON処理 | react-ui |
| Springfox Swagger2 | 2.7.0 | API文書化（未使用状態） | api-gateway |
| Thymeleaf Extras Spring Security5 | 3.0.4 | テンプレートセキュリティ | login |

### YugabyteDB Java Driver

| 項目 | 詳細 |
|------|------|
| GroupId | com.yugabyte |
| ArtifactId | java-driver-core |
| バージョン | 4.6.0-yb-10 |
| プロトコル | YCQL（Cassandra互換）、YSQL（PostgreSQL互換） |

## フロントエンド

### React UI

| 項目 | 技術 | バージョン | 備考 |
|------|------|-----------|------|
| フレームワーク | React | 16.2.0 | クラスコンポーネントベース |
| ルーティング | React Router DOM | 4.2.2 | `<Switch>` / `<Route>` パターン |
| HTTP通信 | Fetch API / Axios | 0.18.0 | ブラウザ標準Fetch API + Axios |
| UIライブラリ | React Bootstrap | 0.32.1 | グリッドレイアウト |
| アイコン | React Materialize | 1.1.1 | マテリアルアイコン |
| CSSフレームワーク | Bootstrap | 3.3.7 | レスポンシブデザイン |
| ユーティリティ | Lodash | 4.17.5 | コレクション操作 |
| ビルドツール | Create React App | - | react-scripts |
| Node.js | Node.js | v16.13.2 | `frontend-maven-plugin` で指定 |
| npm | npm | 8.0.0 | `frontend-maven-plugin` で指定 |

### フロントエンドビルド統合

`react-ui` モジュールは `frontend-maven-plugin` を使用して、MavenビルドプロセスにNode.js/npmビルドを統合している。

```xml
<plugin>
  <groupId>com.github.eirslett</groupId>
  <artifactId>frontend-maven-plugin</artifactId>
  <version>1.12.1</version>
  <configuration>
    <workingDirectory>frontend</workingDirectory>
    <installDirectory>target</installDirectory>
    <nodeVersion>v16.13.2</nodeVersion>
    <npmVersion>8.0.0</npmVersion>
  </configuration>
</plugin>
```

ビルドフロー:
1. `install-node-and-npm` - Node.jsとnpmのインストール
2. `npm install` - 依存関係のインストール
3. `npm run build` - Reactアプリのビルド
4. `maven-resources-plugin` - ビルド成果物を `target/classes/static/` にコピー

## データベース

### YugabyteDB

| 項目 | 詳細 |
|------|------|
| データベース | YugabyteDB |
| YCQL API | Cassandra互換（ポート9042） |
| YSQL API | PostgreSQL互換（ポート5433） |
| キースペース | `cronos`（YCQL） |

### データベースAPI使い分け

| API | 使用サービス | テーブル | ORM |
|-----|-------------|---------|-----|
| YCQL | products-microservice | products, product_rankings | Spring Data Cassandra |
| YCQL | checkout-microservice | orders, product_inventory | Spring Data Cassandra |
| YSQL | cart-microservice | shopping_cart | Spring Data JPA |
| YSQL | login-microservice | users, roles, user_roles | Spring Data JPA + Spring Security |

## インフラ・デプロイ

### コンテナ化

| 項目 | 詳細 |
|------|------|
| ベースイメージ | `eclipse-temurin:17-jre` |
| コンテナランタイム | Docker |
| オーケストレーション | docker-compose.yml |

### Docker Compose構成

| サービス | イメージ | ポート | 備考 |
|---------|---------|-------|------|
| yb-master | yugabytedb/yugabyte:latest | 7000, 7100 | YugabyteDB マスター |
| yb-tserver | yugabytedb/yugabyte:latest | 9000, 9042, 5433, 9100 | YugabyteDB タブレットサーバー |
| eureka-server-local | yugastore/eureka-server-local | 8761 | サービスディスカバリ |
| api-gateway-microservice | yugastore/api-gateway-microservice | 8081 | APIゲートウェイ |
| products-microservice | yugastore/products-microservice | 8082 | 商品カタログ |
| cart-microservice | yugastore/cart-microservice | 8083 | ショッピングカート |
| checkout-microservice | yugastore/checkout-microservice | 8086 | チェックアウト |
| react-ui | yugastore/react-ui | 8080 | フロントエンド |

### Cloud Foundry対応

各サービスに `manifest.yml` が存在し、Cloud Foundryへのデプロイにも対応している。

### Kubernetes対応

`yugabytedb-statefulset.yaml` および各サービス用のKubernetesマニフェストが存在（`gke-helm/`、`kubernetes/` ディレクトリ参照）。

## 外部連携

本システムは外部APIやメッセージキューとの連携は行っていない。全てのサービス間通信はHTTP/RESTで行われ、Eureka経由でサービスディスカバリが行われる。

## CI/CD

リポジトリ内にCI/CDパイプラインの設定ファイルは確認されなかった（GitHub Actions、Jenkinsfile等は不在）。

## サービス間通信

| 通信パターン | 技術 | 詳細 |
|-------------|------|------|
| サービスディスカバリ | Netflix Eureka | 全マイクロサービスがEurekaに登録 |
| REST通信 | OpenFeign | 宣言的HTTPクライアント |
| API Prefix | `/api/v1` | api-gateway-microserviceの基底パス |
| フロントエンド→バックエンド | RestTemplate | react-uiからapi-gatewayへの通信 |

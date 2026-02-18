# 技術スタック詳細

## 概要

Yugastore-javaは、Spring Boot（Java 17）ベースのマイクロサービスアーキテクチャによるECサイトアプリケーションである。フロントエンドにReact、データベースにYugabyteDB（YCQL/YSQL両対応）を使用し、Netflix Eurekaによるサービスディスカバリを採用している。

## バックエンド

| 項目 | 詳細 |
|------|------|
| 言語 | Java 17 |
| フレームワーク | Spring Boot 2.6.3 |
| Spring Cloud | 2021.0.0 |
| ビルドツール | Maven (マルチモジュール構成) |
| サービスディスカバリ | Netflix Eureka (spring-cloud-starter-netflix-eureka-server/client) |
| サービス間通信 | OpenFeign (spring-cloud-starter-openfeign) |
| セキュリティ | Spring Security (spring-boot-starter-security) |
| JSON処理 | Jackson (jackson-core, jackson-databind, jackson-annotations), Gson |
| バリデーション | Hibernate Validator 7.0.1.Final, javax.validation 2.0.1.Final |
| ORM (YSQL) | Spring Data JPA (Hibernate) |
| ORM (YCQL) | Spring Data Cassandra |
| DB Driver (YCQL) | Yugabyte Java Driver 4.6.0-yb-10 |
| DB Driver (YSQL) | PostgreSQL JDBC Driver |
| Webサーバー | 組み込みTomcat |
| モニタリング | Spring Boot Actuator |
| テスト | Spring Boot Starter Test |

## フロントエンド

| 項目 | 詳細 |
|------|------|
| フレームワーク | React 16.2.0 |
| ルーティング | react-router-dom 4.2.2 |
| HTTPクライアント | axios 0.18.0 |
| UIライブラリ | react-bootstrap 0.32.4, Bootstrap 3.3.7, react-materialize 1.0.10 |
| ビルドツール | react-scripts 1.1.1 (Create React App) |
| ユーティリティ | lodash 4.17.13 |
| Node.js | v16.13.2 (frontend-maven-pluginで管理) |
| npm | 8.0.0 |
| Maven連携 | frontend-maven-plugin 1.12.1 (ビルド時にnpm install/buildを実行) |

## データベース

| 項目 | 詳細 |
|------|------|
| DBMS | YugabyteDB |
| YCQL API | Cassandra互換API (ポート9042) |
| YSQL API | PostgreSQL互換API (ポート5433) |
| YCQL Keyspace | `cronos` |
| YSQL Database | `postgres` |
| YCQL使用サービス | products-microservice, checkout-microservice |
| YSQL使用サービス | cart-microservice, login-microservice |

## インフラ・デプロイ

| 項目 | 詳細 |
|------|------|
| コンテナ化 | Docker (各サービスにDockerfileあり) |
| ベースイメージ | eclipse-temurin:17-jre |
| デプロイスクリプト | docker-run.sh |
| クラウド対応 | Pivotal Web Services (manifest.ymlあり) |
| CI/CD | 特に定義なし（コードベース内にCI設定ファイルは存在しない） |

## 主要ライブラリ一覧

### 全サービス共通
- spring-boot-starter-web
- spring-boot-starter-test
- spring-boot-devtools

### サービス固有

| サービス | 固有ライブラリ |
|----------|---------------|
| eureka-server-local | spring-cloud-starter-netflix-eureka-server, jaxb-api, jaxb-impl |
| api-gateway-microservice | spring-cloud-starter-openfeign, spring-boot-starter-data-rest, spring-boot-starter-security, spring-boot-starter-actuator |
| products-microservice | spring-boot-starter-data-cassandra, yugabyte java-driver-core, netty-transport-native-epoll |
| cart-microservice | spring-boot-starter-data-jpa, postgresql driver, spring-boot-starter-security |
| checkout-microservice | spring-boot-starter-data-cassandra, yugabyte java-driver-core, spring-cloud-starter-openfeign |
| login-microservice | spring-boot-starter-data-jpa, spring-boot-starter-security, postgresql, tomcat-embed-jasper, jstl |
| react-ui | gson, frontend-maven-plugin |

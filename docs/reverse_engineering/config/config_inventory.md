# 設定ファイル棚卸し (Config Inventory)

## 概要

本ドキュメントは、yugastore-javaプロジェクトに含まれるすべての設定ファイルを棚卸しし、その役割と設定内容を記録する。

## ビルド設定

### Maven POM ファイル

| ファイル | 役割 | 主な設定 |
|---------|------|---------|
| `pom.xml` (ルート) | 親POM、マルチモジュール定義 | Spring Boot 2.6.3、Java 17、Spring Cloud 2021.0.0、7モジュール定義 |
| `eureka-server-local/pom.xml` | Eurekaサーバービルド定義 | spring-cloud-starter-netflix-eureka-server、jaxb依存関係 |
| `api-gateway-microservice/pom.xml` | APIゲートウェイビルド定義 | openfeign、data-rest、security、actuator |
| `products-microservice/pom.xml` | 商品サービスビルド定義 | data-cassandra、yugabyte java-driver-core 4.6.0-yb-10 |
| `cart-microservice/pom.xml` | カートサービスビルド定義 | data-jpa、postgresql driver |
| `checkout-microservice/pom.xml` | チェックアウトサービスビルド定義 | data-cassandra、openfeign |
| `login-microservice/pom.xml` | ログインサービスビルド定義 | data-jpa、security、tomcat-embed-jasper |
| `react-ui/pom.xml` | フロントエンドビルド定義 | frontend-maven-plugin 1.12.1、Node v16.13.2 |

### フロントエンドビルド設定

| ファイル | 役割 | 主な設定 |
|---------|------|---------|
| `react-ui/frontend/package.json` | npm依存関係定義 | React 16.2.0、axios 0.18.0、react-router-dom 4.2.2 |
| `react-ui/frontend/package.json` (proxy) | 開発用プロキシ設定 | `"/" → "http://localhost:8081"` (APIゲートウェイへプロキシ) |

## アプリケーション設定

### Eurekaサーバー

| ファイル | 設定項目 | 値 |
|---------|---------|-----|
| `eureka-server-local/src/main/resources/application.properties` | サーバーポート | 8761 |
| 同上 | eureka.client.register-with-eureka | false |
| 同上 | eureka.client.fetch-registry | false |

### APIゲートウェイ

| ファイル | 設定項目 | 値 |
|---------|---------|-----|
| `api-gateway-microservice/src/main/resources/application.yml` | サーバーポート | 8081 |
| 同上 | アプリケーション名 | api-gateway-microservice |
| `api-gateway-microservice/src/main/resources/bootstrap.yml` | Eurekaサーバー | `http://localhost:8761/eureka` (環境変数EUREKA_URIで上書き可能) |

### 商品サービス (products-microservice)

| ファイル | 設定項目 | 値 |
|---------|---------|-----|
| `products-microservice/src/main/resources/application.yml` | サーバーポート | 8082 |
| 同上 | アプリケーション名 | products-microservice |
| 同上 | Springプロファイル | `local` (デフォルト) |
| 同上 | YCQL接続先 | `cronos.yugabyte.hostname: localhost`、`cronos.yugabyte.port: 9042` |
| 同上 | YCQL Keyspace | `cronos` |
| `products-microservice/src/main/resources/bootstrap.yml` | Eurekaサーバー | `http://localhost:8761/eureka` |

### カートサービス (cart-microservice)

| ファイル | 設定項目 | 値 |
|---------|---------|-----|
| `cart-microservice/src/main/resources/application.yml` | サーバーポート | 8083 |
| 同上 | アプリケーション名 | cart-microservice |
| 同上 | YSQL接続先 | `jdbc:postgresql://127.0.0.1:5433/postgres` |
| 同上 | YSQL ユーザー | `postgres` (パスワード空) |
| 同上 | JPA DDL自動生成 | `update` |
| 同上 | Hibernateダイアレクト | `org.hibernate.dialect.PostgreSQLDialect` |
| 同上 | ログレベル | `root: debug`、`org.hibernate.SQL: debug` |
| `cart-microservice/src/main/resources/bootstrap.yml` | Eurekaサーバー | `http://localhost:8761/eureka` |

### チェックアウトサービス (checkout-microservice)

| ファイル | 設定項目 | 値 |
|---------|---------|-----|
| `checkout-microservice/src/main/resources/application.yml` | サーバーポート | 8086 |
| 同上 | アプリケーション名 | checkout-microservice |
| 同上 | YCQL接続先 | `cronos.yugabyte.hostname: localhost`、`cronos.yugabyte.port: 9042` |
| 同上 | YCQL Keyspace | `cronos` |
| `checkout-microservice/src/main/resources/bootstrap.yml` | Eurekaサーバー | `http://localhost:8761/eureka` |

### ログインサービス (login-microservice)

| ファイル | 設定項目 | 値 |
|---------|---------|-----|
| `login-microservice/src/main/resources/application.yml` | サーバーポート | 8085 |
| 同上 | YSQL接続先 | `jdbc:postgresql://127.0.0.1:5433/postgres` |
| 同上 | YSQL ユーザー | `postgres` (パスワード空) |
| 同上 | JPA DDL自動生成 | `none` |
| 同上 | MVCビュープレフィックス/サフィックス | `/ `, `.jsp` |
| 同上 | リダイレクトURL | `https://yugastore-ui.cfapps.io` |
| 同上 | ログレベル | `root: info` |
| `login-microservice/src/main/resources/validation.properties` | バリデーションメッセージ | ユーザー名・パスワードのバリデーションルール |

### React UI

| ファイル | 設定項目 | 値 |
|---------|---------|-----|
| `react-ui/src/main/resources/application.yml` | サーバーポート | 8080 |
| 同上 | アプリケーション名 | react-ui |
| 同上 | API基底URL | `cronos.yugabyte.api: http://localhost:8081/api/v1/` |

## コンテナ設定

### Dockerfiles

| ファイル | ベースイメージ | ポート | 備考 |
|---------|-------------|--------|------|
| `api-gateway-microservice/Dockerfile` | eclipse-temurin:17-jre | 8081 | ARG `ipaddr`でEurekaホスト名設定 |
| `products-microservice/Dockerfile` | eclipse-temurin:17-jre | 8082 | ARG `ipaddr`でEureka・YugaByte接続先設定 |
| `checkout-microservice/Dockerfile` | eclipse-temurin:17-jre | 8086 | ARG `ipaddr`でEureka・YugaByte接続先設定 |
| `cart-microservice/Dockerfile` | eclipse-temurin:17-jre | 8083 | ARG `ipaddr`でEureka・YSQL接続先設定 |
| `eureka-server-local/Dockerfile` | eclipse-temurin:17-jre | 8761 | Eurekaサーバー |
| `react-ui/Dockerfile` | eclipse-temurin:17-jre | 8080 | React UIをSpring Bootでホスティング |

### デプロイスクリプト

| ファイル | 役割 | 備考 |
|---------|------|------|
| `docker-run.sh` | 全コンテナの一括起動 | Docker networkの作成、各サービスの順次起動 |

## データベーススキーマ定義

| ファイル | 対象 | 内容 |
|---------|------|------|
| `resources/schema.cql` | YCQL (Cassandra互換) | Keyspace `cronos`、テーブル: products, product_rankings, orders, product_inventory |
| `resources/schema.sql` | YSQL (PostgreSQL互換) | テーブル: shopping_cart |
| `resources/products.json` | サンプルデータ | 商品データ（約6000件）のJSONファイル |

## 環境変数

| 変数名 | 使用箇所 | デフォルト値 | 説明 |
|--------|---------|-------------|------|
| `EUREKA_URI` | bootstrap.yml (各サービス) | `http://localhost:8761/eureka` | Eurekaサーバーのアドレス |
| `cronos.yugabyte.hostname` | application.yml (products, checkout) | `localhost` | YugabyteDB YCQL接続先 |
| `cronos.yugabyte.port` | application.yml (products, checkout) | `9042` | YugabyteDB YCQLポート |
| `cronos.yugabyte.keyspace` | application.yml (products, checkout) | `cronos` | YugabyteDB YCQL Keyspace |
| `cronos.yugabyte.api` | application.yml (react-ui) | `http://localhost:8081/api/v1/` | APIゲートウェイのベースURL |
| `yugastore.redirect.url` | application.yml (login) | `https://yugastore-ui.cfapps.io` | ログイン後のリダイレクト先 |

## ポート一覧

| サービス | ポート | プロトコル |
|---------|--------|-----------|
| Eurekaサーバー | 8761 | HTTP |
| React UI | 8080 | HTTP |
| APIゲートウェイ | 8081 | HTTP |
| 商品サービス | 8082 | HTTP |
| カートサービス | 8083 | HTTP |
| ログインサービス | 8085 | HTTP |
| チェックアウトサービス | 8086 | HTTP |
| YugabyteDB YCQL | 9042 | CQL Native |
| YugabyteDB YSQL | 5433 | PostgreSQL |
| YugabyteDB Web UI | 7000 | HTTP |
| YugabyteDB TServer | 9000 | HTTP |

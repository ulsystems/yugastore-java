# 設定・実行環境の棚卸し（Config Inventory）

## 概要

本ドキュメントは、yugastore-javaの全設定ファイルとその内容を一覧化したものである。

## アプリケーション設定一覧

### 1. Eurekaサーバー（discovery-microservice）

| ファイル | 設定項目 | 値 | 備考 |
|---------|---------|-----|------|
| `application.properties` | `server.port` | 8761 | Eurekaサーバーポート |
| | `eureka.client.register-with-eureka` | false | 自身を登録しない |
| | `eureka.client.fetch-registry` | false | レジストリ取得しない |

### 2. APIゲートウェイ（api-gateway-microservice）

| ファイル | 設定項目 | 値 | 備考 |
|---------|---------|-----|------|
| `application.properties` | `server.port` | 8081 | ゲートウェイポート |
| | `spring.application.name` | `weightage-api-gateway` | Eurekaサービス名 |
| | `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` | Eurekaサーバー |

### 3. 商品マイクロサービス（products-microservice）

| ファイル | 設定項目 | 値 | 備考 |
|---------|---------|-----|------|
| `application.properties` | `server.port` | 8082 | 商品サービスポート |
| | `spring.application.name` | `weightage-products` | Eurekaサービス名 |
| | `spring.data.cassandra.keyspace-name` | `cronos` | YCQLキースペース |
| | `spring.data.cassandra.contact-points` | `localhost` | Cassandra接続先 |
| | `spring.data.cassandra.port` | 9042 | Cassandraポート |
| | `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` | Eurekaサーバー |

### 4. カートマイクロサービス（cart-microservice）

| ファイル | 設定項目 | 値 | 備考 |
|---------|---------|-----|------|
| `application.properties` | `server.port` | 8083 | カートサービスポート |
| | `spring.application.name` | `weightage-cart` | Eurekaサービス名 |
| | `spring.datasource.url` | `jdbc:yugabytedb://localhost:5433/yugabyte` | YSQL接続先 |
| | `spring.datasource.username` | `***`（デフォルト値） | DBユーザー名 |
| | `spring.datasource.password` | `***`（デフォルト値） | DBパスワード |
| | `spring.jpa.hibernate.ddl-auto` | `update`| スキーマ自動更新 |
| | `spring.jpa.properties.hibernate.dialect` | `org.hibernate.dialect.PostgreSQLDialect` | PostgreSQL方言 |
| | `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` | Eurekaサーバー |

### 5. ログインマイクロサービス（login-microservice）

| ファイル | 設定項目 | 値 | 備考 |
|---------|---------|-----|------|
| `application.properties` | `server.port` | 8085 | ログインサービスポート |
| | `spring.application.name` | `weightage-login` | Eurekaサービス名 |
| | `spring.datasource.url` | `jdbc:yugabytedb://localhost:5433/yugabyte` | YSQL接続先 |
| | `spring.datasource.username` | `***`（デフォルト値） | DBユーザー名 |
| | `spring.datasource.password` | `***`（デフォルト値） | DBパスワード |
| | `spring.jpa.hibernate.ddl-auto` | `create-drop`| 起動時にスキーマ再作成 |
| | `spring.jpa.properties.hibernate.dialect` | `org.hibernate.dialect.PostgreSQLDialect` | PostgreSQL方言 |
| | `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` | Eurekaサーバー |

### 6. チェックアウトマイクロサービス（checkout-microservice）

| ファイル | 設定項目 | 値 | 備考 |
|---------|---------|-----|------|
| `application.properties` | `server.port` | 8086 | チェックアウトサービスポート |
| | `spring.application.name` | `weightage-checkout` | Eurekaサービス名 |
| | `spring.data.cassandra.keyspace-name` | `cronos` | YCQLキースペース |
| | `spring.data.cassandra.contact-points` | `localhost` | Cassandra接続先 |
| | `spring.data.cassandra.port` | 9042 | Cassandraポート |
| | `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` | Eurekaサーバー |

### 7. React UIサービス（react-ui）

| ファイル | 設定項目 | 値 | 備考 |
|---------|---------|-----|------|
| `application.properties` | `server.port` | 8080 | UIサービスポート |
| | `cronos.yugabyte.api` | `http://localhost:8081/api/v1/` | APIゲートウェイURL |
| Reactプロキシ設定 (`package.json`) | `proxy` | `http://localhost:8081` | 開発時APIプロキシ |

## ビルド設定

### Maven（pom.xml）

| 設定項目 | 値 | 備考 |
|---------|-----|------|
| Java version | 17 | `<java.version>17</java.version>` |
| Spring Boot | 2.6.3 | `spring-boot-starter-parent` |
| Spring Cloud | 2021.0.0 | `<spring-cloud.version>` |
| パッケージング | JAR | 各サービス個別 |
| マルチモジュール | 7モジュール | 親POMで定義 |

### モジュール一覧（親pom.xml）

```xml
<modules>
    <module>discovery-microservice</module>
    <module>api-gateway-microservice</module>
    <module>products-microservice</module>
    <module>cart-microservice</module>
    <module>login-microservice</module>
    <module>checkout-microservice</module>
    <module>react-ui</module>
</modules>
```

## コンテナ設定

### Dockerfile（各サービス共通パターン）

```dockerfile
FROM fabric8/java-jboss-openjdk8-jdk:1.5.4
ENV JAVA_APP_JAR <service-name>.jar
ENV AB_OFF true
EXPOSE <port>
ADD target/<service-name>.jar /deployments/
```

### docker-compose.yaml

| サービス名 | イメージ | ポート | 依存先 |
|-----------|---------|--------|--------|
| yb-master | yugabytedb/yugabyte:latest | 7000, 7100 | - |
| yb-tserver | yugabytedb/yugabyte:latest | 9000, 9042, 5433, 6379, 9100 | yb-master |
| discovery | yugastore/discovery-microservice | 8761 | - |
| api-gateway | yugastore/api-gateway-microservice | 8081 | discovery |
| products | yugastore/products-microservice | 8082 | discovery, yb-tserver |
| cart | yugastore/cart-microservice | 8083 | discovery, yb-tserver |
| login | yugastore/login-microservice | 8085 | discovery, yb-tserver |
| checkout | yugastore/checkout-microservice | 8086 | discovery, yb-tserver |
| react-ui | yugastore/react-ui | 8080 | api-gateway |

### Docker Composeネットワーク設定

- 環境変数`YB_MASTER`および`YB_TSERVER`でYugabyteDBの接続先を各サービスに渡している
- 例: `SPRING_DATA_CASSANDRA_CONTACTPOINTS=yb-tserver`、`SPRING_DATASOURCE_URL=jdbc:yugabytedb://yb-tserver:5433/yugabyte`

## データベーススキーマ初期化

| ファイル | 用途 | 備考 |
|---------|------|------|
| `resources/schema.cql` | YCQL初期スキーマ | cronos キースペース作成、テーブル定義 |
| `resources/schema.sql` | YSQL初期スキーマ | shopping_cart テーブル定義 |
| `resources/products.cql` | 商品データ投入 | INSERTステートメント |

## 設定上の注意事項

1. **DB認証情報がハードコード**: `application.properties`にDBユーザー名・パスワードがデフォルト値で平文記載されている（本ドキュメントではマスク済み）
2. **DDL自動更新**: cartサービスは`ddl-auto=update`、loginサービスは`ddl-auto=create-drop`（起動ごとにデータ消失）
3. **Eurekaサーバーのローカルホスト固定**: 全サービスが`localhost:8761`を参照（Docker Compose以外では問題となる可能性）
4. **プロキシ設定**: React開発サーバーはAPIゲートウェイ（`localhost:8081`）にプロキシ

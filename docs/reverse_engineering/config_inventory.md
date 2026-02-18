# 設定・実行環境の棚卸し（Config Inventory）

## 概要

本ドキュメントは、yugastore-javaプロジェクトにおける全ての設定ファイルを網羅的に記録したものである。

## アプリケーション設定

### eureka-server-local

| ファイル | パス | 概要 |
|---------|------|------|
| application.properties | `eureka-server-local/src/main/resources/application.properties` | Eurekaサーバー設定 |

**主要設定値:**

```properties
server.port=8761
eureka.client.registerWithEureka=false
eureka.client.fetchRegistry=false
```

- Eurekaサーバー自身はレジストリに登録しない（`registerWithEureka=false`）
- 他のEurekaサーバーからレジストリを取得しない（`fetchRegistry=false`）

### api-gateway-microservice

| ファイル | パス | 概要 |
|---------|------|------|
| application.properties | `api-gateway-microservice/src/main/resources/application.properties` | APIゲートウェイ設定 |

**主要設定値:**

```properties
server.port=8081
spring.application.name=api-gateway-microservice
eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka
```

**Javaコード内設定:**
- `CustomRestMvcConfiguration`: REST APIのベースパスを `/api/v1` に設定
- `SecurityConfiguration`: 全リクエストを許可、CSRF無効化、HTTP Basic認証無効化

### products-microservice

| ファイル | パス | 概要 |
|---------|------|------|
| application.properties | `products-microservice/src/main/resources/application.properties` | 商品サービス設定 |

**主要設定値:**

```properties
server.port=8082
spring.application.name=products-microservice
eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka
```

**YCQL接続設定（YugabyteYCQLConfig.java）:**

| プロパティ | デフォルト値 | 説明 |
|-----------|------------|------|
| `cronos.yugabyte.hostname` | localhost | YugabyteDB YCQL ホスト名 |
| `cronos.yugabyte.port` | 9042 | YugabyteDB YCQL ポート |
| `cronos.yugabyte.keyspace` | cronos | YugabyteDB キースペース名 |

### cart-microservice

| ファイル | パス | 概要 |
|---------|------|------|
| application.properties | `cart-microservice/src/main/resources/application.properties` | カートサービス設定 |

**主要設定値:**

| プロパティ | 値 |
|------------|------|
| `server.port` | `8083` |
| `spring.application.name` | `cart-microservice` |
| `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka` |
| `spring.datasource.url` | `jdbc:postgresql://localhost:5433/yugabyte` |
| `spring.datasource.username` | （設定ファイル参照） |
| `spring.datasource.password` | （設定ファイル参照） |
| `spring.jpa.hibernate.ddl-auto` | `update` |
| `spring.jpa.properties.hibernate.dialect` | `org.hibernate.dialect.PostgreSQLDialect` |

- YSQL（PostgreSQL互換）APIを使用（ポート5433）
- Hibernate DDL自動更新有効（`ddl-auto=update`）

### checkout-microservice

| ファイル | パス | 概要 |
|---------|------|------|
| application.properties | `checkout-microservice/src/main/resources/application.properties` | チェックアウトサービス設定 |

**主要設定値:**

```properties
server.port=8086
spring.application.name=checkout-microservice
eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka
```

**プロファイル別YCQL設定:**

| プロファイル | クラス | ホスト | ポート | キースペース | 認証 |
|------------|--------|-------|-------|------------|------|
| local（デフォルト） | `YugabyteLocalConfig` | `cronos.yugabyte.hostname`（デフォルト: localhost） | 9042 | cronos | なし |
| cloud | `YugabyteCloudConfig` | `cronos.yugabyte.hostname` | 9042 | cronos | あり（username/password） |

### login-microservice

| ファイル | パス | 概要 |
|---------|------|------|
| application.properties | `login-microservice/src/main/resources/application.properties` | ログインサービス設定 |

**主要設定値:**

| プロパティ | 値 |
|------------|------|
| `server.port` | `8085` |
| `spring.application.name` | `login-microservice` |
| `spring.datasource.url` | `jdbc:postgresql://localhost:5433/yugabyte` |
| `spring.datasource.username` | （設定ファイル参照） |
| `spring.datasource.password` | （設定ファイル参照） |
| `spring.jpa.hibernate.ddl-auto` | `update` |

- Spring Securityを使用（BCryptPasswordEncoder）
- Thymeleafテンプレートエンジンを使用

### react-ui

| ファイル | パス | 概要 |
|---------|------|------|
| application.properties | `react-ui/src/main/resources/application.properties` | React UIサービス設定 |

**主要設定値:**

```properties
server.port=8080
cronos.yugabyte.api=http://localhost:8081/api/v1/
```

- API Gatewayへの接続先を `cronos.yugabyte.api` プロパティで設定

## ビルド設定

### Maven POM構成

| ファイル | パス | 概要 |
|---------|------|------|
| 親POM | `pom.xml` | マルチモジュール親POM |
| eureka-server-local | `eureka-server-local/pom.xml` | Eurekaサーバー |
| api-gateway-microservice | `api-gateway-microservice/pom.xml` | APIゲートウェイ |
| products-microservice | `products-microservice/pom.xml` | 商品サービス |
| cart-microservice | `cart-microservice/pom.xml` | カートサービス |
| checkout-microservice | `checkout-microservice/pom.xml` | チェックアウトサービス |
| login-microservice | `login-microservice/pom.xml` | ログインサービス |
| react-ui | `react-ui/pom.xml` | React UI |

**親POM主要設定:**

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>2.6.3</version>
</parent>
<properties>
  <java.version>17</java.version>
  <spring-cloud.version>2021.0.0</spring-cloud.version>
  <yugabytedb.cassandra.driver.version>4.6.0-yb-10</yugabytedb.cassandra.driver.version>
</properties>
```

### フロントエンドビルド設定

| ファイル | パス | 概要 |
|---------|------|------|
| package.json | `react-ui/frontend/package.json` | npm依存関係 |

## コンテナ設定

### Dockerfile一覧

| サービス | パス | ベースイメージ | 公開ポート |
|---------|------|--------------|-----------|
| eureka-server-local | `eureka-server-local/Dockerfile` | eclipse-temurin:17-jre | 8761 |
| api-gateway-microservice | `api-gateway-microservice/Dockerfile` | eclipse-temurin:17-jre | 8081 |
| products-microservice | `products-microservice/Dockerfile` | eclipse-temurin:17-jre | 8082 |
| cart-microservice | `cart-microservice/Dockerfile` | eclipse-temurin:17-jre | 8083 |
| checkout-microservice | `checkout-microservice/Dockerfile` | eclipse-temurin:17-jre | 8086 |
| react-ui | `react-ui/Dockerfile` | eclipse-temurin:17-jre | 8080 |

**Dockerfileの共通パターン:**

```dockerfile
FROM eclipse-temurin:17-jre
COPY ./target/<service>-0.0.1-SNAPSHOT.jar /
EXPOSE <port>
ARG ipaddr
CMD java -jar /<service>-0.0.1-SNAPSHOT.jar --server.port=<port> --eureka.instance.preferIpAddress=true --eureka.instance.hostname=$ipaddr
```

- `ipaddr` ビルド引数でEurekaインスタンスのホスト名を動的に設定
- products、checkoutサービスは追加で `--cronos.yugabyte.hostname=$ipaddr` を指定

### docker-compose.yml

| ファイル | パス | 概要 |
|---------|------|------|
| docker-compose.yml | `docker-compose.yml` | 全サービスのオーケストレーション |

**主要構成:**
- YugabyteDB（yb-master + yb-tserver）
- 全6マイクロサービス + React UI
- `yugastore-net` ブリッジネットワーク

## Cloud Foundry設定

### manifest.yml一覧

| サービス | パス | アプリ名 | 備考 |
|---------|------|---------|------|
| eureka-server-local | `eureka-server-local/manifest.yml` | eureka-server | ホスト名固定 |
| api-gateway-microservice | `api-gateway-microservice/manifest.yml` | api-gateway-microservice | サービスレジストリ参照 |
| products-microservice | `products-microservice/manifest.yml` | products-microservice | サービスレジストリ参照 |
| cart-microservice | `cart-microservice/manifest.yml` | cart-microservice | サービスレジストリ参照 |
| checkout-microservice | `checkout-microservice/manifest.yml` | checkout-microservice | サービスレジストリ参照 |
| login-microservice | `login-microservice/manifest.yml` | yugastore-login | WAR形式 |
| react-ui | `react-ui/manifest.yml` | yugastore-ui | - |

## Kubernetes設定

| ファイル | パス | 概要 |
|---------|------|------|
| yugabytedb-statefulset.yaml | `yugabytedb-statefulset.yaml` | YugabyteDB StatefulSet |
| Helmチャート | `gke-helm/` | GKE用Helmチャート |
| Kubernetesマニフェスト | `kubernetes/` | Kubernetes用マニフェスト |

## 環境変数一覧

| 変数名 | 使用箇所 | デフォルト値 | 説明 |
|--------|---------|------------|------|
| `cronos.yugabyte.hostname` | products, checkout | localhost | YugabyteDB YCQLホスト |
| `cronos.yugabyte.port` | products, checkout | 9042 | YugabyteDB YCQLポート |
| `cronos.yugabyte.keyspace` | products, checkout | cronos | YCQLキースペース |
| `cronos.yugabyte.api` | react-ui | http://localhost:8081/api/v1/ | APIゲートウェイURL |
| `spring.datasource.url` | cart, login | jdbc:postgresql://localhost:5433/yugabyte | YSQL接続URL |
| `spring.datasource.username` | cart, login | （設定ファイル参照） | YSQL接続ユーザー |
| `spring.datasource.password` | cart, login | （設定ファイル参照） | YSQL接続パスワード |
| `ipaddr` | Docker | - | Dockerビルド時のIPアドレス |

## ポートマッピング

| サービス | デフォルトポート | プロトコル | 用途 |
|---------|----------------|----------|------|
| eureka-server-local | 8761 | HTTP | サービスディスカバリ |
| react-ui | 8080 | HTTP | フロントエンド |
| api-gateway-microservice | 8081 | HTTP | APIゲートウェイ |
| products-microservice | 8082 | HTTP | 商品カタログAPI |
| cart-microservice | 8083 | HTTP | ショッピングカートAPI |
| login-microservice | 8085 | HTTP | 認証API |
| checkout-microservice | 8086 | HTTP | チェックアウトAPI |
| YugabyteDB Master | 7000, 7100 | HTTP/RPC | DB管理 |
| YugabyteDB TServer | 9000, 9042, 5433, 9100 | HTTP/YCQL/YSQL/RPC | DBサービス |

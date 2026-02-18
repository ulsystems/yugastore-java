# 技術スタック詳細

## 概要

yugastore-javaは、YugabyteDBをバックエンドデータベースとして使用するEコマースサンプルアプリケーションである。マイクロサービスアーキテクチャを採用し、7つのSpring Bootサービスで構成されている。

## バックエンド

| 項目 | 技術/バージョン | 備考 |
|------|----------------|------|
| 言語 | Java 17 | `pom.xml`の`java.version`で指定 |
| フレームワーク | Spring Boot 2.6.3 | 親POM `spring-boot-starter-parent` |
| Spring Cloud | 2021.0.0 | サービスディスカバリ、Feign等 |
| ビルドツール | Apache Maven | マルチモジュール構成 |
| サービスディスカバリ | Netflix Eureka | `spring-cloud-starter-netflix-eureka-server/client` |
| APIゲートウェイ | 自作（Spring Boot） | `api-gateway-microservice` |
| サービス間通信 | OpenFeign | `spring-cloud-starter-openfeign` |
| ORM (YSQL) | Spring Data JPA / Hibernate | `spring-boot-starter-data-jpa` |
| ORM (YCQL) | Spring Data Cassandra | `spring-boot-starter-data-cassandra` |
| セキュリティ | Spring Security | loginマイクロサービスのみ |
| テンプレートエンジン | Thymeleaf | loginマイクロサービスのみ |
| JSON処理 | Gson | react-uiのREST通信 |

## フロントエンド

| 項目 | 技術/バージョン | 備考 |
|------|----------------|------|
| フレームワーク | React 16.2.0 | クラスコンポーネントベース |
| ビルドツール | react-scripts 1.1.1 | Create React App |
| ルーティング | react-router-dom 4.2.2 | BrowserRouter使用 |
| UIライブラリ | Bootstrap 3.3.7 / react-bootstrap 0.32.4 | グリッドレイアウト |
| UIライブラリ | react-materialize 1.0.10 | アイコン等 |
| HTTPクライアント | axios 0.18.0 / fetch API | 商品取得等 |
| ユーティリティ | lodash 4.17.13 | 配列操作等 |

## データベース

| 項目 | 技術/バージョン | 備考 |
|------|----------------|------|
| データベース | YugabyteDB | 分散SQLデータベース |
| YSQL API | PostgreSQL互換 | カート機能で使用 |
| YCQL API | Cassandra互換 | 商品カタログ、注文、在庫で使用 |
| JDBCドライバ | YugabyteDB JDBC 4.6.0-yb-10 (`com.yugabyte:jdbc-yugabytedb`) | YSQL接続用 |
| Cassandraドライバ | Spring Data Cassandra (Spring Boot管理) | YCQL接続用 |

## インフラ・コンテナ

| 項目 | 技術/バージョン | 備考 |
|------|----------------|------|
| コンテナ | Docker | 各サービスにDockerfile |
| Dockerイメージ | `fabric8io/docker-maven-plugin` 0.31.0 | Mavenビルド時にイメージ生成 |
| ベースイメージ | `fabric8/java-jboss-openjdk8-jdk:1.5.4` | 全サービス共通 |
| オーケストレーション | Docker Compose | `docker-compose.yaml` |

## 主要ライブラリ依存関係

### Spring Boot スターター
- `spring-boot-starter-web` - Webアプリケーション
- `spring-boot-starter-data-jpa` - JPA/Hibernateデータアクセス
- `spring-boot-starter-data-cassandra` - Cassandraデータアクセス
- `spring-boot-starter-security` - Spring Security（loginのみ）
- `spring-boot-starter-thymeleaf` - テンプレートエンジン（loginのみ）
- `spring-boot-starter-actuator` - ヘルスチェック等

### Spring Cloud
- `spring-cloud-starter-netflix-eureka-server` - Eurekaサーバー
- `spring-cloud-starter-netflix-eureka-client` - Eurekaクライアント
- `spring-cloud-starter-openfeign` - 宣言的REST通信

### データベース関連
- `com.yugabyte:jdbc-yugabytedb:4.6.0-yb-10` - YugabyteDB JDBCドライバ
- `javax.validation:validation-api:2.0.1.Final` - バリデーション

## バージョン互換性の注記

- ベースDockerイメージ（`fabric8/java-jboss-openjdk8-jdk:1.5.4`）はJava 8用だが、`pom.xml`ではJava 17を指定しており、不整合がある
- React 16.2.0は非常に古く、`componentWillMount`等の非推奨ライフサイクルメソッドを使用している
- react-scripts 1.1.1も古いバージョンである

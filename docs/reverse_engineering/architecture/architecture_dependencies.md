# 依存関係図

## 概要

本ドキュメントは、yugastore-javaの各モジュール間の依存関係、および外部ライブラリへの依存関係を文書化したものである。

## サービス間依存関係

```mermaid
graph LR
    subgraph プレゼンテーション
        UI[react-ui<br/>:8080]
    end

    subgraph ゲートウェイ
        GW[api-gateway<br/>:8081]
    end

    subgraph ビジネスサービス
        PS[products<br/>:8082]
        CS[cart<br/>:8083]
        CO[checkout<br/>:8086]
        LG[login<br/>:8085]
    end

    subgraph インフラ
        EU[eureka<br/>:8761]
    end

    subgraph データベース
        YCQL[(YCQL<br/>:9042)]
        YSQL[(YSQL<br/>:5433)]
    end

    UI -->|RestTemplate| GW
    GW -->|Feign| PS
    GW -->|Feign| CS
    GW -->|Feign| CO
    CO -->|Feign| CS

    GW -.->|登録| EU
    PS -.->|登録| EU
    CS -.->|登録| EU
    CO -.->|登録| EU
    LG -.->|登録| EU

    PS --> YCQL
    CS --> YSQL
    CO --> YCQL
    LG --> YSQL
```

## 依存方向の分析

### 正常な依存方向
- `react-ui` → `api-gateway`（プレゼンテーション → ゲートウェイ）
- `api-gateway` → `products`, `cart`, `checkout`（ゲートウェイ → ビジネスサービス）
- 各サービス → `eureka`（サービスディスカバリ）
- 各サービス → データベース（データアクセス）

### 注意すべき依存
- `checkout` → `cart`（ビジネスサービス間の直接依存）
  - チェックアウト完了後にカートをクリアするためにFeignクライアント経由で呼び出し
  - サービス間の結合度が高い

### 循環依存
**循環依存は検出されなかった。**

## Mavenモジュール依存関係

### 親POM（yugastore-java）

全モジュール共通の依存管理：

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.6.3</version>
</parent>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>2021.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 各モジュールの主要依存

| モジュール | 主要依存ライブラリ |
|-----------|------------------|
| discovery-microservice | `spring-cloud-starter-netflix-eureka-server` |
| api-gateway-microservice | `spring-cloud-starter-netflix-eureka-client`, `spring-cloud-starter-openfeign` |
| products-microservice | `spring-boot-starter-data-cassandra`, `spring-cloud-starter-netflix-eureka-client` |
| cart-microservice | `spring-boot-starter-data-jpa`, `jdbc-yugabytedb:4.6.0-yb-10`, `spring-cloud-starter-netflix-eureka-client` |
| checkout-microservice | `spring-boot-starter-data-cassandra`, `spring-cloud-starter-openfeign`, `spring-cloud-starter-netflix-eureka-client` |
| login-microservice | `spring-boot-starter-data-jpa`, `spring-boot-starter-security`, `spring-boot-starter-thymeleaf`, `jdbc-yugabytedb:4.6.0-yb-10`, `spring-cloud-starter-netflix-eureka-client` |
| react-ui | `spring-boot-starter-web`, `gson` |

## データベース依存関係

```mermaid
graph TB
    subgraph YCQL[YugabyteDB YCQL - キースペース: cronos]
        products_table[cronos.products]
        rankings_table[cronos.product_rankings]
        orders_table[cronos.orders]
        inventory_table[cronos.product_inventory]
    end

    subgraph YSQL[YugabyteDB YSQL]
        cart_table[shopping_cart]
        user_table[users ※JPA自動生成]
        role_table[roles ※JPA自動生成]
        user_roles[user_roles ※JPA自動生成]
    end

    PS[products-microservice] --> products_table
    PS --> rankings_table
    CO[checkout-microservice] --> orders_table
    CS[cart-microservice] --> cart_table
    LG[login-microservice] --> user_table
    LG --> role_table
    LG --> user_roles
```

## 外部システム依存

本システムには外部システムとの連携は存在しない。全サービスは内部のYugabyteDBのみに依存している。

## 共通ライブラリ・ユーティリティクラス

共有ライブラリモジュールは存在しない。各サービスは独立して同様のクラスを持つ。

### 重複クラス

| クラス名 | 存在するモジュール | 備考 |
|---------|------------------|------|
| `ShoppingCartKey` | api-gateway, cart, checkout | 同名だが実装が異なる |
| `ProductCatalogController` | api-gateway, products | 同名だが役割が異なる |

`ShoppingCartKey`はapi-gatewayとcheckoutではセッションスコープBeanとして`userId`を保持し、cartではJPAの`@EmbeddedId`として使用される。名前は同じだが目的と実装が異なるため、リファクタリング時に混乱の原因となる可能性がある。

# 依存関係図

## 概要

本ドキュメントは、yugastore-javaの各マイクロサービス間の依存関係、外部ライブラリへの依存、およびデータベースへの依存を記録する。

## サービス間依存関係

```mermaid
graph LR
    subgraph "フロントエンド"
        UI[react-ui<br/>:8080]
    end

    subgraph "ゲートウェイ"
        GW[api-gateway<br/>:8081]
    end

    subgraph "バックエンドサービス"
        PS[products<br/>:8082]
        CS[cart<br/>:8083]
        CO[checkout<br/>:8086]
        LS[login<br/>:8085]
    end

    subgraph "インフラサービス"
        EU[eureka<br/>:8761]
    end

    subgraph "データベース"
        YCQL[(YCQL :9042)]
        YSQL[(YSQL :5433)]
    end

    UI -->|RestTemplate| GW
    GW -->|Feign| PS
    GW -->|Feign| CS
    GW -->|Feign| CO
    CO -->|Feign| CS
    CO -->|Feign| PS

    GW -.->|Eureka Client| EU
    PS -.->|Eureka Client| EU
    CS -.->|Eureka Client| EU
    CO -.->|Eureka Client| EU

    PS --> YCQL
    CO --> YCQL
    CS --> YSQL
    LS --> YSQL
```

## サービス間依存関係マトリクス

| 依存元 ＼ 依存先 | eureka | api-gateway | products | cart | checkout | login | YCQL | YSQL |
|-----------------|--------|-------------|----------|------|----------|-------|------|------|
| react-ui | - | **REST** | - | - | - | - | - | - |
| api-gateway | Eureka | - | **Feign** | **Feign** | **Feign** | - | - | - |
| products | Eureka | - | - | - | - | - | **Cassandra** | - |
| cart | Eureka | - | - | - | - | - | - | **JPA** |
| checkout | Eureka | - | **Feign** | **Feign** | - | - | **Cassandra** | - |
| login | - | - | - | - | - | - | - | **JPA** |

## Feignクライアント依存の詳細

### api-gateway-microservice のFeignクライアント

| Feignクライアント | 接続先サービス | 使用エンドポイント |
|-----------------|-------------|-----------------|
| `ProductCatalogRestClient` | products-microservice | `/products-microservice/product/{asin}` |
| | | `/products-microservice/products` |
| | | `/products-microservice/products/category/{category}` |
| `ShoppingCartRestClient` | cart-microservice | `/cart-microservice/shoppingCart/addProduct` |
| | | `/cart-microservice/shoppingCart/productsInCart` |
| | | `/cart-microservice/shoppingCart/removeProduct` |
| `CheckoutRestClient` | checkout-microservice | `/checkout-microservice/shoppingCart/checkout` |

### checkout-microservice のFeignクライアント

| Feignクライアント | 接続先サービス | 使用エンドポイント |
|-----------------|-------------|-----------------|
| `ShoppingCartRestClient` | cart-microservice | `/cart-microservice/shoppingCart/productsInCart` |
| | | `/cart-microservice/shoppingCart/clearCart` |
| `ProductCatalogRestClient` | products-microservice | `/products-microservice/product/{asin}` |

## 外部ライブラリ依存（主要なもの）

### Spring Boot / Spring Cloud

| ライブラリ | バージョン | 使用サービス |
|-----------|----------|------------|
| spring-boot-starter-web | 2.6.3 | 全サービス |
| spring-cloud-starter-netflix-eureka-server | 2021.0.0 | eureka-server |
| spring-cloud-starter-netflix-eureka-client | 2021.0.0 | api-gateway, products, cart, checkout |
| spring-cloud-starter-openfeign | 2021.0.0 | api-gateway, checkout |
| spring-boot-starter-data-cassandra | 2.6.3 | products, checkout |
| spring-boot-starter-data-jpa | 2.6.3 | cart, login |
| spring-boot-starter-security | 2.6.3 | api-gateway, cart, login |
| spring-boot-starter-actuator | 2.6.3 | api-gateway |

### データベースドライバー

| ライブラリ | バージョン | 使用サービス |
|-----------|----------|------------|
| yugabyte java-driver-core | 4.6.0-yb-10 | products, checkout |
| postgresql JDBC driver | (Spring Boot管理) | cart, login |

### その他

| ライブラリ | バージョン | 使用サービス |
|-----------|----------|------------|
| gson | (Spring Boot管理) | react-ui |
| jackson | (Spring Boot管理) | 全サービス |
| hibernate-validator | 7.0.1.Final | api-gateway |
| javax.validation-api | 2.0.1.Final | api-gateway |
| jaxb-api / jaxb-impl | 2.3.0 | eureka-server |
| tomcat-embed-jasper | (Spring Boot管理) | login |
| jstl | 1.2 | login |
| frontend-maven-plugin | 1.12.1 | react-ui |

## 循環依存の分析

**循環依存は検出されなかった。**

サービス間の依存は一方向であり、以下のフローに従っている:

```
react-ui → api-gateway → {products, cart, checkout}
                          checkout → {cart, products}
```

login-microserviceは他のマイクロサービスから呼び出されておらず、独立している。

## 注意すべき依存関係

1. **checkout → cart, products への依存**: チェックアウト処理がカートサービスと商品サービスの両方に依存しているため、いずれかのサービスがダウンするとチェックアウトが失敗する。
2. **Eurekaへの依存**: Eurekaサーバーがダウンすると、Feign経由のサービス間通信が失敗する可能性がある（キャッシュが有効な間は動作する）。
3. **login-microserviceの孤立**: ログインサービスはAPIゲートウェイからの呼び出しがなく、他のサービスと統合されていない。現在は独立した認証サービスとして動作している。

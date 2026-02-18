# 依存関係図

## 概要

本ドキュメントは、yugastore-javaのサービス間依存関係、モジュール間依存関係、外部ライブラリ依存関係を記録したものである。

## サービス間依存関係

```mermaid
graph LR
    subgraph "フロントエンド"
        UI[react-ui<br/>:8080]
    end

    subgraph "ゲートウェイ"
        AG[api-gateway<br/>:8081]
    end

    subgraph "ビジネスサービス"
        PS[products<br/>:8082]
        CS[cart<br/>:8083]
        CO[checkout<br/>:8086]
        LG[login<br/>:8085]
    end

    subgraph "インフラサービス"
        EU[eureka<br/>:8761]
    end

    subgraph "データベース"
        YCQL[(YugabyteDB YCQL<br/>:9042)]
        YSQL[(YugabyteDB YSQL<br/>:5433)]
    end

    UI -->|RestTemplate| AG
    AG -->|Feign| PS
    AG -->|Feign| CS
    AG -->|Feign| CO
    CO -->|Feign| PS
    CO -->|Feign| CS

    PS --> YCQL
    CO --> YCQL
    CS --> YSQL
    LG --> YSQL

    AG -.->|登録| EU
    PS -.->|登録| EU
    CS -.->|登録| EU
    CO -.->|登録| EU
```

## サービス間依存マトリクス

| 依存元 ＼ 依存先 | eureka | api-gateway | products | cart | checkout | login | YugabyteDB YCQL | YugabyteDB YSQL |
|-----------------|--------|-------------|----------|------|----------|-------|----------------|----------------|
| react-ui | - | RestTemplate | - | - | - | - | - | - |
| api-gateway | Eureka Client | - | Feign | Feign | Feign | - | - | - |
| products | Eureka Client | - | - | - | - | - | CassandraRepository | - |
| cart | Eureka Client | - | - | - | - | - | - | JPA/JDBC |
| checkout | Eureka Client | - | Feign | Feign | - | - | CassandraRepository | - |
| login | - | - | - | - | - | - | - | JPA/JDBC |

## Feign クライアント依存関係詳細

### api-gateway-microservice → products-microservice

```java
@FeignClient("products-microservice")
public interface ProductCatalogRestClient {
    @RequestMapping(method = GET, value = "/products-microservice/product/{asin}")
    ResponseEntity<ProductMetadata> getProductDetails(@PathVariable("asin") String asin);

    @RequestMapping(method = GET, value = "/products-microservice/products")
    ResponseEntity<List<ProductMetadata>> getProducts(@RequestParam("limit") int limit, @RequestParam("offset") int offset);

    @RequestMapping(method = GET, value = "/products-microservice/products/category/{category}")
    ResponseEntity<List<ProductRanking>> getProductsByCategory(@PathVariable("category") String category, ...);
}
```

### api-gateway-microservice → cart-microservice

```java
@FeignClient("cart-microservice")
public interface ShoppingCartRestClient {
    @RequestMapping(method = GET, value = "/cart-microservice/shoppingCart/addProduct")
    ResponseEntity<String> addProductToCart(@RequestParam("asin") String asin);

    @RequestMapping(method = GET, value = "/cart-microservice/shoppingCart/removeProduct")
    ResponseEntity<String> removeProductFromCart(@RequestParam("asin") String asin);

    @RequestMapping(method = POST, value = "/cart-microservice/shoppingCart")
    ResponseEntity<String> getProductsInCart();
}
```

### api-gateway-microservice → checkout-microservice

```java
@FeignClient("checkout-microservice")
public interface CheckoutRestClient {
    @RequestMapping(method = POST, value = "/checkout-microservice/shoppingCart/checkout")
    ResponseEntity<String> checkout();
}
```

### checkout-microservice → products-microservice

```java
@FeignClient("products-microservice")
public interface ProductCatalogRestClient {
    @RequestMapping(method = GET, value = "/products-microservice/product/{asin}")
    ResponseEntity<ProductMetadata> getProductDetails(@PathVariable("asin") String asin);
}
```

### checkout-microservice → cart-microservice

```java
@FeignClient("cart-microservice")
public interface ShoppingCartRestClient {
    @RequestMapping(method = POST, value = "/cart-microservice/shoppingCart")
    ResponseEntity<String> getProductsInCart();

    @RequestMapping(method = POST, value = "/cart-microservice/shoppingCart/clearCart")
    ResponseEntity<String> clearCart();
}
```

## 主要ライブラリ依存関係

### 共通依存関係（親POM管理）

| ライブラリ | バージョン | 管理方法 |
|-----------|-----------|---------|
| Spring Boot | 2.6.3 | spring-boot-starter-parent |
| Spring Cloud | 2021.0.0 | spring-cloud-dependencies BOM |
| YugabyteDB Java Driver | 4.6.0-yb-10 | 親POMプロパティ |

### サービス別依存関係

```mermaid
graph TB
    subgraph "eureka-server-local"
        ES_DEP["spring-cloud-starter-netflix-eureka-server"]
    end

    subgraph "api-gateway-microservice"
        AG_DEP1["spring-boot-starter-web"]
        AG_DEP2["spring-boot-starter-security"]
        AG_DEP3["spring-cloud-starter-netflix-eureka-client"]
        AG_DEP4["spring-cloud-starter-openfeign"]
        AG_DEP5["springfox-swagger2"]
    end

    subgraph "products-microservice"
        PS_DEP1["spring-boot-starter-web"]
        PS_DEP2["spring-boot-starter-data-cassandra"]
        PS_DEP3["spring-boot-starter-data-rest"]
        PS_DEP4["spring-cloud-starter-netflix-eureka-client"]
        PS_DEP5["spring-cloud-starter-openfeign"]
        PS_DEP6["yugabytedb java-driver-core"]
    end

    subgraph "cart-microservice"
        CS_DEP1["spring-boot-starter-web"]
        CS_DEP2["spring-boot-starter-data-jpa"]
        CS_DEP3["spring-cloud-starter-netflix-eureka-client"]
        CS_DEP4["postgresql (JDBC Driver)"]
    end

    subgraph "checkout-microservice"
        CO_DEP1["spring-boot-starter-web"]
        CO_DEP2["spring-boot-starter-data-cassandra"]
        CO_DEP3["spring-cloud-starter-netflix-eureka-client"]
        CO_DEP4["spring-cloud-starter-openfeign"]
        CO_DEP5["yugabytedb java-driver-core"]
    end

    subgraph "login-microservice"
        LG_DEP1["spring-boot-starter-web"]
        LG_DEP2["spring-boot-starter-data-jpa"]
        LG_DEP3["spring-boot-starter-security"]
        LG_DEP4["spring-boot-starter-thymeleaf"]
        LG_DEP5["postgresql (JDBC Driver)"]
    end

    subgraph "react-ui"
        UI_DEP1["spring-boot-starter-web"]
        UI_DEP2["gson"]
        UI_DEP3["frontend-maven-plugin"]
    end
```

## 循環依存の確認

### サービスレベル

サービス間の循環依存は**確認されなかった**。依存関係は一方向の階層構造を維持している:

```
react-ui → api-gateway → {products, cart, checkout}
                          checkout → {products, cart}
```

### パッケージレベル

各サービス内のパッケージ依存関係も一方向:

```
controller → service → repository → domain
controller → rest/clients（Feignクライアント）
```

循環依存は確認されなかった。

## 依存関係に関する注意事項

1. **loginサービスの独立性**: login-microserviceはEurekaに登録されておらず、他のサービスからFeignで呼び出されていない。独立したサービスとして機能している。
2. **react-uiの二重構成**: react-uiはSpring Boot（バックエンド）とReact（フロントエンド）の両方を含み、Maven経由でフロントエンドビルドを統合している。
3. **checkoutサービスの複合依存**: checkoutサービスはproductsとcartの両方に依存しており、チェックアウト処理中に複数のサービスを呼び出す。

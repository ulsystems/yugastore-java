# システム構成図

## 概要

Yugastore-javaは、7つのSpring Bootマイクロサービスで構成されるECサイトアプリケーションである。Netflix Eurekaによるサービスディスカバリを採用し、APIゲートウェイパターンで外部リクエストをルーティングする。データベースにはYugabyteDBを使用し、YCQL（Cassandra互換）とYSQL（PostgreSQL互換）の2つのAPIを使い分けている。

## システム全体構成図

```mermaid
graph TB
    subgraph クライアント
        Browser[Webブラウザ]
    end

    subgraph "フロントエンド (ポート8080)"
        ReactUI[React UI<br/>Spring Boot + React<br/>:8080]
    end

    subgraph "サービスディスカバリ"
        Eureka[Eureka Server<br/>:8761]
    end

    subgraph "APIゲートウェイ層"
        Gateway[API Gateway<br/>Spring Boot + OpenFeign<br/>:8081]
    end

    subgraph "マイクロサービス層"
        Products[Products Service<br/>Spring Boot + Cassandra<br/>:8082]
        Cart[Cart Service<br/>Spring Boot + JPA<br/>:8083]
        Checkout[Checkout Service<br/>Spring Boot + Cassandra + Feign<br/>:8086]
        Login[Login Service<br/>Spring Boot + Security + JPA<br/>:8085]
    end

    subgraph "データベース層"
        YCQL[(YugabyteDB YCQL<br/>Cassandra互換<br/>:9042)]
        YSQL[(YugabyteDB YSQL<br/>PostgreSQL互換<br/>:5433)]
    end

    Browser --> ReactUI
    ReactUI -->|REST API| Gateway
    Gateway -->|Feign Client| Products
    Gateway -->|Feign Client| Cart
    Gateway -->|Feign Client| Checkout
    Checkout -->|Feign Client| Cart
    Checkout -->|Feign Client| Products

    Products -.->|登録/発見| Eureka
    Cart -.->|登録/発見| Eureka
    Checkout -.->|登録/発見| Eureka
    Gateway -.->|サービス発見| Eureka

    Products -->|Spring Data Cassandra| YCQL
    Checkout -->|Spring Data Cassandra| YCQL
    Cart -->|Spring Data JPA| YSQL
    Login -->|Spring Data JPA| YSQL
```

## リクエストフロー

### 商品閲覧フロー

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant UI as React UI (:8080)
    participant GW as API Gateway (:8081)
    participant PS as Products Service (:8082)
    participant DB as YugabyteDB YCQL

    B->>UI: GET /products
    UI->>GW: GET /api/v1/products?limit=10&offset=0
    GW->>PS: GET /products-microservice/products (Feign)
    PS->>DB: SELECT FROM cronos.products
    DB-->>PS: 商品データ
    PS-->>GW: List<ProductMetadata>
    GW-->>UI: JSON応答
    UI-->>B: HTMLレンダリング
```

### カート追加〜チェックアウトフロー

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant UI as React UI (:8080)
    participant GW as API Gateway (:8081)
    participant CS as Cart Service (:8083)
    participant CO as Checkout Service (:8086)
    participant PS as Products Service (:8082)
    participant YSQL as YugabyteDB YSQL
    participant YCQL as YugabyteDB YCQL

    B->>UI: POST /cart/add?asin=xxx
    UI->>GW: POST /api/v1/shoppingCart/addProduct
    GW->>CS: GET /cart-microservice/shoppingCart/addProduct (Feign)
    CS->>YSQL: INSERT/UPDATE shopping_cart
    YSQL-->>CS: OK
    CS-->>GW: "Added to Cart"
    GW-->>UI: 応答
    UI-->>B: カート更新

    B->>UI: POST /cart/checkout
    UI->>GW: POST /api/v1/shoppingCart/checkout
    GW->>CO: POST /checkout-microservice/shoppingCart/checkout (Feign)
    CO->>CS: GET /cart-microservice/shoppingCart/productsInCart (Feign)
    CS->>YSQL: SELECT FROM shopping_cart
    YSQL-->>CS: カート商品
    CS-->>CO: Map<String, Integer>
    CO->>PS: GET /products-microservice/product/{asin} (Feign, 各商品)
    PS->>YCQL: SELECT FROM cronos.products
    YCQL-->>PS: 商品詳細
    PS-->>CO: ProductMetadata
    CO->>YCQL: 在庫チェック・注文作成・在庫更新
    CO->>CS: GET /cart-microservice/shoppingCart/clearCart (Feign)
    CS->>YSQL: DELETE FROM shopping_cart
    CO-->>GW: CheckoutStatus
    GW-->>UI: 応答
    UI-->>B: チェックアウト完了
```

## デプロイ構成（Docker）

```mermaid
graph LR
    subgraph "Docker Network: yb-net"
        E[eureka-server<br/>:8761]
        G[api-gateway<br/>:8081]
        P[products-service<br/>:8082]
        C[cart-service<br/>:8083]
        CO[checkout-service<br/>:8086]
        UI[react-ui<br/>:8080]
        DB[YugabyteDB<br/>:9042, :5433, :7000]
    end

    G --> E
    P --> E
    C --> E
    CO --> E
    G --> P
    G --> C
    G --> CO
    UI --> G
    P --> DB
    C --> DB
    CO --> DB
```

## コンポーネント間通信

| 通信元 | 通信先 | 方式 | プロトコル |
|--------|--------|------|-----------|
| ブラウザ | React UI | HTTP | REST |
| React UI | API Gateway | HTTP (RestTemplate) | REST |
| API Gateway | Products Service | HTTP (Feign Client) | REST |
| API Gateway | Cart Service | HTTP (Feign Client) | REST |
| API Gateway | Checkout Service | HTTP (Feign Client) | REST |
| Checkout Service | Cart Service | HTTP (Feign Client) | REST |
| Checkout Service | Products Service | HTTP (Feign Client) | REST |
| Products Service | YugabyteDB | CQL Native Protocol | YCQL (ポート9042) |
| Checkout Service | YugabyteDB | CQL Native Protocol | YCQL (ポート9042) |
| Cart Service | YugabyteDB | PostgreSQL Protocol | YSQL (ポート5433) |
| Login Service | YugabyteDB | PostgreSQL Protocol | YSQL (ポート5433) |
| 全サービス | Eureka Server | HTTP | REST (サービス登録/発見) |

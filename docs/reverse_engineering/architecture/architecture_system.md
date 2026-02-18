# システム構成図

## 概要

Yugastore-javaは、マイクロサービスアーキテクチャを採用したeコマースデモアプリケーションである。Netflix Eurekaによるサービスディスカバリ、Spring Cloud OpenFeignによるサービス間通信、YugabyteDBによる分散データベースを特徴とする。

## システム全体構成図

```mermaid
graph TB
    subgraph クライアント
        Browser[ブラウザ]
    end

    subgraph "フロントエンド層"
        ReactUI["react-ui<br/>:8080<br/>Spring Boot + React"]
    end

    subgraph "サービスディスカバリ"
        Eureka["eureka-server-local<br/>:8761<br/>Netflix Eureka"]
    end

    subgraph "APIゲートウェイ層"
        APIGateway["api-gateway-microservice<br/>:8081<br/>Spring Boot + OpenFeign"]
    end

    subgraph "マイクロサービス層"
        Products["products-microservice<br/>:8082<br/>Spring Boot + YCQL"]
        Cart["cart-microservice<br/>:8083<br/>Spring Boot + YSQL"]
        Checkout["checkout-microservice<br/>:8086<br/>Spring Boot + YCQL"]
        Login["login-microservice<br/>:8085<br/>Spring Boot + YSQL"]
    end

    subgraph "データベース層"
        YCQL["YugabyteDB YCQL<br/>:9042<br/>Cassandra互換API"]
        YSQL["YugabyteDB YSQL<br/>:5433<br/>PostgreSQL互換API"]
    end

    Browser -->|HTTP :8080| ReactUI
    ReactUI -->|REST :8081| APIGateway
    APIGateway -->|Feign| Products
    APIGateway -->|Feign| Cart
    APIGateway -->|Feign| Checkout
    Checkout -->|Feign| Products
    Checkout -->|Feign| Cart

    Products -->|CQL :9042| YCQL
    Checkout -->|CQL :9042| YCQL
    Cart -->|JDBC :5433| YSQL
    Login -->|JDBC :5433| YSQL

    Products -.->|登録/検出| Eureka
    Cart -.->|登録/検出| Eureka
    Checkout -.->|登録/検出| Eureka
    APIGateway -.->|登録/検出| Eureka
```

## 通信フロー

### リクエストフロー

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant RUI as react-ui :8080
    participant AG as api-gateway :8081
    participant E as eureka :8761
    participant PS as products :8082
    participant CS as cart :8083
    participant CO as checkout :8086
    participant DB as YugabyteDB

    Note over B,DB: 商品一覧表示フロー
    B->>RUI: GET /products
    RUI->>AG: GET /api/v1/products (RestTemplate)
    AG->>E: サービス検出 (products-microservice)
    AG->>PS: GET /products-microservice/products (Feign)
    PS->>DB: SELECT FROM cronos.products (YCQL)
    DB-->>PS: 商品データ
    PS-->>AG: 商品リスト
    AG-->>RUI: 商品リスト
    RUI-->>B: JSON応答

    Note over B,DB: カート追加フロー
    B->>RUI: POST /cart/add
    RUI->>AG: POST /api/v1/shoppingCart/addProduct (RestTemplate)
    AG->>E: サービス検出 (cart-microservice)
    AG->>CS: GET /cart-microservice/shoppingCart/addProduct (Feign)
    CS->>DB: INSERT/UPDATE shopping_cart (YSQL)
    DB-->>CS: 結果
    CS-->>AG: カート状態
    AG-->>RUI: カート状態
    RUI-->>B: JSON応答

    Note over B,DB: チェックアウトフロー
    B->>RUI: POST /cart/checkout
    RUI->>AG: POST /api/v1/shoppingCart/checkout (RestTemplate)
    AG->>E: サービス検出 (checkout-microservice)
    AG->>CO: POST /checkout-microservice/shoppingCart/checkout (Feign)
    CO->>CS: POST /cart-microservice/shoppingCart (Feign)
    CS-->>CO: カート内容
    CO->>PS: GET /products-microservice/product/{asin} (Feign)
    PS-->>CO: 商品詳細
    CO->>DB: INSERT orders / UPDATE product_inventory (YCQL)
    DB-->>CO: 結果
    CO->>CS: POST /cart-microservice/shoppingCart/clearCart (Feign)
    CS-->>CO: 完了
    CO-->>AG: 注文結果
    AG-->>RUI: 注文結果
    RUI-->>B: JSON応答
```

## デプロイメント構成

### Docker Compose構成

```mermaid
graph TB
    subgraph "yugastore-net (ブリッジネットワーク)"
        subgraph "YugabyteDB"
            Master["yb-master<br/>:7000, :7100"]
            TServer["yb-tserver<br/>:9000, :9042, :5433, :9100"]
        end

        subgraph "アプリケーションサービス"
            ES["eureka-server-local<br/>:8761"]
            AG["api-gateway<br/>:8081"]
            PS["products<br/>:8082"]
            CS["cart<br/>:8083"]
            CO["checkout<br/>:8086"]
            UI["react-ui<br/>:8080"]
        end
    end

    Master --- TServer
    AG --> ES
    PS --> ES
    CS --> ES
    CO --> ES
    PS --> TServer
    CO --> TServer
    CS --> TServer
```

### Kubernetes構成

Kubernetesデプロイメントでは、YugabyteDBはStatefulSetとして構成され、各マイクロサービスはDeploymentとして構成される。Helmチャート（`gke-helm/`）およびKubernetesマニフェスト（`kubernetes/`）が提供されている。

## ネットワーク構成

| 通信経路 | プロトコル | ポート | 備考 |
|---------|----------|-------|------|
| ブラウザ → react-ui | HTTP | 8080 | 静的ファイル + REST API |
| react-ui → api-gateway | HTTP | 8081 | RestTemplate経由 |
| api-gateway → 各サービス | HTTP | 8082-8086 | OpenFeign経由、Eureka検出 |
| checkout → products/cart | HTTP | 8082/8083 | OpenFeign経由、Eureka検出 |
| products/checkout → YugabyteDB | CQL | 9042 | YCQL（Cassandra互換） |
| cart/login → YugabyteDB | JDBC | 5433 | YSQL（PostgreSQL互換） |
| 全サービス ↔ Eureka | HTTP | 8761 | サービス登録・検出 |

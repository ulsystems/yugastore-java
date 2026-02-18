# システム構成図

## 概要

yugastore-javaは、マイクロサービスアーキテクチャを採用したEコマースアプリケーションである。Netflix Eurekaによるサービスディスカバリを中心に、7つのSpring Bootサービスが連携して動作する。

## システム構成図

```mermaid
graph TB
    subgraph クライアント
        Browser[Webブラウザ]
    end

    subgraph React UIサービス :8080
        ReactApp[React SPA<br/>フロントエンド]
        SpringUI[Spring Boot<br/>UIバックエンド]
    end

    subgraph サービスディスカバリ
        Eureka[Netflix Eureka Server<br/>:8761]
    end

    subgraph APIゲートウェイ :8081
        Gateway[API Gateway<br/>Spring Boot]
    end

    subgraph ビジネスサービス
        Products[商品サービス<br/>:8082]
        Cart[カートサービス<br/>:8083]
        Login[ログインサービス<br/>:8085]
        Checkout[チェックアウトサービス<br/>:8086]
    end

    subgraph データベース
        YCQL[(YugabyteDB<br/>YCQL API<br/>:9042)]
        YSQL[(YugabyteDB<br/>YSQL API<br/>:5433)]
    end

    Browser -->|HTTP| ReactApp
    ReactApp -->|REST API| SpringUI
    SpringUI -->|RestTemplate<br/>HTTP| Gateway

    Gateway -->|Feign Client| Products
    Gateway -->|Feign Client| Cart
    Gateway -->|Feign Client| Checkout

    Products -.->|登録/発見| Eureka
    Cart -.->|登録/発見| Eureka
    Login -.->|登録/発見| Eureka
    Checkout -.->|登録/発見| Eureka
    Gateway -.->|登録/発見| Eureka

    Products -->|Spring Data Cassandra| YCQL
    Cart -->|Spring Data JPA| YSQL
    Login -->|Spring Data JPA| YSQL
    Checkout -->|Spring Data Cassandra| YCQL
```

## リクエストフロー

### 商品閲覧フロー

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant UI as React UI (:8080)
    participant GW as APIゲートウェイ (:8081)
    participant PS as 商品サービス (:8082)
    participant DB as YugabyteDB (YCQL)

    B->>UI: GET /products
    UI->>GW: GET /api/v1/products
    GW->>PS: GET /products-microservice/products (Feign)
    PS->>DB: SELECT FROM cronos.product_rankings
    DB-->>PS: 商品ランキングデータ
    PS->>DB: SELECT FROM cronos.products (各商品)
    DB-->>PS: 商品詳細データ
    PS-->>GW: 商品一覧JSON
    GW-->>UI: 商品一覧JSON
    UI-->>B: HTML + 商品データ
```

### カート追加フロー

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant UI as React UI (:8080)
    participant GW as APIゲートウェイ (:8081)
    participant CS as カートサービス (:8083)
    participant DB as YugabyteDB (YSQL)

    B->>UI: POST /cart/add?asin=xxx
    UI->>GW: POST /api/v1/shoppingCart/addProduct
    GW->>CS: GET /cart-microservice/shoppingCart/addProduct (Feign)
    CS->>DB: INSERT INTO shopping_cart
    DB-->>CS: OK
    CS->>DB: SELECT FROM shopping_cart WHERE user_id='u1001'
    DB-->>CS: カート内容
    CS-->>GW: カート内容JSON
    GW-->>UI: カート内容JSON
    UI-->>B: 更新されたカート表示
```

### チェックアウトフロー

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant UI as React UI (:8080)
    participant GW as APIゲートウェイ (:8081)
    participant CO as チェックアウトサービス (:8086)
    participant CS as カートサービス (:8083)
    participant DB_YCQL as YugabyteDB (YCQL)
    participant DB_YSQL as YugabyteDB (YSQL)

    B->>UI: POST /cart/checkout
    UI->>GW: POST /api/v1/shoppingCart/checkout
    GW->>CO: POST /checkout-microservice/shoppingCart/checkout (Feign)
    CO->>DB_YCQL: INSERT INTO cronos.orders
    DB_YCQL-->>CO: OK
    CO->>CS: GET /cart-microservice/shoppingCart/clearCart (Feign)
    CS->>DB_YSQL: DELETE FROM shopping_cart WHERE user_id='u1001'
    DB_YSQL-->>CS: OK
    CS-->>CO: OK
    CO-->>GW: 注文結果JSON
    GW-->>UI: 注文結果JSON
    UI-->>B: 注文完了表示
```

## サービス間通信

| 呼び出し元 | 呼び出し先 | 通信方式 | 備考 |
|-----------|-----------|---------|------|
| React UI → APIゲートウェイ | RestTemplate | HTTP (同期) | URLハードコード |
| APIゲートウェイ → 商品サービス | OpenFeign | HTTP (同期) | Eureka経由 |
| APIゲートウェイ → カートサービス | OpenFeign | HTTP (同期) | Eureka経由 |
| APIゲートウェイ → チェックアウトサービス | OpenFeign | HTTP (同期) | Eureka経由 |
| チェックアウトサービス → カートサービス | OpenFeign | HTTP (同期) | Eureka経由 |

## ポート一覧

| サービス | ポート | 用途 |
|---------|--------|------|
| Eurekaサーバー | 8761 | サービスディスカバリ |
| React UI | 8080 | フロントエンド + BFF |
| APIゲートウェイ | 8081 | API集約・ルーティング |
| 商品サービス | 8082 | 商品カタログ管理 |
| カートサービス | 8083 | ショッピングカート管理 |
| ログインサービス | 8085 | ユーザー認証・登録 |
| チェックアウトサービス | 8086 | 注文処理 |
| YugabyteDB YCQL | 9042 | Cassandra互換API |
| YugabyteDB YSQL | 5433 | PostgreSQL互換API |
| YugabyteDB Master Web | 7000 | 管理UI |
| YugabyteDB TServer Web | 9000 | TServer管理UI |

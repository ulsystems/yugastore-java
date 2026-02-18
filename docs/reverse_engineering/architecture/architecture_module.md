# モジュール構成図

## 概要

本ドキュメントは、yugastore-javaの各マイクロサービスのパッケージ構造、クラス構成、レイヤーアーキテクチャを記録する。

## プロジェクト全体のモジュール構成

```mermaid
graph TB
    subgraph "yugastore-java (親POM)"
        ES[eureka-server-local]
        AG[api-gateway-microservice]
        PS[products-microservice]
        CS[cart-microservice]
        CO[checkout-microservice]
        LS[login-microservice]
        UI[react-ui]
    end
```

## 各モジュールの詳細構成

### 1. eureka-server-local

```
eureka-server-local/
└── src/main/java/com/yugabyte/yugastore/eureka/
    └── YugastoreEurekaServer.java    # メインクラス (@EnableEurekaServer)
```

**責務**: サービスディスカバリサーバー。設定のみで独自ロジックなし。

### 2. api-gateway-microservice

```mermaid
graph TB
    subgraph "api-gateway-microservice"
        subgraph "Controller層"
            PC[ProductCatalogController]
            SC[ShoppingCartController]
        end
        subgraph "Service層"
            PCS[ProductCatalogServiceRest<br/>インターフェース]
            SCS[ShoppingCartServiceRest<br/>インターフェース]
            PCSI[ProductCatalogServiceRestImpl]
            SCSI[ShoppingCartServiceImpl]
        end
        subgraph "Feignクライアント層"
            PCR[ProductCatalogRestClient]
            SCR[ShoppingCartRestClient]
            COR[CheckoutRestClient]
        end
        subgraph "Domain層"
            PM[ProductMetadata]
            PR[ProductRanking]
        end
    end

    PC --> PCS
    SC --> SCS
    SC --> COR
    PCS --> PCSI
    SCS --> SCSI
    PCSI --> PCR
    SCSI --> SCR
```

```
api-gateway-microservice/
└── src/main/java/com/yugabyte/app/yugastore/
    ├── YugastoreApiGateway.java              # メインクラス
    ├── controller/
    │   ├── ProductCatalogController.java      # 商品カタログAPI
    │   └── ShoppingCartController.java        # ショッピングカートAPI
    ├── service/
    │   ├── ProductCatalogServiceRest.java     # 商品サービスIF
    │   ├── ShoppingCartServiceRest.java       # カートサービスIF
    │   └── impl/
    │       ├── ProductCatalogServiceRestImpl.java  # 商品サービス実装
    │       └── ShoppingCartServiceImpl.java        # カートサービス実装
    ├── rest/clients/
    │   ├── ProductCatalogRestClient.java      # Products Feign
    │   ├── ShoppingCartRestClient.java        # Cart Feign
    │   └── CheckoutRestClient.java            # Checkout Feign
    └── domain/
        ├── ProductMetadata.java               # 商品メタデータDTO
        └── ProductRanking.java                # 商品ランキングDTO
```

**レイヤー構成**: Controller → Service(Interface) → ServiceImpl → FeignClient → 外部マイクロサービス

### 3. products-microservice

```mermaid
graph TB
    subgraph "products-microservice"
        subgraph "Controller層"
            PC2[ProductCatalogController]
        end
        subgraph "Service層"
            ProdS[ProductService<br/>CassandraRepository]
            PRS[ProductRankingService<br/>CassandraRepository]
        end
        subgraph "Domain層"
            PM2[ProductMetadata<br/>@Table products]
            PR2[ProductRanking<br/>@Table product_rankings]
        end
        subgraph "Config層"
            YC[YugabyteYCQLConfig]
        end
    end

    PC2 --> ProdS
    PC2 --> PRS
    ProdS --> PM2
    PRS --> PR2
    YC -.-> ProdS
    YC -.-> PRS
```

```
products-microservice/
└── src/main/java/com/yugabyte/app/yugastore/
    ├── ProductsMicroservice.java              # メインクラス
    ├── controller/
    │   └── ProductCatalogController.java      # 商品カタログ内部API
    ├── service/
    │   ├── ProductService.java                # CassandraRepository<ProductMetadata, String>
    │   └── ProductRankingService.java         # CassandraRepository<ProductRanking, ProductRankingKey>
    ├── domain/
    │   ├── ProductMetadata.java               # YCQL products テーブルマッピング
    │   ├── ProductRanking.java                # YCQL product_rankings テーブルマッピング
    │   └── ProductRankingKey.java             # 複合主キークラス
    └── config/
        └── YugabyteYCQLConfig.java            # YCQL接続設定
```

**レイヤー構成**: Controller → CassandraRepository → YugabyteDB YCQL

### 4. cart-microservice

```mermaid
graph TB
    subgraph "cart-microservice"
        subgraph "Controller層"
            SC2[ShoppingCartController]
        end
        subgraph "Service層"
            SCI[ShoppingCartImpl]
        end
        subgraph "Repository層"
            SCR2[ShoppingCartRepository<br/>CrudRepository]
        end
        subgraph "Domain層"
            SCE[ShoppingCart<br/>@Entity]
            SCK[ShoppingCartKey]
        end
    end

    SC2 --> SCI
    SCI --> SCR2
    SCR2 --> SCE
    SCE --> SCK
```

```
cart-microservice/
└── src/main/java/com/yugabyte/app/yugastore/cart/
    ├── YugastoreCart.java                     # メインクラス
    ├── controller/
    │   └── ShoppingCartController.java        # カート内部API
    ├── service/
    │   └── ShoppingCartImpl.java              # カートビジネスロジック
    ├── repositories/
    │   └── ShoppingCartRepository.java        # JPA CrudRepository
    └── domain/
        ├── ShoppingCart.java                  # JPAエンティティ
        └── ShoppingCartKey.java               # 複合キークラス
```

**レイヤー構成**: Controller → Service → JPA Repository → YugabyteDB YSQL

### 5. checkout-microservice

```mermaid
graph TB
    subgraph "checkout-microservice"
        subgraph "Controller層"
            CC[CheckoutController]
        end
        subgraph "Service層"
            CSI[CheckoutServiceImpl]
        end
        subgraph "Repository層"
            PIR[ProductInventoryRepository<br/>CassandraRepository]
        end
        subgraph "Feignクライアント層"
            SCR3[ShoppingCartRestClient]
            PCR3[ProductCatalogRestClient]
        end
        subgraph "Domain層"
            PI[ProductInventory<br/>@Table product_inventory]
            ORD[Order]
            CS2[CheckoutStatus]
        end
    end

    CC --> CSI
    CSI --> PIR
    CSI --> SCR3
    CSI --> PCR3
    PIR --> PI
```

```
checkout-microservice/
└── src/main/java/com/yugabyte/app/yugastore/cronoscheckoutapi/
    ├── CheckoutMicroservice.java              # メインクラス
    ├── controller/
    │   └── CheckoutController.java            # チェックアウトAPI
    ├── service/
    │   └── CheckoutServiceImpl.java           # チェックアウトビジネスロジック
    ├── repo/
    │   └── ProductInventoryRepository.java    # 在庫CassandraRepository
    ├── rest/clients/
    │   ├── ShoppingCartRestClient.java        # Cart Feign
    │   └── ProductCatalogRestClient.java      # Products Feign
    ├── domain/
    │   ├── ProductInventory.java              # 在庫エンティティ
    │   ├── Order.java                         # 注文モデル
    │   └── CheckoutStatus.java                # チェックアウト結果DTO
    └── config/
        └── YugabyteYCQLConfig.java            # YCQL接続設定
```

**レイヤー構成**: Controller → Service → CassandraRepository + FeignClient

### 6. login-microservice

```mermaid
graph TB
    subgraph "login-microservice"
        subgraph "Controller層"
            UC[UserController<br/>@Controller]
        end
        subgraph "Service層"
            US[UserServiceImpl]
            UDS[UserDetailsServiceImpl]
            SS[SecurityServiceImpl]
        end
        subgraph "Repository層"
            UR[UserRepository]
            RR[RoleRepository]
        end
        subgraph "Domain層"
            UE[User @Entity]
            RE[Role @Entity]
        end
        subgraph "Security設定"
            SC3[SecurityConfig]
            WSC[WebSecurityConfig]
        end
        subgraph "Validator"
            UV[UserValidator]
        end
    end

    UC --> US
    UC --> SS
    UC --> UV
    US --> UR
    US --> RR
    UDS --> UR
    WSC --> UDS
    WSC --> SC3
```

```
login-microservice/
└── src/main/java/com/yugabyte/app/yugastore/
    ├── WebApplication.java                    # メインクラス
    ├── SecurityConfig.java                    # BCryptPasswordEncoder Bean
    ├── WebSecurityConfig.java                 # Spring Security設定
    ├── web/
    │   └── UserController.java                # ログイン/登録コントローラー
    ├── service/
    │   ├── UserService.java                   # ユーザーサービスIF
    │   ├── UserServiceImpl.java               # ユーザーサービス実装
    │   ├── SecurityService.java               # セキュリティサービスIF
    │   ├── SecurityServiceImpl.java           # セキュリティサービス実装
    │   ├── UserDetailsServiceImpl.java        # Spring Security UserDetailsService
    ├── repo/
    │   ├── UserRepository.java                # ユーザーJPAリポジトリ
    │   └── RoleRepository.java                # ロールJPAリポジトリ
    ├── model/
    │   ├── User.java                          # ユーザーエンティティ
    │   └── Role.java                          # ロールエンティティ
    └── validator/
        └── UserValidator.java                 # ユーザー入力バリデーション
```

**レイヤー構成**: Controller → Service → JPA Repository → YugabyteDB YSQL

### 7. react-ui

```mermaid
graph TB
    subgraph "react-ui"
        subgraph "Spring Boot (バックエンド)"
            CPC[CronosProductsController]
            HC[HelloController]
            DRC[DashboardRestConsumer]
        end
        subgraph "React (フロントエンド)"
            App[App.js]
            Components[React Components]
        end
    end

    App --> CPC
    CPC --> DRC
    DRC -->|RestTemplate| ExternalGW[API Gateway :8081]
```

```
react-ui/
├── src/main/java/com/yugabyte/yugastore/ui/
│   ├── YugastoreFrontend.java                 # メインクラス
│   ├── HelloController.java                   # ヘルスチェック
│   ├── controller/
│   │   └── CronosProductsController.java      # Reactからのリクエスト処理
│   ├── rest/
│   │   └── DashboardRestConsumer.java         # APIゲートウェイへのREST呼び出し
│   ├── config/
│   │   └── RestTemplateConfig.java            # RestTemplate Bean定義
│   └── model/
│       └── ProductMetadata.java               # 商品DTO
└── frontend/
    ├── src/
    │   ├── index.js                           # Reactエントリーポイント
    │   └── components/                        # Reactコンポーネント群
    ├── package.json                           # npm依存関係
    └── build/                                 # ビルド済みフロントエンド
```

**レイヤー構成**: React → Spring Boot Controller → RestTemplate → API Gateway

## レイヤーアーキテクチャ全体像

```mermaid
graph TB
    subgraph "プレゼンテーション層"
        React[React Frontend]
        JSP[JSP Views<br/>login-microservice]
    end
    subgraph "API層"
        UICTL[react-ui Controllers]
        GWCTL[API Gateway Controllers]
    end
    subgraph "ビジネスロジック層"
        GWSVC[API Gateway Services]
        PRODSVC[Products Repository]
        CARTSVC[Cart Service/Repository]
        COSVC[Checkout Service]
        LOGINSVC[Login Services]
    end
    subgraph "データアクセス層"
        CASSREPO[Cassandra Repositories<br/>products, checkout]
        JPAREPO[JPA Repositories<br/>cart, login]
    end
    subgraph "データベース層"
        YCQL2[(YCQL)]
        YSQL2[(YSQL)]
    end

    React --> UICTL
    JSP --> LOGINSVC
    UICTL --> GWCTL
    GWCTL --> GWSVC
    GWSVC -->|Feign| PRODSVC
    GWSVC -->|Feign| CARTSVC
    GWSVC -->|Feign| COSVC
    COSVC -->|Feign| CARTSVC
    COSVC -->|Feign| PRODSVC
    PRODSVC --> CASSREPO
    COSVC --> CASSREPO
    CARTSVC --> JPAREPO
    LOGINSVC --> JPAREPO
    CASSREPO --> YCQL2
    JPAREPO --> YSQL2
```

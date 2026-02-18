# モジュール構成図

## 概要

本ドキュメントは、yugastore-javaの各マイクロサービスの内部モジュール構成とレイヤーアーキテクチャを記録したものである。

## 全体モジュール構成

```mermaid
graph TB
    subgraph "yugastore-java（親POM）"
        ES[eureka-server-local]
        AG[api-gateway-microservice]
        PS[products-microservice]
        CS[cart-microservice]
        CO[checkout-microservice]
        LG[login-microservice]
        UI[react-ui]
    end

    AG -->|Feign| PS
    AG -->|Feign| CS
    AG -->|Feign| CO
    CO -->|Feign| PS
    CO -->|Feign| CS
    UI -->|RestTemplate| AG
```

## 各サービスのレイヤー構成

### api-gateway-microservice

```mermaid
graph TB
    subgraph "api-gateway-microservice"
        subgraph "設定層"
            AGSec["SecurityConfiguration<br/>セキュリティ設定"]
            AGRest["CustomRestMvcConfiguration<br/>REST基底パス設定 /api/v1"]
        end
        subgraph "プレゼンテーション層"
            AGProd["ProductCatalogController<br/>商品API"]
            AGCart["ShoppingCartController<br/>カートAPI"]
        end
        subgraph "クライアント層（Feign）"
            AGProdC["ProductCatalogRestClient<br/>→ products-microservice"]
            AGCartC["ShoppingCartRestClient<br/>→ cart-microservice"]
            AGCheckC["CheckoutRestClient<br/>→ checkout-microservice"]
        end
    end

    AGProd --> AGProdC
    AGCart --> AGCartC
    AGCart --> AGCheckC
```

**パッケージ構成:**

```
com.yugabyte.app.yugastore/
├── YugastoreApiGateway.java          # メインクラス (@EnableFeignClients)
├── config/
│   ├── SecurityConfiguration.java     # Spring Security設定
│   └── CustomRestMvcConfiguration.java # REST基底パス設定
├── controller/
│   ├── ProductCatalogController.java  # 商品コントローラー
│   └── ShoppingCartController.java    # カートコントローラー
├── domain/
│   ├── ProductMetadata.java           # 商品ドメインモデル
│   ├── ProductRanking.java            # 商品ランキングモデル
│   └── CheckoutStatus.java           # チェックアウト結果モデル
└── rest/clients/
    ├── ProductCatalogRestClient.java  # Feignクライアント
    ├── ShoppingCartRestClient.java    # Feignクライアント
    └── CheckoutRestClient.java        # Feignクライアント
```

### products-microservice

```mermaid
graph TB
    subgraph "products-microservice"
        subgraph "設定層"
            PSConfig["YugabyteYCQLConfig<br/>YCQL接続設定"]
        end
        subgraph "プレゼンテーション層"
            PSCtrl["ProductCatalogController<br/>商品API"]
            PSRest["ProductMetadataRestRepo<br/>関連商品API"]
        end
        subgraph "サービス層"
            PSSvc["ProductServiceImpl"]
            PSRank["ProductRankingServiceImpl"]
            PSInv["ProductInventoryServiceImpl"]
        end
        subgraph "リポジトリ層"
            PSRepo["ProductMetadataRepo<br/>CassandraRepository"]
            PSRankR["ProductRankingRepository<br/>CassandraRepository"]
            PSInvR["ProductInventoryRepository<br/>CassandraRepository"]
        end
    end

    PSCtrl --> PSSvc
    PSCtrl --> PSRank
    PSRest --> PSSvc
    PSSvc --> PSRepo
    PSRank --> PSRankR
    PSInv --> PSInvR
```

**パッケージ構成:**

```
com.yugabyte.app.yugastore/
├── YugastoreProducts.java             # メインクラス (@EnableDiscoveryClient, @EnableFeignClients)
├── config/
│   └── YugabyteYCQLConfig.java        # YCQL接続設定
├── controller/
│   └── ProductCatalogController.java  # 商品コントローラー
├── domain/
│   ├── ProductMetadata.java           # 商品エンティティ (@Table)
│   ├── ProductRanking.java            # ランキングエンティティ (@Table)
│   └── ProductInventory.java          # 在庫エンティティ (@Table)
├── repo/
│   ├── ProductMetadataRepo.java       # 商品リポジトリ
│   ├── ProductRankingRepository.java  # ランキングリポジトリ
│   ├── ProductInventoryRepository.java # 在庫リポジトリ
│   └── rest/
│       └── ProductMetadataRestRepo.java # REST関連商品エンドポイント
└── service/
    ├── ProductService.java            # インターフェース
    ├── ProductRankingService.java     # インターフェース
    ├── ProductInventoryService.java   # インターフェース
    └── impl/
        ├── ProductServiceImpl.java    # 実装
        ├── ProductRankingServiceImpl.java # 実装
        └── ProductInventoryServiceImpl.java # 実装
```

### cart-microservice

```mermaid
graph TB
    subgraph "cart-microservice"
        subgraph "プレゼンテーション層"
            CSCtrl["ShoppingCartController<br/>カートAPI"]
        end
        subgraph "サービス層"
            CSSvc["ShoppingCartImpl<br/>@Transactional"]
        end
        subgraph "リポジトリ層"
            CSRepo["ShoppingCartRepository<br/>CrudRepository"]
        end
        subgraph "ドメイン層"
            CSEnt["ShoppingCart<br/>@Entity"]
            CSKey["ShoppingCartKey<br/>@Embeddable"]
        end
    end

    CSCtrl --> CSSvc
    CSSvc --> CSRepo
    CSRepo --> CSEnt
    CSEnt --> CSKey
```

**パッケージ構成:**

```
com.yugabyte.app.yugastore.cart/
├── YugastoreCart.java                 # メインクラス (@EnableDiscoveryClient)
├── controller/
│   └── ShoppingCartController.java    # カートコントローラー
├── domain/
│   ├── ShoppingCart.java              # カートエンティティ (@Entity)
│   └── ShoppingCartKey.java           # 複合キー (@Embeddable)
├── repositories/
│   └── ShoppingCartRepository.java    # カートリポジトリ (CrudRepository)
└── service/
    ├── ShoppingCartService.java       # インターフェース
    └── ShoppingCartImpl.java          # 実装 (@Transactional)
```

### checkout-microservice

```mermaid
graph TB
    subgraph "checkout-microservice"
        subgraph "設定層"
            COLocal["YugabyteLocalConfig<br/>ローカルYCQL設定"]
            COCloud["YugabyteCloudConfig<br/>クラウドYCQL設定"]
        end
        subgraph "プレゼンテーション層"
            COCtrl["CheckoutController<br/>チェックアウトAPI"]
        end
        subgraph "サービス層"
            COSvc["CheckoutServiceImpl<br/>注文処理ロジック"]
        end
        subgraph "リポジトリ層"
            CORepo["ProductInventoryRepository<br/>CassandraRepository"]
        end
        subgraph "クライアント層（Feign）"
            COProdC["ProductCatalogRestClient<br/>→ products-microservice"]
            COCartC["ShoppingCartRestClient<br/>→ cart-microservice"]
        end
    end

    COCtrl --> COSvc
    COSvc --> CORepo
    COSvc --> COProdC
    COSvc --> COCartC
```

**パッケージ構成:**

```
com.yugabyte.app.yugastore.cronoscheckoutapi/
├── YugastoreCheckout.java             # メインクラス (@EnableDiscoveryClient, @EnableFeignClients)
├── config/
│   ├── YugabyteLocalConfig.java       # ローカルYCQL設定 (@Profile("local"))
│   └── YugabyteCloudConfig.java       # クラウドYCQL設定 (@Profile("cloud"))
├── controller/
│   └── CheckoutController.java        # チェックアウトコントローラー
├── domain/
│   ├── Order.java                     # 注文エンティティ (@Table)
│   └── ProductInventory.java          # 在庫エンティティ (@Table)
├── repositories/
│   └── ProductInventoryRepository.java # 在庫リポジトリ
├── rest/clients/
│   ├── ProductCatalogRestClient.java  # Feignクライアント
│   └── ShoppingCartRestClient.java    # Feignクライアント
└── service/
    ├── CheckoutService.java           # インターフェース
    └── CheckoutServiceImpl.java       # 実装
```

### login-microservice

```mermaid
graph TB
    subgraph "login-microservice"
        subgraph "設定層"
            LGSec["SecurityConfig<br/>BCryptPasswordEncoder"]
            LGWeb["WebSecurityConfig<br/>Spring Security設定"]
        end
        subgraph "プレゼンテーション層"
            LGCtrl["UserController<br/>@Controller"]
        end
        subgraph "サービス層"
            LGSvc["UserServiceImpl"]
            LGDet["UserDetailsServiceImpl<br/>Spring Security連携"]
            LGVal["UserValidator"]
        end
        subgraph "リポジトリ層"
            LGUserR["UserRepository<br/>JpaRepository"]
            LGRoleR["RoleRepository<br/>JpaRepository"]
        end
        subgraph "ドメイン層"
            LGUser["User<br/>@Entity"]
            LGRole["Role<br/>@Entity"]
        end
    end

    LGCtrl --> LGSvc
    LGCtrl --> LGVal
    LGSvc --> LGUserR
    LGSvc --> LGRoleR
    LGDet --> LGUserR
    LGUserR --> LGUser
    LGRoleR --> LGRole
    LGUser ---|多対多| LGRole
```

**パッケージ構成:**

```
com.yugabyte.app.yugastore/
├── YugastoreLogin.java                # メインクラス
├── SecurityConfig.java                # パスワードエンコーダー設定
├── WebSecurityConfig.java             # Spring Security Web設定
├── model/
│   ├── User.java                      # ユーザーエンティティ (@Entity)
│   └── Role.java                      # ロールエンティティ (@Entity)
├── repo/
│   ├── UserRepository.java            # ユーザーリポジトリ (JpaRepository)
│   └── RoleRepository.java            # ロールリポジトリ (JpaRepository)
├── service/
│   ├── UserService.java               # インターフェース
│   ├── UserServiceImpl.java           # 実装
│   └── UserDetailsServiceImpl.java    # Spring Security UserDetailsService
└── web/
    ├── UserController.java            # コントローラー (@Controller)
    └── UserValidator.java             # バリデーション
```

### react-ui

```mermaid
graph TB
    subgraph "react-ui"
        subgraph "Spring Boot バックエンド"
            UICtrl["CronosProductsController<br/>@RestController"]
            UICfg["CronosConfig<br/>RestTemplate設定"]
            UIRest["DashboardRestConsumer<br/>API Gateway通信"]
        end
        subgraph "React フロントエンド"
            App["App<br/>ルーティング定義"]
            Home["Home<br/>ホーム画面"]
            Prods["Products<br/>商品一覧"]
            ShowP["ShowProduct<br/>商品詳細"]
            CartC["Cart<br/>カート画面"]
            Main["Main<br/>レイアウト"]
        end
    end

    UICtrl --> UIRest
    UIRest -->|RestTemplate| ExtAG["api-gateway :8081"]
    App --> Home
    App --> Prods
    App --> ShowP
    App --> CartC
    App --> Main
```

**パッケージ構成:**

```
react-ui/
├── src/main/java/com/yugabyte/yugastore/ui/
│   ├── YugastoreReactUi.java          # メインクラス
│   ├── config/
│   │   └── CronosConfig.java          # RestTemplate Bean
│   ├── controller/
│   │   └── CronosProductsController.java # UIプロキシコントローラー
│   └── rest/
│       └── DashboardRestConsumer.java # API Gateway通信クライアント
└── frontend/src/components/
    ├── App/index.js                   # アプリルート・ルーティング
    ├── Home/index.js                  # ホーム画面
    ├── Products/index.js              # 商品一覧
    ├── ShowProduct/index.js           # 商品詳細
    ├── Cart/index.js                  # カート画面
    └── Main/
        ├── index.js                   # レイアウト
        └── components/
            ├── Navbar/index.js        # ナビゲーションバー
            ├── Hero/index.js          # ヒーローセクション
            ├── Highlights/index.js    # ハイライト
            ├── Logo/index.js          # ロゴ
            ├── Footer/index.js        # フッター
            └── Subscribe/index.js     # 購読セクション
```

## 共通レイヤーパターン

本システムは以下の一貫したレイヤーパターンを採用している:

| レイヤー | 役割 | 使用アノテーション |
|---------|------|------------------|
| コントローラー | HTTPリクエスト受付・レスポンス返却 | `@RestController`, `@Controller` |
| サービス | ビジネスロジック | `@Service`, `@Transactional` |
| リポジトリ | データアクセス | `CassandraRepository`, `CrudRepository`, `JpaRepository` |
| ドメイン | エンティティ定義 | `@Table`（YCQL）, `@Entity`（YSQL/JPA） |
| 設定 | 接続・セキュリティ設定 | `@Configuration` |
| Feignクライアント | サービス間REST通信 | `@FeignClient` |

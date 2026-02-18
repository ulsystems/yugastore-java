# モジュール構成図

## 概要

yugastore-javaは、Mavenマルチモジュール構成で7つのサービスモジュールを持つ。各モジュールは独立したSpring Bootアプリケーションとしてデプロイ可能である。

## モジュール階層

```mermaid
graph TB
    subgraph yugastore-java[yugastore-java 親POM]
        direction TB
        
        subgraph インフラ層
            discovery[discovery-microservice<br/>Eurekaサーバー]
        end
        
        subgraph ゲートウェイ層
            gateway[api-gateway-microservice<br/>APIゲートウェイ]
        end
        
        subgraph プレゼンテーション層
            reactui[react-ui<br/>React SPA + Spring Boot BFF]
        end
        
        subgraph ビジネスロジック層
            products[products-microservice<br/>商品カタログ]
            cart[cart-microservice<br/>ショッピングカート]
            checkout[checkout-microservice<br/>チェックアウト]
            login[login-microservice<br/>ユーザー認証]
        end
    end
```

## 各モジュールの内部構成

### 1. discovery-microservice

```
discovery-microservice/
└── src/main/java/com/yugabyte/app/yugastore/
    └── DiscoveryMicroserviceApplication.java  # @EnableEurekaServer
```

**責務**: Eurekaサーバーの起動のみ。ビジネスロジックなし。

### 2. api-gateway-microservice

```
api-gateway-microservice/
└── src/main/java/com/yugabyte/app/yugastore/
    ├── ApiGatewayMicroserviceApplication.java  # @EnableFeignClients
    ├── controller/
    │   ├── ProductCatalogController.java       # 商品API (@RequestMapping("/api/v1"))
    │   └── ShoppingCartController.java         # カート/チェックアウトAPI
    ├── service/
    │   ├── ProductCatalogService.java          # 商品サービス (@FeignClient)
    │   ├── ShoppingCartService.java            # カートサービス (@FeignClient)
    │   └── CheckoutService.java                # チェックアウトサービス (@FeignClient)
    └── domain/
        └── ShoppingCartKey.java                # カートキー (Session-scoped Bean)
```

**レイヤー構成**:
- Controller層: REST APIエンドポイント定義
- Service層: Feignクライアントインターフェース（実装はSpring Cloudが生成）
- Domain層: セッションスコープのBean定義

### 3. products-microservice

```
products-microservice/
└── src/main/java/com/yugabyte/app/yugastore/
    ├── ProductsMicroserviceApplication.java
    ├── controller/
    │   └── ProductCatalogController.java       # 商品API
    ├── service/
    │   ├── ProductCatalogService.java          # インターフェース
    │   └── impl/
    │       └── YCQLProductCatalogServiceImpl.java  # YCQL実装
    ├── repo/
    │   ├── ProductCatalogRepository.java       # cronos.products リポジトリ
    │   └── ProductRankingRepository.java       # cronos.product_rankings リポジトリ
    └── domain/
        ├── ProductMetadata.java                # @Table("products") エンティティ
        ├── ProductMetadataKey.java             # 複合主キー
        └── ProductRanking.java                 # @Table("product_rankings") エンティティ
```

**レイヤー構成**:
- Controller層 → Service層（インターフェース） → Service実装 → Repository層 → YugabyteDB (YCQL)

### 4. cart-microservice

```
cart-microservice/
└── src/main/java/com/yugabyte/app/yugastore/cart/
    ├── CartMicroserviceApplication.java
    ├── controller/
    │   └── ShoppingCartController.java         # カートAPI
    ├── service/
    │   ├── ShoppingCartService.java            # インターフェース
    │   └── impl/
    │       └── YSQLShoppingCartServiceImpl.java  # YSQL実装
    ├── repo/
    │   └── ShoppingCartRepository.java         # JPA リポジトリ
    └── domain/
        ├── ShoppingCart.java                   # @Entity JPA エンティティ
        └── ShoppingCartKey.java                # @EmbeddedId 複合キー
```

**レイヤー構成**:
- Controller層 → Service層（インターフェース） → Service実装 → Repository層（JPA） → YugabyteDB (YSQL)

### 5. checkout-microservice

```
checkout-microservice/
└── src/main/java/com/yugabyte/app/yugastore/
    ├── CheckoutMicroserviceApplication.java    # @EnableFeignClients
    ├── controller/
    │   └── CheckoutController.java             # チェックアウトAPI
    ├── service/
    │   ├── CheckoutService.java                # インターフェース
    │   ├── impl/
    │   │   └── YCQLCheckoutServiceImpl.java    # YCQL実装
    │   └── ShoppingCartService.java            # カートサービスFeignクライアント
    ├── repo/
    │   └── OrderRepository.java                # cronos.orders リポジトリ
    └── domain/
        ├── Order.java                          # @Table("orders") エンティティ
        ├── OrderKey.java                       # 複合主キー
        └── ShoppingCartKey.java                # Session-scoped Bean
```

**レイヤー構成**:
- Controller層 → Service層 → Repository層 → YugabyteDB (YCQL)
- Service層 → Feign Client → カートサービス（カートクリア処理）

### 6. login-microservice

```
login-microservice/
└── src/main/java/com/yugabyte/app/yugastore/
    ├── LoginMicroserviceApplication.java
    ├── web/
    │   └── UserController.java                 # ログイン/登録 コントローラー
    ├── service/
    │   ├── UserService.java                    # インターフェース
    │   └── UserServiceImpl.java                # 実装
    ├── repo/
    │   ├── UserRepository.java                 # JPA リポジトリ
    │   └── RoleRepository.java                 # JPA リポジトリ
    ├── model/
    │   ├── User.java                           # @Entity ユーザー
    │   └── Role.java                           # @Entity ロール
    ├── validator/
    │   └── UserValidator.java                  # バリデーター
    └── config/
        └── WebSecurityConfig.java              # Spring Security設定
```

**レイヤー構成**:
- Controller層（web） → Service層 → Repository層（JPA） → YugabyteDB (YSQL)
- セキュリティ: Spring Security + BCryptPasswordEncoder

### 7. react-ui

```
react-ui/
├── src/main/java/com/yugabyte/yugastore/ui/
│   ├── YugastoreUiApplication.java
│   ├── controller/
│   │   └── CronosProductsController.java       # BFFコントローラー
│   └── rest/
│       └── DashboardRestConsumer.java           # RestTemplate APIクライアント
└── frontend/
    └── src/
        ├── index.js                             # Reactエントリーポイント
        └── components/
            ├── App/index.js                     # ルーティング定義、状態管理
            ├── Home/index.js                    # ホームページ
            ├── Products/index.js                # 商品一覧
            ├── ShowProduct/index.js             # 商品詳細
            ├── Cart/index.js                    # カート画面
            └── Main/components/                 # 共通UIコンポーネント
                ├── NavBar/index.js
                ├── Hero/index.js
                ├── Footer/index.js
                ├── Subscribe/index.js
                ├── Highlights/index.js
                └── Logo/index.js
```

**レイヤー構成**:
- フロントエンド: React SPA（クラスコンポーネント）
- バックエンド: BFF（Backend For Frontend）パターン
  - Controller層 → RestConsumer → APIゲートウェイ

## 共通パターン

### レイヤーアーキテクチャ
全ビジネスサービスは以下のレイヤーパターンに従う：

```
Controller → Service（Interface） → ServiceImpl → Repository → Database
```

### セッションスコープBean
APIゲートウェイとチェックアウトサービスで`ShoppingCartKey`がセッションスコープBeanとして定義されている。ハードコードされたユーザーID `"u1001"` を保持する。

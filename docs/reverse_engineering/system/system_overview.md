# システム概要書

## 1. システム概要

### 1.1 システム名称
**Yugastore** - YugabyteDB デモンストレーション用Eコマースアプリケーション

### 1.2 目的
YugabyteDBの分散SQLデータベース機能（YCQL/YSQL デュアルAPI）を活用したマイクロサービスアーキテクチャのリファレンス実装。商品閲覧、カート管理、チェックアウトなどのEコマース基本機能を提供する。

### 1.3 主要機能

| 機能 | 説明 |
|------|------|
| 商品カタログ閲覧 | カテゴリ別の商品一覧表示、ページネーション、商品詳細表示 |
| ショッピングカート | 商品の追加・削除・数量変更、カート内容の閲覧 |
| チェックアウト | 在庫確認、注文作成、カートクリア |
| ユーザー認証 | ユーザー登録、ログイン、Spring Security認証 |
| 関連商品表示 | "Also Bought"セクションによる関連商品レコメンデーション |

### 1.4 サンプルデータ
約6,000件の商品データ（Books, Music, Beauty, Electronics カテゴリ）がCSVファイルから投入可能。`cassandra-loader`ツールを使用してYCQLテーブルにバルクロードする。

---

## 2. システム構成

### 2.1 アーキテクチャスタイル
マイクロサービスアーキテクチャ。7つの独立したSpring Bootアプリケーションで構成される。

### 2.2 サービス一覧

| サービス | ポート | 役割 | DB API |
|---------|--------|------|--------|
| eureka-server-local | 8761 | サービスディスカバリ | なし |
| api-gateway-microservice | 8081 | APIゲートウェイ | なし |
| products-microservice | 8082 | 商品カタログ管理 | YCQL |
| cart-microservice | 8083 | ショッピングカート管理 | YSQL |
| login-microservice | 8085 | ユーザー認証 | YSQL |
| checkout-microservice | 8086 | チェックアウト・注文管理 | YCQL |
| react-ui | 8080 | フロントエンドUI | なし |

### 2.3 技術スタック

| レイヤー | 技術 |
|---------|------|
| フロントエンド | React 16.2、Bootstrap 3.3.7、React Router 4 |
| バックエンド | Spring Boot 2.6.3、Java 17 |
| サービス間通信 | Spring Cloud OpenFeign、Netflix Eureka |
| データベース | YugabyteDB (YCQL: Cassandra互換、YSQL: PostgreSQL互換) |
| ORM | Spring Data Cassandra (YCQL)、Spring Data JPA/Hibernate (YSQL) |
| 認証 | Spring Security、BCrypt |
| コンテナ | Docker |
| ビルド | Maven 3、frontend-maven-plugin |

### 2.4 システム構成図

```mermaid
graph TB
    Browser[ブラウザ]
    
    subgraph "アプリケーション層"
        UI[React UI<br/>:8080]
        GW[API Gateway<br/>:8081]
        PS[Products<br/>:8082]
        CS[Cart<br/>:8083]
        LS[Login<br/>:8085]
        CO[Checkout<br/>:8086]
        EU[Eureka<br/>:8761]
    end
    
    subgraph "データベース層"
        YCQL[(YugabyteDB YCQL<br/>:9042)]
        YSQL[(YugabyteDB YSQL<br/>:5433)]
    end
    
    Browser --> UI
    UI --> GW
    GW --> PS
    GW --> CS
    GW --> CO
    CO --> CS
    CO --> PS
    Browser --> LS
    
    PS --> YCQL
    CO --> YCQL
    CS --> YSQL
    LS --> YSQL
    
    GW -.-> EU
    PS -.-> EU
    CS -.-> EU
    CO -.-> EU
```

---

## 3. データベース構成

### 3.1 YCQL テーブル（Keyspace: cronos）

| テーブル | 用途 | レコード規模 |
|---------|------|------------|
| products | 商品カタログ | 約6,000件 |
| product_rankings | カテゴリ別ランキング | カテゴリ × 商品数 |
| product_inventory | 商品在庫 | 商品数と同等 |
| orders | 注文データ | チェックアウト毎に1件 |

### 3.2 YSQL テーブル（Database: postgres）

| テーブル | 用途 | レコード規模 |
|---------|------|------------|
| shopping_cart | ショッピングカート | ユーザー × カート内商品 |
| username | ユーザーアカウント | 登録ユーザー数 |
| role | ユーザーロール | 少数 |
| username_roles | ユーザー・ロール関連 | ユーザー × ロール |

---

## 4. デプロイメント

### 4.1 実行方法

**ローカル実行**: 各サービスを個別に`mvn spring-boot:run`で起動する。YugabyteDBが事前に起動している必要がある。

**Docker実行**: `docker-run.sh`スクリプトで全サービスをDockerコンテナとして起動可能。

### 4.2 必要な外部サービス

| サービス | ポート | 用途 |
|---------|--------|------|
| YugabyteDB YCQL | 9042 | Cassandra互換API |
| YugabyteDB YSQL | 5433 | PostgreSQL互換API |
| YugabyteDB Web UI | 7000, 9000 | 管理コンソール |

---

## 5. 主要な処理フロー

### 5.1 商品閲覧フロー
ブラウザ → React UI → API Gateway → Products Service → YugabyteDB YCQL

### 5.2 カート操作フロー
ブラウザ → React UI → API Gateway → Cart Service → YugabyteDB YSQL

### 5.3 チェックアウトフロー
ブラウザ → React UI → API Gateway → Checkout Service → {Cart Service, Products Service, YugabyteDB YCQL}

### 5.4 ユーザー認証フロー
ブラウザ → Login Service → YugabyteDB YSQL（独立したWebアプリケーション）

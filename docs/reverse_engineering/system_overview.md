# システム概要書

## 1. システムの目的

yugastore-javaは、YugabyteDB（分散SQLデータベース）の機能を紹介するためのEコマースサンプルアプリケーションである。Amazonスタイルのオンラインストアを模擬し、商品閲覧、カート管理、チェックアウト機能を提供する。

## 2. システムの特徴

- **マイクロサービスアーキテクチャ**: 7つの独立したSpring Bootサービスで構成
- **分散データベース**: YugabyteDBのデュアルAPI（YCQL/YSQL）を活用
- **サービスディスカバリ**: Netflix Eurekaによる動的サービス検出
- **React SPA**: モダンなシングルページアプリケーション

## 3. アーキテクチャ概要

```
┌──────────────┐     ┌───────────────┐     ┌──────────────────┐
│  ブラウザ     │────→│  React UI     │────→│  APIゲートウェイ   │
│              │     │  (:8080)      │     │  (:8081)          │
└──────────────┘     └───────────────┘     └────────┬─────────┘
                                                     │
                              ┌───────────────────────┼────────────────┐
                              │                       │                │
                     ┌────────▼───────┐   ┌──────────▼──────┐  ┌─────▼──────────┐
                     │ 商品サービス    │   │ カートサービス    │  │ チェックアウト   │
                     │ (:8082)        │   │ (:8083)         │  │ (:8086)        │
                     └────────┬───────┘   └──────────┬──────┘  └─────┬──────────┘
                              │                       │                │
                     ┌────────▼───────┐   ┌──────────▼──────┐  ┌─────▼──────────┐
                     │ YugabyteDB     │   │ YugabyteDB      │  │ YugabyteDB     │
                     │ YCQL (:9042)   │   │ YSQL (:5433)    │  │ YCQL (:9042)   │
                     └────────────────┘   └─────────────────┘  └────────────────┘

                     ┌────────────────┐
                     │ Eurekaサーバー  │ ← 全サービスが登録
                     │ (:8761)        │
                     └────────────────┘

                     ┌────────────────┐
                     │ ログインサービス │ ← 独立動作（未統合）
                     │ (:8085)        │
                     └────────────────┘
```

## 4. サービス一覧

| サービス名 | ポート | 役割 | データベースAPI |
|-----------|--------|------|---------------|
| discovery-microservice | 8761 | Netflix Eurekaサーバー（サービスレジストリ） | なし |
| api-gateway-microservice | 8081 | APIゲートウェイ（リクエストルーティング） | なし |
| products-microservice | 8082 | 商品カタログの提供 | YCQL |
| cart-microservice | 8083 | ショッピングカート管理 | YSQL |
| login-microservice | 8085 | ユーザー認証・登録 | YSQL |
| checkout-microservice | 8086 | チェックアウト・注文処理 | YCQL |
| react-ui | 8080 | フロントエンドUI + BFF | なし（APIゲートウェイ経由） |

## 5. 技術スタック要約

| カテゴリ | 技術 |
|---------|------|
| バックエンド | Java 17、Spring Boot 2.6.3、Spring Cloud 2021.0.0 |
| フロントエンド | React 16.2.0、Bootstrap 3、react-router-dom 4 |
| データベース | YugabyteDB（YCQL + YSQL） |
| サービスディスカバリ | Netflix Eureka |
| サービス間通信 | OpenFeign、RestTemplate |
| コンテナ | Docker、Docker Compose |
| ビルド | Maven（マルチモジュール） |

## 6. データフロー

### 商品閲覧
1. ブラウザ → React UI（fetch API）→ Spring Boot BFF（RestTemplate）→ APIゲートウェイ → 商品サービス（Feign）→ YugabyteDB YCQL

### カート操作
1. ブラウザ → React UI → APIゲートウェイ → カートサービス → YugabyteDB YSQL

### チェックアウト
1. ブラウザ → React UI → APIゲートウェイ → チェックアウトサービス → YugabyteDB YCQL（注文保存）
2. チェックアウトサービス → カートサービス（カートクリア）→ YugabyteDB YSQL

## 7. ビジネス機能

### 実装済み機能
- 商品カタログ閲覧（カテゴリ別、ページネーション付き）
- 商品詳細表示（レビュー情報、関連商品含む）
- ショッピングカート（追加、削除、一覧表示）
- チェックアウト（注文作成、カートクリア）
- ユーザー登録・ログイン（独立サービス）

### 未実装・制限事項
- ユーザー認証とEコマース機能の統合
- ユーザーごとのカート管理（ユーザーID固定 `u1001`）
- 注文履歴の閲覧機能
- 商品検索機能
- 在庫管理の反映（`product_inventory`テーブルは未使用）
- 決済処理
- 配送管理

## 8. デプロイメント

### ローカル実行
各サービスを以下の順序で起動：
1. YugabyteDB → 2. Eurekaサーバー → 3. 各マイクロサービス → 4. React UI

### Docker Compose
`docker-compose.yaml`で全サービスを一括起動可能。`depends_on`で起動順序を制御。

## 9. 関連ドキュメント

- [技術スタック詳細](code/technical_stack.md)
- [設定・実行環境の棚卸し](code/config_inventory.md)
- [エントリーポイント一覧](code/entry_points.md)
- [システム構成図](architecture/architecture_system.md)
- [モジュール構成図](architecture/architecture_module.md)
- [依存関係図](architecture/architecture_dependencies.md)
- [ER図](data_model/data_model_erd.md)
- [テーブル定義書](data_model/data_model_tables.md)
- [エンティティ対応表](data_model/data_model_entity_mapping.md)
- [API仕様書](code/api_specification.md)
- [画面遷移図](code/screen_transition.md)
- [現行課題一覧](issues/current_issues.md)
- [セキュリティ概要](security/security_overview.md)

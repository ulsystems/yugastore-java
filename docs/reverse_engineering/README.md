# yugastore-java リバースエンジニアリング仕様書

## 概要

本ドキュメント群は、yugastore-java（YugabyteDBを活用したマイクロサービスベースのeコマースデモアプリケーション）のコードベースをリバースエンジニアリングし、包括的な仕様書として整理したものである。

## システム概要

- **アプリケーション種別:** eコマースデモアプリケーション
- **アーキテクチャ:** マイクロサービス（7サービス構成）
- **バックエンド:** Java 17, Spring Boot 2.6.3, Spring Cloud 2021.0.0
- **フロントエンド:** React 16.2.0
- **データベース:** YugabyteDB（YCQL + YSQL）
- **サービスディスカバリ:** Netflix Eureka
- **サービス間通信:** Spring Cloud OpenFeign, RestTemplate

## 目次

### フェーズ1: 初期調査

| ドキュメント | 説明 | 種別 |
|-------------|------|------|
| [技術スタック](./technical_stack.md) | 言語、フレームワーク、ライブラリ、バージョン情報 | MUST |
| [設定棚卸し](./config_inventory.md) | 全設定ファイルの一覧と内容 | MUST |
| [エントリーポイント一覧](./entry_points.md) | コントローラー、ルーティング、Feignクライアント | MUST |
| [実行時スナップショット](./runtime/runtime_snapshot.md) | エンドポイント利用頻度の推定 | SHOULD |

### フェーズ2: アーキテクチャ解析

| ドキュメント | 説明 | 種別 |
|-------------|------|------|
| [システム構成図](./architecture/architecture_system.md) | 全体構成、デプロイメント、通信フロー | MUST |
| [モジュール構成図](./architecture/architecture_module.md) | 各サービスの内部レイヤー構成 | MUST |
| [依存関係図](./architecture/architecture_dependencies.md) | サービス間・ライブラリ依存関係 | MUST |

### フェーズ3: データモデル解析

| ドキュメント | 説明 | 種別 |
|-------------|------|------|
| [ER図](./data_model/data_model_erd.md) | テーブル間のリレーション図 | MUST |
| [テーブル定義書](./data_model/data_model_tables.md) | 全テーブルのカラム定義 | MUST |
| [エンティティ対応表](./data_model/data_model_entity_mapping.md) | Javaエンティティ↔テーブルのマッピング | MUST |

### フェーズ4: API・画面仕様

| ドキュメント | 説明 | 種別 |
|-------------|------|------|
| [API仕様・エンドポイント一覧](./code/api_endpoints.md) | 全APIのHTTPメソッド、URI、パラメータ | MUST |
| [画面遷移図](./code/screen_transition.md) | React画面遷移とデータフロー | SHOULD |

### フェーズ5: ビジネスロジック

| ドキュメント | 説明 | 種別 |
|-------------|------|------|
| [ビジネスロジック・共通処理](./code/business_logic.md) | 業務ロジック、共通処理、横断的関心事 | MUST |

### フェーズ6: セキュリティ・課題

| ドキュメント | 説明 | 種別 |
|-------------|------|------|
| [セキュリティ概要](./security/security_overview.md) | 認証・認可・PII取り扱い | MUST |
| [現行課題一覧](./issues/current_issues.md) | 設計・コード品質・セキュリティ・パフォーマンスの課題 | MUST |

## ディレクトリ構成

```
docs/reverse_engineering/
├── README.md                          # 本ファイル（目次）
├── technical_stack.md                 # 技術スタック
├── config_inventory.md                # 設定棚卸し
├── entry_points.md                    # エントリーポイント一覧
├── architecture/
│   ├── architecture_system.md         # システム構成図
│   ├── architecture_module.md         # モジュール構成図
│   └── architecture_dependencies.md   # 依存関係図
├── data_model/
│   ├── data_model_erd.md              # ER図
│   ├── data_model_tables.md           # テーブル定義書
│   └── data_model_entity_mapping.md   # エンティティ対応表
├── code/
│   ├── api_endpoints.md               # API仕様・エンドポイント一覧
│   ├── screen_transition.md           # 画面遷移図
│   └── business_logic.md              # ビジネスロジック・共通処理
├── runtime/
│   └── runtime_snapshot.md            # 実行時スナップショット
├── security/
│   └── security_overview.md           # セキュリティ概要
└── issues/
    └── current_issues.md              # 現行課題一覧
```

## 主要な発見事項

### アーキテクチャ

- 7つのマイクロサービスで構成（Eureka, API Gateway, Products, Cart, Checkout, Login, React UI）
- Netflix Eurekaによるサービスディスカバリ
- OpenFeignによる宣言的サービス間通信
- YugabyteDBのYCQL（Cassandra互換）とYSQL（PostgreSQL互換）の両APIを使い分け

### データモデル

- YCQL: 4テーブル（products, product_rankings, orders, product_inventory）
- YSQL: 4テーブル（shopping_cart, users, roles, user_roles）
- product_rankingsテーブルは非正規化パターンを採用

### 主要課題（詳細は[現行課題一覧](./issues/current_issues.md)参照）

| 重大度 | 課題 |
|--------|------|
| 高 | login-microserviceが他サービスと未統合（認証が機能していない） |
| 高 | 全APIが認証不要（`permitAll()`） |
| 高 | 分散トランザクション未実装（チェックアウト処理） |
| 高 | ユーザー識別が固定値（`"anonymous"`） |
| 中 | 関連商品取得のN+1問題 |
| 中 | HTTPメソッドの不適切な使用（GETで状態変更） |
| 中 | グローバル例外ハンドラー未実装 |

## 調査方法

- ソースコードの静的解析（コントローラー、サービス、リポジトリ、エンティティ、設定ファイル）
- DDLスクリプト（`resources/schema.cql`, `resources/schema.sql`）の解析
- Reactコンポーネントのルーティング・APIコール解析
- Maven POM、Dockerfile、docker-compose.ymlの解析
- 実行環境への接続は行っていない（オフライン解析のみ）

## 備考

- 本ドキュメントはデモアプリケーションのコード解析に基づくものであり、本番運用を前提としたシステムではない
- login-microserviceは開発途中（work in progress）の状態であり、メインのeコマースフローとは統合されていない
- 全ての図はMermaid形式で記述されている

# Yugastore-Java リバースエンジニアリング仕様書

## 概要

本ドキュメント群は、yugastore-java（YugabyteDBデモンストレーション用Eコマースアプリケーション）のコードベースを静的解析し、リバースエンジニアリングによって作成した仕様書である。

**対象リポジトリ**: ulsystems/yugastore-java  
**調査日**: 2026年2月  
**調査手法**: ソースコードの静的解析（動的解析は未実施）

---

## 成果物一覧

### システム概要
| ドキュメント | 説明 | 分類 |
|------------|------|------|
| [システム概要書](system/system_overview.md) | システム全体の概要、構成、技術スタック | MUST |
| [現行課題一覧](system/current_issues.md) | 発見された課題・問題点（重要度別） | MUST |
| [セキュリティ概要](system/security_overview.md) | 認証・認可・データ保護・脆弱性分析 | MUST |

### アーキテクチャ
| ドキュメント | 説明 | 分類 |
|------------|------|------|
| [システム構成図](architecture/architecture_system.md) | サービス構成、デプロイメント構成（Mermaid図） | MUST |
| [モジュール構成図](architecture/architecture_module.md) | 各サービスのパッケージ・クラス階層 | MUST |
| [依存関係図](architecture/architecture_dependencies.md) | サービス間依存関係、外部ライブラリ依存 | MUST |

### データモデル
| ドキュメント | 説明 | 分類 |
|------------|------|------|
| [ER図](data_model/data_model_erd.md) | YCQL/YSQLテーブルのER図（Mermaid図） | MUST |
| [テーブル定義書](data_model/data_model_tables.md) | 全テーブルのカラム定義・制約・インデックス | MUST |
| [エンティティ対応表](data_model/data_model_entity_mapping.md) | Javaエンティティ⇔DBテーブルのマッピング | MUST |

### コード分析
| ドキュメント | 説明 | 分類 |
|------------|------|------|
| [API仕様書](code/api_specification.md) | 全REST APIエンドポイントの詳細仕様 | MUST |
| [ビジネスロジック分析](code/business_logic.md) | 主要ビジネスロジックの処理フロー・ルール | MUST |
| [画面遷移図](code/screen_transition.md) | React UIの画面遷移・ユーザーフロー | SHOULD |

### 設定・構成
| ドキュメント | 説明 | 分類 |
|------------|------|------|
| [技術スタック](config/technical_stack.md) | 使用技術・フレームワーク・バージョン一覧 | MUST |
| [設定ファイル棚卸し](config/config_inventory.md) | 全設定ファイルの一覧と内容 | MUST |
| [エントリーポイント一覧](config/entry_points.md) | コントローラー・ルーティング定義 | MUST |

---

## システム概要（サマリー）

Yugastoreは7つのSpring Bootマイクロサービスで構成されるEコマースアプリケーションである。

```
┌─────────────┐    ┌──────────────┐    ┌─────────────────┐
│  React UI   │───▶│ API Gateway  │───▶│ Products Service│──▶ YCQL
│   :8080     │    │   :8081      │    │   :8082         │
└─────────────┘    │              │    └─────────────────┘
                   │              │    ┌─────────────────┐
                   │              │───▶│  Cart Service   │──▶ YSQL
                   │              │    │   :8083         │
                   └──────────────┘    └─────────────────┘
                          │            ┌─────────────────┐
                          └───────────▶│Checkout Service │──▶ YCQL
                                       │   :8086         │
┌─────────────┐                        └─────────────────┘
│Login Service│──▶ YSQL
│   :8085     │            ┌─────────────────┐
└─────────────┘            │  Eureka Server  │
                           │   :8761         │
                           └─────────────────┘
```

### 主要な技術スタック
- **バックエンド**: Spring Boot 2.6.3 / Java 17
- **フロントエンド**: React 16.2 / Bootstrap 3.3.7
- **データベース**: YugabyteDB（YCQL: Cassandra互換 / YSQL: PostgreSQL互換）
- **サービス間通信**: Spring Cloud OpenFeign / Netflix Eureka
- **認証**: Spring Security / BCrypt（login-microserviceのみ）

---

## 主要な発見事項

### 重大な課題
1. **CQLインジェクション脆弱性**: チェックアウト処理でCQL文を文字列連結で構築（→ [詳細](system/current_issues.md#11-cqlインジェクション脆弱性重大)）
2. **ユーザーIDのハードコード**: 全ユーザーが同一IDで動作（→ [詳細](system/current_issues.md#12-ユーザーidのハードコード重大)）

### アーキテクチャ上の注意点
- ログインサービスが他サービスと未統合
- サービス間通信のリトライ/サーキットブレーカーの欠如
- テストコードの欠如
- EOLコンポーネントの使用（Spring Boot 2.6.x, React 16.2）

### 推奨事項
→ [現行課題一覧](system/current_issues.md) および [セキュリティ概要](system/security_overview.md) を参照

---

## ディレクトリ構成

```
docs/reverse_engineering/
├── README.md                                    ← 本ファイル
├── architecture/
│   ├── architecture_system.md                   # システム構成図
│   ├── architecture_module.md                   # モジュール構成図
│   └── architecture_dependencies.md             # 依存関係図
├── data_model/
│   ├── data_model_erd.md                        # ER図
│   ├── data_model_tables.md                     # テーブル定義書
│   └── data_model_entity_mapping.md             # エンティティ対応表
├── code/
│   ├── api_specification.md                     # API仕様書
│   ├── business_logic.md                        # ビジネスロジック分析
│   └── screen_transition.md                     # 画面遷移図
├── config/
│   ├── technical_stack.md                       # 技術スタック
│   ├── config_inventory.md                      # 設定ファイル棚卸し
│   └── entry_points.md                          # エントリーポイント一覧
└── system/
    ├── system_overview.md                       # システム概要書
    ├── current_issues.md                        # 現行課題一覧
    └── security_overview.md                     # セキュリティ概要
```

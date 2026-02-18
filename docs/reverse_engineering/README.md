# リバースエンジニアリング仕様書 - yugastore-java

## 概要

本ドキュメント群は、yugastore-javaリポジトリのリバースエンジニアリングにより作成された仕様書である。

**対象システム**: yugastore-java（YugabyteDB Eコマースサンプルアプリケーション）
**調査日**: 2026年2月
**調査ブランチ**: master

## ドキュメント一覧

### システム概要

| ドキュメント | 概要 | 分類 |
|-------------|------|------|
| [システム概要書](system_overview.md) | システム全体の目的、アーキテクチャ、機能の概要 | MUST |

### アーキテクチャ（architecture/）

| ドキュメント | 概要 | 分類 |
|-------------|------|------|
| [システム構成図](architecture/architecture_system.md) | システム全体の構成図、リクエストフロー、サービス間通信 | MUST |
| [モジュール構成図](architecture/architecture_module.md) | 各マイクロサービスの内部構成、レイヤーアーキテクチャ | MUST |
| [依存関係図](architecture/architecture_dependencies.md) | サービス間・ライブラリ間の依存関係、データベース依存 | MUST |

### データモデル（data_model/）

| ドキュメント | 概要 | 分類 |
|-------------|------|------|
| [ER図](data_model/data_model_erd.md) | YCQL/YSQLのデータモデル図、テーブル間関係 | MUST |
| [テーブル定義書](data_model/data_model_tables.md) | 全テーブルのカラム定義、制約、インデックス情報 | MUST |
| [エンティティ対応表](data_model/data_model_entity_mapping.md) | Javaエンティティ ↔ DBテーブルの対応関係 | MUST |

### コード・API（code/）

| ドキュメント | 概要 | 分類 |
|-------------|------|------|
| [技術スタック詳細](code/technical_stack.md) | バックエンド・フロントエンド・DB・インフラの技術スタック | MUST |
| [設定・実行環境の棚卸し](code/config_inventory.md) | アプリケーション設定、ビルド設定、コンテナ設定 | MUST |
| [エントリーポイント一覧](code/entry_points.md) | 全コントローラー、ルーティング定義、エンドポイント | MUST |
| [API仕様書](code/api_specification.md) | 全REST APIの詳細仕様（メソッド、URI、パラメータ、レスポンス） | MUST |
| [画面遷移図](code/screen_transition.md) | React SPA の画面遷移、各画面の機能、状態管理 | SHOULD |

### 課題（issues/）

| ドキュメント | 概要 | 分類 |
|-------------|------|------|
| [現行課題一覧](issues/current_issues.md) | 設計、コード品質、DB、セキュリティ、インフラの課題 | MUST |

### セキュリティ（security/）

| ドキュメント | 概要 | 分類 |
|-------------|------|------|
| [セキュリティ概要](security/security_overview.md) | 認証・認可・データ保護・通信セキュリティの概要 | MUST |

## ディレクトリ構成

```
docs/reverse_engineering/
├── README.md                                   # 本ファイル（目次）
├── system_overview.md                          # システム概要書
├── architecture/
│   ├── architecture_system.md                  # システム構成図
│   ├── architecture_module.md                  # モジュール構成図
│   └── architecture_dependencies.md            # 依存関係図
├── data_model/
│   ├── data_model_erd.md                       # ER図
│   ├── data_model_tables.md                    # テーブル定義書
│   └── data_model_entity_mapping.md            # エンティティ対応表
├── code/
│   ├── technical_stack.md                      # 技術スタック詳細
│   ├── config_inventory.md                     # 設定・実行環境の棚卸し
│   ├── entry_points.md                         # エントリーポイント一覧
│   ├── api_specification.md                    # API仕様書
│   └── screen_transition.md                    # 画面遷移図
├── issues/
│   └── current_issues.md                       # 現行課題一覧
└── security/
    └── security_overview.md                    # セキュリティ概要
```

## 主要な発見事項

### アーキテクチャ
- 7つのSpring Bootマイクロサービスで構成（Eurekaによるサービスディスカバリ）
- YugabyteDBのデュアルAPI（YCQL + YSQL）を活用した分散データベース設計
- React SPAフロントエンド + BFF（Backend For Frontend）パターン

### 重大な課題
1. **ユーザーIDのハードコード**: `"u1001"`が複数箇所でハードコードされており、マルチユーザー対応不可
2. **認証機能の未統合**: ログインサービスが独立動作し、Eコマース機能との認証連携なし
3. **全APIが認証なし**: 商品閲覧、カート操作、チェックアウトが認証なしでアクセス可能

### その他の注意点
- DockerベースイメージがJava 8用（pom.xmlはJava 17指定）
- `ddl-auto=create-drop`により起動ごとにユーザーデータが消失
- React 16.2.0、非推奨のライフサイクルメソッドを使用
- HTTPメソッドの不整合（カートのGETによる状態変更）

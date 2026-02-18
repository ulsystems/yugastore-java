# 画面遷移図

## 概要

yugastore-javaのフロントエンドはReact SPAで構成され、react-router-dom v4によるクライアントサイドルーティングを使用している。

## 画面遷移図

```mermaid
flowchart TD
    Home[ホーム画面<br/>パス: /] --> ProductsByCategory[カテゴリ別商品一覧<br/>パス: /:category]
    Home --> Cart[カート画面<br/>パス: /cart]
    Home --> ProductDetail[商品詳細画面<br/>パス: /item/:id]

    ProductsByCategory --> ProductDetail
    ProductsByCategory --> Cart

    ProductDetail --> Cart
    ProductDetail --> AlsoBought[関連商品詳細<br/>パス: /item/:id]

    Cart --> Checkout[チェックアウト完了<br/>カート画面内で表示]

    subgraph カテゴリページ
        Books[Books<br/>パス: /Books]
        Music[Music<br/>パス: /Music]
        Beauty[Beauty<br/>パス: /Beauty]
        Electronics[Electronics<br/>パス: /Electronics]
    end

    Home --> Books
    Home --> Music
    Home --> Beauty
    Home --> Electronics

    Books --> ProductDetail
    Music --> ProductDetail
    Beauty --> ProductDetail
    Electronics --> ProductDetail
```

## 画面一覧

### 1. ホーム画面（`/`）

**コンポーネント**: `Home` → `Products`（インライン）

**表示内容**:
- ヒーローバナー（`Hero`コンポーネント）
- カテゴリ別ベストセラー（各4商品）:
  - Books
  - Music
  - Beauty
  - Electronics

**API呼び出し**:
- `GET /products/category/Books?limit=4&offset=0`
- `GET /products/category/Music?limit=4&offset=0`
- `GET /products/category/Beauty?limit=4&offset=0`
- `GET /products/category/Electronics?limit=4&offset=0`

**ユーザーアクション**:
- 商品クリック → 商品詳細画面へ遷移
- カテゴリ名クリック → カテゴリ別商品一覧へ遷移
- 「Add to Cart」ボタン → カートに追加（画面遷移なし）
- ナビバーのカートアイコン → カート画面へ遷移

---

### 2. カテゴリ別商品一覧（`/:category`、`/Books`、`/Music`、`/Beauty`、`/Electronics`）

**コンポーネント**: `Products`

**表示内容**:
- カテゴリ名ヘッダー
- 商品グリッド（12商品/ページ）
- ページネーション（Previous/Next）

**API呼び出し**:
- `GET /products/category/{category}?limit=12&offset={offset}`

**ユーザーアクション**:
- 商品クリック → 商品詳細画面へ遷移
- 「Add to Cart」ボタン → カートに追加（画面遷移なし）
- 「Previous page」/「Next page」 → ページネーション（offset変更）

---

### 3. 商品詳細画面（`/item/:id`）

**コンポーネント**: `ShowProduct`

**表示内容**:
- 商品画像
- 商品タイトル
- 星評価（5段階）
- レビュー数・星数
- 価格
- 商品説明
- 「Add to Cart」ボタン
- 「Also bought」セクション（関連商品、最大4件）

**API呼び出し**:
- `GET /products/details?asin={id}` （商品詳細）
- `GET /products/details?asin={also_bought_id}` × 最大4回（関連商品）

**ユーザーアクション**:
- 「Add to Cart」ボタン → カートに追加（画面遷移なし）
- 関連商品クリック → 別の商品詳細画面へ遷移

---

### 4. カート画面（`/cart`）

**コンポーネント**: `Cart`（CartProducts）

**表示内容**:
- カート内商品一覧（画像、タイトル、価格、数量）
- 各商品の「Remove」ボタン
- 合計金額
- 税金（$0.00固定）
- 「Checkout」ボタン
- チェックアウト完了時: 注文番号、注文詳細

**API呼び出し**:
- `GET /products/details?asin={product_id}` × カート内商品数（商品詳細取得）
- `POST /cart/checkout` （チェックアウト実行時）

**ユーザーアクション**:
- 「Remove」ボタン → カートから商品削除
- 「Checkout」ボタン → チェックアウト実行 → 完了メッセージ表示

---

### 5. ソート済み商品一覧（`/sort/:query`）

**コンポーネント**: `Products`

**表示内容**: 指定されたクエリでソートされた商品一覧

**注記**: UIからこの画面への遷移リンクは現在存在しない（未使用ルート）

---

## 共通レイアウト

全画面で以下の共通コンポーネントが表示される：

```
┌─────────────────────────────┐
│       NavBar                │ ← カート数量バッジ付き
├─────────────────────────────┤
│                             │
│      メインコンテンツ        │ ← 各画面のコンテンツ
│                             │
├─────────────────────────────┤
│       Subscribe             │ ← サブスクリプションセクション
├─────────────────────────────┤
│       Footer                │ ← フッター
└─────────────────────────────┘
```

## ログイン画面（独立サービス）

ログインマイクロサービスは独立したThymeleafベースのWebアプリケーションとして動作し、React SPAとは統合されていない。

```mermaid
flowchart TD
    LoginPage[ログイン画面<br/>パス: /login] --> Welcome[ウェルカム画面<br/>パス: /welcome]
    RegistrationPage[ユーザー登録画面<br/>パス: /registration] --> Welcome
    LoginPage --> RegistrationPage
```

**注記**: ログイン画面はポート8085で独立して動作し、Eコマース機能（ポート8080）とは連携していない。

## 状態管理

React SPAのグローバル状態は`App`コンポーネントのstateで管理される：

| 状態 | 型 | 説明 | 更新タイミング |
|------|-----|------|-------------|
| `cart.data` | Object | カート内容（asin → quantity マップ） | カート追加/削除/チェックアウト時 |
| `cart.total` | Number | カート内商品総数 | カート更新時に計算 |
| `cart.error` | Boolean | エラー状態 | API呼び出し失敗時 |
| `scrolled` | Boolean | スクロール状態 | ウィンドウスクロール時 |

**注記**: Reduxなどの状態管理ライブラリは使用されておらず、Appコンポーネントのローカルstateのみで管理されている。propsドリリングにより子コンポーネントに状態が伝播される。

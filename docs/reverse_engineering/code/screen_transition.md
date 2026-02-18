# 画面遷移図

## 概要

本ドキュメントは、yugastore-javaのReactフロントエンドの画面遷移を記録する。React Router v4を使用したSPA（Single Page Application）構成である。

## 画面遷移図

```mermaid
flowchart TD
    subgraph "React SPA (ポート8080)"
        HOME["/ ホーム画面<br/>Home コンポーネント"]
        BOOKS["/Books 書籍一覧<br/>Products コンポーネント"]
        MUSIC["/Music 音楽一覧<br/>Products コンポーネント"]
        BEAUTY["/Beauty 美容一覧<br/>Products コンポーネント"]
        ELECTRONICS["/Electronics 電子機器一覧<br/>Products コンポーネント"]
        CATEGORY["/:category カテゴリ一覧<br/>Products コンポーネント"]
        SORT["/sort/:query ソート結果<br/>Products コンポーネント"]
        ITEM["/item/:id 商品詳細<br/>ShowProduct コンポーネント"]
        CART["/cart カート<br/>CartProducts コンポーネント"]
    end

    HOME -->|"カテゴリリンク"| BOOKS
    HOME -->|"カテゴリリンク"| MUSIC
    HOME -->|"カテゴリリンク"| BEAUTY
    HOME -->|"カテゴリリンク"| ELECTRONICS
    HOME -->|"商品クリック"| ITEM

    BOOKS -->|"商品クリック"| ITEM
    MUSIC -->|"商品クリック"| ITEM
    BEAUTY -->|"商品クリック"| ITEM
    ELECTRONICS -->|"商品クリック"| ITEM
    CATEGORY -->|"商品クリック"| ITEM

    ITEM -->|"Also Boughtクリック"| ITEM

    CART -->|"商品名クリック"| ITEM
```

## 共通ナビゲーション

```mermaid
flowchart LR
    subgraph "Navbar (全画面共通)"
        LOGO["ロゴ → /"]
        NAV_BOOKS["Books → /Books"]
        NAV_MUSIC["Music → /Music"]
        NAV_BEAUTY["Beauty → /Beauty"]
        NAV_ELECTRONICS["Electronics → /Electronics"]
        NAV_CART["カートアイコン → /cart<br/>(商品数バッジ表示)"]
    end
```

全画面で共通のNavbarコンポーネントが表示される。Navbarにはカテゴリリンクとカートアイコン（商品数表示）が含まれる。

## 画面一覧

### 1. ホーム画面 (`/`)

**コンポーネント**: `Home`

**構成要素**:
- Heroバナー（トップ画像）
- カテゴリ別ベストセラー（各4件）:
  - Books
  - Music
  - Beauty
  - Electronics

**APIコール**: 
- `GET /products/category/Books?limit=4&offset=0`
- `GET /products/category/Music?limit=4&offset=0`
- `GET /products/category/Beauty?limit=4&offset=0`
- `GET /products/category/Electronics?limit=4&offset=0`

### 2. カテゴリ別商品一覧 (`/Books`, `/Music`, `/Beauty`, `/Electronics`, `/:category`)

**コンポーネント**: `Products`

**構成要素**:
- カテゴリタイトル
- 商品グリッド（3列、12件/ページ）
  - 商品画像
  - 星評価
  - 商品名
  - 価格
  - カート追加ボタン
- ページネーション（Previous / Next）

**APIコール**: `GET /products/category/{category}?limit=12&offset={offset}`

**ページネーション**:
- 1ページ12件
- Previousボタン: `offset - 12`
- Nextボタン: `offset + 12`
- 最初のページではPreviousが無効化
- 結果が12件未満の場合Nextが無効化

### 3. 商品詳細 (`/item/:id`)

**コンポーネント**: `ShowProduct`

**構成要素**:
- 商品画像（大サイズ）
- 商品名
- 星評価とレビュー数
- 価格
- 商品説明
- カート追加ボタン
- "Also bought"セクション（関連商品4件まで）

**APIコール**:
- `GET /products/details?asin={id}` (商品詳細)
- `GET /products/details?asin={also_bought_id}` × N件 (関連商品)

### 4. カート画面 (`/cart`)

**コンポーネント**: `CartProducts`

**構成要素**:
- カート内商品リスト
  - 商品画像
  - 商品名（リンク → 商品詳細）
  - 単価 × 数量
  - Removeボタン
- 合計金額
- 税額（常に$0.00）
- Checkoutボタン
- チェックアウト完了メッセージ（注文番号表示）

**APIコール**:
- `POST /cart/get` (カート内容取得)
- `GET /products/details?asin={id}` × N件 (カート内商品の詳細)
- `POST /cart/checkout` (チェックアウト実行)

**チェックアウトフロー**:
```mermaid
flowchart TD
    A[カート画面表示] --> B[Checkoutボタンクリック]
    B --> C[POST /cart/checkout]
    C --> D{成功?}
    D -->|成功| E["Thank you! 表示<br/>注文番号: #kmp-{orderNumber}<br/>注文詳細表示"]
    D -->|失敗| F[エラー表示]
    E --> G[カート再取得 → カート空表示]
```

## ログイン画面（login-microservice: ポート8085）

**備考**: ログイン画面はReact SPAとは別のアプリケーション（JSPベース）である。

### 5. ログイン画面 (`/login`)

**ビュー**: `login.jsp`

**構成要素**:
- ユーザー名入力フィールド
- パスワード入力フィールド
- ログインボタン
- 登録リンク

### 6. ユーザー登録画面 (`/registration`)

**ビュー**: `registration.jsp`

**構成要素**:
- ユーザー名入力フィールド
- パスワード入力フィールド
- パスワード確認入力フィールド
- 登録ボタン

**遷移**: 登録成功 → ログイン画面

## 画面遷移とAPI呼び出しの対応

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant R as React UI
    participant S as Spring Boot (react-ui)
    participant G as API Gateway
    participant P as Products Service
    participant C as Cart Service
    participant CO as Checkout Service

    Note over U,CO: ホーム画面表示
    U->>R: / にアクセス
    R->>S: GET /products/category/Books?limit=4
    S->>G: GET /api/v1/products/category/Books?limit=4
    G->>P: Feign呼び出し
    P-->>G: 商品リスト
    G-->>S: 商品リスト
    S-->>R: 商品リスト

    Note over U,CO: カートに追加
    U->>R: Add to Cartクリック
    R->>S: POST /cart/add?asin=xxx
    S->>G: POST /api/v1/shoppingCart/addProduct
    G->>C: Feign呼び出し
    C-->>G: カート更新結果
    G-->>S: カート内容
    S-->>R: カート内容

    Note over U,CO: チェックアウト
    U->>R: Checkoutクリック
    R->>S: POST /cart/checkout
    S->>G: POST /api/v1/shoppingCart/checkout
    G->>CO: Feign呼び出し
    CO->>C: カート内商品取得
    CO->>P: 商品詳細・在庫確認
    CO-->>G: CheckoutStatus
    G-->>S: CheckoutStatus
    S-->>R: CheckoutStatus
```

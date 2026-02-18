# 画面遷移図

## 概要

本ドキュメントは、yugastore-javaのReactフロントエンド画面遷移を記録したものである。

## 画面遷移図

```mermaid
flowchart TD
    Home["ホーム画面<br/>/"]
    Products["商品一覧画面<br/>/:category"]
    Music["Music一覧<br/>/Music"]
    Books["Books一覧<br/>/Books"]
    Beauty["Beauty一覧<br/>/Beauty"]
    Electronics["Electronics一覧<br/>/Electronics"]
    Sort["ソート済み一覧<br/>/sort/:query"]
    ShowProduct["商品詳細画面<br/>/item/:id"]
    Cart["カート画面<br/>/cart"]
    Checkout["チェックアウト完了<br/>（カート画面内）"]

    Home -->|カテゴリリンク| Books
    Home -->|カテゴリリンク| Music
    Home -->|カテゴリリンク| Beauty
    Home -->|カテゴリリンク| Electronics
    Home -->|商品クリック| ShowProduct
    Books -->|商品クリック| ShowProduct
    Music -->|商品クリック| ShowProduct
    Beauty -->|商品クリック| ShowProduct
    Electronics -->|商品クリック| ShowProduct
    Products -->|商品クリック| ShowProduct
    Sort -->|商品クリック| ShowProduct
    ShowProduct -->|関連商品クリック| ShowProduct
    ShowProduct -->|カートに追加| Cart

    Home -->|ナビバー カートアイコン| Cart
    Products -->|ナビバー カートアイコン| Cart
    ShowProduct -->|ナビバー カートアイコン| Cart

    Cart -->|チェックアウトボタン| Checkout
```

## 画面一覧

### ホーム画面（/）

- **コンポーネント:** `Home`
- **レイアウト:** `Navbar` + `Hero` + カテゴリ別商品セクション + `Subscribe` + `Footer`
- **機能:**
  - ヒーローセクション表示
  - カテゴリ別ベストセラー4件ずつ表示（Books, Music, Beauty, Electronics）
  - 各商品にカート追加ボタン
  - カテゴリ名クリックで商品一覧画面へ遷移

### 商品一覧画面（/:category, /Music, /Books, /Beauty, /Electronics）

- **コンポーネント:** `Products`
- **レイアウト:** `Navbar` + カテゴリタイトル + 商品グリッド + ページネーション + `Subscribe` + `Footer`
- **機能:**
  - カテゴリ別商品一覧表示（12件/ページ）
  - ページネーション（Previous page / Next page）
  - 各商品にカート追加ボタン
  - 商品クリックで商品詳細画面へ遷移
  - 星評価の表示

### 商品詳細画面（/item/:id）

- **コンポーネント:** `ShowProduct`
- **レイアウト:** `Navbar` + 商品画像 + 商品詳細情報 + 関連商品セクション + `Subscribe` + `Footer`
- **機能:**
  - 商品画像の大きな表示
  - 商品名、説明、価格、レビュー情報の表示
  - カートに追加ボタン
  - 「Also bought」セクション（関連商品4件まで表示）
  - 関連商品クリックで別の商品詳細画面へ遷移

### カート画面（/cart）

- **コンポーネント:** `Cart`（CartProducts）
- **レイアウト:** `Navbar` + カート内容リスト + 合計・税金 + チェックアウトボタン + `Subscribe` + `Footer`
- **機能:**
  - カート内商品の一覧表示（商品画像、名前、価格、数量）
  - 各商品の「Remove」ボタン
  - 合計金額の表示（税金は$0.00固定）
  - チェックアウトボタン
  - チェックアウト完了後、注文番号と注文詳細を表示
  - カート空の場合「Cart is empty」メッセージ

### ソート済み一覧画面（/sort/:query）

- **コンポーネント:** `Products`
- **機能:** ソートパラメータ（num_stars, num_reviews, num_buys, num_views）に基づいた商品表示

## 共通コンポーネント

### Navbar

- ロゴ（ホームへのリンク）
- カテゴリナビゲーション: Electronics, Books, Music, Beauty
- カートアイコン（カート内商品数表示）
- スクロール時のスタイル変更（50px以上スクロールで変化）

### Hero

- ヒーローバナー画像表示
- ホーム画面のみに表示

### Subscribe

- メール購読セクション（UI表示のみ、機能未実装）

### Footer

- フッターセクション

## データフロー

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant App as App（ルート）
    participant H as Home
    participant P as Products
    participant SP as ShowProduct
    participant C as Cart
    participant API as Spring Boot API

    Note over U,API: ページ読み込み時
    U->>App: ページアクセス
    App->>API: POST /cart/get
    API-->>App: カート状態 {asin: quantity}
    App->>App: state.cart を更新

    Note over U,API: 商品一覧表示
    U->>P: カテゴリ選択
    P->>API: GET /products/category/{category}?limit=12&offset=0
    API-->>P: 商品配列
    P->>P: state.products を更新

    Note over U,API: 商品詳細表示
    U->>SP: 商品クリック
    SP->>API: GET /products/details?asin={id}
    API-->>SP: 商品詳細
    SP->>API: GET /products/details?asin={also_bought[0..3]}
    API-->>SP: 関連商品詳細

    Note over U,API: カート追加
    U->>App: カート追加ボタンクリック
    App->>API: POST /cart/add?asin={asin}
    API-->>App: 更新されたカート状態
    App->>App: state.cart を更新

    Note over U,API: チェックアウト
    U->>C: チェックアウトボタンクリック
    C->>API: POST /cart/checkout
    API-->>C: {orderNumber, orderDetails}
    C->>App: fetchCart() でカートを再取得
```

## login-microservice 画面

login-microserviceはReactフロントエンドとは独立したThymeleafベースの画面を持つ。

| 画面 | URI | テンプレート | 機能 |
|------|-----|-----------|------|
| ユーザー登録画面 | GET /registration | registration.html | ユーザー登録フォーム |
| ログイン画面 | GET /login | login.html | ログインフォーム |
| ウェルカム画面 | GET /, /welcome | welcome.html | ログイン後のウェルカムページ |

**備考:** login-microserviceの画面はメインのeコマースフロントエンド（React）とは統合されていない。独立した認証機能として開発途中の状態である。

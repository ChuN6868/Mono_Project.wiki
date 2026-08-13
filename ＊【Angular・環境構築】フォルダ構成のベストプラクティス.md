[Angular目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 推奨フォルダ構成

素晴らしい質問です！現在の構成を踏まえて、Angularのベストプラクティスに沿ったフォルダ構成を提案します。

```
src/app/
├── app.ts                          # ルートコンポーネント(シンプルに)
├── app.html
├── app.css
├── app.config.ts                   # アプリケーション設定
├── app.routes.ts                   # ルーティング定義
│
├── core/                           # アプリ全体で1度だけ使用されるもの
│   ├── layout/                     # レイアウトコンポーネント
│   │   ├── header/
│   │   │   ├── header.component.ts
│   │   │   ├── header.component.html
│   │   │   └── header.component.css
│   │   ├── sidebar/
│   │   │   ├── sidebar.component.ts
│   │   │   ├── sidebar.component.html
│   │   │   └── sidebar.component.css
│   │   └── footer/
│   │       ├── footer.component.ts
│   │       ├── footer.component.html
│   │       └── footer.component.css
│   │
│   ├── services/                   # グローバルサービス
│   │   ├── auth.service.ts         # 認証サービス
│   │   ├── menu.service.ts         # メニュー管理サービス
│   │   └── api.service.ts          # API通信サービス(各featuresなどの全てのHTTP ServiceのBaseクラスとなるもの)
│   │
│   ├── guards/                     # ルートガード
│   │   └── auth.guard.ts
│   │
│   ├── interceptors/               # HTTPインターセプター
│   │   └── auth.interceptor.ts
│   │
│   └── models/                     # グローバルな型定義
│       ├── menu-item.interface.ts
│       └── user.interface.ts
│
├── shared/                         # 複数箇所で再利用されるもの
│   ├── components/                 # 共通コンポーネント
│   │   ├── loading-spinner/
│   │   ├── confirmation-dialog/
│   │   └── error-message/
│   │
│   ├── directives/                 # 共通ディレクティブ
│   │   └── tooltip.directive.ts
│   │
│   ├── pipes/                      # 共通パイプ
│   │   └── date-format.pipe.ts
│   │
│   └── utils/                      # ユーティリティ関数
│       └── date-utils.ts
│
├── features/                       # 機能ごとのモジュール(ページ)
│   ├── home/                       # ホーム機能
│   │   ├── home.component.ts
│   │   ├── home.component.html
│   │   ├── home.component.css
│   │   └── home.routes.ts          # この機能のルート定義
│   │
│   ├── authority/                  # 決済権限管理機能
│   │   ├── authority.component.ts
│   │   ├── authority.component.html
│   │   ├── authority.component.css
│   │   ├── authority.routes.ts
│   │   ├── components/             # この機能専用のコンポーネント
│   │   │   ├── authority-list/
│   │   │   └── authority-form/
│   │   └── services/               # この機能専用のサービス
│   │       └── authority.service.ts  # ここからBaseサービス(api.service.ts)を呼び出す
│   │
│   ├── users/                      # ユーザー管理機能
│   │   ├── users.component.ts      # 親コンポーネント
│   │   ├── users.component.html
│   │   ├── users.component.css
│   │   ├── users.routes.ts
│   │   ├── pages/                  # サブページ
│   │   │   ├── user-list/
│   │   │   │   ├── user-list.component.ts
│   │   │   │   ├── user-list.component.html
│   │   │   │   └── user-list.component.css
│   │   │   └── user-create/
│   │   │       ├── user-create.component.ts
│   │   │       ├── user-create.component.html
│   │   │       └── user-create.component.css
│   │   ├── components/             # この機能専用のコンポーネント
│   │   │   └── user-form/
│   │   └── services/
│   │       └── user.service.ts
│   │
│   └── settings/                   # 設定機能
│       ├── settings.component.ts
│       ├── settings.component.html
│       ├── settings.routes.ts
│       └── pages/
│           ├── hoge1/
│           └── hoge2/
│
└── assets/                         # 静的リソース
    ├── images/
    ├── icons/
    └── styles/
```

## フォルダの役割と使い分け

### 1. **`core/` - コアモジュール**

**特徴:**
- アプリ全体で**1度だけ読み込まれる**
- **シングルトン**として動作
- アプリケーション起動時に必要なもの

**配置するもの:**
- レイアウトコンポーネント(ヘッダー、サイドバー、フッター)
- グローバルサービス(認証、API通信)
- ガード、インターセプター

### 2. **`shared/` - 共有モジュール**

**特徴:**
- **複数の機能で再利用される**
- 機能に依存しない汎用的なもの

**配置するもの:**
- 共通コンポーネント(ボタン、ダイアログ、スピナー)
- パイプ、ディレクティブ
- ユーティリティ関数

### 3. **`features/` - 機能モジュール**

**特徴:**
- **ビジネスロジックの単位**
- 遅延ロード(Lazy Loading)可能
- 各機能は独立している

**配置するもの:**
- ページコンポーネント
- その機能専用のコンポーネント
- その機能専用のサービス
- ルート定義

## 現在の `pages/` との比較

| 項目 | 現在 (pages/) | 推奨 (features/) |
|------|--------------|------------------|
| **名前** | pages(ページ中心) | features(機能中心) |
| **構造** | フラット | 機能ごとに階層化 |
| **サービス** | 別の場所？ | 各機能内に配置 |
| **ルート** | 中央集権的 | 各機能で管理 |
| **スケーラビリティ** | △ 増えると管理困難 | ✅ 機能単位で独立 |

このフォルダ構成に移行しますか？それとも現在の構造で続けますか？
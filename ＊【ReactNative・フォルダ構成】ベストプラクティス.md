[ReactNative目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ReactNative%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

ReactNativeではフォルダ構成のベストプラクティスは明確にない。

## 定番のフォルダ構成

### /srcフォルダを使う

ReactNativeのプロジェクト作成時にはsrcフォルダは存在しないが、作成することが推奨される。<br>
Expo の **File-based Routing（Expo Router）** を前提とした、現在主流のフォルダ構成を紹介します。<br>
`src/` 配下に責務ごとに分離する **Feature-based + Layered** 構成が、中〜大規模プロジェクトで最も保守性が高いとされています。

```text
my-expo-app/
├── app/                      # Expo Router: 画面とルーティング
│   ├── (auth)/               # ルートグループ: 認証関連
│   │   ├── login.tsx
│   │   └── signup.tsx
│   ├── (tabs)/               # ルートグループ: タブナビゲーション
│   │   ├── _layout.tsx       # アプリの大枠を定義（今回の場合は、「メイン（Home＋Account）＋フッター」という構造）
│   │   ├── account.tsx       # フッターで切り替える先の画面
│   │   └── (home)/           # アプリの中枠を定義（ここでは「Home」の中を、「広告＋ヘッダー＋コンテンツ」に定義）
│   │       ├── _layout.tsx   # 上部タブ定義 + 広告配置
│   │       ├── index.tsx     # 上部タブが「すべて」の際に表示（★初期表示したいため、ファイル名はindex.tsx）
│   │       ├── food.tsx      # 上部タブが「食料」の際に表示
│   │       └── drink.tsx     # 上部タブが「飲み物」の際に表示
│   │
│   ├── _layout.tsx           # ルートレイアウト
│   └── +not-found.tsx        # 404画面
│
├── src/                      # アプリケーションロジック
│   ├── db/                   # DBそのもの（ローカル端末にデータを書き込むなら必要）
│   │   ├── index.ts                  # 公開API（外部はここからしかimportしない）
│   │   ├── client.ts                 # SQLiteProvider + useDatabase
│   │   ├── errors.ts                 # 型付きエラー
│   │   ├── transactions.ts           # 複数操作のトランザクションヘルパー
│   │   ├── schema/                   # テーブル定義（DDL + 型 + mapper）
│   │   │   ├── index.ts
│   │   │   └── users.ts
│   │   ├── migrations/               # 1マイグレーション = 1ファイル
│   │   │   ├── index.ts              # 実行ランナー
│   │   │   ├── types.ts
│   │   │   └── 001_create_users.ts
│   │   ├── repositories/             # CRUD操作、フロントとDBの間の層（ローカル端末にデータを書き込むなら必要）
│   │   │   ├── index.ts
│   │   │   └── userRepository.ts
│   │   └── seeds/                    # 開発用ダミーデータ（__DEV__時のみ）
│   │       ├── index.ts
│   │       └── users.seed.ts
│   │
│   ├── components/           # 再利用可能なUIコンポーネント
│   │   ├── ui/               # 汎用UI (Button, Input, Card)
│   │   └── common/           # 共通コンポーネント (Header, Loading)
│   │
│   ├── features/             # 機能単位のモジュール（重要）
│   │   ├── auth/
│   │   │   ├── components/   # この機能専用のコンポーネント
│   │   │   ├── hooks/
│   │   │   ├── api/          # このフォルダ経由でfetchやaxiosを呼び出す
│   │   │   └── types.ts
│   │   └── todo/
│   │       ├── components/
│   │       ├── hooks/
│   │       └── api/
|   |           ├── index.ts        # re-export
|   |           ├── get-todos.ts    # 一覧取得
|   |           ├── get-todo.ts     # 単体取得
|   |           ├── create-todo.ts  # 作成
|   |           ├── update-todo.ts  # 更新
|   |           ├── delete-todo.ts  # 削除
|   |           └── types.ts        # Todo関連の型
│   │
│   ├── hooks/                # 共通カスタムフック
│   ├── lib/                  # 外部ライブラリのラッパー (supabase, axios)
|   |   └── api-client.ts     # axios/ky インスタンスの初期化
│   ├── services/             # API通信、ビジネスロジック
│   ├── store/                # 状態管理 (Zustand, Redux等)
│   ├── constants/            # 定数 (Colors, Layout, Config)
│   ├── theme/                # テーマ・スタイリング
│   ├── utils/                # ユーティリティ関数
│   └── types/                # 共通の型定義 (TypeScript)
│
├── assets/                   # 画像、フォント、アイコン
│   ├── images/
│   └── fonts/
│
├── .env                      # 環境変数
├── app.json                  # Expo設定
├── eas.json                  # EAS Build/Submit設定
├── babel.config.js
├── tsconfig.json
└── package.json
```

- app/は画面定義のみに限定する
  - Expo Routerのapp配下にはルーティングに直結する画面ファイルのみを置く（.tsxと_layout.tsx）。
  - ロジックやUIはsrc配下に分離することでルーター変更時の影響を局所化できる。
- src/features/で機能単位に凝集
  - 画面ではなく、機能（ドメイン）単位でフォルダを切ることで、機能追加・削除がフォルダ単位で完結。
  - 各feature内にcomponents, hooks, api, types.tsを配置するのが定石。
- コンポーネントは2層に分ける
  - src/components/ui/...プロジェクト横断の汎用UI（Buttonなど）
  - src/features/{feature}/components/...特定機能専用
- Path Aliasを必ず設定
  - tsconfig.jsonとbabel.config.jsでエイリアスを設定し、../../../の地獄を回避する。
```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@app/*": ["app/*"],
      "@assets/*": ["assets/*"]
    }
  }
}
```

```js
// babel.config.js
plugins: [
  ['module-resolver', {
    alias: { '@': './src', '@assets': './assets' }
  }]
]
```

- Route Groups `(group)/` を活用
  - `(auth)`, `(tabs)` のように括弧で囲むと、URLには現れずにレイアウトをグループ化できます。
  - 認証フローとメインフローの分離に必須です。

---

### Expo 特有の補足

| 項目 | ベストプラクティス |
|------|------------------|
| 環境変数 | `EXPO_PUBLIC_` プレフィックスで `.env` に定義（クライアント側に公開する場合のみ） |
| ネイティブ設定 | `app.json` / `app.config.ts` に集約（`ios/` `android/` フォルダは作らない=Managed Workflow維持） |
| ビルド設定 | `eas.json` で dev/preview/production プロファイルを定義 |
| アセット参照 | `require('@assets/images/logo.png')` 形式を推奨 |

---

### 参考リンク

- [Expo Router 公式ドキュメント](https://docs.expo.dev/router/introduction/)
- [Expo の File-based Routing](https://docs.expo.dev/develop/file-based-routing/)
- [bulletproof-react](https://github.com/alan2207/bulletproof-react) … Reactのベストプラクティス集（RNにも応用可）

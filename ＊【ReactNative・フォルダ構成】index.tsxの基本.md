# 概要

- 最初に画面表示されるファイル
- `app/(tabs)/index.tsx`に配置

## 役割

- 書くこと
  - 画面メタ情報の設定（タイトル、ヘッダーボタンなど）
  - 画面レベルの状態管理（モード切替・タブ選択など）
  - Featureコンポーネントの組み立て・配置
- 書いてはいけないこと
  - ビジネスロジック
    - →features/のhooksへ
  - API通信
    - →features配下のapi/へ
  - 複雑なUI
    - →features配下のcomponents/へ


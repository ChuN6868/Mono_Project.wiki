# 概要

## 作成手順

1. AzurePortal上で、「関数アプリ」で検索
<img width="644" height="255" alt="スクリーンショット 2026-05-19 113707" src="https://github.com/user-attachments/assets/b4704db1-4d00-4459-b033-852cfbb4e80e" />

2. 「+作成」ボタンを押下
3. 下記のプラン選択画面が表示されるので適切なプランを選択
    - フレックス従量課金 ←従量課金制なら最新はこれ
    - Functions Premium
    - App Service
    - Container Apps 環境
    - 従量課金（Windows）←レガシー

4. 「基本タブ」の入力
    - リージョンやランタイムスタックなどを入力
    - インスタンスサイズについては、512MB・2048MB・4096MBから選択（【注意】大きいほどコストがかかる）
      - 軽い定期バッチ → 512 MB から試す
      - 普通の業務バッチ → 2,048 MB が無難。Microsoft も 既定の推奨サイズ としています。 
      - 重い処理 / 並列多め / CPUメモリ多め → 4,096 MB を検討 

5. 「Storageタブ」の入力
6. 「Azure OpenAIタブ」の入力
7. 「ネットワークタブ」の入力
8. 「監視」

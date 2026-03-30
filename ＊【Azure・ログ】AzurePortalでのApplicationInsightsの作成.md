[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

- ApplicationInsightsよりも先にLogAnalyticsを作成する必要がある
  - これ自体にはデータの保管機能はないため、保管先としてログアナを指定する必要があるから
- ApplicationInsightsでは、データの「収集・分析・可視化」を担当し、保管はログアナに任せている
  - つまりApplicationInsights無しでは、ログアナにWebAppsのログは流れてこない

```
Web App
  │
  │ ① アプリのデータを自動収集
  ↓
Application Insights
  │ ② データを分析・加工
  │ ③ ダッシュボード・アラートで可視化
  │
  │ ④ データの保管はログアナに送る
  ↓
Log Analytics ワークスペース
  └── データ保管（KQL で直接検索も可能）
```

## 無料枠

- データ取り込み量が月に5GBを超過しなければ無料
- ログアナでのデータの保持期間はデフォルトで30日であり、30日経過後は自動で削除される
  - つまりデフォルトでは31日目以降のデータは存在しないため無料
  - もし、それ以上保管したい場合は設定を変更し課金が必要
  - ※ただし、アプリケーションインサイト由来のデータだけは別枠であり、デフォルトで90日間保管される
    - そのほかのログはデフォルト通り30日間までしか保管されない

リソース | 無料枠 | 超過時
-- | -- | --
Log Analytics ワークスペース | 5GB/月 のデータ取り込み | $2.76/GB
Application Insights | 5GB/月 のデータ取り込み（Log Analytics と共有） | $2.76/GB
リソース自体の保持 | 無料（データ保持30日まで無料） | 31日以降は$0.10/GB/月

## 作成手順

### Step1: リソースの作成

1. AzurePortal上の検索バーで、「Application Insights」で検索し、「Application Insights」を選択
<img width="532" height="285" alt="image" src="https://github.com/user-attachments/assets/132be2be-d31a-4399-813c-455fac850a28" />


2. 「＋作成」ボタンを押下
3. 基本タブでの設定
    - サブスク、リソースグループ、名前（任意）、リージョンを選択
    - LogAnalyticsワークスペースでは、事前に作成したログアナを選択
4. タグタブでの設定
    - 不要（スキップ）
5. 確認と作成タブで「作成」を選択

### Step2: Web App に Application Insights を接続

1. Azure Portalで対象の Web App を開く
2. 左メニュー「監視」→「Application Insights」
3. 「Application Insights を有効にする」
4. 「既存のリソースを選択」→ Step1 で作成した ApplicationInsights のリソースを選択
5. 「適用」

## 補足１（ついでに作成されるリソース）

ApplicationInsights作成時に下記の二つのリソースも作成されるが気にしないで大丈夫。

リソース | 何か | 料金
-- | -- | --
Application Insights Smart Detection | 異常（応答時間の急増、エラー率の上昇等）を自動検知するルール群 | 無料
Failure Anomalies - hogehoge-AppInsights | アプリの失敗率が異常に上がった時に通知するアラートルール | 無料

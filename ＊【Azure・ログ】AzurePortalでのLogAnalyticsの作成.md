[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

- ApplicationInsightよりも先にLogAnalyticsを作成する必要がある
- ログアナが使用されないことはほぼ無いので毎回のように作成するリソースとなる
- ログアナでのログの最長の保存期間は、730日（約2年）である

## 無料枠

- データ取り込み量が月に5GBを超過しなければ無料
- データの保持期間はデフォルトで30日であり、30日経過後は自動で削除される
  - つまりデフォルトでは31日目以降のデータは存在しないため無料
  - もし、それ以上保管したい場合は設定を変更し課金が必要

リソース | 無料枠 | 超過時
-- | -- | --
Log Analytics ワークスペース | 5GB/月 のデータ取り込み | $2.76/GB
Application Insights | 5GB/月 のデータ取り込み（Log Analytics と共有） | $2.76/GB
リソース自体の保持 | 無料（データ保持30日まで無料） | 31日以降は$0.10/GB/月

## 作成手順

### Step1: リソースの作成

1. AzurePortal上の検索バーで、「Log Analytics」で検索し、「Log Analytics ワークスペース」を選択
<img width="528" height="273" alt="image" src="https://github.com/user-attachments/assets/2ea30f00-4250-4f8d-b27b-08b07b284a89" />

2. 「＋作成」ボタンを押下
3. 基本タブでの設定
    - サブスク、リソースグループ、名前（任意）、リージョンを選択
4. タグタブでの設定
    - 不要（スキップ）
5. 確認と作成タブで「作成」を選択
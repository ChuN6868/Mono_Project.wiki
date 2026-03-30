# 概要

基本的に、設定値は`environment > devまたはprod.bicepparam`で設定する。

## 設定項目一覧

- サブスクリプション
  - Bicepのデプロイコマンドでリソースグループを指定しているため、それに紐づくサブスクが自動で設定
- リソースグループ
  - デプロイコマンドで指定
- リソース名（name）
  - environment > devまたはprod.bicepparamで設定
- リージョン（location）
  - 何も設定しなければデプロイコマンドで指定したリソースグループが紐づくリージョンが自動で設定
  - 明示的に設定するなら、environment > devまたはprod.bicepparamで`japaneast`を設定
- データ保持期間（retentionInDays）
  - 30~730日の間で設定する。
  - environment > devまたはprod.bicepparamで設定
-SKU（sku name）
  - 下記のどちらかを選択
    - 'PerGB2018'
      - （従量課金制。5GB/月まで無料）
    - 'CapacityReservation'
      - （日100GB以上の大規模向け予約割引）
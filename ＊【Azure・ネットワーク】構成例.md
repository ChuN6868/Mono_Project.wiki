# 概要

プライベートエンドポイントのことはPEと表記する

## 構成例１（初期・最小）

```
FrontDoor + WAF + FE/BE WebApp + DB Private接続
```

- 特徴
  - 小さく始めたい、まずは運用を回したい、といった場合に構築
  - 認証認可の厳格化、BE側で許可元をAzureFrontDoor.Backendサービスタグに限定（かつX-Azure-FDIDヘッダー一致で自分のFrontDoor経由だけ許可するようにする）などの設定が重要
  - FrontDoor, FE/BE WebAppはパブリックアクセス可能（PEなし）
  - DBやStorageなどのデータ層, AppConfiguration, KeyVaultはパブリックアクセス不可が推奨（PEあり）
- リスク
  - FrontDoorでの設定ミス時にBEに直アクセスされる危険性
  - Bot負荷を完全には防げない
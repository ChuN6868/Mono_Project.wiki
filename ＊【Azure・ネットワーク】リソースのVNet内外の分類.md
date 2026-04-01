# 概要

生成AIで、ベストプラクティスな構成でVNetの内外に置くべきリソースをまとめさせた。

## VNet の中に入れるもの

リソース | VNet との関わり方 | 説明
-- | -- | --
WebApp (FE) | VNet統合 + Private Endpoint | 送信をVNet経由にし、受信用にPEを設置
WebApp (BE) | VNet統合 + Private Endpoint | 同上
PostgreSQL | Private Endpoint | パブリックアクセス無効化、PE経由のみ
App Configuration | Private Endpoint | パブリックアクセス無効化、PE経由のみ
VM (DevOps Agent) | 直接配置 | サブネット内に実体がある

## VNet の外に置くもの

リソース | 理由
-- | --
Front Door | グローバルサービス。VNet に入れられない（そもそもリージョンに属さない）
Log Analytics | コントロールプレーンサービス。VNet外で動作
App Insights | 同上
Azure Monitor | 同上

## 図にすると

```
┌─ インターネット ──────────────────────────────────┐
│                                                   │
│   Front Door          ← VNet非対応（グローバル）    │
│                                                   │
│   Azure Monitor  ┐                                │
│   Log Analytics  ├─── ← VNet外の管理サービス        │
│   App Insights   ┘                                │
│                                                   │
└───────────────────────────┬───────────────────────┘
                            │
          ┌─────────────────▼─────────────────────┐
          │ VNet                                    │
          │                                        │
          │  ┌─ snet-fe-integration ─┐             │
          │  │ FE WebApp (VNet統合)   │             │
          │  └───────────────────────┘             │
          │                                        │
          │  ┌─ snet-be-integration ─┐             │
          │  │ BE WebApp (VNet統合)   │             │
          │  └───────────────────────┘             │
          │                                        │
          │  ┌─ snet-vm ────────────┐              │
          │  │ VM (DevOps Agent)     │              │
          │  └───────────────────────┘             │
          │                                        │
          │  ┌─ snet-private-endpoints ──────────┐ │
          │  │ PE: FE WebApp      (10.0.4.10)    │ │
          │  │ PE: BE WebApp      (10.0.4.11)    │ │
          │  │ PE: PostgreSQL     (10.0.4.20)    │ │
          │  │ PE: App Config     (10.0.4.30)    │ │
          │  └───────────────────────────────────┘ │
          │                                        │
          └────────────────────────────────────────┘
```

## 補足: 監視系を「より安全に」したい場合

Log Analytics / App Insights もデータ送信経路をプライベートにできます。

方法 | 内容
-- | --
AMPLS（Azure Monitor Private Link Scope） | 監視データの送信を VNet 経由にする

```
通常:
  WebApp ──インターネット──→ App Insights

AMPLS適用後:
  WebApp ──VNet統合──→ AMPLS Private EP ──→ App Insights
```

ただし AMPLS は構成が複雑で制約も多い（1 VNet に 1 AMPLS のみ等）ため、多くのプロジェクトでは監視系はパブリック経由のままにしています。監視データの送信は TLS で暗号化されており、Microsoft のバックボーンを通るため、実用上のリスクは低いです。


## まとめ

分類 | リソース | 理由
-- | -- | --
VNet 内 | WebApp (FE/BE), PostgreSQL, App Config, VM | アプリデータが流れる。ネットワーク層で保護すべき
VNet 外 | Front Door, Log Analytics, App Insights, Azure Monitor | グローバルサービス or 管理系。VNet に入れられない or 入れる必要性が低い

判断基準はシンプルで、「業務データ・ユーザーデータが流れる経路はVNet内、管理・監視系はVNet外」です。
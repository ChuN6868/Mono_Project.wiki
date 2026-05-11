# React Native の3段階構成（2026年時点）

React Native 開発は、現在かなり大きく分けると以下の3段階です。

```txt
① Expo Go
② Development Build
③ Bare React Native
```

---

# ① Expo Go

## イメージ

```txt
既製品のアプリの中で動かす
```

Expo があらかじめ用意したアプリ内で、JavaScriptコードを実行する。

---

## 特徴

- 環境構築が超簡単
- QRコードで即確認
- 開発速度が非常に速い
- ネイティブ設定不要

---

## 向いているもの

### 一般的なアプリ

- SNS
- Todo
- EC
- チャット
- 管理アプリ
- 教育アプリ
- SaaS系

---

## できること

- カメラ
- GPS
- ローカル通知
- API通信
- SQLite
- SecureStore
- 基本Push通知

---

## できない / 制限があるもの

- 独自Bluetooth機器接続
- 高度Push通知
- 独自ネイティブSDK
- 一部ログインSDK
- アプリ内課金
- 高度地図SDK

---

# ② Development Build

## イメージ

```txt
自分専用のExpo Go
```

独自ネイティブモジュールを含めた専用アプリを生成する。

---

## 特徴

- Expoの快適さを維持
- 独自ネイティブSDK追加可能
- 実務ではかなり強い
- 商用アプリの大半を作れる

---

## できるようになる代表例

---

## Bluetooth機器接続

例：

- 体重計
- 心拍計
- IoTデバイス
- LEDデバイス

---

## 高度Push通知

例：

- 通知タップで特定画面
- カスタム通知音
- バックグラウンド通知
- 通知カテゴリ

---

## Firebase Native SDK

例：

- Analytics
- Crashlytics
- Dynamic Links

---

## 本格ログイン

例：

- Googleログイン
- Appleログイン
- LINEログイン

---

## アプリ内課金

例：

- サブスク
- 有料プラン

---

## 高度地図機能

例：

- Google Maps SDK
- Mapbox

---

## 実務上の位置づけ

```txt
一般商用アプリの大半はここで十分
```

---

# ③ Bare React Native

## イメージ

```txt
iOS / Android を完全に直接触る
```

---

## 特徴

- 完全自由
- ネイティブ最適化可能
- OS深部まで制御可能
- Swift/Kotlinを直接扱う

---

## Bareが向いている代表例

---

## スマートウォッチ連携

例：

- Apple Watch
- Wear OS

---

## ホーム画面Widget

例：

- 天気Widget
- Todo Widget

---

## 車載システム

例：

- CarPlay
- Android Auto

---

## 通話アプリ

例：

- LINE通話
- Discord通話

必要：

- CallKit
- Audio Session制御

---

## ARアプリ

例：

- Pokemon GO系
- 空間認識

必要：

- ARKit
- ARCore

---

## 動画編集アプリ

例：

- TikTok系
- CapCut系

必要：

- GPU最適化
- FFmpeg
- ネイティブレンダリング

---

## 超低遅延音声処理

例：

- ギターエフェクタ
- DAW
- カラオケ採点

---

## AI画像解析 / OCR

例：

- リアルタイム画像解析
- OCR
- CoreML連携

---

## OSレベル常時バックグラウンド処理

例：

- 常時GPS
- 歩数計測
- 高頻度同期

---

## 特殊業務SDK

例：

- 医療機器SDK
- 決済端末SDK
- 企業専用SDK

---

# ざっくり比較表

| 機能レベル | Expo Go | Development Build | Bare RN |
|---|---|---|---|
| UI開発 | ◎ | ◎ | ◎ |
| カメラ | ◎ | ◎ | ◎ |
| GPS | ◎ | ◎ | ◎ |
| Push通知 | △ | ◎ | ◎ |
| Bluetooth | × | ◎ | ◎ |
| Firebase Native | △ | ◎ | ◎ |
| アプリ内課金 | △ | ◎ | ◎ |
| Widget | × | △ | ◎ |
| Apple Watch | × | △ | ◎ |
| AR | × | △ | ◎ |
| 動画編集 | × | △ | ◎ |
| 音声DSP | × | △ | ◎ |
| 開発速度 | ◎ | ○ | △ |
| 自由度 | △ | ○ | ◎ |

---

# 現代React Nativeの現実的な流れ

現在かなり多いのは：

```txt
Expo Go
↓
Development Build
↓
必要ならBare化
```

---

# 2026年時点の実務感覚

## 多くのアプリ

```txt
Development Buildまでで十分
```

---

## 最初からBare推奨なケース

- AR
- 動画編集
- 音声DSP
- 医療
- 高度IoT
- OS深部制御

---

# 初学者へのおすすめ

## 基本戦略

```txt
まずExpo Go
↓
必要になったらDevelopment Build
↓
本当に必要ならBare
```

この流れが現在の王道。
# 概要

開発環境の用意が容易なExpoだが、そのままでは実装不可な範囲がある。<br>
Expo, Development Build, Bare React Nativeのそれぞれを利用する判断基準をまとめる。

## Expoでできなくて、DemelopmentBuildで対応可能な範囲

### ケース1：Bluetooth機器接続

例えば：

- 体重計
- 心拍計
- IoTデバイス
- LEDデバイス

接続したい。

```
【Expo Go】
無理。

理由：
Bluetooth SDKが入ってない。
```

```
【Development Build】
可能。

例えば：
react-native-ble-plx
など導入。
```

### ケース2：高度Push通知

例えば：

- 通知タップで特定画面
- カスタム通知音
- 通知カテゴリ
- バックグラウンド通知処理

```
【Expo Go】
一部のみ。

【Development Build】
かなり本格対応可能。
```

### ケース3：Firebase Native SDK

例えば：

- Analytics
- Crashlytics
- Dynamic Links

```
【Expo Go】
制限あり。

【Development Build】
普通に可能。
```

### ケース4：ログイン機能強化

例えば：

- Google Sign-In
- Apple Sign-In
- LINEログイン

```
Expo Go
不安定/制約あり。

Development Build
実運用レベル可能。
```

### ケース5：アプリ内課金

例えば：

- サブスク
- 有料プラン

```
Expo Go
実質厳しい。

Development Build
可能。
```

### ケース6：地図強化

例えば：

- Google Maps SDK
- Mapbox

```
Expo Go
制限あり。

Development Build
可能。
```

つまり、Development Buildでできる世界はかなり広い。<br>
⇒実際、「一般的な商用アプリの大半」は作れる。
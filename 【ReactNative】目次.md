# 概要

- ReactNativeとは
  - スマホアプリ開発向けに使用する。
  - iPhoneとAndroidの両方に対応できるのが強み。
- Expoとは
  - 本来はAndroidStudioやXcodeでビルドが必要だが、それの初学者向けの代用。
  - React Nativeを「すぐ動かせる・簡単に作れる・配布できる」ようにした開発プラットフォーム。
  - ただし、デフォルトで既製品であるExpoが用意している機能しか利用できない。
    - 機能を追加したいのなら、Development Buildを用いて、「自分専用Expo Go」を作る必要あり（大半はこれで解決）。
    - Development Buildでもできない機能は純正のBare React Nativeで作る必要あり。

→今回はReactNative＋Expoの組み合わせを前提とする

## Expoと純正のReactiNativeでできることの違い

- Expoで実装できる範囲（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BBExpo%E3%80%91%E5%AE%9F%E8%A3%85%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2)）

## 開発時の仕組み

スマホアプリの開発において、「バンドル」「Metroサーバー」「ビルド」といった内容を理解しておかないと、なぜMacでしかiOSのデバッグができないのかや、Expo GoならなぜMac無しでiOSアプリのデバッグができるのか理解できない。

- バンドル・Metroサーバーとは（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E9%96%8B%E7%99%BA%E6%99%82%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF%E3%80%91%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%83%BBMetro%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%A8%E3%81%AF)）
  - 用語説明
  - なぜMac無しでiOSをデバッグできないのか
  - なぜExpo GoでiOSをデバッグできるのか
  - 本番環境との仕組みの違い
  - コマンド一覧もここに記述してある

## 環境構築

### 前提条件

- PC
  - nodeのインストール
- スマホ
  - スマホにExpo goのインストール

### expoを用いたプロジェクト作成

```cmd
// プロジェクトの作成
npx create-expo-app <プロジェクト名>

// アプリの起動（PCが有線LANで、スマホがWiFiの時には--tunnelオプションが必要）
cd <プロジェクト名>
npx expo start --tunnel

// iPhoneのカメラで読み取って起動するとアプリを起動できる
```

### 純正のReactNativeのプロジェクト作成

```cmd
// プロジェクトの作成
// プロジェクト名にハイフンは使えない
npx @react-native-community/cli init <プロジェクト名>

// npxが、@react-native-community/cli というパッケージをglobalとプロジェクト内で探し、無ければ一時的にキャッシュにCLIをダウンロードする
// →yで良い

// CocoaPods（iOS用の依存関係管理ツール）のインストール確認がされる
// →Xcodeが入っているならy、入っていなくてAndroid用ならn

// プロジェクト作成後にsrc/フォルダは存在しないため、必要に応じて作成していく
```

### Expoと純正の違い

観点 | create-expo-app | RN Community CLI init
-- | -- | --
ネイティブフォルダ (android/ios) | なし(prebuildで後生成) | 最初から生成
ルーティング | expo-router 同梱 (src/app/) | 未同梱、App.tsx単体
エントリーポイント | expo-router/entry | index.js → App.tsx
設定の中心 | app.json | android/・ios/内の各種設定ファイル
ビルド方法 | expo start / EAS Build | Gradle / Xcode を直接使用
追加ファイル | AGENTS.md, .claude/(AIエージェント向け) | なし

### データ保存

スマホアプリのデータの保存には下記の３タイプがある

- ローカル保存（端末内）
  - 最もシンプル
  - SQLiteを用いる場合の環境構築（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%80%91ReactNative%C3%97Expo%C3%97SQLite)）
- クラウド保存（一般的な本格アプリ）
  - バックエンドを導入してクラウド上のDBに保存
- ハイブリッド（最近多い）
  - まずローカル保存して、あとでクラウド同期

## エミュレータ

- Xcode（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E3%82%A8%E3%83%9F%E3%83%A5%E3%83%AC%E3%83%BC%E3%82%BF%E3%80%91Xcode%E3%81%A7%E3%81%AE%E3%83%87%E3%83%90%E3%83%83%E3%82%B0)）
  - PC上でiOSのエミュレーターを実行できる
  - Macでしか使用できない
- AndroidStudio（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E3%82%A8%E3%83%9F%E3%83%A5%E3%83%AC%E3%83%BC%E3%82%BF%E3%80%91AndroidStudio%E3%81%A7%E3%81%AE%E3%83%87%E3%83%90%E3%83%83%E3%82%B0)）
  - PC上でAndroidのエミュレーターを実行できる
  - MacでもWindowsでも使用できる
- expo go
  - エミュレーターではなく、手持ちのスマホやPC上のエミュレーターにインストールするアプリ
  - PC上のMetroサーバーから送信されたバンドルを受け取り、スマホアプリとして動作する


## フォルダ構成

- index.tsxの基本（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E6%A7%8B%E6%88%90%E3%80%91index.tsx%E3%81%AE%E5%9F%BA%E6%9C%AC)）
- ベストプラクティス（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E6%A7%8B%E6%88%90%E3%80%91%E3%83%99%E3%82%B9%E3%83%88%E3%83%97%E3%83%A9%E3%82%AF%E3%83%86%E3%82%A3%E3%82%B9)）

### app/(tabs)/index.tsx

最初に画面表示されるファイルの場所。

## コーディング

- ReactNativeの基本（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%80%91%E5%9F%BA%E6%9C%AC%E6%83%85%E5%A0%B1)）
- ルーティング（[リンク]()）
- 画面上部にあるタブ切り替えUIの実装（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%80%91%E3%82%BF%E3%83%96%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88UI%E3%81%AE%E5%AE%9F%E8%A3%85)）
  - 左右スワイプで切り替え可能
- Safe Area（セーフエリア）について（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%80%91SafeArea%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)）
  - 画面の端のうち、ノッチ・ステータスバー・ホームバーなどに被らない安全な領域のこと
  - スマホアプリを開発するなら、この領域を意識してレイアウトを設計する必要がある
- モーダルの実装（リンク未作成）
  - `npx expo install react-native-modal`が必要
- Push通知の実装
  - ローカルアプリだけで完結するPush通知の実装（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90ReactNative%E3%83%BB%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%80%91Expo%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E9%80%9A%E7%9F%A5%E5%AE%9F%E8%A3%85%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)）

## API通信関係

いつか調査

## 単体テスト

いつか調査

## 結合テスト

AIを用いた結合テストの自動化についていつか調査

- adb
  - Android SDK付属の標準CLIツール（PlatformTools）
  - ブラウザのPlaywrightMCPに近い挙動で、AIに具体的な作業を指示すると画面操作もスクショも自動でやってくれる
    - AndroidStudioのエミュレーターでは動作した実績あり
    - Android実機でも動作するとのAI回答あり
  - AndroidStudio付属なので、iOSの時は使えないのがデメリット
    - WindowsでもMacでもAndroidの操作をする分には問題なく動作する
  - Androidエミュレーター全般に言えるが、日本語入力に対応していないため、別途「ADBKeyBoard」をエミュレーターにインストールする必要がある（実機も同様）
  - 画面情報をテキストベースではなく、スクショから読み取るため、デフォルトだと操作の一つ一つが非常に遅い
    - 改善案１（uiautomator dump）
      - 今開いているスマホ画面の情報をテキスト情報（.xml）としてエミュレータ内に一旦取得する
        - `adb shell uiautomator dump`
      - その後、それをpullコマンドでPC内に落とす
        - `adb pull /sdcard/window_dump.xml ./window_dump.xml`
      - 上記の操作を画面ごとに実行して読み込むようにプロンプトを作成すればxmlの情報で位置情報の精度が上がる
      - ※ただ、画面ごとにこの処理をするのでは結局速さが速くなるのか不明
    - 改善案２（mobile-mcp）
      - 下記に別途記載
- Maestro
  - モバイル専用のE2Eテストフレームワーク（単体のCLIツール）
  - WindowsでもMacでも動作するらしい
- Mobile MCP（[参照](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ClaudeCode%E3%80%91%E7%9B%AE%E6%AC%A1#mcp%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E8%BF%BD%E5%8A%A0%E6%89%8B%E9%A0%86)）
  - AI構造化ツールを提供する専用サーバープロセス
  - Webアプリでいう、Playwright MCPのように使えるらしい
  - Androidエミュレーター全般に言えるが、日本語入力に対応していないため、別途「ADBKeyBoard」をエミュレーターにインストールする必要がある（実機も同様）

項目 | adb直接操作(今回実演した方法) | Maestro | Mobile MCP(mobile-mcp等)
-- | -- | -- | --
正体 | Android SDK付属の標準CLIツール(Platform Tools) | モバイル専用のE2Eテストフレームワーク(単体のCLIツール) | AIに構造化ツールを提供する専用サーバープロセス(MCPサーバー)
導入コスト | ゼロ(SDKに最初から入っている) | 別途インストールが必要 | MCPサーバーの導入・設定が必要
動作方式 | 私がその場で画面を見て判断 → 座標をコマンドで指定 | 事前に書いたYAMLフローを毎回同じ手順で実行 | 私がその場で画面を見て判断 → 構造化ツール(要素名指定など)で操作
判断主体 | AI(私)がライブで判断 | 人間(私)が事前に書いたスクリプト通り | AI(私)がライブで判断
事前のスクリプト作成 | 不要 | 必要(操作手順をYAMLで作り込む) | 不要
要素の指定方法 | 画面のスクショを見て座標を目視で推定(誤差が出うる) | testID等で要素を名前指定(正確) | アクセシビリティツリー等から要素を名前指定(正確)
再現性(毎回同じ動作か) | 中(その都度AIが判断するため多少の揺れあり) | 高(全く同じ手順を毎回実行) | 中(その都度AIが判断するため多少の揺れあり)
スクリーンショット取得 | ○(adb exec-out screencapで可能、今回実演済み) | ○(フロー内に組み込み可能) | ○(専用ツールとして提供されることが多い)
アプリへのネイティブコード追加 | 不要 | 不要 | 不要
Windows環境での実績 | ○(今回このセッションで動作確認済み) | 未検証(Mac/Linux前提のインストーラーが基本) | 未検証
今回の目的(事前準備なしで既存機能確認+スクショ)への適合度 | ◎(実際に採用・実演済み) | △(事前準備を避けたい今回の要望とは相性が悪い) | ◎(理屈上は近いが未導入)
向いている用途 | 探索的な動作確認、その場での自由なチェック | 厳密に同じ手順を繰り返す回帰テスト、CI組み込み | 探索的な動作確認(adbより洗練された操作性)


## ビルド

スマホアプリは公開するためにビルドする必要がある。
```
React Nativeコード
↓
iPhoneアプリ(.ipa)
Androidアプリ(.aab)
```

- 特にiPhoneはビルドにXcodeが必須で、Macが必要となる
  - ★Expoを用いた開発なら、Expoが提供する「スマホアプリをクラウドでビルドしてくれるサービス」を利用できる
  - ⇒これの名称が「EAS Build（Expo Application Services Build）」
  - ⇒★ただし、Expoの中でもEAS Buildは有料なので注意（一応、無料枠あるらしい）

EAS Buildがある場合のフロー
```txt
コードをExpoへ送る
↓
Expo側のMac/Linuxサーバーがビルド
↓
完成したアプリをDL
```

### 実際のコマンド

```bash
eas build -p ios
```

または

```bash
eas build -p android
```

## リリース

いつか調査

## バージョンアップ

スマホアプリは定期的なバージョンアップが求められる（Apple StoreやMicrosort Storeから）

### Android

`android/`配下のファイルで設定値があるが、Expoの場合と純正ReactNativeの場合で更新方法が異なる。

#### Expoの手順

`android/`フォルダは`expo prebuild`が自動生成するものであり、何かの拍子で`npx expo prebuild --clean`が走ると、手で書き換えた内容は消えて、`node_modules/react-native`由来のデフォルト値に巻き戻される。<br>なので恒久的な変更は app.json(Expo設定)側に書く必要がある。

1. expo-build-properties プラグインを導入する
    - `npx expo install expo-build-properties`を実行
      - Expoの公式プラグインで、Android/iOSのネイティブビルド設定をapp.json経由で上書きできるようにするもの

2. app.json の plugins にAPIレベルを追記する

```
"plugins": [
  "expo-router",
  [
    "expo-splash-screen",
    { "backgroundColor": "#208AEF", "image": "./assets/images/splash-icon.png", "imageWidth": 76 }
  ],
  [
    "expo-build-properties",
    {
      "android": {
        "compileSdkVersion": 36,
        "targetSdkVersion": 36,
        "minSdkVersion": 24
      }
    }
  ]
]
上げたい値だけをここに指定します。
```

3. 必要なSDK Platformをインストール
    - 新しいAPIレベルのSDK PlatformがAndroid Studio SDK Managerに無ければ、事前にインストール。

4. android/ フォルダを再生成する
    - `npx expo prebuild --clean`を実行し、app.json の設定内容が反映された新しい `android/app/build.gradle` を作り直す
      - 反映されたかどうかは、`android/gradle.properties`のファイルの下の方を見れば更新後のバージョンが記載されている

5. ビルドして動作確認
    - `npx expo run:android`
      - 新しいAPIレベルで非推奨・削除されたAPIを使っていないか、ビルドエラー/警告をチェック
      - 実機・エミュレーターでの動作確認(特に権限まわりや通知など、APIレベルごとに挙動が変わりやすい箇所)
6. (該当する場合)使用ライブラリのバージョンも確認
    - react-native や expo 自体が古いと、新しいAPIレベルに対応していないことがあります。
    - その場合は先に npx expo install --fix などでSDK自体をアップグレードする必要が出てきます。

#### 純正ReactNativeの手順

`app.json`(Expo設定)の仕組みがそもそも無いので、その場合は素直に `android/app/build.gradle` や `android/build.gradle` を直接編集して `compileSdk` / `targetSdkVersion` / `minSdkVersion` を書き換える、で問題ありません(このプロジェクトのように prebuild で上書きされる心配がないため)。<br>

- 参考
  - APIレベルは、ReactNativeのバージョンに紐づいて上がるため、下記のReactNativeのバージョンアップグレード方法が参考になる
    - [リンク](https://react-native-community.github.io/upgrade-helper/)

## 補足

### ADBKeyBoardの導入手順

実際にはClaudeCodeにインストールを全部やってもらったので下記の操作はしていない

- ステップ1: ADBKeyboard.apk をダウンロード
  - GitHub(senzhk/ADBKeyBoard)のリリースページから .apk ファイルを取得し、作業しているPC(Mac)にダウンロードします。
- ステップ2: エミュレーター/実機へインストール
  - adb install ADBKeyboard.apk
  - ※インストール先はPCではなくエミュレーター(または実機)側です(前回説明した通り)。
- ステップ3: IME(キーボード)として有効化
  - adb shell ime enable com.android.adbkeyboard/.AdbIME
- ステップ4: デフォルトの入力方式として設定
  - adb shell ime set com.android.adbkeyboard/.AdbIME
- ステップ5: 日本語テキストを送信
  - adb shell am broadcast -a ADB_INPUT_TEXT --es msg 'こんにちは'
- ステップ6: 動作確認
  - エミュレーターの「設定」→「システム」→「言語と入力」を開き、ADBKeyBoardが一覧に追加されていることを確認できます(インストール自体の確認)。
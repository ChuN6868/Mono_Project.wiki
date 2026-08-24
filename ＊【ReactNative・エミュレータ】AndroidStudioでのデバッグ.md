[ReactNative目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ReactNative%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

## デバッグ手順（PC上のエミュレーター）

### エミュレータの作成

1. Android Studioを起動
2. 右上または「More Actions」から Virtual Device Manager（旧: AVD Manager）を開く
3. 「＋」アイコンのCreate Virtual Device をクリック
4. 端末の種類を選択（例: Pixel 6）→ Next
5. システムイメージ（Android OSのバージョン）を選択 → まだダウンロードしていなければ横のダウンロードアイコンでダウンロード → Next
6. 設定を確認して Finish

### エミュレータの起動

7. Virtual Device Managerの一覧から、作成した端末の ▶（再生ボタン） をクリックすると、エミュレータのウィンドウが立ち上がりスマホ画面が表示されます。

### React Nativeアプリを実行

#### 【純正React Nativeの場合】

8. プロジェクトのルートフォルダで`npx react-native run-android`を実行する

#### 【Expoの場合】

8. プロジェクトのルートフォルダで`npx expo start`を実行し、その後「a」ボタンを押下してAndroidでExpoを起動する


## デバッグ手順（Android実機）

1. 実機側でUSBデバッグを有効化
    - 「設定」→「デバイス情報」→「ビルド番号」を 7回連続タップして開発者モードを有効化
    - 「設定」→「システム」→「開発者向けオプション」を開く
    - 「USBデバッグ」をONにする
2. PCと実機をUSB接続
    - USBケーブルでMacと実機を接続
    - 実機側に「USBデバッグを許可しますか？」というダイアログが出たら「許可」をタップ（「このパソコンから常に許可する」にチェックすると次回から省略可）
3. 接続確認（やってもやらなくても可）
    - `adb devices`で接続デバイスを確認
      - 実機のシリアル番号が表示されていればOK
      - シリアル番号は、「設定」>「デバイス情報」>「モデル」から確認可能
4. アプリを実機にインストール&起動
    - プロジェクトルートで:`npx react-native run-android`
5. Metro bundlerとの接続
    - USB接続時は自動的にMetroと通信されますが、うまくいかない場合は以下でポートフォワーディングを設定:
    - adb reverse tcp:8081 tcp:8081
6. 開発者メニュー（リロード、Live Reload等）
    - 実機を**振る（シェイク）**か、以下で開発者メニューを起動:
      - adb shell input keyevent 82

### 補足

- 実機でも console.log はMetroのターミナルに出力されます
- Android StudioのLogcatも実機ログをそのまま確認できます（adb logcat でも可）
- Wi-Fi経由のワイヤレスデバッグをご希望であれば、Android 11+なら開発者向けオプションの「ワイヤレスデバッグ」からペアリングも可能です
- 結合テスト/_backup/android/ に既存のテスト手順書があるようですが、実機特有の手順を追記したい場合はお知らせください。
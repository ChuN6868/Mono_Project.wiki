[ReactNative目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ReactNative%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

## デバッグ手順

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
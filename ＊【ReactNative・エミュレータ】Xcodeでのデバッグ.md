[ReactNative目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ReactNative%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

ここでは、下記の2通りのデバッグ手順をまとめる
- Mac上で起動したエミュレーターでのデバッグ
- Macに接続したiPhone実機でのデバッグ

## デバッグ手順（Mac上のエミュレーター）

1. Xcodeでプロジェクトを開く
    - ios/FoodInventoryApp.xcworkspace をダブルクリックで開く(.xcodeprojではなく.xcworkspace)
    - FoodInventoryApp(プロジェクトルートフォルダ)/ios/FoodInventoryApp.xcworkspace にある
    - Finderで開く場合は、Finderの「移動」メニューから色々なフォルダを開くことができる

2. Metroバンドラーを起動
    - ターミナルでプロジェクトルートに移動し実行:
```cmd
npx react-native start
※先ほど起動したものが残っていればそのままでOK

// まだ一度も実行していなければ下記のコマンドも必要
npm install
pod install
```

3. シミュレータを選択
    - Xcode左上、スキーム名(FoodInventoryApp)の隣にあるデバイス選択メニューをクリック
    - 「iPhone 16」など好きなシミュレータを選択(実機は選ばない)
4. ビルド&実行
    - ▶️ボタン、または Cmd + R
    - 初回はビルドに数分かかります
    - 自動でシミュレータが起動し、アプリが立ち上がります
5. デバッグ画面を開く
    - ビルド後は自動的に下部にデバッグエリア(コンソール)が表示されます
    - 表示されていない場合: メニューの View > Debug Area > Activate Console、またはショートカット Cmd + Shift + Y
    - 左ペイン: 変数/スレッド一覧、右ペイン: コンソールログ(printやクラッシュログなど)
6. ブレークポイントを設定する場合
    - コードエディタの行番号の左側をクリックすると青いブレークポイントが付く
    - 実行がそこで止まり、変数の中身などを確認できます
7. React Native(JS側)のデバッグ
    - シミュレータ上で Cmd + D を押すとDev Menuが開く
    - 「Open Debugger」を選ぶとブラウザ/Chrome DevTools的なJSデバッガが開く
    - Xcodeのコンソールにも console.log の出力がある程度流れます
    - signing(署名)設定は実機でないため不要です。この手順で進めて、何か画面が違ったり止まったりしたら教えてください。

## デバッグ手順（iPhone実機）

1. Xcodeでプロジェクトを開く
    - ios/FoodInventoryApp.xcworkspace をダブルクリックで開く(.xcodeprojではなく.xcworkspace)
    - FoodInventoryApp(プロジェクトルートフォルダ)/ios/FoodInventoryApp.xcworkspace にある
    - Finderで開く場合は、Finderの「移動」メニューから色々なフォルダを開くことができる

2. Metroバンドラーを起動
    - ターミナルでプロジェクトルートに移動し実行:
```
npx react-native start
※先ほど起動したものが残っていればそのままでOK
```

3. iPhone実機の設定
    - iPhoneをLightningケーブルでMacに接続し、「このコンピュータを信頼しますか？」のダイアログで「信頼」をタップ
    - iOS16以降ではデベロッパーモードをOnにする必要があるため、下記手順でOnにする
      - iPhoneの「設定」>「プライバシーとセキュリティ」>「セキュリティ」>「デベロッパーモード」
    - Xcode左上、スキーム名(FoodInventoryApp)の隣にあるデバイス選択メニューをクリック
      - ここに、「iOS Device」という枠組みができ、その中に一つだけ選択肢があるはずなのでそれを選択
    - Signing & Capabilitiesの設定
      - Xcodeアプリ左上の方にあるフォルダアイコン（Show the Project navigator）をクリック
      - 一番上の青いプロジェクトアイコンをクリック（プロジェクト名のフォルダ）
      - 「Signing & Capabilities」というタブをクリック
      - 「Automatically manage signing」というチェックボックスにチェックを入れる（デフォルトで入っていることが多い）
      - 「Team」というドロップダウンメニューがあるので、AppleIDを登録
        - AppleIDでのサインイン後は、Teamプルダウンで該当のものを選択する
      - Bundle Identifierの値は世界で一意である必要があるため、`com.hogehoge.foodinventoryapp`のように自分のドメインに変更する
4. ビルド&実行
    - ▶️ボタン、または Cmd + R
    - 初回はビルドに数分かかります
    - 自動でシミュレータが起動し、アプリが立ち上がります
      - もしiPhone側での署名が求められたら、iPhoneの「設定」>「一般」>「VPNとデバイス管理」>ここに何かが表示されているはずなので設定する
5. デバッグ画面を開く
    - ビルド後は自動的に下部にデバッグエリア(コンソール)が表示されます
    - 表示されていない場合: メニューの View > Debug Area > Activate Console、またはショートカット Cmd + Shift + Y
    - 左ペイン: 変数/スレッド一覧、右ペイン: コンソールログ(printやクラッシュログなど)
6. ブレークポイントを設定する場合
    - コードエディタの行番号の左側をクリックすると青いブレークポイントが付く
    - 実行がそこで止まり、変数の中身などを確認できます
7. React Native(JS側)のデバッグ
    - シミュレータ上で Cmd + D を押すとDev Menuが開く
    - 「Open Debugger」を選ぶとブラウザ/Chrome DevTools的なJSデバッガが開く
    - Xcodeのコンソールにも console.log の出力がある程度流れます
    - signing(署名)設定は実機でないため不要です。この手順で進めて、何か画面が違ったり止まったりしたら教えてください。
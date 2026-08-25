[ReactNative目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ReactNative%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

- 本番環境のスマホアプリとは話が異なるので注意
- あくまで開発のデバッグ時の仕組みを整理したもの

## 用語説明

### バンドルとは

簡潔に言うと、ReactNativeで作成したJavaScriptやTypeScriptのコードを、スマホアプリが読み取れるように一つにまとめたもの。アプリはこれを読み取って動く。

1. importをたどる
2. TS/JSXをJSへ変換
3. 必要ファイルを解析・変換・結合し、アプリが実行できるJSのまとまりにする

### Metroサーバーとは

ローカルのPC上で動作するものであり、JavaScriptやTypeScriptをバンドル（まとめる）し、それを開発用スマホアプリに送信するサーバー。

### ビルドとは

`ios/`・`android/`のソースコードから実行可能なアプリ（IPA／APK／AAB）に変換する作業のこと

- 開発ビルドと本番ビルドで意味合いが少し異なるので注意
  - 開発ビルド（Debug build）
    - バンドルを内部に含めず、起動時にMetroから受け取る
    - 開発中はコードを何回も書き換えるため、そのたびにアプリを作り直すのは非効率であるためバンドルをMetroから受け取る仕組みにしてある
    - デバッグ用に使用
  - 本番ビルド（Release build）
    - バンドルを内部に含め、Metro不要でアプリ単体で動作する
    - 本番アプリは単体で動作する必要があるため、Metroに接続せずとも動作するようにしてある
    - ストア（iOS・Android）提出・配布用に使用

## デバッグ時のフロー

デバッグするためには、下記3点が必要
- エミュレーター
  - 実機でも、XcodeやAndroidStudio上のマシンでも
- Metroサーバーによって送信されるバンドル
- エミュレーターの中に用意されたアプリの箱
  - 「ビルド」して作成するもの

「エミュレータ」の中の「スマホアプリ」が、「PC」内で動作している「Metroサーバーから送信されたバンドル」を受け取ることでアプリが動作し、デバッグをすることができる仕組みとなっている。

### 本番環境との違い

- AppleStoreなどからインストールする本番環境のスマホアプリは、「箱」の中に「バンドル」が最初から組み込まれており、Metroサーバーは使わない
- Metroサーバーが登場するのはバンドルの送信が別途必要となる開発時だけ

### Mac無しでiOSアプリのデバッグができない理由

Windowsと実機のiPhoneだけでできるのは、「エミュレーターの用意（実機）」と「Metroサーバーによるバンドルの送信」だけであり、「ビルドされたアプリ（箱）の作成」ができない。<br>
iOSアプリのビルドにはXcodeが必要となってしまうためWindowsだけではデバッグができない。

### Expo GoでiOSアプリのデバッグができる理由

同じ条件（Windows × iPhone）でも、Expo Goを使用するとiOSアプリのデバッグをすることができる。<br>
これは、「Expo Go」というすでにビルドされたアプリをAppleStoreから用意することができているため、ExpoGoがバンドルを受け取り、実行できるからである。

## コマンドとの対応

- Metroサーバーの起動
  - Expoの場合：
    - `npx expo start`：Expo GO/Development Build向けにMetroを起動
    - `npx expo start --go`：Expo Goで使う前提でMetroを起動
    - `npx expo start --dev-client`：Development Build向けにMetroを起動
    - `npx expo start --android`：Metro起動＋Androidエミュレーターで開く
    - `npx expo start --ios`：Metro起動＋iOSシミュレーターで開く（Mac必要）
    - `npx expo run:android`：`android/`がなければ`prebuild`で生成し、GradleでAPKをビルド後、エミュレーターにインストールし、アプリを起動し、Metroも起動
      - 既にandroidフォルダが存在する場合は、差分があろうがなかろうがそのフォルダの中身は一切触らない
    - `npx expo run:ios`：iOSアプリをビルド後、Metroも起動（Mac必要）
  - ReactNativeCLIの場合：
    - `npx react-native start`：Metroだけを単独で起動
    - `npx react-native run-android`：Androidアプリをビルド後、Metroも起動
    - `npx react-native run-ios`：iOSアプリをビルド後、Metroも起動（Mac必要）

- ネイティブプロジェクトの生成
  - Expoの場合：
    - `npx expo prebuild`：`ios/`・`android/`を生成・更新する
      - 2回目以降の実行では、差分だけ更新する形になるが、上手くいかず不整合が生じる可能性があるため2回目以降は--cleanオプション有りの方で実行すること
      - `--platform`を指定しない場合は、実行しているOSに応じて対象プラットフォームを自動判定する
        - macOS上で実行 → androidとiosの両方を生成
        - Windows/Linux上で実行 → androidのみ生成
    - `npx expo prebuild --clean`：既存の`ios/`・`android/`を削除して再生成する
  - ReactNativeCLIの場合：
    - 初回のプロジェクト作成時に生成されているため、該当なし

- 
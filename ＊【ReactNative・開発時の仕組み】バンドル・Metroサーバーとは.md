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
    - `npx expo run:android`：Androidアプリをビルド後、Metroも起動
    - `npx expo run:ios`：iOSアプリをビルド後、Metroも起動（Mac必要）
  - ReactNativeCLIの場合：
    - `npx react-native start`：Metroだけを単独で起動
    - `npx react-native run-android`：Androidアプリをビルド後、Metroも起動
    - `npx react-native run-ios`：iOSアプリをビルド後、Metroも起動（Mac必要）
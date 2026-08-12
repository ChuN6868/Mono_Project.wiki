# 概要

## 環境構築

- Macでの環境構築（[参照](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Mac%E3%80%91%E7%9B%AE%E6%AC%A1#androidstudio%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)）
- Windowsでの環境構築（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90AndroidStudio%E3%83%BB%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%80%91Windows%E3%81%A7%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)）

## SDKについて

SDKはSofrware Development Kitの略称であり、一言でいうと、「特定のプラットフォーム向けのアプリを作るために必要な道具一式が入った工具箱」。<br>
Android用のアプリを作りたいなら、Android SDKというアンドロイド専用のSDKが必要。<br>
Android StudioはこのAndroid SDKをGUIで一元管理できるものとなっている。

### 具体的なAndroid SDKの中身

中身 | 役割
-- | --
Platform Tools | adb コマンドなど、PCとAndroid端末をやり取りする道具
Build Tools | アプリをビルド(コンパイル)する道具
SDK Platforms(例: Android 16用) | 各Androidバージョン向けのAPI・ライブラリ（APIレベルと関連性がある）
Emulator | PC上で仮想的にAndroidスマホを動かす機能
NDK | C++などネイティブコードをコンパイルする道具

Android SDKの中身に、ビルドツールやエミュレーターなどが含まれており、Android Studioはこれらのインストールやバージョン管理をGUIで分かりやすくしたものにすぎない（Android StudioがSDKそのものではない）

## 画面操作

### インストール済みSDK Platformsバージョン（APIレベル）の確認

1. 「More Actions」>「SDK Manager」を開く
2. 開くと、サイドバーの「Languages & Frameworks」>「Android SDK」が開かれているはず
3. タブの中の「SDK Platforms」が選択されているはずなので、この画面から確認可能（チェックが入っていればインストール済み）

### インストール済みNDKのバージョン確認

1. 「More Actions」>「SDK Manager」を開く
2. 開くと、サイドバーの「Languages & Frameworks」>「Android SDK」が開かれているはず
3. タブを「SDK Tools」に切り替え、画面右下の「Show Package Details」にチェックを入れる（詳細が見れるようになる）
4. 下の方にスクロールするとNDKの記載があり、この画面から確認可能（チェックが入っていればインストール済み）
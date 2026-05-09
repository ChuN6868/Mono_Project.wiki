# 概要

スマホアプリ開発向けに使用する。<br>
iPhoneとAndroidの両方に対応できるのが強み。

## 環境構築

### 前提条件

- nodeのインストール
- スマホにExpo goのインストール

### expoを用いたプロジェクト作成

```cmd
// プロジェクトの作成
npx create-expo-app <プロジェクト名>

// アプリの起動
// iPhoneのカメラで読み取って起動するとアプリを起動できる
cd <プロジェクト名>
npx expo start --tunnel
```
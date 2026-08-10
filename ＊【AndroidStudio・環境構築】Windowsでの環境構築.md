[AndroidStudio目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Android-Studio%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

## インストール手順

1. 公式サイトへアクセスし、ダウンロードボタンを押下（[リンク](https://developer.android.com/studio?hl=ja)）
2. exeファイルを開いてボタンポチポチで設定をしていく
    - Choose Components画面
      - Android Studioはチェック
      - Android Virtual Deviceはエミュレーターを使うならチェック
    - Install Location
      - 規定値のままでよい
    - Start Menu Folder
      - 規定値のままでよい

## 初回設定手順

3. インストールしたAndroid Studioアプリを開く
4. 何か出るので、「Don't send」を選択
5. Install Type
    - Customを選択
6. SDK Components Setup
    - そのままNext
7. Verify Settings
    - 内容に問題がなければNext
8. License Agreement
    - Acceptを選択してNext（ダウンロードが開始）
9. 完了したら、「Finish」を押下

## 環境変数の設定

10. 環境変数を開き、下記のパスを通す
    - 変数：
      - ANDROID_HOME
    - 値：
      - C:\Users\<ユーザー名>\AppData\Local\Android\Sdk
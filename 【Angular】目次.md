# 概要

- 以下、フロントエンドで共通する内容
  - 一般的にフロントエンドで実装する機能（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90%E5%85%B1%E9%80%9A%E9%83%A8%E5%93%81%E3%83%BB%E3%83%95%E3%83%AD%E3%83%B3%E3%83%88%E3%82%A8%E3%83%B3%E3%83%89%E3%80%91%E4%B8%80%E8%88%AC%E7%9A%84%E3%81%AB%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E6%A9%9F%E8%83%BD%E3%81%BE%E3%81%A8%E3%82%81)）
  - ユーザー目線でのUIの考え方（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90%E5%85%B1%E9%80%9A%E9%83%A8%E5%93%81%E3%83%BB%E3%83%95%E3%83%AD%E3%83%B3%E3%83%88%E3%82%A8%E3%83%B3%E3%83%89%E3%80%91%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%9B%AE%E7%B7%9A%E3%81%A7%E3%81%AEUI%E3%81%AE%E8%80%83%E3%81%88%E6%96%B9)）

## 環境構築

- プロジェクトの作成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%80%91%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90)）
- フォルダ構成のベストプラクティス（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%80%91%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E6%A7%8B%E6%88%90%E3%81%AE%E3%83%99%E3%82%B9%E3%83%88%E3%83%97%E3%83%A9%E3%82%AF%E3%83%86%E3%82%A3%E3%82%B9)）
- ng generateコマンドの使い方（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%80%91ng-generate%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)）

## パッケージ

npmはNode Package Managerの略称であり、`npm install`系のコマンドでインストールできる単位がパッケージである。<br>
インストールされたパッケージはpackage.jsonに書き込まれる。<br>
ここではパッケージのおすすめをまとめる。

- PWA（Progressive Web App）
  - PWAは、Webアプリなのにスマホアプリみたいに見えて・使えるようにする仕組み
  - `ng add @angular/pwa`だけでかなり自動でPWA化できる（かなり楽）
- ag-Grid（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E3%80%91ag%E2%80%90Grid)）
- Angular Material
  - Angular Materialの使用方法（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BBAngularMaterial%E3%80%91%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)）
  - Angular MaterialのCSSスタイルを上書き（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BBAngularMaterial%E3%80%91Angular-Material%E3%81%AE%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%82%92%E4%B8%8A%E6%9B%B8%E3%81%8D)）

## guard

- 実装方法（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BBguard%E3%80%91%E5%AE%9F%E8%A3%85%E6%96%B9%E6%B3%95)）
- 各ファイルの責務（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BBguard%E3%80%91%E5%90%84%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E8%B2%AC%E5%8B%99)）

## ライフサイクルフック（Lifecycle Hooks）

Angularの公式用語で、コンポーネントの生成から破棄までの各タイミングに介入するメソッドの総称

フック | タイミング | 具体例
-- | -- | --
ngOnChanges | @Inputが変わるたび | 親コンポネントのプルダウンでの引数が変わったらAPIを再呼び出ししてデータ更新
ngOnInit | 初期化時（1回） | フィーチャーフラグの取得、サービスのsubscribe開始
ngDoCheck | 変更検知のたび | オブジェクトの深い比較（配列の中身が変わったか等）
ngAfterViewInit | ビュー初期化後（1回） | DOM要素のサイズ取得、外部ライブラリ（チャート等）の初期化
ngOnDestroy | 破棄時（1回） | subscribeの解除（unsubscribe）、タイマーのクリア

## getterプロパティ

## 実装例

- 基本的な機能いろいろ（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E5%AE%9F%E8%A3%85%E4%BE%8B%E3%80%91%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E6%A9%9F%E8%83%BD%E3%81%84%E3%82%8D%E3%81%84%E3%82%8D)）
- CSVインポート（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E5%AE%9F%E8%A3%85%E4%BE%8B%E3%80%91CSV%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%AE%9F%E8%A3%85%E6%96%B9%E6%B3%95)）
- テキストエリアの自動リサイズ（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E5%AE%9F%E8%A3%85%E4%BE%8B%E3%80%91%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A8%E3%83%AA%E3%82%A2%E3%81%AE%E8%87%AA%E5%8B%95%E3%83%AA%E3%82%B5%E3%82%A4%E3%82%BA)）
- URL文字列情報の取得（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E5%AE%9F%E8%A3%85%E4%BE%8B%E3%80%91URL%E6%96%87%E5%AD%97%E5%88%97%E6%83%85%E5%A0%B1%E3%81%AE%E5%8F%96%E5%BE%97)）

## 単体テスト

- 実装～実行方法（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88%E3%80%91%E5%AE%9F%E8%A3%85%EF%BD%9E%E5%AE%9F%E8%A1%8C%E6%96%B9%E6%B3%95)）
- providersのテスト（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88%E3%80%91providers%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88)）
  - 詳細なことはほとんど書いていない
- 単体テストの並列化（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88%E3%80%91%E5%8D%98%E4%BD%93%E3%83%86%E3%82%B9%E3%83%88%E3%81%AE%E4%B8%A6%E5%88%97%E5%8C%96)）
  - 具体的な手順は書いていない

## その他

- component.tsファイル内の推奨構成（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E3%81%9D%E3%81%AE%E4%BB%96%E3%80%91component.ts%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%86%85%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90)）
- 同期・非同期処理の見分け方（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E3%81%9D%E3%81%AE%E4%BB%96%E3%80%91%E5%90%8C%E6%9C%9F%E3%83%BB%E9%9D%9E%E5%90%8C%E6%9C%9F%E5%87%A6%E7%90%86%E3%81%AE%E8%A6%8B%E5%88%86%E3%81%91%E6%96%B9)）
- コンポーネント間の変数の受け渡し（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E3%81%9D%E3%81%AE%E4%BB%96%E3%80%91%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E9%96%93%E3%81%AE%E5%A4%89%E6%95%B0%E3%81%AE%E5%8F%97%E3%81%91%E6%B8%A1%E3%81%97)）
- 配列やオブジェクトのコピー時の注意点（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Angular%E3%83%BB%E3%81%9D%E3%81%AE%E4%BB%96%E3%80%91%E9%85%8D%E5%88%97%E3%82%84%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%82%B3%E3%83%94%E3%83%BC%E6%99%82%E3%81%AE%E6%B3%A8%E6%84%8F%E7%82%B9)）
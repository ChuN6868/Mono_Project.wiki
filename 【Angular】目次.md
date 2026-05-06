## 環境構築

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

## Angularパッケージまとめ

`npm install`系のコマンドでpackage.jsonに書き込むもので、おすすめを書きだす

### PWA（Progressive Web App）
PWAは、Webアプリなのにスマホアプリみたいに見えて・使えるようにする仕組み

* ng add @angular/pwa だけでかなり自動でPWA化できる（かなり楽）

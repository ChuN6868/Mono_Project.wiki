# Angular MaterialのCSSスタイルのカスタム

Angular Materialの多くの機能（例として、<mat-list-item>など）はShadow DOMのようなカプセル化がされており、  
通常のCSSでは内部スタイルを上書きできないためここで上書きする方法をまとめる。

## １．グローバルスタイルファイルに記述（推奨）
`style.css`にスタイルを記述する方法
* メリット
  * `::ng-deep`不要
  * シンプルで保守性が高い
  * Angularの将来バージョンでも動作する
* デメリット
  * グローバルに適応されるため、他のコンポーネントに影響する可能性がある（.custom-sidebarなどの自作classで範囲を限定すれば問題なし）
```code
.custom-sidebar .mat-mdc-list-item:hover {
  background-color: red;
}
```

## ２．Angular MaterialのCSSカスタムプロパティを使用（推奨）
Angular Materialの公式なカスタマイズ方法


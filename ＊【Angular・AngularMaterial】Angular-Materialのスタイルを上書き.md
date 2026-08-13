[Angular目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91%E7%9B%AE%E6%AC%A1)

---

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
* メリット
  * Angular Material公式のカスタマイズ方法
  * 最も安全で将来性がある
* デメリット
  * すべてのスタイルがCSSカスタムプロパティで公開されているわけではない
  * どのプロパティが利用可能かドキュメントを確認する必要がある
```code
/* styles.css または app.css */
.custom-sidebar {
  --mdc-list-list-item-hover-state-layer-color: rgba(0, 0, 0, 0.04);
  --mdc-list-list-item-hover-state-layer-opacity: 1;
}
```

## ３．ng-deepによるカプセル化の突破（非推奨）
強制的にカプセル化を突破する方法
* デメリット
  * ::ng-deep は非推奨で、将来削除される予定
  * グローバルスタイルに影響を与える可能性がある
```code
.custom-sidebar ::ng-deep .mat-mdc-list-item:hover {
  background-color: red;
}
```

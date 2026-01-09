# 概要
angularやreactなど幅広いフレームワークで使用可能なテーブル作成用のライブラリ

## インストール方法
package.jsonおよびpackage.lock.jsonに記載されれば完了
```cmd
npm install ag-grid-angular ag-grid-community
```

## コーディング方法
main.tsに下記を追記（AG Grid v31以降）
```typescript
import { ModuleRegistry, AllCommunityModule } from 'ag-grid-community';

// AG Grid Community モジュールを全コンポネントで使用できるようにmain.tsで登録
// これによりアプリケーション起動時に登録できる
ModuleRegistry.registerModules([AllCommunityModule]);
```

style.cssに下記を追記  
⇒と当初はなっていたが、AG Grid v33以降から非推奨となったためやらない
```css
@import 'ag-grid-community/styles/ag-grid.css';
@import 'ag-grid-community/styles/ag-theme-quartz.css';
```
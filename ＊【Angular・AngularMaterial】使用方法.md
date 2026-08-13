[Angular目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# Angular Materialの使用方法
https://v18.material.angular.dev/

【目次】
* [ヘッダー](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91Angular-Material%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E3%83%98%E3%83%83%E3%83%80%E3%83%BC)
* [サイドバー](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91Angular-Material%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E3%82%B5%E3%82%A4%E3%83%89%E3%83%90%E3%83%BC)
* [ボタン系]()
* [テーブル系]()
* [アコーディオン系]()
* [複数のアコーディオンを設定したい場合]()
* [アイコン系]()
* [アコーディオン×アイコン](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91Angular-Material%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E3%82%A2%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%82%AA%E3%83%B3%E3%82%A2%E3%82%A4%E3%82%B3%E3%83%B3%E8%87%AA%E5%88%86%E3%81%A7%E7%B4%B0%E3%81%8B%E3%81%8F%E8%A8%AD%E5%AE%9A%E3%81%97%E3%81%9F%E3%81%84%E5%A0%B4%E5%90%88)
* [テキストボックスの使い方](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91Angular-Material%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%83%9C%E3%83%83%E3%82%AF%E3%82%B9%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)
* [モーダルウィンドウ](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91Angular-Material%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95#%E3%83%A2%E3%83%BC%E3%83%80%E3%83%AB%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6)

## 環境構築
下記のコマンドでインストールする
```
// パターン１
ng add @angular/material
// angular/materialとcdkが同一バージョンに揃ったものがpackage.jsonにインストールされる
// その他必要とされる設定も自動で設定されるため、下記のangular.jsonも不要
// ⇒と思っていたが、この方法で生成されるcustom-theme.scssではcolor="primary"等の機能が動かないため削除して、angular.jsonを修正した

// パターン２
npm install @angular/material@18.2.14 @angular/cdk@18.2.14
// angular/materialとcdkのバージョンはマイナーバージョンを含めて揃える必要がある
// angular/materialとcdkのメジャーバージョンはangularのメジャーバージョンと揃える必要がある（今回の場合はv18）
// 最終的にpackage.jsonやnode_modulesにmaterialの記載があり、angular.jsonにテーマが記載されていれば運用できる
```

angular.jsonを下記のように修正
```
// build.options.stylesの箇所を下記のように修正
// 特に必要はないが、test.options.stylesにも同様の記載をしておくのが良いかも
"styles": [
  "src/styles.css",
  "node_modules/@angular/material/prebuilt-themes/indigo-pink.css" // ←これ
],
```

## ヘッダー
最低限、component.tsに下記の記載が必要。
```
import { MatToolbarModule } from '@angular/material/toolbar';

@Component({
  imports: [
    MatToolbarModule,
  ],
})
```

その後、component.htmlに下記のように記載
```
<div>
  <mat-toolbar color="primary">
    <span>ほげほげシステム</span>
  </mat-toolbar>
</div>
```

※colorにprimaryを設定しても色が変わらない場合はangular.jsonの下記を確認
```
// build.options.stylesの箇所が下記のようになっていることを確認
// 特に必要はないが、test.options.stylesにも同様の記載をしておくのが良いかも
"styles": [
  "src/styles.css",
  "node_modules/@angular/material/prebuilt-themes/indigo-pink.css" // ←たいていの場合、この記載が不足している
],
```

## サイドバー
最低限、component.tsに下記の記載が必要。
```
import { MatSidenavModule } from '@angular/material/sidenav';
import { MatListModule } from '@angular/material/list';

@Component({
  imports: [
    MatSidenavModule,
    MatListModule,
  ],
})
export class App {
  /** サイドバーの開閉状態 */
  public isSidebarOpen = true;

  /** メニュー項目の定義 */
  public menuItems = [
    { label: 'ホーム', route: '/home', icon: 'home' },
    { label: '決済権限管理', route: '/authority', icon: 'security' },
    { label: 'ユーザー管理', route: '/users', icon: 'people' },
    { label: '設定', route: '/settings', icon: 'settings' },
  ]

  /**
   * サイドバーの開閉を切り替える
   */
  public toggleSidebar(): void {
    this.isSidebarOpen = !this.isSidebarOpen;
    console.log('Sidebar toggled:', this.isSidebarOpen ? 'Open' : 'Closed');
  }
}
```

その後、component.htmlに下記のように記載
```
<!-- Angular Materialを用いたヘッダー作成 -->
<div class="custom-app-wrapper">
  <!-- ヘッダー -->
  <mat-toolbar color="primary" class="custom-header">
    <button mat-icon-button (click)="toggleSidebar()" class="menu-button">
      <mat-icon>menu</mat-icon>
    </button>
    <span class="header-title">ほげほげシステム</span>
    <span class="spacer"></span>
    <div class="user-info">
      <mat-icon class="user-icon">account_circle</mat-icon>
      <span class="user-name">山田太郎</span>
      <span class="user-role">(管理者)</span>
    </div>
  </mat-toolbar>

  <!-- サイドバー及びメインコンテンツ -->
  <div class="custom-main-container">
    <mat-sidenav-container class="sidenav-container">
      <mat-sidenav [opened]="isSidebarOpen" [mode]="'side'" class="custom-sidebar">
        <mat-nav-list>
          @for (item of menuItems; track item.route) {
          <mat-list-item [routerLink]="item.route" routerLinkActive="active-link">
            <mat-icon matListItemIcon>{{ item.icon }}</mat-icon>
            <span matListItemTitle>{{ item.label }}</span>
          </mat-list-item>
          }
        </mat-nav-list>
      </mat-sidenav>
      <mat-sidenav-content class="custom-content">
        <router-outlet></router-outlet>
      </mat-sidenav-content>
    </mat-sidenav-container>
  </div>
</div>
```

app.cssに下記のように記述
```
/* アプリ全体のラッパー */
.custom-app-wrapper {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  width: 100%;
}

/* ヘッダー */
.custom-header {
  position: sticky;
  top: 0;
  z-index: 1000;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.menu-button {
  margin-right: 16px;
}

.header-title {
  font-size: 20px;
  font-weight: 500;
}

.spacer {
  flex: 1 1 auto;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 8px;
}

.user-icon {
  font-size: 32px;
  width: 32px;
  height: 32px;
}

.user-name {
  font-size: 14px;
  font-weight: 500;
}

.user-role {
  font-size: 12px;
  opacity: 0.8;
}

/* メインコンテナ */
.custom-main-container {
  flex: 1;
  display: flex;
  overflow: hidden;
}

.sidenav-container {
  flex: 1;
  width: 100%;
}

/* サイドバー */
.custom-sidebar {
  width: 280px;
  border-right: 1px solid rgba(0, 0, 0, 0.12);
}

/* メニューアイテムのアクティブ状態 */
.custom-sidebar ::ng-deep .active-link {
  background-color: rgba(63, 81, 181, 0.1);
  color: #3f51b5;
}

.custom-sidebar ::ng-deep .mat-mdc-list-item:hover {
  background-color: rgba(0, 0, 0, 0.04);
}

/* コンテンツエリア */
.custom-content {
  padding: 20px;
  background-color: #f5f5f5;
  overflow: auto;
}
```

## ボタン系
最低限、component.tsに下記の記載が必要。
```
import { MatButtonModule } from '@angular/material/button';

@Component({
  imports: [
    MatButtonModule,
  ],
})
```

その後、component.htmlに下記のように記載
```
// colorは種類が少ないので、代わりにclassで自分で定義も可
// disabledを追記することで非活性にできる
<button mat-raised-button color="primary">決定ボタン</button>
```

※colorにprimaryを設定しても色が変わらない場合はangular.jsonの下記を確認
```
// build.options.stylesの箇所が下記のようになっていることを確認
// 特に必要はないが、test.options.stylesにも同様の記載をしておくのが良いかも
"styles": [
  "src/styles.css",
  "node_modules/@angular/material/prebuilt-themes/indigo-pink.css" // ←たいていの場合、この記載が不足している
],
```

※cssで作成したclassを追記しても色の変更がされない場合は下記のようにcssを書く
```
// （非推奨）
// !importantを追記することでAngular Materialの設定を上書きできるようになる
// ただし、buttonにdisabledを設定してもここで設定した色から変わらなくなってしまう
.success-button {
  background-color: #4caf50 !important;
  color: white !important;
}

.success-button:hover {
  background-color: #43a047 !important;
}
```
```
// （推奨）
// F12で優先されているstyleを確認したところ、--mdc-protected-button-container-colorの変数を上書きする必要があることが分かった
// disabledを設定すれば色もdisabledが反映される
.success-button {
  --mdc-protected-button-container-color: #4caf50;
  --mdc-protected-button-label-text-color: white;
}

.success-button:hover {
  --mdc-protected-button-container-color: #43a047;
}
```

## テーブル系
最低限、component.tsに下記の記載が必要。
```
import { MatTableModule } from '@angular/material/table';

@Component({
  imports: [
    MatTableModule,
  ],
})
export class SampleComponent {
  displayedColumns: string[] = ['position', 'name', 'weight', 'symbol'];
  dataSource = [
    { position: '1', name: '水素', weight: 1.0079, symbol: 'H' },
    { position: '2', name: 'ヘリウム', weight: 4.0026, symbol: 'He' },
  ];
}
// 値を入れたくないセルがあれば、name: '水素'の箇所を削除すれば消えてくれる
```

その後、component.htmlに下記のように記載  
※class="mat-elevation-z8"はドロップシャドウの強さであり、z0は影なしで、z24が最大の強さとなる（classをそもそも記述しなければ影なしとなるが明示的に書く場合はz0を記述する）
```
<table mat-table [dataSource]="dataSource" class="mat-elevation-z8">
  <!-- Position Column -->
  <ng-container matColumnDef="position">
    <th mat-header-cell *matHeaderCellDef>ポジション</th>
    <td mat-cell *matCellDef="let element">{{ element.position }}</td>
  </ng-container>

// ボタンをテーブル内に配置したい場合は、下記の要に記載
  <!-- Name Column -->
  <ng-container matColumnDef="name">
    <th mat-header-cell *matHeaderCellDef></th>
    <td mat-cell *matCellDef="let element">
      <button mat-raised-button class="success-button">登録</button>
    </td>
  </ng-container>

  <!-- Weight Column -->
  <ng-container matColumnDef="weight">
    <th mat-header-cell *matHeaderCellDef></th>
    <td mat-cell *matCellDef="let element">{{ element.weight }}</td>
  </ng-container>

  <!-- Symbol Column -->
  <ng-container matColumnDef="symbol">
    <th mat-header-cell *matHeaderCellDef>記号</th>
    <td mat-cell *matCellDef="let element">{{ element.symbol }}</td>
  </ng-container>

  <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
  <tr mat-row *matRowDef="let row; columns: displayedColumns"></tr>
</table>
```

## アコーディオン系
下記の公式ページが参考になるかも  
https://v18.material.angular.dev/components/expansion/overview

最低限、component.tsに下記の記載が必要。
```
import {MatExpansionModule} from '@angular/material/expansion';

@Component({
  imports: [
    MatExpansionModule
  ],
})
```

その後、component.htmlに下記のように記載
```
<mat-expansion-panel hideToggle>
    <mat-expansion-panel-header>
        <mat-panel-title> This is the expansion title </mat-panel-title>
        <mat-panel-description> This is a summary of the content </mat-panel-description>
    </mat-expansion-panel-header>
    <p>This is the primary content of the panel.</p>
</mat-expansion-panel>
```
※hideToggleを記述すると「展開・折りたたみ用のアイコンを隠す」という意味になるので基本的には不要
※BrowserAnimationsModuleが読み込まれていない場合はエラーが発生するので、provideAnimationsを使ってアニメーションを有効化する必要がある  
※main.tsでapp.config.tsをimportしている場合は下記のようにapp.config.tsを修正する
```
import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideAnimations } from '@angular/platform-browser/animations'; // ← 追加

import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes),
    provideAnimations() // ← 追加
  ]
};
```

### 複数のアコーディオンを設定したい場合
mat-accordionで複数のaccordionを囲むと管理しやすい
```
// multiを定義すると複数同時に展開でき、記述しないとどれか一つしか同時に展開できなくなる
<mat-accordion multi>
    <mat-expansion-panel>
        <mat-expansion-panel-header>
            <mat-panel-title> This is the expansion title </mat-panel-title>
            <mat-panel-description>
            </mat-panel-description>
        </mat-expansion-panel-header>
    </mat-expansion-panel>

    <mat-expansion-panel>
        <mat-expansion-panel-header>
            <mat-panel-title>Another Title</mat-panel-title>
        </mat-expansion-panel-header>
        <p>Other Content</p>
    </mat-expansion-panel>
</mat-accordion>
```

## アイコン系

index.htmlに下記を追加
```
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
```

component.tsに下記を追加
```
import { ChangeDetectionStrategy, Component } from '@angular/core';
import {MatIconModule} from '@angular/material/icon';

@Component({
  imports: [
    MatIconModule
  ],
  changeDetection: ChangeDetectionStrategy.OnPush,
})
```

component.htmlに下記を記述
```
// Homeのアイコン
<mat-icon aria-hidden="false" aria-label="Example home icon" fontIcon="home"></mat-icon>

// チェックサークルのアイコン
<mat-icon>check_circle_outline</mat-icon>
```

アイコンリストは下記のリンク先などを参照  
https://www.angularjswiki.com/angular/angular-material-icons-list-mat-icon-list/

## アコーディオン×アイコン（自分で細かく設定したい場合）
アコーディオンのタイトルに「展開・折り畳み」のアイコンを追加し、アイコンの回転をできるようにする  
※hideToggleを削除すればAngularが用意しているものを使えるので、あくまで自分で設定したい場合の話  
component.htmlの<mat-panel-description>を修正
```
<mat-expansion-panel hideToggle #panel> // #panelを追加
    <mat-expansion-panel-header>
        <mat-panel-title> This is the expansion title </mat-panel-title>
        <!-- ↓アコーディオンの補足情報を書ける場所だが、今回はここにアイコンを配置 -->
        <mat-panel-description>
            <mat-icon [class.rotated]="panel.expanded">expand_more</mat-icon> // 追加
        </mat-panel-description>
    </mat-expansion-panel-header>
</mat-expansion-panel>
```

style.cssに追記
```
mat-icon {
  transition: transform 0.3s ease;
}

mat-icon.rotated {
  transform: rotate(180deg); /* expand_more → expand_less に見える */
}

// transition | CSSのプロパティにアニメーション的な変化を加える設定
// transform | transformプロパティ（回転・拡大縮小など）の変化にアニメをつける
// 0.3s | 変化にかける時間：0.3秒でアニメーションが完了する
// ease | アニメーションの速度カーブ（最初と最後がなめらか、中間が速め）
```

panel.expandedとrotatedクラスの関係性
```
[class.rotated]="panel.expanded"
→ これは「panel.expanded が true のとき、rotated クラスを付ける」というAngularの構文です。

panel.expanded
→ これは <mat-expansion-panel> が現在展開されているかどうかを示す 内部の状態プロパティです（Angular Materialが提供）

## 処理の流れ
初期状態（折りたたまれている） → panel.expanded === false

クラス rotated は付かない

transform: none → ▼ 表示

アコーディオンをクリックして展開
→ panel.expanded === true

rotated クラスが付く

transform: rotate(180deg) が有効 → ▼ がくるっと回転して ▲ 風になる
```

## テキストボックスの使い方
参考：https://v18.material.angular.dev/components/form-field/overview  
component.tsに下記を追加
```
import {MatFormFieldModule} from '@angular/material/form-field';
import {MatInputModule} from '@angular/material/input';

@Component({
  imports: [
    MatFormFieldModule,
    MatInputModule,
  ],
})
```

component.htmlに下記を追加
```
// appearanceをfillにすると下線だけ、outlineにすると枠線ができる（デフォルトはfill）
<mat-form-field appearance="fill">
  <mat-label>Textarea</mat-label>
  <textarea matInput></textarea>
</mat-form-field>
```

## モーダルウィンドウ
Modal=「他の操作を受け付けない状態」の意味であり、ウィンドウを開くと他の操作ができず、ユーザーの注意を強制的に引き付ける場合に有効。

### component.tsに下記を追記
```typescript
import { MatDialogModule, MatDialog } from '@angular/material/dialog';
import { ScrollStrategyOptions } from '@angular/cdk/overlay'; // モーダルウィンドウ表示時に背景にスクロールバーが表示されるのを防ぐため

@Component({
  imports: [MatButtonModule, MatDialogModule],
})

export class HogeComponent {
  /** MatDialogサービス */
  private readonly dialog = inject(MatDialog);

  /** ScrollStrategyサービス */
  private readonly scrollStrategy = inject(ScrollStrategyOptions); // モーダルウィンドウ表示時に背景にスクロールバーが表示されるのを防ぐため

  /**
   * hogeモーダルを開く
   */
  public openHogeDialog(): void {
    const dialogRef = this.dialog.open(DepartmentRolloutDialogComponent, {
      width: '400px',
      height: '200px',
      autoFocus: false, // モーダル表示時の自動フォーカスを無効化
      scrollStrategy: this.scrollStrategy.noop(), // モーダル表示中の背景スクロールを制御（スクロールバー表示を維持してレイアウトシフトを防ぐ）
    });

    // モーダルが閉じられた後の処理
    dialogRef.afterClosed().subscribe((result) => {
      if (result === true) {
        this.hogehogeYes(); // 「はい」押下時に関数を呼び出して処理をする（「いいえ」なら何もしない）
      }
    });
  }

  /** 「はい」押下時の処理を実装 */
  private hogehogeYes(): void {
    console.log('はいボタン押下');
  }
}

/**
 * モーダルウィンドウ用のダイアログコンポーネント
 */
@Component({
  selector: 'app-hoge-dialog',
  standalone: true,
  imports: [MatDialogModule, MatButtonModule],
  styleUrl: './hoge.component.css',
  template: `
    <h2 mat-dialog-title>ここはダイアログタイトル</h2>
    <mat-dialog-content>
      <p>ここはダイアログコンテンツ</p>
    </mat-dialog-content>
    <mat-dialog-actions align="end">
      <button mat-raised-button [mat-dialog-close]="false" class="modal-button">いいえ</button>
      <button mat-raised-button color="primary" [mat-dialog-close]="true" class="modal-button">はい</button>
    </mat-dialog-actions>
  `,
})
export class HogeDialogComponent {}
```

### component.htmlに下記を記述
```html
<button
    mat-raised-button
    (click)="openHogeDialog()"
>
    モーダルウィンドウ表示ボタン
</button>
```

### component.css
```css
.modal-button {
  width: 80px;
}
```

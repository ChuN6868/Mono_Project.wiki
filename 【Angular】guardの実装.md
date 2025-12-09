# Angular Route Guard ガイド

## **Angular Route Guard とは**

**定義:**
- ルート（URL）へのアクセスを**制御する仕組み**
- 認証・認可のチェックに使用される
- ページ遷移の前後で処理を実行できる

---

## **Guard の種類**

Angular には複数種類のGuardがあります：

### **1. CanActivate（最も一般的）**

**用途:** ルートをアクティブ化（表示）する前のチェック

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);
  
  // ログインチェック
  if (authService.isLoggedIn()) {
    return true;  // アクセス許可
  }
  
  // 未ログインの場合はログインページにリダイレクト
  router.navigate(['/login']);
  return false;  // アクセス拒否
};
ルート設定:
const routes: Routes = [
  {
    path: 'dashboard',
    component: DashboardComponent,
    canActivate: [authGuard]  // ← Guardを適用
  }
];
```

2. CanActivateChild

用途: 子ルートへのアクセスチェック
```typescript
export const adminGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  
  // 管理者権限チェック
  return authService.hasRole('admin');
};
ルート設定:
const routes: Routes = [
  {
    path: 'admin',
    component: AdminComponent,
    canActivateChild: [adminGuard],  // 全子ルートに適用
    children: [
      { path: 'users', component: UsersComponent },
      { path: 'settings', component: SettingsComponent }
    ]
  }
];
```

3. CanDeactivate

用途: ページを離れる前のチェック（未保存データの警告など）
```typescript
export const unsavedChangesGuard: CanDeactivateFn<ComponentWithForm> = (component) => {
  if (component.hasUnsavedChanges()) {
    return confirm('未保存の変更があります。ページを離れますか？');
  }
  return true;
};
```

4. CanLoad（Angular 18では非推奨）

用途: モジュールの遅延読み込み前のチェック
```typescript
export const featureGuard: CanMatchFn = (route, segments) => {
  const authService = inject(AuthService);
  return authService.canAccessFeature(route.path);
};
```

5. CanMatch（Angular 14.1+で推奨）

用途: ルートマッチング時のチェック（CanLoadの改良版）
```typescript
export const roleBasedGuard: CanMatchFn = (route, segments) => {
  const authService = inject(AuthService);
  const requiredRole = route.data?.['role'];
  return authService.hasRole(requiredRole);
};
```

6. Resolve

用途: ルート表示前にデータを取得
```typescript
export const userResolver: ResolveFn<User> = (route, state) => {
  const userService = inject(UserService);
  const userId = route.paramMap.get('id')!;
  return userService.getUser(userId);
};
```

ルート設定:
```
{
  path: 'user/:id',
  component: UserDetailComponent,
  resolve: { user: userResolver }  // データを事前取得
}
```

## **実践的な使用例**

### **認証・認可Guard（複合例）**

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router, ActivatedRouteSnapshot } from '@angular/router';
import { AuthService } from './auth.service';

export const authGuard: CanActivateFn = (route: ActivatedRouteSnapshot, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  // 1. ログインチェック
  if (!authService.isLoggedIn()) {
    router.navigate(['/login'], {
      queryParams: { returnUrl: state.url }  // リダイレクト後の戻り先を保存
    });
    return false;
  }

  // 2. 権限チェック（route.dataから必要な権限を取得）
  const requiredRoles = route.data['roles'] as string[];
  if (requiredRoles && !authService.hasAnyRole(requiredRoles)) {
    router.navigate(['/access-denied']);
    return false;
  }

  return true;
};
```

**ルート設定:**
```typescript
const routes: Routes = [
  {
    path: 'admin',
    component: AdminComponent,
    canActivate: [authGuard],
    data: { roles: ['admin', 'superuser'] }  // 必要な権限を指定
  },
  {
    path: 'user-dashboard',
    component: UserDashboardComponent,
    canActivate: [authGuard],
    data: { roles: ['user', 'admin'] }
  }
];
```

---

### **非同期Guard（Observable/Promise）**

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';
import { map } from 'rxjs/operators';

export const asyncAuthGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  // サーバーに認証状態を問い合わせ（非同期）
  return authService.checkAuth().pipe(
    map(isAuthenticated => {
      if (isAuthenticated) {
        return true;
      }
      router.navigate(['/login']);
      return false;
    })
  );
};
```

---

## **Angular 18 での最新記法（Functional Guard）**

Angular 15以降、**関数型Guard**が推奨されています。

### **旧形式（クラスベース・非推奨）**

```typescript
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (this.authService.isLoggedIn()) {
      return true;
    }
    this.router.navigate(['/login']);
    return false;
  }
}
```

### **新形式（関数型・推奨）**

```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isLoggedIn()) {
    return true;
  }
  router.navigate(['/login']);
  return false;
};
```

---

## **複数Guardの組み合わせ**

```typescript
const routes: Routes = [
  {
    path: 'protected',
    component: ProtectedComponent,
    canActivate: [authGuard, roleGuard, featureFlagGuard]  // 複数適用可能
    // 全てのGuardがtrueを返した場合のみアクセス許可
  }
];
```

**実行順序:** 配列の順番通りに実行されます。

---

## **Guard の戻り値**

Guardは以下のいずれかを返せます：

| 戻り値 | 意味 |
|--------|------|
| `true` | アクセス許可 |
| `false` | アクセス拒否 |
| `UrlTree` | 別のURLにリダイレクト |
| `Observable<boolean \| UrlTree>` | 非同期チェック |
| `Promise<boolean \| UrlTree>` | 非同期チェック |

### **UrlTreeの例:**

```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isLoggedIn()) {
    return true;
  }

  // UrlTreeを返してリダイレクト
  return router.createUrlTree(['/login'], {
    queryParams: { returnUrl: state.url }
  });
};
```

---

## **実装のベストプラクティス**

### ✅ **推奨**

1. **関数型Guardを使用**（Angular 15+）
2. **inject()関数でDI**
3. **権限情報はroute.dataで渡す**
4. **非同期処理はObservableで**
5. **リダイレクト先をqueryParamsで保存**

### ❌ **避けるべき**

1. クラスベースGuard（古い形式）
2. Guard内で複雑なビジネスロジック
3. Guardの多重ネスト
4. 同期的なAPI呼び出し

---

## **K3プロジェクトでのGuard使用例（推測）**

K3プロジェクトでは以下のようなGuardが使われている可能性があります：

```typescript
// src/app/core/guards/auth.guard.ts
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  // JWTトークンチェック
  if (!authService.isAuthenticated()) {
    router.navigate(['/login']);
    return false;
  }

  return true;
};

// src/app/core/guards/role.guard.ts
export const ceoGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);

  // 社長（CEO）権限チェック
  return authService.hasRole('ceo');
};
```

---

## **まとめ**

| 項目 | 内容 |
|------|------|
| **主な用途** | 認証・認可のチェック |
| **種類** | CanActivate, CanActivateChild, CanDeactivate, CanMatch, Resolve |
| **最新形式** | 関数型Guard（CanActivateFn） |
| **戻り値** | boolean, UrlTree, Observable, Promise |
| **実行タイミング** | ルート遷移の前 |

Guardは**セキュリティの要**であり、適切に実装することで不正アクセスを防げます！

何か具体的な実装例を見たい場合は教えてください。
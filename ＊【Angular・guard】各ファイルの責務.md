[Angular目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# Angular 認証の責務分離ベストプラクティス

## 責務の分離

| ファイル | 責務 | 役割 |
|---------|------|------|
| **auth.service.ts** | 認証ロジック・状態管理 | ログイン、ログアウト、ユーザー情報管理、API通信 |
| **auth.guard.ts** | ルーティング制御 | 認証状態のチェック、アクセス可否の判定、リダイレクト |

---

## ベストプラクティスの責務分担

### auth.service.ts の責務

#### ✅ やるべきこと

- ログイン・ログアウトの処理
- ユーザー情報の保持・取得
- トークンの管理（保存・取得・削除）
- 認証状態の管理
- API通信（認証関連）
- ユーザーの権限チェック

#### ❌ やるべきでないこと

- ルーティングの制御
- リダイレクト処理
- ルートガードのロジック

---

### auth.guard.ts の責務

#### ✅ やるべきこと

- 認証状態のチェック（`authService`を使って）
- アクセス可否の判定
- リダイレクト処理
- ルート遷移の制御

#### ❌ やるべきでないこと

- ログイン・ログアウトの実装
- トークンの保存・削除
- API通信
- ユーザー情報の管理

---

## 具体的な実装例

### 1. auth.service.ts（認証ロジック・状態管理）

```typescript
// core/services/auth.service.ts
import { Injectable, inject } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';
import { tap } from 'rxjs/operators';
import { ApiService } from './api.service';

export interface User {
  id: number;
  username: string;
  email: string;
  role: 'user' | 'admin' | 'superadmin';
  displayName: string;
}

export interface LoginRequest {
  username: string;
  password: string;
}

export interface LoginResponse {
  token: string;
  user: User;
  expiresIn: number;
}

@Injectable({
  providedIn: 'root',
})
export class AuthService {
  private api = inject(ApiService);

  private readonly TOKEN_KEY = 'auth_token';
  private readonly USER_KEY = 'current_user';

  // 認証状態を監視可能にする
  private currentUserSubject = new BehaviorSubject<User | null>(null);
  public currentUser$ = this.currentUserSubject.asObservable();

  constructor() {
    // 初期化時にlocalStorageから復元
    this.loadUserFromStorage();
  }

  // ===================================
  // 認証関連の処理
  // ===================================

  /**
   * ログイン処理
   */
  login(credentials: LoginRequest): Observable<LoginResponse> {
    return this.api.post<LoginResponse>('/auth/login', credentials).pipe(
      tap((response) => {
        this.saveAuthData(response);
        this.currentUserSubject.next(response.user);
        console.log('✅ ログイン成功:', response.user);
      })
    );
  }

  /**
   * ログアウト処理
   */
  logout(): void {
    this.api.post<void>('/auth/logout', {}).subscribe({
      next: () => {
        this.clearAuthData();
        console.log('✅ ログアウト成功');
      },
      error: () => {
        // エラーでも強制的にログアウト
        this.clearAuthData();
      }
    });
  }

  // ===================================
  // 認証状態の確認（Guardから呼ばれる）
  // ===================================

  /**
   * ログイン状態を確認
   * ⚠️ Guardがこのメソッドを使ってアクセス可否を判定する
   */
  isLoggedIn(): boolean {
    const token = this.getToken();
    const user = this.getCurrentUser();
    return token !== null && user !== null && !this.isTokenExpired();
  }

  /**
   * 管理者権限があるか確認
   * ⚠️ Guardがこのメソッドを使って権限チェックする
   */
  isAdmin(): boolean {
    const user = this.getCurrentUser();
    return user?.role === 'admin' || user?.role === 'superadmin';
  }

  /**
   * 最高管理者権限があるか確認
   */
  isSuperAdmin(): boolean {
    const user = this.getCurrentUser();
    return user?.role === 'superadmin';
  }

  /**
   * 特定の権限があるか確認
   */
  hasRole(role: string): boolean {
    const user = this.getCurrentUser();
    return user?.role === role;
  }

  // ===================================
  // ユーザー情報の取得
  // ===================================

  /**
   * 現在のユーザー情報を取得
   */
  getCurrentUser(): User | null {
    return this.currentUserSubject.value;
  }

  /**
   * トークンを取得
   */
  getToken(): string | null {
    return localStorage.getItem(this.TOKEN_KEY);
  }

  // ===================================
  // プライベートメソッド（内部処理）
  // ===================================

  /**
   * 認証データを保存
   */
  private saveAuthData(response: LoginResponse): void {
    localStorage.setItem(this.TOKEN_KEY, response.token);
    localStorage.setItem(this.USER_KEY, JSON.stringify(response.user));

    const expiresAt = new Date().getTime() + response.expiresIn * 1000;
    localStorage.setItem('token_expires_at', expiresAt.toString());
  }

  /**
   * 認証データをクリア
   */
  private clearAuthData(): void {
    localStorage.removeItem(this.TOKEN_KEY);
    localStorage.removeItem(this.USER_KEY);
    localStorage.removeItem('token_expires_at');
    this.currentUserSubject.next(null);
  }

  /**
   * ストレージからユーザー情報を復元
   */
  private loadUserFromStorage(): void {
    const userJson = localStorage.getItem(this.USER_KEY);

    if (userJson && !this.isTokenExpired()) {
      try {
        const user: User = JSON.parse(userJson);
        this.currentUserSubject.next(user);
      } catch (error) {
        console.error('ユーザー情報の復元に失敗:', error);
        this.clearAuthData();
      }
    }
  }

  /**
   * トークンの有効期限をチェック
   */
  private isTokenExpired(): boolean {
    const expiresAt = localStorage.getItem('token_expires_at');

    if (!expiresAt) {
      return true;
    }

    return new Date().getTime() > parseInt(expiresAt, 10);
  }
}
```

---

### 2. auth.guard.ts（ルーティング制御）

```typescript
// core/guards/auth.guard.ts
import { inject } from '@angular/core';
import { Router, CanActivateFn, CanActivateChildFn } from '@angular/router';
import { AuthService } from '../services/auth.service';

/**
 * 認証Guard (CanActivate)
 *
 * 責務:
 * - AuthServiceを使って認証状態をチェック
 * - アクセス可否を判定
 * - 未認証の場合はログインページにリダイレクト
 */
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  // AuthServiceに認証チェックを委譲
  if (authService.isLoggedIn()) {
    console.log('✅ 認証OK: アクセス許可');
    return true;
  }

  // 未認証の場合はリダイレクト（ルーティング制御はGuardの責務）
  console.warn('❌ 未認証: ログインページにリダイレクト');
  router.navigate(['/login'], {
    queryParams: { returnUrl: state.url }
  });
  return false;
};

/**
 * 認証Guard (CanActivateChild)
 * 子ルート全体に適用する認証チェック
 */
export const authGuardChild: CanActivateChildFn = (_route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isLoggedIn()) {
    console.log('✅ 認証OK (子ルート): アクセス許可');
    return true;
  }

  console.warn('❌ 未認証 (子ルート): ログインページにリダイレクト');
  router.navigate(['/login'], {
    queryParams: { returnUrl: state.url }
  });
  return false;
};

/**
 * 管理者Guard (CanActivate)
 *
 * 責務:
 * - AuthServiceを使って認証状態と権限をチェック
 * - アクセス可否を判定
 * - 権限不足の場合はアクセス拒否ページにリダイレクト
 */
export const adminGuard: CanActivateFn = (_route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  // まずログインチェック
  if (!authService.isLoggedIn()) {
    console.warn('❌ 未認証: ログインページにリダイレクト');
    router.navigate(['/login'], {
      queryParams: { returnUrl: state.url }
    });
    return false;
  }

  // 管理者権限チェック（AuthServiceに委譲）
  if (authService.isAdmin()) {
    console.log('✅ 管理者権限OK: アクセス許可');
    return true;
  }

  // 権限不足の場合はリダイレクト
  console.warn('❌ 管理者権限なし: アクセス拒否');
  router.navigate(['/access-denied']);
  return false;
};

/**
 * 管理者Guard (CanActivateChild)
 */
export const adminGuardChild: CanActivateChildFn = (_route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (!authService.isLoggedIn()) {
    console.warn('❌ 未認証 (子ルート): ログインページにリダイレクト');
    router.navigate(['/login'], {
      queryParams: { returnUrl: state.url }
    });
    return false;
  }

  if (authService.isAdmin()) {
    console.log('✅ 管理者権限OK (子ルート): アクセス許可');
    return true;
  }

  console.warn('❌ 管理者権限なし (子ルート): アクセス拒否');
  router.navigate(['/access-denied']);
  return false;
};

/**
 * 最高管理者Guard (CanActivate)
 */
export const superAdminGuard: CanActivateFn = (_route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (!authService.isLoggedIn()) {
    console.warn('❌ 未認証: ログインページにリダイレクト');
    router.navigate(['/login'], {
      queryParams: { returnUrl: state.url }
    });
    return false;
  }

  if (authService.isSuperAdmin()) {
    console.log('✅ 最高管理者権限OK: アクセス許可');
    return true;
  }

  console.warn('❌ 最高管理者権限なし: アクセス拒否');
  router.navigate(['/access-denied']);
  return false;
};
```

---

## データフローの可視化

```
┌─────────────────────────────────────────────────────────────┐
│                     ユーザーがルートにアクセス                      │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                        auth.guard.ts                          │
│  ・ルーティング制御                                              │
│  ・authService.isLoggedIn() を呼び出し                          │
│  ・authService.isAdmin() を呼び出し                             │
│  ・リダイレクト処理                                               │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                       auth.service.ts                         │
│  ・認証状態を返す（true/false）                                  │
│  ・権限チェック結果を返す（true/false）                            │
│  ・トークン・ユーザー情報の管理                                     │
└─────────────────────────────────────────────────────────────┘
                              ↓
                   認証OK → ページ表示
                   認証NG → ログインページへリダイレクト
```

---

## 使用例: ログインコンポーネント

```typescript
// features/auth/login/login.component.ts
import { Component, inject } from '@angular/core';
import { Router } from '@angular/router';
import { FormsModule } from '@angular/forms';
import { AuthService } from '../../../core/services/auth.service';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [FormsModule],
  templateUrl: './login.component.html',
})
export class LoginComponent {
  private authService = inject(AuthService);
  private router = inject(Router);

  username = '';
  password = '';
  errorMessage = '';
  isLoading = false;

  onSubmit(): void {
    this.isLoading = true;
    this.errorMessage = '';

    // AuthServiceにログイン処理を委譲
    this.authService.login({
      username: this.username,
      password: this.password
    }).subscribe({
      next: (response) => {
        console.log('ログイン成功:', response.user);

        // ログイン後のリダイレクト
        this.router.navigate(['/home']);
      },
      error: (error) => {
        this.errorMessage = error.message;
        this.isLoading = false;
      },
      complete: () => {
        this.isLoading = false;
      }
    });
  }
}
```

---

## まとめ: 責務の明確な分離

### auth.service.ts の責務

| 責務 | 具体例 |
|------|--------|
| **認証処理** | `login()`, `logout()` |
| **状態管理** | `currentUser$`, `getCurrentUser()` |
| **トークン管理** | `getToken()`, `saveAuthData()`, `clearAuthData()` |
| **権限チェック** | `isLoggedIn()`, `isAdmin()`, `isSuperAdmin()` |
| **API通信** | ログインAPI、ログアウトAPI |

### auth.guard.ts の責務

| 責務 | 具体例 |
|------|--------|
| **ルーティング制御** | `return true` または `return false` |
| **状態確認** | `authService.isLoggedIn()` を呼ぶ |
| **リダイレクト** | `router.navigate(['/login'])` |
| **権限チェック** | `authService.isAdmin()` を呼ぶ |

---

## ベストプラクティスのポイント

✅ **Guardは判定とリダイレクトのみ**
✅ **Serviceがビジネスロジックを持つ**
✅ **Guardはサービスのメソッドを呼ぶだけ**
✅ **Serviceはルーティングを知らない**
✅ **責務が明確で、テストしやすい**

この分離により、**保守性が高く、拡張しやすいアーキテクチャ**が実現できます！
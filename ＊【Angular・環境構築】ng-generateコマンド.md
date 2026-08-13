[Angular目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# ClaudeCodeで生成した結果をまとめる

Angular CLIの`ng generate`（省略形: `ng g`）でよく使うコマンドを紹介します。

## 基本構文

```bash
ng generate <schematic> <name> [options]
# または省略形
ng g <schematic> <name> [options]
```

## 🎯 最もよく使うコマンド

### 1. コンポーネント生成

```bash
# 基本形
ng g component pages/home

# 省略形（最も使う）
ng g c pages/home

# オプション付き
ng g c pages/home --standalone              # スタンドアロンコンポーネント（Angular 17推奨）
ng g c pages/home --skip-tests              # テストファイルを作らない
ng g c pages/home --inline-style            # CSSを別ファイルにしない
ng g c pages/home --inline-template         # HTMLを別ファイルにしない
ng g c pages/home --flat                    # フォルダを作らない
ng g c pages/home --dry-run                 # 実行せずプレビュー（重要！）
```

生成されるファイル:
```
pages/home/
├── home.component.ts
├── home.component.html
├── home.component.css
└── home.component.spec.ts
```

### 2. サービス生成

```bash
# 基本形
ng g service services/auth

# 省略形
ng g s services/auth

# オプション付き
ng g s services/auth --skip-tests
```

生成されるファイル:
```
services/
├── auth.service.ts
└── auth.service.spec.ts
```

### 3. モジュール生成（Angular 16以前）

```bash
ng g module features/users
ng g m features/users                       # 省略形
ng g m features/users --routing             # ルーティングモジュールも生成
```

### 4. ガード生成

```bash
# 基本形
ng g guard guards/auth

# 実行すると、どのガードタイプを使うか聞かれる
? Which type of guard would you like to create?
  ❯ CanActivate      # ルートに入る前
    CanActivateChild # 子ルートに入る前
    CanDeactivate    # ルートから出る前
    CanMatch         # 遅延ロード前
```

生成されるファイル:
```
guards/
├── auth.guard.ts
└── auth.guard.spec.ts
```

### 5. インターセプター生成

```bash
ng g interceptor interceptors/auth
ng g interceptor interceptors/error-handler
```

### 6. パイプ生成

```bash
ng g pipe pipes/date-format
ng g p pipes/date-format                    # 省略形
```

使用例:
```typescript
// date-format.pipe.ts
@Pipe({ name: 'dateFormat' })
export class DateFormatPipe implements PipeTransform {
  transform(value: string): string {
    // 実装
  }
}
```

### 7. ディレクティブ生成

```bash
ng g directive directives/tooltip
ng g d directives/tooltip                   # 省略形
```

### 8. インターフェース生成

```bash
ng g interface models/user
ng g interface models/user --type=model     # user.model.ts として生成
```

生成されるファイル:
```typescript
// user.ts
export interface User {
}
```

### 9. Enum生成

```bash
ng g enum enums/user-role
```

### 10. クラス生成

```bash
ng g class models/user
ng g class models/user --type=model         # user.model.ts として生成
ng g class models/user --skip-tests
```

## 🚀 実践的な使い方

### パターン1: 機能単位で一気に生成

```bash
# users機能を作る例
ng g c features/users/users --standalone
ng g c features/users/pages/user-list --standalone
ng g c features/users/pages/user-detail --standalone
ng g c features/users/components/user-form --standalone
ng g s features/users/services/user
ng g interface features/users/models/user --type=interface
```

### パターン2: 階層構造で生成

```bash
# core配下にサービスを配置
ng g s core/services/auth
ng g s core/services/api

# shared配下に共通コンポーネント
ng g c shared/components/loading-spinner --standalone
ng g c shared/components/error-message --standalone
```

### パターン3: dry-runで確認してから実行

```bash
# まずプレビュー（ファイルは作られない）
ng g c pages/dashboard --dry-run

# 問題なければ本実行
ng g c pages/dashboard
```

## 📋 よく使うオプション一覧

| オプション | 省略形 | 説明 | 例 |
|-----------|--------|------|-----|
| --standalone | - | スタンドアロンコンポーネント | `ng g c home --standalone` |
| --skip-tests | - | テストファイルを生成しない | `ng g c home --skip-tests` |
| --dry-run | -d | 実行せずプレビュー | `ng g c home --dry-run` |
| --flat | - | フォルダを作らない | `ng g c home --flat` |
| --inline-style | -s | CSSを別ファイルにしない | `ng g c home -s` |
| --inline-template | -t | HTMLを別ファイルにしない | `ng g c home -t` |
| --module | -m | 特定のモジュールに追加 | `ng g c home -m app` |
| --export | - | モジュールからエクスポート | `ng g c home --export` |

## 🎨 組み合わせ例

### よく使う組み合わせ

```bash
# 1. テストなし、スタンドアロン
ng g c pages/home --standalone --skip-tests

# 2. シンプルなコンポーネント（HTML/CSS別ファイル不要）
ng g c components/button --standalone -s -t --skip-tests

# 3. フラットなサービス（フォルダ作らない）
ng g s auth --flat --skip-tests

# 4. プレビューしてから実行
ng g c pages/dashboard --standalone --dry-run
ng g c pages/dashboard --standalone
```

## 📝 便利なエイリアス設定

`.bashrc` や `.zshrc` に追加すると便利:

```bash
# よく使うコマンドのエイリアス
alias ngc='ng g c --standalone --skip-tests'
alias ngs='ng g s --skip-tests'
alias ngi='ng g interface --type=interface'
alias ngd='ng g --dry-run'
```

使用例:
```bash
ngc pages/home           # ng g c pages/home --standalone --skip-tests
ngs services/auth        # ng g s services/auth --skip-tests
```

## 🔍 全コマンド一覧を確認

```bash
# すべての生成可能なスキーマを表示
ng g --help

# 特定のスキーマのオプションを確認
ng g component --help
ng g service --help
```

## まとめ: 最もよく使う5つ

1. `ng g c` - コンポーネント生成（最頻出）
2. `ng g s` - サービス生成
3. `ng g interface` - インターフェース生成
4. `ng g guard` - ガード生成
5. `ng g pipe` - パイプ生成

これらを覚えておけば、Angular開発の大部分をカバーできます！

[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

## ログイン画面による認証

AppService→「設定」→「認証」を開くとIDプロバイダーの項目がある。ここをMicrosoftと設定するとMicrosoftのログイン画面を使用できる<br>

- その右側に表示されている「アプリ（クライアント）ID」とは何？？
  - 各組織で発行された、そのアプリのためだけに作成されたID
  - テナントIDの方は、アプリごとではなく組織そのもののIDのこと（Bicepで出てくるtenantIdとは別なので注意）

- 「認証の設定」の右側の「編集」ボタンで詳細の設定が見れる
  - FEは302でログイン画面にリダイレクトさせる（Webサイトに推奨）
    - ここで設定してあることにより、「アプリのドメイン」にアクセスすると、Microsoftのログイン画面に遷移する
    - →ログインするとCookieにトークンが入り、ユーザー名等を取得できるようになる
    - FEの開発者ツールのCookieのトークンを削除した場合
      - 画面をリロードすると、「アプリのドメイン」へのアクセス判定となり、ログイン画面に遷移
      - FE内で別の画面に遷移すると、「アプリのドメイン内での遷移」であり、すでにCookieのトークンは関係なしにFEにユーザー情報が保持されているため普通に遷移できる
  - BEは認証されていないものであったらリダイレクトではなくエラーを返せばいいので401を返す（APIならこれ推奨）

### その他のIDプロバイダーと実用的な選び方

シーン | おすすめ
-- | --
社内システム | Microsoft Entra ID 一択
個人開発・技術系 | GitHub が手軽
一般向けサービス | Google + Apple（カバー率が高い）
既存の認証基盤がある | OpenID Connect で接続

※複数プロバイダーの併用も可能（下記のように複数を同時に設定して、ユーザーに選ばせることもできます。）
```
ログイン画面
  ├── Microsoftでログイン
  ├── Googleでログイン
  └── GitHubでログイン
```

### ログアウト機能含むその他の提供される機能

App Service の認証（EasyAuth）を有効にすると、以下のエンドポイントが<strong>自動的に</strong>用意されます：

エンドポイント | 役割
-- | --
/.auth/login/`<provider>` | ログイン開始
/.auth/me | ログイン中のユーザー情報を返す
/.auth/logout | ログアウト
/.auth/refresh | トークンのリフレッシュ

`/.auth/logout`にアクセスすると何が起こるか

```
1. ブラウザが /.auth/logout にリクエスト
    ↓
2. App Service が認証セッション（トークンCookie）を破棄
    ↓
3. 認証プロバイダー（Google / Entra ID）のログアウトURLにリダイレクト
    ↓
4. プロバイダー側のセッションも破棄
    ↓
5. ログアウト完了 → アプリのトップページに戻る
```
- ポイント
  - 自分でログアウトAPIを作る必要はない（App Service が全て処理する）
  - Cookie ベースのセッションが削除されるので、再度アクセスすると認証画面に戻る
  - `/.auth/me`と同様、Angular アプリのコードではなくApp Service のインフラ層が処理する

つまりフロントエンドは`window.location.href = '/.auth/logout'`でリダイレクトするだけで、ログアウト処理は App Service が全てやってくれます。

## IDプロバイダー①：Google認証と②：Entra ID認証の併用

現在のBicepでは、Google認証のみが設定されている。
ここでは、Google認証に加えてEntra ID（Microsoft）認証も有効にし、ログイン時にユーザーがどちらかを選択できるようにする。

```
ログイン画面
  ├── Googleでログイン
  └── Microsoftでログイン（Entra ID）
```

---

## IDプロバイダー①：Google認証

```
ユーザー
  → FE (Web App) にアクセス
  → 未ログインなら Google ログイン画面にリダイレクト
  → Google アカウントでログイン
  → FE に戻る（認証済み）
```

### 必要なもの

| 必要なもの | 取得元 | 料金 |
|-----------|--------|------|
| Google クライアントID | Google Cloud Console | 無料 |
| Google クライアントシークレット | Google Cloud Console | 無料 |
| App Service (Free F1) | Azure | 無料 |

---

### Step 1: Google Cloud Console で OAuth クライアントIDを作成

#### 1-1. Google Cloud Console にアクセス

- [Google Cloud Console](https://console.cloud.google.com/) にGoogleアカウントでログイン

#### 1-2. プロジェクトを作成

1. 画面上部のプロジェクト選択 → **「新しいプロジェクト」**
2. プロジェクト名を入力（例: `mono-project-dev`）
3. **「作成」** をクリック

#### 1-3. OAuth 同意画面を設定

1. 左メニュー → **「APIとサービス」** → **「OAuth 同意画面」**
2. User Type: **「外部」** を選択（Googleアカウントを持つ全ユーザーが対象）
3. 以下を入力:

| 項目 | 値 |
|------|-----|
| アプリ名 | 任意（例: `Mono Project`） |
| ユーザーサポートメール | 自分のメールアドレス |
| デベロッパーの連絡先情報 | 自分のメールアドレス |

4. スコープ: デフォルトのまま（email, profile, openid）
5. **「保存して次へ」**

#### 1-4. 認証情報（クライアントID）を作成

1. 左メニュー → **「APIとサービス」** → **「認証情報」**
2. **「認証情報を作成」** → **「OAuthクライアントID」**
3. 以下を入力:

| 項目 | 値 |
|------|-----|
| アプリケーションの種類 | **ウェブアプリケーション** |
| 名前 | 任意（例: `Mono Project Dev`） |
| 承認済みリダイレクトURI | `https://<WebApp名>.azurewebsites.net/.auth/login/google/callback` |

> **リダイレクトURI の例:**
> `https://app-bicep-lesson-dev-fe-hogehoge-20260314.azurewebsites.net/.auth/login/google/callback`
> ※ WebApp名は `dev.bicepparam` の `webAppNameFrontend` の値に合わせる

※もしWebAppの名前を変更した場合は、リダイレクトで設定したURLを修正して「保存」をする必要がある

4. **「作成」** をクリック
5. 表示される **クライアントID** と **クライアントシークレット** をメモする

> **重要:** クライアントシークレットはこの画面でしか表示されない場合があるため、必ず控えておく

---

### Step 2: Bicep を修正

#### 2-1. web-app.bicep に Google 認証パラメータを追加

`infrastructure/bicep/modules/web-app.bicep` に以下のパラメータを追加:

```bicep
// デフォルト値をfalseにする設定
@description('Google認証を有効にするか')
param enableGoogleAuth bool = false

@description('Google OAuth クライアントID')
param googleClientId string = ''

@secure()
@description('Google OAuth クライアントシークレット')
param googleClientSecret string = ''
```

`infrastructure/bicep/modules/web-app.bicep` に以下のGoogle認証設定を追加:

```bicep
// Google認証設定（enableGoogleAuth が true の場合のみ作成）
resource authSettings 'Microsoft.Web/sites/config@2023-12-01' = if (enableGoogleAuth) {
  parent: webApp
  name: 'authsettingsV2'
  properties: {
    globalValidation: {
      requireAuthentication: true
      unauthenticatedClientAction: 'RedirectToLoginPage'
      redirectToProvider: 'google'
    }
    identityProviders: {
      google: {
        enabled: true
        registration: {
          clientId: googleClientId
          clientSecretSettingName: 'GOOGLE_CLIENT_SECRET'
        }
        validation: {
          allowedAudiences: [
            googleClientId
          ]
        }
      }
    }
    login: {
      tokenStore: {
        enabled: true
      }
    }
  }
}

// クライアントシークレットをアプリ設定に格納
resource appSettings 'Microsoft.Web/sites/config@2023-12-01' = if (enableGoogleAuth) {
  parent: webApp
  name: 'appsettings'
  properties: {
    GOOGLE_CLIENT_SECRET: googleClientSecret
  }
}
```

#### 2-2. main.bicep に Google 認証パラメータを追加

`infrastructure/bicep/main.bicep` に以下のパラメータを追加:

```bicep
@description('Google OAuth クライアントID')
param googleClientId string = ''
// ↑ Google Cloud Console で取得したクライアントID

@secure()
@description('Google OAuth クライアントシークレット')
param googleClientSecret string = ''
// ↑ Google認証のシークレットをデプロイ時にコマンドラインで渡す（コードに含めない）
```

FE用モジュール呼び出しに認証パラメータを追加:

```bicep
// FE用 Web App を作成するモジュールを呼び出し（Google認証付き）
module webAppFrontend 'modules/web-app.bicep' = {
  name: 'webAppFrontendDeployment'
  params: {
    ~~ 
    その他パラメータ
    ~~
    enableGoogleAuth: true // Google認証を有効にする
    googleClientId: googleClientId // Google認証パラメータから渡す（誰のアプリか、を識別するだけなので設定ファイルに書き込んでよい）
    googleClientSecret: googleClientSecret // Google認証パラメータから渡す（secure() でマスクされる。暗証番号のようなものなので設定ファイルに書き込まない）
  }
}
```

> BE用の `webAppBackend` は変更不要（`enableGoogleAuth` のデフォルトが `false` のため）

#### 2-3. dev.bicepparam にクライアントIDを追加

`infrastructure/bicep/environments/dev.bicepparam` に追加:

```
param googleClientId = '<Step 1 で取得したクライアントID>'
```

> **クライアントシークレットは bicepparam に書かない。**
> デプロイ時にコマンドラインで渡す（次のステップ参照）

---

### Step 3: デプロイ

```bash
// 事前にプレビュー
az deployment group create \
  --resource-group <リソースグループ名> \
  --template-file infrastructure/bicep/main.bicep \
  --parameters infrastructure/bicep/environments/dev.bicepparam \
  --parameters googleClientSecret='<クライアントシークレット>' \
  --what-if

// デプロイ
az deployment group create \
  --resource-group <リソースグループ名> \
  --template-file infrastructure/bicep/main.bicep \
  --parameters infrastructure/bicep/environments/dev.bicepparam \
  --parameters googleClientSecret='<Step 1 で取得したクライアントシークレット>'
```

> `@secure()` を付けたパラメータはコマンドラインで渡すことで、コードに秘密情報を含めずにデプロイできる

---

### Step 4: 動作確認

1. デプロイ完了後、FE の URL にアクセス:
   ```
   https://<webAppNameFrontend>.azurewebsites.net
   ```
2. Google のログイン画面にリダイレクトされる
3. Google アカウントでログイン
4. アプリに戻り、認証済みの状態でアクセスできる

#### 認証情報の確認

ログイン後、以下のエンドポイントで認証情報を確認できる:

```
https://<webAppNameFrontend>.azurewebsites.net/.auth/me
```

レスポンス例:
```json
{
  "clientPrincipal": {
    "identityProvider": "google",
    "userId": "1234567890",
    "userDetails": "user@gmail.com",
    "userRoles": ["authenticated", "anonymous"]
  }
}
```

---

### トラブルシューティング

| 症状 | 原因と対処 |
|------|-----------|
| リダイレクトURIエラー | Google Cloud Console のリダイレクトURIが Web App の URL と一致していない。末尾の `/.auth/login/google/callback` を含めて正確に設定する |
| 403 Forbidden | OAuth 同意画面が「テスト」モードのままで、テストユーザーに追加されていない。同意画面でユーザーを追加するか「公開」に変更する |
| ログイン後に白い画面 | Web App 自体にアプリがデプロイされていない。認証設定とは別にアプリのデプロイが必要 |
| クライアントシークレットが無効 | シークレットの有効期限が切れている。Google Cloud Console で再作成する |

---

### 補足: セキュリティに関する注意

- **クライアントシークレットは Git にコミットしない**（`dev.bicepparam` に直接書かない）
- 本番運用では **Azure Key Vault** にシークレットを格納し、Key Vault参照で取得するのが望ましい
- OAuth 同意画面を「公開」にすると誰でもログインできるようになるため、必要に応じてアクセス制限を検討する

- 設定ファイルにシークレットを書かなくても、パイプラインのコードに書き込んだらセキュリティ対策で意味がなくなる
  - パイプラインではシークレットをコード外に保管し、実行時に注入する仕組みを使います。

```
× パイプラインYAMLに直接書く（コードに書くのと同じ）
  --parameters googleClientSecret='GOCSPX-xxxxx'

○ CI/CDの「シークレット変数」機能を使う
  --parameters googleClientSecret=$(GOOGLE_CLIENT_SECRET)
                                   ↑ 実行時にCI/CD側から注入される
```

各CI/CDサービスのシークレット管理
サービス | 設定場所 | コードに含まれるか
-- | -- | --
GitHub Actions | Settings → Secrets and variables → Actions | No
Azure DevOps | Pipelines → Library → Variable groups | No
Azure Key Vault | Azure Portal → Key Vault → シークレット | No

---

## IDプロバイダー②：Entra ID（Microsoft）認証

```
ユーザー
  → FE (Web App) にアクセス
  → 未ログインならプロバイダー選択画面を表示
  → 「Microsoftでログイン」を選択
  → Microsoft のログイン画面にリダイレクト
  → Microsoft アカウント（組織アカウント等）でログイン
  → FE に戻る（認証済み）
```

### 必要なもの

| 必要なもの | 取得元 | 料金 |
|-----------|--------|------|
| Entra ID アプリケーション（クライアント）ID | Azure Portal（Microsoft Entra ID） | 無料 |
| Entra ID クライアントシークレット | Azure Portal（Microsoft Entra ID） | 無料 |
| テナントID | Azure Portal（Microsoft Entra ID） | 無料 |
| App Service (Free F1) | Azure | 無料 |

---

### Step 1: Azure Portal で Entra ID アプリを登録

#### 1-1. Azure Portal にアクセス

- [Azure Portal](https://portal.azure.com/) にログイン

#### 1-2. アプリの登録を作成

1. 左メニューまたは検索バー → **「Microsoft Entra ID」**
2. 左メニュー → **「アプリの登録」** → **「新規登録」**
3. 以下を入力:

| 項目 | 値 |
|------|-----|
| 名前 | 任意（例: `Mono Project Dev`） |
| サポートされているアカウントの種類 | **この組織ディレクトリのみに含まれるアカウント**（シングルテナント） |
| リダイレクトURI | **Web** / `https://<WebApp名>.azurewebsites.net/.auth/login/aad/callback` |

> **リダイレクトURI の例:**
> `https://app-bicep-lesson-dev-fe-hogehoge-20260314.azurewebsites.net/.auth/login/aad/callback`
> ※ WebApp名は `dev.bicepparam` の `webAppNameFrontend` の値に合わせる
> ※ Google認証のコールバックパスは `/google/callback` だが、Entra ID は **`/aad/callback`** であることに注意

4. **「登録」** をクリック
5. 表示される **アプリケーション（クライアント）ID** と **ディレクトリ（テナント）ID** をメモする

#### 1-3. クライアントシークレットを作成

1. 登録したアプリの画面 → 左メニュー → **「証明書とシークレット」**
2. **「新しいクライアントシークレット」** をクリック
3. 説明と有効期限を設定し、**「追加」**
4. 表示される **「値」** をメモする（シークレットの値。一度しか表示されない）

> **重要:** 「シークレットID」ではなく **「値」** の方をメモすること。画面を離れると二度と表示されない

#### 1-4. 「IDトークン」の発行

1. 「Microsoft EntraID」→「管理」→「アプリの登録」を選択
2. 「ディレクトリ内のすべてのアプリケーションを表示」を必要に応じて選択
3. 自分で登録済みのアプリを選択
4. サイドバーから「管理」→「Authentication（Preview）」を選択
5. 「設定」タブに切り替える
6. 「IDトークン（暗黙的およびハイブリッドフローに使用）」にチェックを入れて、「保存」を押下する

---

### Step 2: Bicep を修正

#### 2-1. web-app.bicep に Entra ID 認証パラメータを追加

`infrastructure/bicep/modules/web-app.bicep` に以下のパラメータを追加:

```bicep
@description('Entra ID認証を有効にするか')
param enableEntraIdAuth bool = false

@description('Entra ID アプリケーション（クライアント）ID')
param entraIdClientId string = ''

@secure()
@description('Entra ID クライアントシークレット')
param entraIdClientSecret string = ''

@description('Entra ID テナントID')
param entraIdTenantId string = ''
```

#### 2-2. web-app.bicep の認証設定を修正（Google + Entra ID 併用）

既存の `authSettings` リソースを修正して、Google と Entra ID の両方に対応させる。
条件分岐を `enableGoogleAuth || enableEntraIdAuth` に変更し、`identityProviders` に `azureActiveDirectory` を追加する。

```bicep
// 認証設定（enableGoogleAuth または enableEntraIdAuth が true の場合のみ作成）
resource authSettings 'Microsoft.Web/sites/config@2023-12-01' = if (enableGoogleAuth || enableEntraIdAuth) {
  parent: webApp
  name: 'authsettingsV2'
  properties: {
    globalValidation: {
      requireAuthentication: true
      unauthenticatedClientAction: 'RedirectToLoginPage'
      // ↑ 未認証ユーザーをログインページにリダイレクトする
    }
    identityProviders: {
      // Google認証（enableGoogleAuth が true の場合）
      google: enableGoogleAuth
        ? {
            enabled: true
            registration: {
              clientId: googleClientId
              clientSecretSettingName: 'GOOGLE_CLIENT_SECRET'
            }
            validation: {
              allowedAudiences: [
                googleClientId
              ]
            }
          }
        : null
      // Entra ID認証（enableEntraIdAuth が true の場合）
      azureActiveDirectory: enableEntraIdAuth
        ? {
            enabled: true
            registration: {
              openIdIssuer: '${environment().authentication.loginEndpoint}${entraIdTenantId}/v2.0'
              clientId: entraIdClientId
              clientSecretSettingName: 'ENTRA_ID_CLIENT_SECRET'
            }
            validation: {
              allowedAudiences: [
                entraIdClientId
              ]
            }
          }
        : null
    }
    login: {
      tokenStore: {
        enabled: true
      }
    }
  }
}
```

**変更のポイント:**

| 変更箇所 | 変更前（Google単独） | 変更後（Google + Entra ID） |
|----------|--------------------|-----------------------------|
| 条件 | `enableGoogleAuth` | `enableGoogleAuth \|\| enableEntraIdAuth` |
| `redirectToProvider` | `'google'` | 削除（選択画面を表示させるため） |
| `identityProviders` | `google` のみ | `google` + `azureActiveDirectory` を追加 |
| 各プロバイダー | 常に設定 | 三項演算子で有効/無効を切り替え |

#### 2-3. web-app.bicep の appSettings を修正

既存の `appSettings` リソースを修正して、Entra ID のシークレットも格納する:

```bicep
// クライアントシークレットをアプリ設定に格納
resource appSettings 'Microsoft.Web/sites/config@2023-12-01' = if (enableGoogleAuth || enableEntraIdAuth) {
  parent: webApp
  name: 'appsettings'
  properties: {
    ...(enableGoogleAuth ? { GOOGLE_CLIENT_SECRET: googleClientSecret } : {})
    ...(enableEntraIdAuth ? { ENTRA_ID_CLIENT_SECRET: entraIdClientSecret } : {})
  }
}
```

> ※ Bicep ではスプレッド構文 `...()` が使えないため、実際には以下のように union() 関数を使う:

```bicep
resource appSettings 'Microsoft.Web/sites/config@2023-12-01' = if (enableGoogleAuth || enableEntraIdAuth) {
  parent: webApp
  name: 'appsettings'
  properties: union(
    enableGoogleAuth ? { GOOGLE_CLIENT_SECRET: googleClientSecret } : {},
    enableEntraIdAuth ? { ENTRA_ID_CLIENT_SECRET: entraIdClientSecret } : {}
  )
}
```

#### 2-4. main.bicep に Entra ID 認証パラメータを追加

`infrastructure/bicep/main.bicep` に以下のパラメータを追加:

```bicep
@description('Entra ID アプリケーション（クライアント）ID')
param entraIdClientId string = ''
// ↑ Azure Portal のアプリの登録で取得したクライアントID

@secure()
@description('Entra ID クライアントシークレット')
param entraIdClientSecret string = ''
// ↑ Entra ID のシークレットをデプロイ時にコマンドラインで渡す（コードに含めない）

@description('Entra ID テナントID')
param entraIdTenantId string = ''
// ↑ Azure Portal の Microsoft Entra ID の概要画面で確認できるテナントID
```

FE用モジュール呼び出しに認証パラメータを追加:

```bicep
// FE用 Web App を作成するモジュールを呼び出し（Google認証 + Entra ID認証付き）
module webAppFrontend 'modules/web-app.bicep' = {
  name: 'webAppFrontendDeployment'
  params: {
    ~~
    その他パラメータ
    ~~
    enableGoogleAuth: true
    googleClientId: googleClientId
    googleClientSecret: googleClientSecret
    enableEntraIdAuth: true               // Entra ID認証を有効にする
    entraIdClientId: entraIdClientId      // Entra IDのクライアントID
    entraIdClientSecret: entraIdClientSecret // Entra IDのシークレット（secure()でマスク）
    entraIdTenantId: entraIdTenantId      // Entra IDのテナントID
  }
}
```

> BE用の `webAppBackend` は変更不要（`enableEntraIdAuth` のデフォルトも `false` のため）

#### 2-5. dev.bicepparam にクライアントIDとテナントIDを追加

`infrastructure/bicep/environments/dev.bicepparam` に追加:

```
param entraIdClientId = '<Step 1 で取得したアプリケーション（クライアント）ID>'
param entraIdTenantId = '<Step 1 で取得したディレクトリ（テナント）ID>'
```

> **クライアントシークレットは bicepparam に書かない。**
> デプロイ時にコマンドラインで渡す（次のステップ参照）

---

### Step 3: デプロイ

```bash
// 事前にプレビュー
az deployment group create \
  --resource-group <リソースグループ名> \
  --template-file infrastructure/bicep/main.bicep \
  --parameters infrastructure/bicep/environments/dev.bicepparam \
  --parameters googleClientSecret='<Googleクライアントシークレット>' \
  --parameters entraIdClientSecret='<Entra IDクライアントシークレット>' \
  --what-if

// デプロイ
az deployment group create \
  --resource-group <リソースグループ名> \
  --template-file infrastructure/bicep/main.bicep \
  --parameters infrastructure/bicep/environments/dev.bicepparam \
  --parameters googleClientSecret='<Googleクライアントシークレット>' \
  --parameters entraIdClientSecret='<Entra IDクライアントシークレット>'
```

> Google と Entra ID の両方のシークレットをコマンドラインで渡す

---

### Step 4: 動作確認

1. デプロイ完了後、FE の URL にアクセス:
   ```
   https://<webAppNameFrontend>.azurewebsites.net
   ```
2. プロバイダー選択画面が表示される（Google / Microsoft）
3. **「Microsoftでログイン」** を選択
4. Microsoft のログイン画面にリダイレクトされる
5. Microsoft アカウント（組織アカウント）でログイン
6. アプリに戻り、認証済みの状態でアクセスできる

#### 認証情報の確認

ログイン後、以下のエンドポイントで認証情報を確認できる:

```
https://<webAppNameFrontend>.azurewebsites.net/.auth/me
```

Entra ID でログインした場合のレスポンス例:
```json
{
  "clientPrincipal": {
    "identityProvider": "aad",
    "userId": "abcdef12-3456-7890-abcd-ef1234567890",
    "userDetails": "user@example.onmicrosoft.com",
    "userRoles": ["authenticated", "anonymous"]
  }
}
```

> `identityProvider` が `"aad"` になっていれば Entra ID 認証が正常に動作している。
> Google でログインした場合は `"google"` と表示される。

#### 各プロバイダーの直接ログインURL

プロバイダー選択画面を経由せず、直接特定のプロバイダーでログインさせたい場合:

| プロバイダー | 直接ログインURL |
|-------------|----------------|
| Google | `https://<WebApp名>.azurewebsites.net/.auth/login/google` |
| Entra ID | `https://<WebApp名>.azurewebsites.net/.auth/login/aad` |

> FE側のコードでログインボタンを作り、それぞれのURLにリダイレクトさせることも可能

---

### トラブルシューティング

| 症状 | 原因と対処 |
|------|-----------|
| リダイレクトURIエラー | Azure Portal のアプリの登録でリダイレクトURIが Web App の URL と一致していない。末尾の `/.auth/login/aad/callback` を含めて正確に設定する |
| AADSTS50011 エラー | リダイレクトURIの不一致。アプリの登録 → 認証 → リダイレクトURI を確認する |
| AADSTS700016 エラー | テナントIDまたはクライアントIDが間違っている。`openIdIssuer` のテナントIDを確認する |
| 組織外のユーザーがログインできない | アプリ登録時に「この組織ディレクトリのみ」を選択した場合、同一テナントのユーザーしかログインできない。必要に応じて「任意の組織ディレクトリ内のアカウント」に変更する |
| プロバイダー選択画面が表示されない | `redirectToProvider` が設定されている可能性がある。複数プロバイダーの場合は `redirectToProvider` を削除する |
| シークレットの有効期限切れ | Entra ID のシークレットにはデフォルトで有効期限（6ヶ月、12ヶ月、24ヶ月）がある。期限切れの場合は Azure Portal で再作成する |

---

### 補足: Google認証とEntra ID認証の比較

| 項目 | Google認証 | Entra ID認証 |
|------|-----------|-------------|
| 設定場所 | Google Cloud Console | Azure Portal（Microsoft Entra ID） |
| コールバックパス | `/.auth/login/google/callback` | `/.auth/login/aad/callback` |
| identityProvider名 | `google` | `azureActiveDirectory` |
| `.auth/me` の identityProvider | `"google"` | `"aad"` |
| シークレット格納先の設定名 | `clientSecretSettingName` | `clientSecretSettingName` |
| 発行者URL (issuer) | 不要（Googleが自動解決） | `https://sts.windows.net/{テナントID}/v1.0` |
| ユースケース | 一般向けサービス | 社内システム、組織内ユーザー |

### 補足: セキュリティに関する注意（Google認証と共通）

- **クライアントシークレットは Git にコミットしない**（`dev.bicepparam` に直接書かない）
- 本番運用では **Azure Key Vault** にシークレットを格納し、Key Vault参照で取得するのが望ましい
- Entra ID のシークレットには有効期限があるため、期限管理を行うこと
- 組織外のユーザーにアクセスさせたくない場合は「シングルテナント」設定を維持する
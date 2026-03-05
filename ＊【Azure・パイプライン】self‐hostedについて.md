[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# Azure DevOps Self-hosted Agent ガイド
DevOpsのパイプラインを実行する環境を自分で用意する場合に必要。  
- 本番運用ではVM等の常時起動マシンが一般的であるが、検証・学習目的ならローカルPCでもできる。  
- フローは、Azure DevOpsからジョブを受け取り、その後設定された処理を実行するというもの（DBへのmigration、FE・BEのデプロイ、など）。
- MS-hostedではIPが勝手に変わるなどしてアクセス制限設定がしづらい。self-hostedであればVMに対してIPを割り当てられるためネットワークでのアクセス制御がしやすい。
  - 社内システムなどでは一般的にself-hosted
  - 逆に、FEやBEのテスト実行などはIP制御が必要ないので、管理が楽なMS-hostedが利用される

## Self-hosted Agent とは

Azure DevOps Pipelinesのビルド/テストを実行するマシン（エージェント）のうち、**自分たちで用意・管理するもの**をSelf-hosted Agentと呼ぶ。

### Microsoft-hosted との比較

| | Microsoft-hosted | Self-hosted |
|---|---|---|
| 管理者 | Microsoft | 自分たち |
| マシン | Microsoftのクラウド上VM | 自社サーバーやVM（Azure VM含む） |
| メンテナンス | 自動（毎回クリーンな環境） | 手動（ディスク管理等が必要） |
| コスト | 並列ジョブ数で課金 | マシン費用のみ |

> **補足**: Azure Portal上でVMを作成した場合でも、自分でエージェントソフトをインストール・管理している時点でSelf-hostedとなる。

> **補足**: 「Self-hosted」はAzure DevOps固有の用語ではなく、CI/CD全般で使われる一般的な用語。GitHub Actionsでは「Self-hosted runner」、GitLab CIでは「Self-managed runner」と呼ばれる。

---

## セットアップ手順

Self-hosted Agentは以下の3ステップで構築される（Linux想定）。

### Step 1: エージェントのダウンロード・展開

Azure DevOps → Organization Settings → Agent pools → Default → New agent

ここから必要なOS別の圧縮ファイルをダウンロード。

```bash
// 作業ディレクトリの作成
mkdir ~/azagent && cd ~/azagent
// azagent配下にダウンロードしたファイルを手動で配置
～手動～
// 解凍（バージョンはダウンロードしたファイルに合わせる）
tar -xzf vsts-agent-linux-x64-<version>.tar.gz
```

### Step 2: Azure DevOpsへの登録

```bash
./config.sh --url https://dev.azure.com/<組織名> --pool <プール名> --agent <エージェント名>
```

パラメータ | 取得場所 |
-- | -- |
<組織名> | Azure DevOpsのURL。https://dev.azure.com/XXXXX のXXXXX部分 |
<プール名> | Azure DevOps → Organization Settings → Agent pools で作成したものを選択 |
<エージェント名> | 自分で自由に命名。どのマシンか分かる名前にする |

コマンドを実行すると対話形式で設定が開始される。
```
１．TFVC（Team Foundation Version Control）ライセンスの同意確認（Yで進めてよい）
２．PATの認証方式の選択（そのままEnterでよい（デフォルト））
３．DevOps⇒ユーザーアイコン⇒Personal access tokens⇒New Tokens⇒Agent PoolsでRead & manageにチェック⇒Create⇒作成されたtokenを張り付ける
４．ワークフォルダのパス指定（そのままEnterでデフォルトの_workが使われる）
```

対話形式でPAT（Personal Access Token）を入力することで、指定したAzure DevOps組織・エージェントプールにこのマシンが登録される。

### Step 3: サービスとして登録

```bash
sudo ./svc.sh install
sudo ./svc.sh start
```

systemdサービスとして登録し、VM起動時にエージェントが自動実行されるようにする。

### サービス管理コマンド

```bash
sudo ./svc.sh start    # 起動
sudo ./svc.sh stop     # 停止
sudo ./svc.sh status   # 状態確認
```

---

## ディレクトリ構成

### エージェントルート (`~/azagent/`)

```
~/azagent/
├── .agent                              # エージェント名、プール名、組織の情報
├── .credentials                        # 認証方式の設定（OAuth等）
├── .credentials_rsaparams              # RSA鍵ペア（Azure DevOpsとの認証に使用）
├── .env                                # 環境変数の設定
├── .path                               # PATH環境変数の保存
├── .service                            # systemdサービス名の記録
├── _diag/                              # エージェントの診断ログ（トラブルシューティング用）
├── _work/                              # パイプライン実行時のワークスペース
├── bin/                                # エージェントの実行バイナリ（.NETランタイム含む）
├── config.sh                           # Azure DevOpsへの登録スクリプト
├── env.sh                              # 環境変数の読み込みスクリプト
├── externals/                          # Node.js等の外部ツール
├── license.html                        # ライセンス
├── run.sh                              # フォアグラウンドでエージェントを起動するスクリプト
├── run-docker.sh                       # Docker内での起動用スクリプト
├── runsvc.sh                           # サービスモードでの起動スクリプト（svc.sh installで生成）
├── svc.sh                              # サービスのinstall/start/stop/statusを管理するスクリプト
└── vsts-agent-linux-x64-*.tar.gz       # エージェント本体のアーカイブ
```

#### ファイルの生成タイミング

| タイミング | 生成されるファイル |
|---|---|
| tar展開時 | `bin/`, `externals/`, `config.sh`, `env.sh`, `run.sh`, `run-docker.sh`, `license.html` |
| `config.sh` 実行時 | `.agent`, `.credentials`, `.credentials_rsaparams`, `.env`, `.path` |
| `svc.sh install` 実行時 | `.service`, `runsvc.sh` |
| パイプライン実行時 | `_work/`, `_diag/` |

### ワークスペース (`_work/`)

```
_work/
├── 1/                      # パイプライン定義ごとのワークスペース（番号は自動採番）
│   └── s/                  #   ソースコード（source）
├── 2/
├── 3/
│   └── s/
│       ├── frontend/       #   フロントエンドプロジェクト
│       └── backend/        #   バックエンドプロジェクト
├── ...
├── SourceRootMapping/      # パイプライン定義と番号フォルダの対応表（JSON）
├── _tasks/                 # タスク（npm, Maven等）のバイナリキャッシュ
├── _temp/                  # ビルド中の一時ファイル置き場
└── _tool/                  # ツールインストーラーがDLしたランタイムのキャッシュ
```

- 各番号フォルダはパイプライン定義に1対1で対応する
- 欠番がある場合は過去に削除されたパイプライン
- どの番号がどのパイプラインかは `cat SourceRootMapping/*/SourceFolder.json` で確認可能

---

## ディスク管理

Self-hostedエージェントではディスク管理が自己責任となる。Microsoft-hostedのように毎回クリーンな環境が提供されないため、ビルド成果物やキャッシュが蓄積してディスクを圧迫する。

### 容量確認コマンド

```bash
# ディスク全体の使用状況
df -h /

# ワークスペースごとの使用量
du -sh ~/azagent/_work/* | sort -rh

# ビルド成果物の使用量
du -sh ~/azagent/_work/*/s/frontend/node_modules ~/azagent/_work/*/s/backend/target 2>/dev/null | sort -rh
```

### 容量不足時の対応

#### 即効策：ビルド成果物の削除

`node_modules` や `target/` は次回ビルド時に再生成されるため安全に削除できる。

```bash
# フロントエンドの依存関係キャッシュ
rm -rf ~/azagent/_work/*/s/frontend/node_modules

# バックエンドのビルド成果物
rm -rf ~/azagent/_work/*/s/backend/target
```

#### 根本策：VMディスクの拡張

パイプラインが複数ある場合、30GBでは不足しやすい。Azure PortalまたはBicepテンプレートでOSディスクを64GB以上に拡張することを推奨する。

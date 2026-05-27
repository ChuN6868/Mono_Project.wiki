# 概要

DevOpsでは「組織」と「プロジェクト」に分けて権限を管理する仕組みがある（階層は、組織＞プロジェクト）。<br>
それぞれで何を設定できて、どのように権限を付与するのかまとめる。

## 組織設定（Organization Settings）

### オーナーの設定

DevOpsでは組織に対してオーナーを１人だけ設定することができる。<br>
DevOpsにおいて、一番上の権限となる。

- オーナーの変更方法
  - 「Organization Settings」→「Overview」→「Change Owner」を選択
  - オーナーに設定したい人のメールアドレスを入力し、「change」を押下

### 組織の管理者への割り当て（Project Collection Administrators）

オーナーに次ぐ権限の設定方法<br>
オーナーになっている場合は自動でここにも登録されるはず。<br>
他には下記のようなグループがデフォルトで用意されている。

グループ名 | 説明
-- | --
Project Collection Administrators | 組織全体の最高権限。すべての操作が可能
Project Collection Build Administrators | ビルドリソースの管理権限
Project Collection Build Service Accounts | ビルドサービス用のサービスアカウント
Project Collection Proxy Service Accounts | プロキシサービス用
Project Collection Service Accounts | サービスアカウント用
Project Collection Test Service Accounts | テストサービス用
Project Collection Valid Users | 組織内の全有効ユーザー（自動管理）

- 設定方法
  - 「Organization Settings」→「Permissions」→「Project Collection Administrators」→「Members」を選択
  - 追加する場合は「Add」を押下し、削除する場合は「ユーザーの右側にある３点リーダー」から「Remove」を押下

- できること
  - 基本的に組織の設定に関する全ての操作が可能
    - どのようなチケットを使用するか（チケット、バグ、、、など）
    - イテレーションやバックログで何を表示させるか、など

要するに、組織の設定をちゃんと管理する人に割り当てる

### 組織のユーザーの追加・削除方法

EntraIDと紐づいて管理されているため、テナント外部のユーザーの追加はEntraIDのテナントで内部ユーザーであるアカウントで行う必要がある。<br>
⇒裏では、自動的にテナントに対して外部ユーザーをゲストユーザーとして追加する処理が行われているため。

- 設定方法
  - 「Organization Settings」→「Users」を選択
  - 追加する場合
    - 「Add users」を選択
    - ユーザーのメールアドレスを入力
    - Access levelを選択（Stakeholder / Basic）
      - Stakeholder
        - コストが0円で無限に追加してよい
        - リポジトリは見れないがそれ以外はできる（編集はできたっけ？）
      - Basic
        - 5$程度のコストがかかるので注意
        - 開発する人はこっちに設定
    - そのユーザーをどの「プロジェクト」に加えるかも設定できる
      - その場合はどの権限で加えるかも設定する（Contributors / Administrators）
  - 削除する場合
    - ユーザーの右端の３点リーダーを押下し、「Remove from organization」を押下
    - 組織から削除すると、その下の階層であるプロジェクトからも削除される
- 外部ユーザーを招待する際の注意点
  - DevOpsのデフォルトの設定では外部ユーザーを招待してもアクセスできない
  - サイドバーの「Security → Policies → User policies → External guest access」をOnにする

## プロジェクト設定（Project Settings）

プロジェクト側で設定する権限ロールは主に下記の２つ（Readersはあまり使われない）
- Project Contributors
- Project Administrators

※（注意点）DevOpsは安全設計のため、異なる二つの権限が与えられた場合は、低い方の権限で判定される。<br>
⇒ContributorsとAdministratorsが割り当てられると、Contributorsが採用される。

### Contributors

- 特徴
  - 基本的な開発に関する作業はすることができる
  - ただし、プロジェクトの設定変更に関する操作はできない
  - 一般的な開発者はこっち

### Administrators

- 特徴
  - Contributorsに加えて、プロジェクトの設定変更に関する作業が可能
  - プロジェクトの設定をきちんと管理できる人を設定する
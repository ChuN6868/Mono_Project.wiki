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
オーナーになっている場合は自動でここにも登録されるはず。

- 設定方法
  - 「Organization Settings」→「Permissions」→「Project Collection Administrators」→「Members」を選択
  - 追加する場合は「Add」を押下し、削除する場合は「ユーザーの右側にある３点リーダー」から「Remove」を押下

- できること
  - 基本的に組織の設定に関する全ての操作が可能
    - どのようなチケットを使用するか（チケット、バグ、、、など）
    - イテレーションやバックログで何を表示させるか、など

要するに、組織の設定をちゃんと管理する人に割り当てる

## プロジェクト設定（Project Settings）
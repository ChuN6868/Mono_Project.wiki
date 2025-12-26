# DevOpsやGitHubが持つ機能

## 直接mainブランチへのpush禁止
設定方法は不明だが、DevOps上で設定をすることができる。  
もしpushしてもエラーが出る。

## mainブランチの削除禁止
super userなどはmainブランチも消すことが出来てしまう。  
ただ、これはsuper userであっても消せないようにするのが望ましい。

## DevOpsでのブランチポリシー設定
1. DevOps左下の歯車アイコンをクリック
2. Repos > Repositories を選択
3. All Repositoriesから対象のリポジトリを選択
4. Policiesタブから「main」ブランチを選択
5. 下記項目にチェックを入れる（権限が必要）
    * Minimum number of reviewers
      * 最低限必要なレビュアーの数を「1」に設定
    * Prohibit the most recent pusher from approving their own changes
      * 自分のプルリクに対して、自己承認でマージすることを防ぐ
    * When new changes are pushed:（プルリクの途中で変更がプッシュされたときの挙動）
      * Reset all approval votes (does not reset votes to reject or wait)
        * 新しいコミットがプッシュされたら、全ての承認投票をリセットする（ただし却下や待機の投票はリセットしない）
    * Check for linked work items
      * Requiredに設定
    * Check for comment resolution
      * Requiredに設定

## DevOpsでのブランチセキュリティ設定
上記ブランチポリシー設定の右タブにある
<img width="1433" height="488" alt="image" src="https://github.com/user-attachments/assets/09035bd2-f66b-4541-9a45-7e14553b7374" />

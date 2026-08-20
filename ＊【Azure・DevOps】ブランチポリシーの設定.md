[DevOps目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1#devops)

---

# 概要

- mainブランチへの直プッシュを禁止して、mainブランチを保護するのが一般的に必要な設定である
- 今回はDevOpsでの設定方法だが、GitHubでも同じような設定があるはず

## 直接mainブランチへのpush禁止

もしmainブランチに直接pushしても、エラーが出るようにDevOps上で設定をすることができる。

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
<img width="700" height="240" alt="image" src="https://github.com/user-attachments/assets/09035bd2-f66b-4541-9a45-7e14553b7374" />

# 概要

## mainブランチを指定したコミット時点まで戻す方法

### 方法１：履歴ごと消して戻す

コミットが無かったものとして削除する方法

```
# 1. 戻したいコミットを確認
git log --oneline

# 2. 指定したコミットまで戻す（それ以降のコミットは消える）
git reset --hard <コミットハッシュ>

# 3. リモートに反映（force push が必要）
git push --force origin main
```

### 方法２：履歴は残して戻す

指定したコミットまでの変更を打ち消す新しいコミットを作る方法

```
# 指定したコミットまでの変更を打ち消す新しいコミットを作る
git revert --no-commit <戻したいコミットの次>..HEAD
git commit -m "Revert to <コミットハッシュ>"
git push origin main
```

※打ち消したいコミットが最新（HEAD）の場合は下記のようにする

```
git revert --no-commit <最新のコミット>
git commit -m "Revert: 【インフラ】ログアウト時の挙動を修正"
git push origin main
```

### 補足

```
git log --oneline の結果:

abc1234  ← 最新（壊れた状態）
def5678  ← その前
ghi9012  ← ★ここに戻したい
jkl3456  ← さらに前
```

- 方法1（reset） の場合:

`git reset --hard ghi9012   # ★戻したいコミット自体を指定`

- 方法2（revert） の場合:

`git revert --no-commit def5678..HEAD   # ★戻したいコミットの「次」からHEADまでを打ち消す`

revert では「打ち消したい範囲」を指定するため、ghi9012 ではなく def5678（その次のコミット）が起点になります。ghi9012..HEAD と書くと ghi9012 自体は含まれず、def5678 と abc1234 が打ち消されます。

### 違い

  | reset --hard | revert
-- | -- | --
履歴 | 消える | 残る（打ち消しコミットが追加）
force push | 必要 | 不要
チーム開発 | 他メンバーに影響あり | 安全

個人プロジェクトなら 方法1（reset） が簡単です。チーム開発なら 方法2（revert） が安全です。
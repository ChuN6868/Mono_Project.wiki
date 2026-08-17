[GitHub目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90GitHub%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# プロジェクトの作成
Gitでリポジトリを作成する場合で記述

1. Gitで新規リポジトリを作成する（一旦README.mdや.gitignore等は作成しない）
2. ローカルでリポジトリと同名のフォルダを作成する（例として、Mono_Project）
3. README.mdのファイルを作成し、差分のために下記の内容をファイル内に記述する
```code
# Mono_Project
```
4. Gitの画面で表示されている下記コマンドをMono_Projectのディレクトリで実行する
```cmd
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/ChuN6868/Mono_Project.git
git push -u origin main
```



# node.jsのインストール手順
直接、node.jsを入れるのではなくて、nvm（node version manager）を入れる
```
↓↓↓インストールは以下URLから↓↓↓
https://github.com/coreybutler/nvm-windows/releases

↓↓↓nvmが入ったか確認↓↓↓
nvm version

↓↓↓nvmでインストールされているnode一覧を表示↓↓↓
nvm ls

↓↓↓node.jsの22.14.0をインストール↓↓↓
nvm install 22.14.0

↓↓↓利用バージョンを22.14.0に設定↓↓↓
nvm use 22.14.0

↓↓↓Node.jsのバージョンを確認↓↓↓
node -v
```
※nodeのバージョン管理はnvm以外にはvoltaというものがあり、基本的にそちらが優秀
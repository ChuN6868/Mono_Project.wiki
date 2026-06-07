[VSCode目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90VSCode%E3%80%91%E7%9B%AE%E6%AC%A1)

# VSCodeで保存時に自動でフォーマッター実行

## 事前準備
必要な拡張機能は下記の通り  
<img width="895" height="180" alt="image" src="https://github.com/user-attachments/assets/d5186a96-7b4f-4e1b-809a-46be11785012" />


## VSCodeでの設定方法
/.vscode/settings.jsonに下記を記述
```json
{
  "editor.formatOnSave": true, // 保存時にフォーマッターを実行するかどうか
//   "editor.formatOnPaste": true,  // ペースト時も実行する場合はtrue
//   "editor.formatOnType": true,    // 入力時も実行する場合はtrue（セミコロンや閉じ括弧を打った時など）
  // 各言語ごとにフォーマッターを指定できる（設定しない場合はVSCODEがデフォルトで認識しているフォーマッターが使用される（Prettier拡張機能がインストールされていればPrettier、なければVSCODE内臓のフォーマッター））
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode" // 使用するフォーマッター拡張機能のID
  },
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[css]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```
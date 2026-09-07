[Node.js目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Node.js%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

直接、node.jsを入れるのではなくて、nvm（node version manager）を入れる

## NVMでのNodeインストール手順
```
↓↓↓インストールは以下URLから↓↓↓
https://github.com/coreybutler/nvm-windows/releases
// 下の方にスクロールするとAssetsの中にexeファイルがあるのでそれをダウンロードして実行
// 一般的なインテルやAMD製のCPUを使用しているならamd64のsetup.exeファイルを選ぶ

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

## その他NVMコマンド
🧭 基本操作コマンド
コマンド | 説明
-- | --
nvm install <version> | 指定した Node.js のバージョンをインストール例: nvm install 20.10.0
nvm install node | 最新の安定版（最新 LTS ではない）をインストール
nvm install --lts | 最新の LTS（長期サポート）版をインストール
nvm uninstall <version> | 指定したバージョンをアンインストール
nvm use <version> | 指定したバージョンに切り替える例: nvm use 18
nvm current | 現在使用中の Node.js バージョンを表示
nvm ls または nvm list | インストール済みの Node.js バージョン一覧を表示
nvm ls available | インストール可能なすべての Node.js バージョンを表示（--ltsオプションはwindows版には無い）

🪄 よく使う組み合わせ例
<pre class="overflow-visible!" data-start="1310" data-end="1484"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-comment"># 最新の LTS をインストールして使う</span></span><span>
nvm install --lts
nvm use --lts
nvm </span><span><span class="hljs-built_in">alias</span></span><span> default lts/*

</span><span><span class="hljs-comment"># プロジェクトごとに Node バージョンを固定</span></span><span>
</span><span><span class="hljs-built_in">echo</span></span><span> </span><span><span class="hljs-string">"18.17.0"</span></span><span> &gt; .nvmrc
nvm use   </span><span><span class="hljs-comment"># 自動的に .nvmrc のバージョンを使う</span></span></span></code></div></div></pre><!--EndFragment-->

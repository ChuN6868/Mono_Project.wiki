# 概要

主にMacの環境構築についてまとめる

## SCROLL REVERSER

Macのデフォルトの設定機能ではマウスだけのスクロールを反転できないので、個別にスクロール設定するためのツール

- 手順
  - サイトにアクセス（[インストール用リンク](https://pilotmoon.com/scrollreverser/)）
  - 遷移後、「Download」ボタンを押下する
  - ダウンロードしたファイルを開く
  - 画面右上に「↕︎」のアイコンが表示されるので、Scroll Reverserを動作させる、を押下
  - 必要な権限などをアプリに付与し、マウスだけの上下スクロールを反転させる

- 補足
  - ダウンロードフォルダに配置されるので、ドラッグしてアプリケーションフォルダに移動しておくと良い
  - 「↕︎」のアイコンをクリックして、設定を開き、アプリのタブからログイン時に開始にチェックを入れておくと良い

## Homebrew

Macのパッケージ管理ツール

- 手順
  - サイトにアクセス（[リンク](https://brew.sh/ja/)）
  - 記載されているコマンドをコピーし、ターミナルで実行する
  - Enterを押しながら進める
  - インストールが完了したら、`brew -v`してバージョンが表示されることを確認する
    - インストール完了後、ターミナルを一度再起動しないと表示はされない

## zsh-autosuggestions

入力中のコマンドに対して、過去の履歴からグレーでサジェストを表示する機能。<br>
PowerShellの予測入力と同じ感覚で使える。

- 手順
  - `brew install zsh-autosuggestions`を実行
  - `echo 'source $(brew --prefix)/share/zsh-autosuggestions/zsh-autosuggestions.zsh' >> ~/.zshrc`を実行して、`~/.zshrc`に追記する
  - 念のため`source ~/.zshrc`を実行し、変更を反映させる
  - `cat ~/.zshrc`を実行し、設定ファイルに書き込まれていれば毎回動作するはず

※`~/.zshrc`はターミナル起動時に自動で読み込まれる設定ファイル

## nodebrew

Node.jsのバージョン管理ツール

- 手順
  - ターミナルを開き、`brew install nodebrew`を実行
  - `nodebrew setup`を実行し、nodebrewのPATHを確認する
  - （最近のMacはデフォルトでzshなので）下記コマンドを実行して、`.zshrc`を開く
    - `vim ~/zshrc`
  - 「i」を押してインサートモードにして、先ほど確認したPATHを書き込む（`export PATH~ ~/bin:$PATH`）
  - 「escキー」を押し、「:wq」と入力して保存する
    - 操作を間違えたら「escキー」と「:q!」で取り消しする
  - `source ~/.zshrc`を実行し、編集したPATHを有効にする

## Node.js

nodeのインストール手順

- 手順
  - `nodebrew ls-remote`を実行し、インストール可能なバージョン一覧を表示
  - `nodebrew install-binary vX.X.X`を実行し、インストール（Xの部分は自分で選択する）
  - `nodebrew use vX.X.X`を実行し、使用するnodeのバージョンを選択（Xの部分は自分で選択する）
  - `node -v`を実行し、正しく設定されたことを確認する
    - 同時に、Node.jsのパッケージ管理ツールである「npm」もインストールされる
    - `nom -version`を実行し、バージョンを確認しておく

## Watchman

ファイルの変更時の自動再ビルドで、ファイル検知を行うために利用するツール

- 手順
  - `brew install watchman`を実行し、インストール
  - `watchman --version`を実行し、バージョン確認

## React Native

ReactNativeCliは非推奨となったため、もしインストールされていたら削除する手順になっている

- 手順
  - `npm list -g --depth=0`を実行し、ReactNativeCliがインストールされていないことを確認
    - インストールされてたら`npm uninstall -g react-native-cli`を実行して削除
  - `npm install -g react-native@X.X.X`を実行し、インストール（Xの部分は自分で選択する）
  - 再度`npm list -g --depth=0`を実行し、指定したバージョンが表示されることを確認

## Xcode

Safariだと重すぎて開かないので、Chromeなどで開くとよいかも

- インストール手順
  - サイトにアクセスする（[旧バージョンのサイト](https://learn.microsoft.com/ja-jp/previous-versions/xamarin/ios/troubleshooting/questions/previous-xcode)）
  - 旧バージョンの段落の「Apple Developer Downloads ページ」付近のリンクをクリック（[一応そのリンク](https://developer.apple.com/downloads/more/)）
  - 任意のアカウントでサインインする
  - ツールとリソースの欄のXcodeのさらに詳しく、を選択
    - 結果はこのサイト（[いきなりここに飛んで良い](https://developer.apple.com/download/all/?q=Xcode)）
  - 上部の検索バーで使用したいXcodeのバージョンを入力し、検索する（例：16.1）
  - View Detailsを開き、「Xcode 16.1.xip」のようなダウンロードリンクをクリック
  - ダウンロードしたファイルを実行すると、「Xcode」アプリがダウンロードフォルダに生成されるので、「アプリケーション」に移動させる
- 設定手順
  - アプリを起動する
  - Agreeボタンを押して次の画面へ
  - macOSが選択されていることを確認し、インストールを実行
  - <img width="240" height="315" alt="スクリーンショット 2026-06-23 16 04 55" src="https://github.com/user-attachments/assets/c545ce55-d7f7-450e-8736-cce026947bc6" />
  - Xcodeの再起動が促されるので、再起動を実行
  - Continueを押下
  - <img width="300" height="350" alt="image" src="https://github.com/user-attachments/assets/9d9fa7a7-7024-4d7b-b805-3293e71a661b" />
  - Xcodeを開いた状態で画面左上からSettingsを開く
  - <img width="130" height="156" alt="image" src="https://github.com/user-attachments/assets/3ade927c-5b01-41a7-8ef7-528016152fa1" />
  - Locationsタブを開き、Command Line Toolsの箇所を確認し、指定したバージョンとなっていることを確認
  - Accountsタブを開き、左下の＋ボタンを押下する
  - <img width="400" height="260" alt="image" src="https://github.com/user-attachments/assets/c947b649-a27e-4502-840b-deef341630a6" />
  - Apple IDを選択して、Continueボタンを押下
  - <img width="190" height="136" alt="image" src="https://github.com/user-attachments/assets/504f1682-9bb3-431b-9b15-92d36a2e8437" />
  - アカウントやパスワードを入力しておく
  - アカウントに追加される

## CocoaPods

iOSアプリ用のパッケージ管理ツール

- 手順
  - `brew -v`を実行し、Homebrewがインストールされていることを確認する
  - `brew install rbenv ruby-build`を実行しセットアップを行う
  - `ruby -v`を実行し、Rubyがインストールできたか確認する
  - 環境変数PATHを通す
    - `vi ~/.zshrc`を実行し、設定ファイルを開く
    - `i`を押してインサートモードにして、下記のPATHを書き込む
      - `export PATH="$HOME/.rbenv/bin:$PATH"`
      - `eval "$(rbenv init -)"`
    - `source ~/.zshrc`を実行し、編集したPATHを有効にする
    - `rbenv --version`を実行し、rbenvがインストールできているか確認する
  - `rbenv install --list`を実行し、インストール可能なRubyの最新バージョンを確認する
  - `rbenv install X.X.X`を実行し、Rubyをインストールする（X.X.Xの箇所は適切なバージョンに置き換える）
  - `rbenv global X.X.X`を実行し、globalにインストールしたRubyのバージョンを指定する
  - `rbenv init`を実行し、反映させる
  - `rbenv versions`を実行し、Rubyがインストールできているか確認する
  - `which gem`を実行し、正常にrbenvのgemが動作するか確認する
    - `/Users/<UserName>/.rbenv/shims/gem`のようであればOK
  - `gem install cocoapods -v X.X.X`を実行し、指定バージョンのCocoaPodsをインストールする
  - `pod --version`を実行し、インストールできたかを確認する
  - `pod setup`を実行し、セットアップを行う
  
## JDK(OpenJDK)インストール

アプリを開発するためのJava開発環境

- 手順
  - ダウンロードサイトに遷移する（[リンク](https://learn.microsoft.com/ja-jp/java/openjdk/download)）
  - 指定バージョンのOpenJDKの.pkgファイルをダウンロードして実行する
  - <img width="360" height="375" alt="image" src="https://github.com/user-attachments/assets/ea4d5135-b3e6-44dc-bc46-b31bf0ea34dd" />
  - インストールボタンを押下して進める（パスワードを聞かれたら入力）
  - `java -version`でバージョンを確認
  - 同様にJavaのコンパイラーもインストールされているため`javac -version`でバージョンを確認

※バージョンを間違えた場合

- 削除手順
  - `.pkg`インストーラーで入れた場合は下記のフォルダに入っている
    - `/Library/Java/JavaVirtualMachines/`
  - `sudo rm -rf /Library/Java/JavaVirtualMachines/microsoft-21.jdk`のように削除する

## AndroidStudioインストール

Androidアプリの開発環境

- 手順
  - 公式サイトへアクセスしダウンロードボタンを押下（[リンク](http://developer.android.com/studio?hl=ja)）
  - <img width="800" height="390" alt="image" src="https://github.com/user-attachments/assets/f21a7ee0-ebd2-431b-b201-7d3c4cc3d9cb" />
  - Macの上部のタブから、「🍎」→「このMacについて」→「チップ」の箇所を確認し、Apple M⚪︎系であれば「Mac with Apple chip」を選択(Intel系ならインテルの方を選択)
  - <img width="760" height="440" alt="image" src="https://github.com/user-attachments/assets/43811d7a-7f32-4c62-af7c-9d76215c92d7" />
  - ダウンロードが完了したらファイルを開いて、アプリケーションフォルダにドラッグする
  - アプリを開き、何か出てくるので「Don't send」を選択
  - Nextを押下
  - Customを選択してNext
  - <img width="440" height="330" alt="image" src="https://github.com/user-attachments/assets/40cb5d79-3b29-4079-a65f-cecb4e050994" />
  - SDK Componentの話になるので、そのままNextを押下
  - Verify Settingsの話になるので、そのままNextを押下
  - Licenseの話になるので、全てAcceptにしてNextを押下
  - 全て完了したら、Finishを押下
  - 「More Actions」>「SDK Manager」を選択
  - <img width="400" height="315" alt="image" src="https://github.com/user-attachments/assets/8088ed48-a5be-4a9d-b686-e3007197032a" />
  - 必要なAndroid SDKを選択し、OKボタンを押下
  - ターミナルで`open ~/.zshrc`を実行し、下記の記述を追記する
    - `export ANDROID_HOME=自分のAndroid SDKのディレクトリ`
    - `export PATH=$PATH:$ANDROID_HOME/emulator`
    - `export PATH=$PATH:$ANDROID_HOME/tools`
    - `export PATH=$PATH:$ANDROID_HOME/tools/bin`
    - `export PATH=$PATH:$ANDROID_HOME/platform-tools`
      - 自分のAndroid SDKのディレクトリは、Android StudioのSettingsから「Android SDK」で検索して出てくる画面から確認可能
      - <img width="480" height="350" alt="image" src="https://github.com/user-attachments/assets/ffc4e7d6-ce19-4322-b094-73e8b3ea5737" />
  - ターミナルを再起動し、`adb`を実行し、下記の表示がされることを確認する
  - <img width="540" height="60" alt="image" src="https://github.com/user-attachments/assets/e09fcf73-869e-4c2f-9814-71f700d736e8" />
  
## Gradleインストール

指定バージョンをインストールしたいため、SDKMANを使用する。

1. `curl -s "https://get.sdkman.io" | zsh `を実行し、SDKMANをインストール
2. `source ~/.sdkman/bin/sdkman-init.sh`を実行し、更新する
3. `sdk help`を実行し、インストール完了したか確認する
4. `sdk install gradle 8.3`のようにバージョンを指定してGradleをインストールする
5. `sdk use gradle 8.3`で使用するバージョンを切り替える
6. `gradle -v`でGradleがインストールされたか確認する


## Sourcetreeインストール

## A5SQLインストール

## キーボード操作用のショートカット

タッチパッドが使用できず、一般的なキーマウのみで操作する場合のショートカットをまとめる

- 半角全角の切り替え
  - 設定 > テキスト入力の入力ソースの編集をクリック
  - Caps LockキーでABC入力モードと切り替える、にチェックを入れる
  - Windowsでよく使うキーボードなら、Ctrlキーを押すと切り替わるようになる
- Launchpadの開き方（４本指でつまむ動作で開かれるアプリ一覧画面のこと）
  - 設定 > キーボードショートカット > LaunchpadとDock
  - Launchpadを表示にチェックを入れ、ショートカットキーを設定（F4キーなど）
- 操作スペースの左右切り替え（３本指で左右スライドした際に画面を切り替える作業のこと）
  - 設定 > キーボードショートカット > Mission Control
  - Mission Controlのパネルを開き、左右の操作スペースの切り替えに任意のショートカットを割り当てる
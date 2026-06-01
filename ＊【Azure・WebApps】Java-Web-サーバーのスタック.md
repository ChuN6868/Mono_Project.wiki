[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

Azure PortalのGUIで作成したWebAppsに対して、SpringBootで作成したバックエンドアプリをデプロイした際、動作しなかったため、注意点などをまとめる。

## JavaWebサーバーのスタックについて

ランタイムでJavaを選択した際は添付画像のように、「JavaWebサーバーのスタック」を選択する必要がある。

<img width="500" height="220" alt="image" src="https://github.com/user-attachments/assets/d86eabc7-9c4b-4def-8d45-e27fdbc73722" />

- 選択肢の選び方
  - JarでSpringBootを作成していた場合は、Java SE (Embedded Web Server)
  - WarでSpringBootを作成していた場合は、Apache Tomcat 10.1

## JarとWarについて

まず、Tomcatを知る必要がある。<br>
Apache Tomcatとは、Java の Web アプリケーションを動かすためのサーバーソフトウェア。<br>
⇒ユーザー（ブラウザ）と自分が書いたJavaコード（機能そのもの）の間に立って処理してくれるイメージ。

- JAR
  - TomcatがSpringBootアプリの中に内蔵されている
  - java -jar app.jarで単体起動すると、アプリがTomcatごと立ち上がる
  - Azureは「起動してくれ」と命令するだけ
- WAR
  - TomcatがSpringBootアプリの外側にいる
  - AzureのTomcatがWARを展開して起動する
  - アプリ自体はサーバー機能を持たない

### Spring Bootでは基本JARで十分

下記のような場合以外は、基本はJARを選択する
- 既存の Tomcat サーバーへのデプロイを前提とした設計
- 複数の WAR を1つの Tomcat に相乗りさせたい
- レガシーシステムとの互換性が必要

  | Java SE (JAR) | Tomcat (WAR)
-- | -- | --
推奨度 | 一般的 | 特殊な要件のみ
設定の手軽さ | 簡単 | やや複雑
Azure Web App との相性 | 良い | 良い
用途 | 新規開発全般 | レガシー移行・複数WAR共存

## 補足

nodeなどは、JARの形式に近く、最初からサーバー機能が内蔵されている設計。<br>
ただし、SpringBootは元々はWARしかなかったものが、内臓して便利にするためにJARとして進化した経緯がある。<br>

- node
  - そもそも初期からサーバー内臓
- SpringBoot
  - もともとWAR（外部Tomcat前提）だったものを、「内臓しよう」としてJARに進化
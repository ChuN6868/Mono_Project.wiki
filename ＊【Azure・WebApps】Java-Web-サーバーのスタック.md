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

何もわかっていないので、要調査。
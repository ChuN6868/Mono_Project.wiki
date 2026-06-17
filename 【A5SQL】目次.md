# 概要

## 環境構築

MicrosoftStoreからインストールするのが一番簡単

## 物理ER図

- A5SQLでの物理ER図の作成
  - おすすめ設定（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90A5SQL%E3%83%BB%E7%89%A9%E7%90%86ER%E5%9B%B3%E3%80%91%E3%81%8A%E3%81%99%E3%81%99%E3%82%81%E8%A8%AD%E5%AE%9A)）
    - DBの種類の指定
    - 共通列の定義
    - エンティティの表示内容を増やす
- 物理ER図からDDLへの変換（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90A5SQL%E3%83%BB%E7%89%A9%E7%90%86ER%E5%9B%B3%E3%80%91%E7%89%A9%E7%90%86ER%E5%9B%B3%E3%81%8B%E3%82%89DDL%E3%81%AE%E8%87%AA%E5%8B%95%E4%BD%9C%E6%88%90)）

## テーブル

- テーブルの自動インクリメントの番号のリセット（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90A5SQL%E3%83%BB%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%80%91%E8%87%AA%E5%8B%95%E3%82%A4%E3%83%B3%E3%82%AF%E3%83%AA%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%83%AA%E3%82%BB%E3%83%83%E3%83%88)）

## その他

- DB接続タイムアウト（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90A5SQL%E3%83%BB%E3%81%9D%E3%81%AE%E4%BB%96%E3%80%91DB%E6%8E%A5%E7%B6%9A%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%A2%E3%82%A6%E3%83%88)）
- SQL実行計画の取得（[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90A5SQL%E3%83%BB%E3%81%9D%E3%81%AE%E4%BB%96%E3%80%91SQL%E5%AE%9F%E8%A1%8C%E8%A8%88%E7%94%BB%E3%81%AE%E5%8F%96%E5%BE%97)）
- AzureリソースのDBへの接続
  - 「データベース」を右クリックし、「データベースの追加と削除」をクリック
    - <img width="281" height="152" alt="image" src="https://github.com/user-attachments/assets/2ab80b53-71ed-46b6-add2-c3d064c44265" />
  - 必要な情報を入力する（サーバー名の箇所は、ログインコマンドの-hの右側の文字列のこと）
  - SSLモードの欄を必須にする必要がある
<img width="737" height="347" alt="image" src="https://github.com/user-attachments/assets/8d46b72c-2d21-4a70-a4a2-cc55ff10be6f" />
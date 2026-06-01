[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

下記のような設定をすることができる。
- mainブランチへの直push禁止
- 承認が必ず1つ以上必要
- セルフ承認禁止
- featureブランチのpush時に自動でプルリク作成の提案が表示される設定？？？（プロジェクトによってはあったので設定箇所があるかも？）

などなど

## 設定方法

1. Repos > Branches を選択
2. mainブランチの右側の3点リーダーをクリック
3. 下の方にスクロールすると、Branch policiesがあるのでクリック
4. 好みに応じてポリシーを設定
    - mainへの直push禁止
      - 承認が1人以上という設定を入れることで間接的に防ぐことが可能
      - オプションでセルフ承認の禁止も入れることが可能
<img width="926" height="510" alt="image" src="https://github.com/user-attachments/assets/4eab494c-4fa4-40d3-a9b8-4d1b661eff03" />

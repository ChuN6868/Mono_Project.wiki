[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

AppServiceのリソース作成時に、クォータ不足による作成エラーが発生することがある。<br>
これは、自身のサブスクで該当のリージョン内にそのプランのAppServiceの作成上限があり、それに引っかかっていることを意味する。<br>
AzurePortal上から申請をして、上限を上げてもらう必要がある。

## 手順

1. `https://portal.azure.com/#create/Microsoft.Support`にアクセスする
2. 問題の種類で、クォータのものを選択する
    - <img width="575" height="179" alt="image" src="https://github.com/user-attachments/assets/c54f390e-7e9b-4103-8b9d-69a8d71f7c6d" />
3. クォータの種類で、Webアプリのものを選択する
    - <img width="598" height="316" alt="image" src="https://github.com/user-attachments/assets/d6c70568-fc89-4052-904d-f04c14c9dbea" />
4. 「次へ」を押下
5. ３追加の詳細タブに遷移するので、要求の詳細から、「詳細を入力」のリンクを押下
6. 作成したいリージョンやプラン、台数などを選択する
    - ファイルのアップロードは無くてもよかった
7. 残りは連絡情報など必要な情報を選択して、サポートリクエストを作成する
8. 数分でリクエスト済みのメールが届き、さらに30分かからないくらいの時間で対応完了のメールが届く
[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

## トリガーの種類

トリガー | 起動条件
-- | --
HTTP Trigger | HTTPリクエスト受信時（今回のHelloWorldFunctionはこれ）
Timer Trigger | 指定したCRON式のスケジュールで定期実行
Blob Trigger | Blob Storageへのファイル追加・更新時
Queue Trigger | Storage Queueにメッセージが入った時
Service Bus Trigger | Service Busのキュー/トピックにメッセージが入った時
Event Hub Trigger | Event Hubsにイベントが送信された時
Event Grid Trigger | Event Gridからイベント通知を受けた時
Cosmos DB Trigger | Cosmos DBのコレクションにデータ変更（挿入/更新）があった時
SignalR Trigger | SignalRサービスからのメッセージ受信時
Kafka Trigger | Kafkaトピックにメッセージが入った時

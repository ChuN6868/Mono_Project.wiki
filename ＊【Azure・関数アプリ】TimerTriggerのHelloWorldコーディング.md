[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

特定の時刻になった際に、テーブルにデータを追加する関数を実装する。<br>
ローカルでのAzureStorage再現はVScode拡張機能のAzuriteを使用する。

## 実装手順

### 事前準備

TimmerTriggerは、スケジュール管理のために、AzureStorageが必要となり、ローカル環境で実行する場合でも代替品を用意する必要がある。

- Azurite
  - 概要
    - Microsoft製の、Azure Storage（Blob/Queue/Table）をローカルPC上で再現するエミュレータ。
    - クラウド契約やコストなしで、Azure Storageに依存する処理をローカル開発中に動作確認できる。
  - 導入方法
    - VScode拡張機能（一番手軽。今回はこれ）
      - <img width="700" height="162" alt="image" src="https://github.com/user-attachments/assets/c15103dc-644c-4605-8194-7dd58b859fb7" />
    - `npx azurite`（Node.jsがあれば一時実行可）
    - Docker（mcr.microsoft.com/azure-storage/azuriteイメージ）

### コーディング

別途DB接続の設定が必要だが、それは[リンク](https://github.com/ChuN6868/Mono_Project/wiki/%EF%BC%8A%E3%80%90Azure%E3%83%BB%E9%96%A2%E6%95%B0%E3%82%A2%E3%83%97%E3%83%AA%E3%80%91DB%E3%81%A8%E3%81%AE%E6%8E%A5%E7%B6%9A)を参照

- `functions\src\main\java\com\demo\functions\WorkRequestCreateFunction.java`の中身を作成する
```
package com.demo.functions;

import com.microsoft.azure.functions.ExecutionContext;
import com.microsoft.azure.functions.annotation.FunctionName;
import com.microsoft.azure.functions.annotation.TimerTrigger;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

public class WorkRequestCreateFunction {

    // status_mst: 1=未着手 として新規作成する
    private static final int DEFAULT_STATUS_ID = 1;
    private static final DateTimeFormatter TITLE_FORMATTER = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm");

    @FunctionName("WorkRequestCreate")
    public void run(
            @TimerTrigger(name = "timerInfo", schedule = "0 */10 * * * *") String timerInfo,
            final ExecutionContext context) {

        context.getLogger().info("WorkRequestCreate function triggered.");

        try (Connection connection = getConnection()) {
            insertWorkRequest(connection, context);
        } catch (SQLException e) {
            context.getLogger().severe("work_request作成に失敗しました: " + e.getMessage());
            throw new RuntimeException(e);
        }
    }

    private Connection getConnection() throws SQLException {
        String url = System.getenv("SPRING_DATASOURCE_URL");
        String user = System.getenv("SPRING_DATASOURCE_USERNAME");
        String password = System.getenv("SPRING_DATASOURCE_PASSWORD");
        return DriverManager.getConnection(url, user, password);
    }

    private void insertWorkRequest(Connection connection, ExecutionContext context) throws SQLException {
        String title = LocalDateTime.now().format(TITLE_FORMATTER);

        // work_request_idはIDENTITY/serialではないため、現在の最大値+1を採番する
        String sql = "INSERT INTO work_request "
                + "(work_request_id, status_id, work_request_title, work_request_deadline, created_at, work_request_summary, updated_at) "
                + "SELECT COALESCE(MAX(work_request_id), 0) + 1, ?, ?, NULL, CURRENT_TIMESTAMP, NULL, CURRENT_TIMESTAMP "
                + "FROM work_request";

        try (PreparedStatement statement = connection.prepareStatement(sql)) {
            statement.setInt(1, DEFAULT_STATUS_ID);
            statement.setString(2, title);
            statement.executeUpdate();
        }

        context.getLogger().info("work_requestを作成しました: " + title);
    }
}
```

- `.gitignore`の中身を作成する
  - Azurite関連でローカルで作成されるものを排除する
```
# Azurite (ローカルストレージエミュレータ) の生成物
__blobstorage__/
__queuestorage__/
__azurite_db_blob__.json
__azurite_db_blob_extent__.json
__azurite_db_queue__.json
__azurite_db_queue_extent__.json
__azurite_db_table__.json
```

### 起動

1. Azuriteの起動
    - Ctrl + Shift + Pでコマンドパレットを開き、`Azurite:Start`を選択すると起動される
2. ローカルでAzureFunctionを起動させる
3. VScode上のログ等で実行されるたびに表示される
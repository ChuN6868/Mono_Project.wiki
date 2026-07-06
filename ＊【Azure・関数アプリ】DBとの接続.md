[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

今回は、ランタイムがJava V21の前提でまとめる。

## 手順

1. `functions/pom.xml`に対して、postgesqlの依存関係を記述

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>functions</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <java.version>21</java.version>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <azure.functions.maven.plugin.version>1.36.0</azure.functions.maven.plugin.version>
        <azure.functions.java.library.version>3.1.0</azure.functions.java.library.version>
        <!-- Azure Portal で作成した Function App 名に合わせてください -->
        <functionAppName>your-function-app-name</functionAppName>
        <functionResourceGroup>your-resource-group</functionResourceGroup>
        <functionAppRegion>japaneast</functionAppRegion>
    </properties>

    <dependencies>
        <dependency>
            <groupId>com.microsoft.azure.functions</groupId>
            <artifactId>azure-functions-java-library</artifactId>
            <version>${azure.functions.java.library.version}</version>
        </dependency>

        <!-- ↓ここから↓ -->
        <!-- backend/pom.xml と同じPostgreSQLドライバ(接続文字列も揃える) -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>42.7.4</version>
        </dependency>
        <!-- ↑ここまで↑ -->

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.11.0</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-core</artifactId>
            <version>5.12.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
                <configuration>
                    <source>21</source>
                    <target>21</target>
                    <encoding>UTF-8</encoding>
                </configuration>
            </plugin>
            <plugin>
                <groupId>com.microsoft.azure</groupId>
                <artifactId>azure-functions-maven-plugin</artifactId>
                <version>${azure.functions.maven.plugin.version}</version>
                <configuration>
                    <appName>${functionAppName}</appName>
                    <resourceGroup>${functionResourceGroup}</resourceGroup>
                    <region>${functionAppRegion}</region>
                    <runtime>
                        <os>linux</os>
                        <javaVersion>21</javaVersion>
                    </runtime>
                    <appSettings>
                        <property>
                            <name>FUNCTIONS_EXTENSION_VERSION</name>
                            <value>~4</value>
                        </property>
                    </appSettings>
                </configuration>
                <executions>
                    <execution>
                        <id>package-functions</id>
                        <goals>
                            <goal>package</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.3.1</version>
            </plugin>
        </plugins>
    </build>
</project>
```

2. `functions/local.settings.json`を作成

```
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true", // ←今回は関係ない（TimerTrigger用）
    "FUNCTIONS_WORKER_RUNTIME": "java",
    "TZ": "Asia/Tokyo", // ←今回は関係ない（TimerTrigger用）
    "SPRING_DATASOURCE_URL": "jdbc:postgresql://localhost:5432/demo",
    "SPRING_DATASOURCE_USERNAME": "postgres",
    "SPRING_DATASOURCE_PASSWORD": "" // ←環境変数で登録しておく
  }
}
```

3. `functions/src/main/java/com/<プロジェクト名>/functions/HelloWorldFunction2.java`を作成する

```java
package com.demo.functions;

import com.microsoft.azure.functions.*;
import com.microsoft.azure.functions.annotation.*;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Optional;

public class HelloWorldFunction2 {

    @FunctionName("HelloWorld2")
    public HttpResponseMessage run(
            @HttpTrigger(
                name = "req",
                methods = {HttpMethod.GET, HttpMethod.POST},
                authLevel = AuthorizationLevel.ANONYMOUS
            )
            HttpRequestMessage<Optional<String>> request,
            final ExecutionContext context) {

        context.getLogger().info("HelloWorld2 function triggered.");

        try (Connection connection = getConnection()) {
            String json = fetchWorkRequests(connection);
            return request.createResponseBuilder(HttpStatus.OK)
                    .header("Content-Type", "application/json")
                    .body(json)
                    .build();
        } catch (SQLException e) {
            context.getLogger().severe("work_request取得に失敗しました: " + e.getMessage());
            return request.createResponseBuilder(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body("Failed to fetch work_request: " + e.getMessage())
                    .build();
        }
    }

    private Connection getConnection() throws SQLException {
        String url = System.getenv("SPRING_DATASOURCE_URL");
        String user = System.getenv("SPRING_DATASOURCE_USERNAME");
        String password = System.getenv("SPRING_DATASOURCE_PASSWORD");
        return DriverManager.getConnection(url, user, password);
    }

    private String fetchWorkRequests(Connection connection) throws SQLException {
        String sql = "SELECT work_request_id, status_id, work_request_title, "
                + "work_request_deadline, created_at, work_request_summary, updated_at "
                + "FROM work_request";

        StringBuilder json = new StringBuilder("[");
        try (Statement statement = connection.createStatement();
             ResultSet rs = statement.executeQuery(sql)) {

            boolean first = true;
            while (rs.next()) {
                if (!first) {
                    json.append(",");
                }
                first = false;

                json.append("{")
                        .append("\"work_request_id\":").append(rs.getInt("work_request_id")).append(",")
                        .append("\"status_id\":").append(rs.getInt("status_id")).append(",")
                        .append("\"work_request_title\":").append(toJsonString(rs.getString("work_request_title"))).append(",")
                        .append("\"work_request_deadline\":").append(toJsonString(String.valueOf(rs.getTimestamp("work_request_deadline")))).append(",")
                        .append("\"created_at\":").append(toJsonString(String.valueOf(rs.getTimestamp("created_at")))).append(",")
                        .append("\"work_request_summary\":").append(toJsonString(rs.getString("work_request_summary"))).append(",")
                        .append("\"updated_at\":").append(toJsonString(String.valueOf(rs.getTimestamp("updated_at"))))
                        .append("}");
            }
        }
        json.append("]");
        return json.toString();
    }

    private String toJsonString(String value) {
        if (value == null || "null".equals(value)) {
            return "null";
        }
        return "\"" + value.replace("\\", "\\\\").replace("\"", "\\\"") + "\"";
    }
}
```

4. ローカルのFunctionsのサーバーを起動し、アクセスして動作するか確認する
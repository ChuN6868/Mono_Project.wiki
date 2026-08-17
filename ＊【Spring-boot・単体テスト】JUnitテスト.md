[SpringBoot目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Spring-boot%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# JUnitでの単体テスト

VSCODEで行う前提で記載する

## テストコードの作成方法

テストは各クラスごとに行う
1. テスト対象のファイルを開き、クラス名をダブルクリック
2. 右クリック > ソースアクション > Generate Tests を選択
3. コマンドパレットで生成されるテストファイルを設定するが、デフォルトのままEnterを押す
4. テスト対象のメソッドを選択してテストコードの箱を作成（中身は空）
5. 中身を自分で書き込む

### 注意事項
* デフォルトではclassの左にpublicが付いているが、JUnit5の最新のベストプラクティスでは不要なので削除する
* Controllerのクラスをテストする場合はServiceやDAOはテストしない（⇒モックを使う必要あり）
* Given、When、Thenの枠で作成する（モックに関してはそれより上に書いてた）
* 基本的に、バックエンドで単体テストを行うのはControllerおよびService
* テストケースを作成する際は、まず日本語でそのクラスがやっていることを箇条書きでまとめ、それらがテストできるように書くとよい
  * ただし、全てをテストする必要はなく、適切なやらない判断が必要（コメントやチケットなど、どこかにその判断結果があるとよい）

## テストの実行
1. 各voidの左側に緑色の▽ボタンが表示されるのでそちらを押下すると実行される

## 構造の例
class配下は下記のようになる（Controllerのクラスをテストする場合）
```java
import static org.junit.jupiter.api.Assertions.assertAll;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

// 下記でimportするのは、org.mockito.junit.jupiter.MockitoExtensionの方
@ExtendWith(MockitoExtension.class)
class HogeControllerTest {
    @InjectMocks
    // テスト対象
    HogeController hogeController;

    @Mock
    // テストの範囲から外してモックで代用するもの（Serviceのテストはそっちのテストファイルで実施）
    HogeServiceImpl hogeServiceImpl;

    @Nested
    @DisplayName("getHogeメソッド")
    class GetHogeTest {
        @Test
        void 正常系_○○の場合_○○が返却されること() {
        // Given 事前に必要なデータや状態を準備する
        // 以下、一般的なGivenの内容
        // 1. Requestモデルの作成
        GetHogeRequestModel request = new GetHogeRequestModel();
        request.setFiscalYear("2026");
        request.setHogedata("aa");
        request.setHogeHogedata("bb");

        // 2. mockResponseデータの作成（返却想定のデータと、それが呼び出されるトリガーを設定）
        // - when()を用いて、serviceの関数を呼び出された場合の返却内容をここで設定する
        //   - thenReturn()の中で用意したモックを返却させている
        // - Mockが複数必要であれば複数作成する
        // - ちょっとService側のコードを書いちゃったので頭の中で変換して
        // Mock: ほげ管理IDと最終更新日時の取得
        GetHogeMngEntity mockMngEntity = new GetHogeMngEntity();
        mockMngEntity.setHogeMngId(123);
        mockMngEntity.setUpdateDatetime(LocalDateTime.of(2025, 12, 10, 13, 15, 43));
        when(hogeServiceImpl.selectHogeMngId(
            anyString(), anyString(), anyString())).thenReturn(mockMngEntity);
        // Mock: ほげ説明データの取得
        String mockDescription = "モック用レスポンスデータ（ほげ説明データ）";
        when(hogeServiceImpl.selectHogeDescription(12).thenReturn(mockDescription));


        // When 実行する
        // 以下、一般的なWhenの内容
        // 1. InjectMocksで設定したhogeController.hogeMethod(request)を呼び出し、result変数に結果を格納
        GetHogeResponseModel response = hogeController.getHoge(request);

        // Then 結果を検証する
        // 以下、一般的なThenの内容
        // 1. result変数に格納された値を、AssertAllを用いて期待値と比較
        assertAll(
            () -> assertNotNull(response, "レスポンスがnullではないこと"),
            () -> assertEquals(123, response.getHogeMngId(), "ほげ管理IDが一致すること"),
            () -> assertEquals("ほげ2の内容",
                    response.getGetHogeList().get(1).getHogeContent(),
                    "2番目のほげ内容が一致すること"));
        }

        @Test
        void 正常系_○○の場合_○○が発生すること() {
        ~~~~~~~~~~~~~~
        }

        @Test
        void 異常系_○○の場合_○○が発生すること() {
        ~~~~~~~~~~~~~~
        }
    }

    @Nested
    @DisplayName("postHogeメソッド")
    class PostHogeTest {
        @Test
        void 正常系_○○の場合_○○が発生すること() {
        ~~~~~~~~~~~~~~
        }

        @Test
        void 異常系_○○の場合_○○が発生すること() {
        ~~~~~~~~~~~~~~
        }
    }
}
```
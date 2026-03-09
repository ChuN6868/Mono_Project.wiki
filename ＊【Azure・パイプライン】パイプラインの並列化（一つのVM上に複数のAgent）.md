[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 前提
azagentは作成済みで、すでに一つのAgentは動作する状態であること。

## 手順
1. azagent2のフォルダ作成（フォルダ名は任意）
2. azagentフォルダ内のtarを新規フォルダでも展開
```
tar -xzf ~/azagent/vsts-agent-linux-x64-4.269.0.tar.gz
```
3. エージェント名だけを変えてAzureDevOpsに登録
```
./config.sh --url https://dev.azure.com/<組織名（同一）> --pool <pool名（同一）> --agent <agent名（ここだけ変える）>
```
4. サービスとして登録し、起動する
```
sudo ./svc.sh install
sudo ./svc.sh start
```
5. DevOpsを確認し、同一のpoolの中に新規で作成したエージェント名のagentがOnlineであることを確認する
6. DevOpsの「並列ジョブ数」のライセンス制限を確認する
    - Azure DevOps → Organization Settings → Parallel jobs
    - self-hostedのParallel jobsを確認し、2以上に変更する（privateプロジェクトだと費用が発生する。publicプロジェクトなら無制限）
    - ※2026/03/09現在、publicプロジェクトの作成は制限されており不可能（publicプロジェクトはgithubの使用が推奨されている）

<img width="400" height="440" alt="image" src="https://github.com/user-attachments/assets/6c7800e9-2bc1-4692-bca4-ed535463b152" /><br>
7. 設定が完了したら、パイプラインを2つ以上同時に実行し、それぞれのエージェントで動作していることを確認する

### Git Hub上でのパイプライン作成方法（self-hosted agentを使用する方法）

1. GitHub → リポジトリ → Settings → Actions → Runners → New self-hosted runner
2. Linuxを選択し、self-hostedを動かすLinux上で表示されたコマンドを実行する
3. YAMLの`runs-on`を変更
```
runs-on: self-hosted #←ここを変更
```
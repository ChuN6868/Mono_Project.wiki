[Azure目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Azure%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

アジャイルやスクラムなど、

## 設定方法

### 例１：デフォルトのプロセスをAgileに変更

1. Organization Settings > Boards > Process を開く
2. デフォルトでは「Basic」が選択されているので「Agile」にカーソルを合わせる
3. 3点リーダーが出てくるので「Set as default process」を選択

### 例２：既存のProjectのプロセスをAgileに変更

デフォルトを変更しても、すでに作成済みのプロジェクトのプロセスは変更されないため下記手順で設定

1. Organization Settings > Boards > Process を開く
2. Basicの「Team projects」列をクリックする（プロジェクトが1つ以上割り当てられているはず）
3. 変更したいプロジェクトにカーソルを合わせ、3点リーダーから「Change process」を選択する
4. 変更先のプロセスを選択し、「save」をクリック

### 例３：Agileプロセスをカスタムして、Resolved列を追加する

Agileプロセスの設定では、New・Active・Closed・Removedしか存在しない。<br>
⇒承認のステップを増やしたいときなどは、Resolvedを追加したくなる。<br>
⇒ただし、Agileプロセスのステップは修正不可なため、カスタムのプロセスを作成する必要がある。

1. Organization Settings > Boards > Process を開く
2. Agileにカーソルを合わせ、3点リーダーから「Create inherited process」を選択
3. プロセス名を適当に設定（例：Custom-Agile）
4. 作成されたプロセスをクリックし、Work item typesタブの「Task」をクリック
5. Statesタブを開き、「New state」をクリック
6. Nameに「Resolved」を入力し、State categoryにもプルダウンから「Resolved」を選択
7. Createをクリック
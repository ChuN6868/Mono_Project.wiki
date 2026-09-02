[ClaudeCode目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ClaudeCode%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# 概要

- mobile-mcpを使って、android端末の操作を自動化する際に使用する
- デフォルトでは日本語入力に対応できないため、devicekit-androidを使用するのだが、バージョンによってバグがあるのでバージョン指定等を行う

## 実装方法

1. `.claude/skills/<任意のスキル名>/SKILL.md`を作成する
    - 今回はスキル名は`mobile-mcp-japanese-input`とする
2. SKILL.mdの中身を下記のように記述する

~~~
---
name: mobile-mcp-japanese-input
description: mobile-mcpでAndroid端末を操作していて日本語入力が必要になった場合に使用する。Android端末はデフォルトで日本語入力(IME)に対応していないため、日本語のテキスト入力・検証が必要な操作の前に必ず参照する。
---

# mobile-mcp での Android 日本語入力対応

## 前提

mobile-mcp (`mobile_type_keys` など) で Android 実機・エミュレータを操作する場合、
端末のデフォルトIMEは日本語入力に対応していない。そのため、日本語のテキストを
入力する必要がある操作を行う前に、日本語対応IMEをインストール・設定する必要がある。

## ルール

**日本語入力用のIMEツールとして、必ず `devicekit-android` を選択すること。**
他の日本語入力アプリ・IME(Google日本語入力、Gboardなど)を代わりに導入しない。

## 手順

1. 対象のAndroid端末/エミュレータに `devicekit-android` がインストール済みか確認する
   (`mcp__mobile-mcp__mobile_list_apps` などで確認)。
2. 未インストールの場合は `devicekit-android` をインストールする
   (`mcp__mobile-mcp__mobile_install_app` を使用)。
   - 入手元(公式リポジトリ): https://github.com/mobile-next/devicekit-android
   - **必ず v1.2.2 を使用すること**:
     https://github.com/mobile-next/devicekit-android/releases/download/1.2.2/mobilenext-devicekit.apk
   - パッケージ名: `com.mobilenext.devicekit`
   - **注意: v1.2.3以降(ファイル名が `devicekit.apk` に変更されたバージョン)は
     クリップボード設定用の受信コンポーネント(`ClipboardBroadcastReceiver`)が
     実装されておらず、`mobile_type_keys` での日本語入力が機能しない
     (クリップボードに文字が反映されない不具合を実機で確認済み、2026-09-02)。
     最新版ではなく v1.2.2 を明示的に指定してインストールすること。**
3. `devicekit-android` を日本語入力が可能なIMEとして有効化・選択する。
4. **インストール直後に一度だけ、クリップボード設定が実際に機能しているか検証する**:
   `adb shell am broadcast -a devicekit.clipboard.set -e encoding base64 -e text <base64文字列> -n com.mobilenext.devicekit/.ClipboardBroadcastReceiver`
   を実行し、`adb shell dumpsys clipboard` で `Primary Clip` に文字が実際に
   設定されているか確認する。`am broadcast` は受信先が存在しなくても
   `result=0` を返す(＝一見成功して見えるだけ)ため、`Broadcast completed`
   のログだけで成功と判断しないこと。空(`{T(0)}` 相当)のままなら
   バージョンが合っていない可能性が高い。
5. 検証OKなら、`mobile_type_keys` 等で日本語テキストの入力・検証を行う。

## 注意事項

- 日本語入力が絡むテスト・操作を依頼された際は、作業前に上記の手順で
  `devicekit-android` の導入状況を確認してから進めること。
- すでに他のIMEが設定されている場合でも、日本語入力用としては
  `devicekit-android` に切り替える。
~~~
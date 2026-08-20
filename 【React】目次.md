# 概要

SPA（Single Page Application）で動作するフロントエンド用のフレームワーク

## 環境構築(create-viteを使用した場合→jsxの拡張子になる)

```cmd
npx create-vite@latest <プロジェクト名> --template react-ts
// 普通のJavaScriptで作成したい場合は最後のreact-tsをreactにすればよい。

※もしReactのバージョンを指定したい場合は、プロジェクト作成後に下記のコマンドを実行（v18の場合）
npm install react@18 react-dom@18
```

npm run devでサーバーを起動できるようになる。

## HelloWorld

`src/App.tsx`を下記のように修正。

```ts
function App() {
  return (
    <>
      <div>
        <h1>Hello World</h1>
      </div>
    </>
  )
}

export default App
```

## フォルダ構成のベストプラクティス

要学習

## ルーティング設定

要学習

## 単体テスト

要学習
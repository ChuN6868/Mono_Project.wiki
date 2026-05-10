[ReactNative目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ReactNative%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

## SafeAreaViewの実装方法

SafeAreaViewは「ステータスバーやノッチを避けて安全領域にコンテンツを配置する」コンポーネント

```tsx
import { SafeAreaView } from 'react-native-safe-area-context';

export default function HomeLayout() {
    return (
        <SafeAreaView
            style={{ flex: 1, backgroundColor: '#fff' }} // 余白部分のカラーを白に設定
            edges={['top']} // タブナビゲーションの上部にスペースを確保するために 'top' を指定（top, bottomから選択）
        >
            <Text>こんにちは</Text> ← 上部の日付とかの場所に被らなくなる
        </SafeAreaView>
    );
}
```

## どんな時に使うか

### 使う場面

- headerShown: falseのとき
  - デフォルトのヘッダーが無いため自分で余白確保が必要
- モーダル画面の上部
  - モーダルもステータスバーに被ることがある
- 下部に固定バーを置くとき
  - ホームバーに被らないように下端も対応

### 使わなくてよい場面

- Stackのヘッダーを表示しているとき
  - ヘッダーが自動でステータスバー分の余白を取る
- Tabsのフッターの中身
  - フッター自体が下端を処理している
- 画面の中央や中段
  - 上下端に触れない部分は対応不要
  - ★余白は重複してしまうので、必要な箇所だけに設定すること
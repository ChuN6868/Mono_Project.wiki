# 概要

## SafeAreaView

SafeAreaViewは「ステータスバーやノッチを避けて安全領域にコンテンツを配置する」コンポーネント

```tsx
import { SafeAreaView } from 'react-native-safe-area-context';

export default function HomeLayout() {
    return (
        <SafeAreaView
            style={{ flex: 1, backgroundColor: '#f5f5f5' }}
            edges={['top']}
        >
            <Text>こんにちは</Text> ← 上部の日付とかの場所に被らなくなる
        </SafeAreaView>
    );
}
```
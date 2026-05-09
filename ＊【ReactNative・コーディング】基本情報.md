# 概要

## ReactNativeで使えるタグについて

ReactNativeではHTMLタグは使用不可であり、代わりに下記のタグを使用する。

Web（HTML） | React Native
-- | --
div | View
p | Text
h1 | Text
span | Text
img | Image
button | Pressable / Button

## import先について

ViewやTextタグを使う際のインポート方法

```tsx
// VScodeが他の場所からインポートしようとしてくるので注意！
import { Text, View } from 'react-native';

export const HelloHoge = () => {
    return (
        <View>
            <Text>Hello Hoge</Text>
        </View>
    )
}
```

## コメントの書き方について

ReactNativeでのコメント方法（`// コメント`のようには書けないので注意）
```jsx
{/* これがコメント */}
```

## 他のコンポーネントの呼び出し方

あるコンポーネント内に上記のHelloHoge.tsxを呼び出して表示させたい場合。

```tsx
import { HelloHoge } from '@/src/features/hogehoge/components/HelloHoge';

export default function HomeScreen() {
  return (
      {/* ここにHelloHogeコンポーネントを呼び出し */}
      <HelloHoge />
  );
}
```
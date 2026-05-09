# 概要

## ReactNativeで使えるタグについて

ReactNativeではHTMLタグは使用不可であり、代わりに下記のタグを使用する。

HTMLタグ | React Native
-- | --
div | View
span | Text
p | Text
h1 | Text
button | Pressable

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
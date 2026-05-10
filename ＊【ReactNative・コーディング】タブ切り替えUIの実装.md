# 概要

## 必要な準備

下記のnpm installが必要

```cmd
npm install @react-navigation/material-top-tabs
```

## 実装例

```tsx
import {
    createMaterialTopTabNavigator,
    MaterialTopTabNavigationOptions,
    MaterialTopTabNavigationEventMap,
} from '@react-navigation/material-top-tabs';
import { ParamListBase, TabNavigationState } from '@react-navigation/native';
import { SafeAreaView } from 'react-native-safe-area-context';

const { Navigator } = createMaterialTopTabNavigator();

const MaterialTopTabs = withLayoutContext<
    MaterialTopTabNavigationOptions,
    typeof Navigator,
    TabNavigationState<ParamListBase>,
    MaterialTopTabNavigationEventMap
>(Navigator);

export default function HomeLayout() {
    return (
            <MaterialTopTabs
                screenOptions={{
                    tabBarLabelStyle: {
                        fontSize: 14,
                        fontWeight: '600',
                    },
                    tabBarActiveTintColor: '#2196F3',
                    tabBarInactiveTintColor: '#999',
                    tabBarIndicatorStyle: {
                        backgroundColor: '#2196F3',
                        height: 3,
                    },
                    tabBarStyle: {
                        backgroundColor: '#fff',
                    },
                }}
            >
                <MaterialTopTabs.Screen name="index" options={{ title: 'すべて' }} />
                <MaterialTopTabs.Screen name="food" options={{ title: '非常食' }} />
                <MaterialTopTabs.Screen name="drink" options={{ title: '飲み物' }} />
            </MaterialTopTabs>
    );
}
```
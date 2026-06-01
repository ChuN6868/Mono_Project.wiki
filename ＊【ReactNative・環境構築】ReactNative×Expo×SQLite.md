[ReactNative目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90ReactNative%E3%80%91%E7%9B%AE%E6%AC%A1)

# 概要

スマホのローカル端末で、SQLite（RDB）が起動してデータを保存する仕組みを実装

## メリット・デメリット

- メリット
  - ユーザー数が増えても、各端末内に各自のDBを構築するため管理の負荷はゼロ
  - 開発も簡単
- デメリット
  - ローカルでしか保存されないため、データ移行や家族間共有などができない

## 開発時の構築手順

### Step1: SQLite導入

```
npx expo install expo-sqlite
```

### Step2: database、schema、migration、seedファイルの作成

`src/db/database.ts`ファイルの中身を下記のように作成

```ts
import * as SQLite from 'expo-sqlite';

// DB接続（シングルトン）
export const db = SQLite.openDatabaseSync('myapp.db'); // データベース名は自由（myapp.db）
```

`src/db/schema.ts`ファイルの中身を下記のように作成

```ts
export const USER_TABLE = `
CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE,
  created_at TEXT NOT NULL
);
`;
```

`src/db/migrations.ts`ファイルの中身を下記のように作成

```ts
import { db } from './database';
import { USER_TABLE } from './schema';
import { seedUsers } from './seed';

export function migrate() {
  // テーブル作成
  db.execSync(USER_TABLE);

  // 初期データ投入
  seedUsers();
}
```

`src/db/seed.ts`ファイルの中身を下記のように作成

```ts
import { db } from './database';

/**
 * 初期ユーザーデータ投入（開発用）
 * ※すでにデータがある場合は何もしない
 */
export function seedUsers() {
  // ★重要：すでにデータがあるならスキップ
  const result = db.getFirstSync<{ count: number }>(
    `SELECT COUNT(*) as count FROM users`
  );

  if (result?.count && result.count > 0) {
    return;
  }

  const users = [
    { name: 'Taro Yamada', email: 'taro@example.com' },
    { name: 'Hanako Suzuki', email: 'hanako@example.com' },
    { name: 'John Doe', email: 'john@example.com' },
  ];

  for (const user of users) {
    db.runSync(
      `
      INSERT INTO users (name, email, created_at)
      VALUES (?, ?, ?)
      `,
      [
        user.name,
        user.email,
        new Date().toISOString(),
      ]
    );
  }
}
```

### Step3: repositoryファイルの作成

`src/repositories/hogeRepository.ts`の中身を下記のように作成

```ts
import { db } from "../db/database";

export type User = {
  id: number;
  name: string;
  email: string;
  created_at: string;
};

/**
 * ユーザー一覧取得
 */
export function getUsers(): User[] {
  return db.getAllSync<User>(
    `SELECT * FROM users ORDER BY id DESC`
  );
}

/**
 * ユーザー1件取得
 */
export function getUserById(id: number) {
  return db.getFirstSync(
    `SELECT * FROM users WHERE id = ?`,
    [id]
  );
}

/**
 * ユーザー作成
 */
export function createUser(
  name: string,
  email: string
) {
  db.runSync(
    `INSERT INTO users (name, email, created_at)
     VALUES (?, ?, ?)`,
    [name, email, new Date().toISOString()]
  );
}

/**
 * ユーザー更新
 */
export function updateUser(
  id: number,
  name: string,
  email: string
) {
  db.runSync(
    `UPDATE users
     SET name = ?, email = ?
     WHERE id = ?`,
    [name, email, id]
  );
}

/**
 * ユーザー削除
 */
export function deleteUser(id: number) {
  db.runSync(
    `DELETE FROM users WHERE id = ?`,
    [id]
  );
}
```

### Step4: step2で作成したファイルの実行

`app/_layout.tsx`のファイルに下記を追加

```tsx
import { useEffect } from 'react';
import { migrate } from '@/src/db/migrations';

export default function RootLayout() {
  // ★ここが重要（DB初期化）
  useEffect(() => {
    migrate();
  }, []);

  return (
    // 割愛
  );
}
```

### Step5: 画面からrepositoryファイルを呼び出し、DB操作の実行

任意の画面で下記のように記述し、DB操作を実行

```tsx
import { getUsers } from '@/src/repositories/hogeRepository';
import { useEffect, useState } from 'react';
import { View, Text, FlatList } from 'react-native';

/**
 * Userテーブルの型定義
 * SQLiteから取得したデータの構造を表す
 */
type User = {
  id: number;
  name: string;
  email: string;
  created_at: string;
};

export default function TabTwoScreen() {
  /**
   * 画面表示用のユーザー一覧ステート
   * 初期値は空配列
   */
  const [users, setUsers] = useState<User[]>([]);

  /**
   * 画面初回表示時にユーザーデータを取得
   *
   * ※useEffect([])なのでマウント時に1回だけ実行される
   * ※Repository層からDBデータを取得してstateに反映
   */
  useEffect(() => {
    // SQLiteからユーザー一覧を取得
    const data = getUsers();

    // 取得したデータをstateに保存し画面再レンダリング
    setUsers(data);
  }, []);

  return (
    <View style={{ flex: 1, padding: 16 }}>
      {/* 画面タイトル */}
      <Text style={{ fontSize: 20, fontWeight: 'bold', marginBottom: 12 }}>
        Users
      </Text>

      {/* ユーザー一覧のリスト表示 */}
      <FlatList
        data={users} // 表示するデータ配列
        keyExtractor={(item) => item.id.toString()} // 一意キー（React最適化用）
        renderItem={({ item }) => (
          <View
            style={{
              padding: 12,
              borderBottomWidth: 1,
              borderColor: '#ddd',
            }}
          >
            {/* ユーザー名 */}
            <Text style={{ fontSize: 16 }}>{item.name}</Text>

            {/* メールアドレス（補助情報） */}
            <Text style={{ color: 'gray' }}>{item.email}</Text>
          </View>
        )}
      />
    </View>
  );
}
```
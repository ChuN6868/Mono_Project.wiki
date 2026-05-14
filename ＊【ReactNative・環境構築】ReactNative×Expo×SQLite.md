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
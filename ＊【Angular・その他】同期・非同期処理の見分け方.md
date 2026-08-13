[Angular目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91%E7%9B%AE%E6%AC%A1)

---

非同期処理の場合は適切にasyncやawaitを使う必要が出てくる。

どんなメソッドだと非同期処理になるのか？

## 非同期処理になるパターン一覧

### 1. Observable + subscribe（今回のケース）

```typescript
// 非同期：subscribeのコールバックは後から実行
someMethod(): void {
  this.httpClient.get('/api').subscribe(data => {
    this.result = data;  // ← 後から実行
  });
}  // ← すぐにreturn
```

### 2. Promise + then

```typescript
// 非同期：thenのコールバックは後から実行
someMethod(): void {
  fetch('/api').then(response => {
    this.result = response;  // ← 後から実行
  });
}  // ← すぐにreturn
```

### 3. setTimeout / setInterval

```typescript
// 非同期：指定時間後に実行
someMethod(): void {
  setTimeout(() => {
    this.result = 'done';  // ← 1秒後に実行
  }, 1000);
}  // ← すぐにreturn
```

### 4. async/await（awaitなしで呼び出した場合）

```typescript
// asyncメソッドをawaitなしで呼ぶと待たない
async loadData(): Promise<void> {
  const data = await this.httpClient.get('/api').toPromise();
  this.result = data;
}

// ❌ awaitなしで呼ぶと待たない
someMethod(): void {
  this.loadData();  // ← 待たずに次へ進む
  console.log(this.result);  // ← まだundefined
}
```

### 5. イベントリスナー / コールバック

```typescript
// 非同期：イベント発生時に実行
someMethod(): void {
  document.addEventListener('click', () => {
    this.clicked = true;  // ← クリック時に実行
  });
}  // ← すぐにreturn
```

### 6. requestAnimationFrame

```typescript
// 非同期：次のフレームで実行
someMethod(): void {
  requestAnimationFrame(() => {
    this.rendered = true;  // ← 次フレームで実行
  });
}
```

---

## 見分け方のポイント

| パターン | キーワード | 非同期？ |
|----------|-----------|---------|
| `.subscribe()` | Observable | ✅ 非同期 |
| `.then()` | Promise | ✅ 非同期 |
| `setTimeout` / `setInterval` | タイマー | ✅ 非同期 |
| `addEventListener` | イベント | ✅ 非同期 |
| `async` 関数を `await` なしで呼ぶ | Promise | ✅ 非同期 |
| `await` で待つ | Promise | 待つ |
| `firstValueFrom()` + `await` | Observable → Promise | 待つ |

---

## 簡単な見分け方

**「コールバック関数（`() => {}`）を渡している」** 場合は、ほぼ非同期です。

```typescript
// コールバックを渡している → 非同期
something.subscribe(() => { ... });
something.then(() => { ... });
setTimeout(() => { ... }, 1000);
element.addEventListener('click', () => { ... });
```

---

## 結果を待ちたい場合の対処法

| 元のパターン | 待つ方法 |
|-------------|----------|
| `subscribe` | `new Promise` + `resolve` または `firstValueFrom` |
| `then` | `await` |
| `setTimeout` | `new Promise` + `resolve` |
| `async`関数 | `await` で呼ぶ |
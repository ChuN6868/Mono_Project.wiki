[Angular目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Angular%E3%80%91%E7%9B%AE%E6%AC%A1)

---

# テキストエリアの自動リサイズ
入力文字量に応じた自動リサイズを実装する

## 実装コード
自動リサイズをすると、DOMの書き換えによってスクロールバーの位置が画面上部に移動してしまうことがある。<br>
その場合の対処法が下記のコード。

```html
<textarea
  matInput
  formControlName="body"
  [attr.maxlength]="BODY_MAX_LENGTH"
  #bodyTextarea
  class="body-textarea"
  (input)="hogeTextareaInput($event)"
></textarea>
```

```typescript
public hogeTextareaInput(ev: Event): void {
    const ta = ev.target as HTMLTextAreaElement | null;
    if (!ta) return;
    const textarea =
      ev.target instanceof HTMLTextAreaElement ? ev.target : null;
    if (!textarea) return;
    /** スクロール位置の保持 */
    const mainContent = document.querySelector('.main-content');
    const scrollTop =
      mainContent instanceof HTMLElement ? mainContent.scrollTop : 0;
    const before = textarea.value;
    const before = ta.value;
    const max = this.BODY_MAX_LENGTH;
    // 100文字制限
    const normalized = before.length > max ? before.substring(0, max) : before;
    // カーソル維持
    const pos = ta.selectionStart ?? normalized.length;
    const pos = textarea.selectionStart ?? normalized.length;
    // DOM値が変わった場合のみDOM操作
    if (normalized !== before) {
      ta.value = normalized;
      textarea.value = normalized;
      const newPos = Math.min(pos, normalized.length);
      ta.setSelectionRange(newPos, newPos);
      textarea.setSelectionRange(newPos, newPos);
    }
    // ReactiveFormsへは常に同期（文字数カウンター表示を常に正しく更新するため）
    this.form.get('body')?.setValue(normalized);
    /** テキストエリアの高さの自動調整 */
    textarea.style.height = 'auto';
    textarea.style.height = `${textarea.scrollHeight}px`;
    /** スクロール位置を復元 */
    if (mainContent) {
      mainContent.scrollTop = scrollTop;
    }
  }
```
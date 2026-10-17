---
icon: lucide/globe-code
---

# Browser Script

## Force Allow Paste

```ts
var allowPaste = function (e) {
  e.stopImmediatePropagation();
  return true;
};
document.addEventListener("paste", allowPaste, true);
```

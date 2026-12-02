# Combinatorial Calculator

組合計算機（課程專題）。純前端單一檔案，用瀏覽器開啟 `index.html` 即可使用，不需要安裝或伺服器。

**Demo:** https://s9988766-creator.github.io/CourseProject-combinatorial-calculator/

## 功能

| 區塊 | 輸入 | 輸出 |
|---|---|---|
| 排列組合 | n, r | P(n,r)、C(n,r)、n^r、C(r+n−1, r) |
| 特殊數列 | n | 前 n 項 Catalan、三角形數、調和數、Fibonacci、Lucas |
| Eulerian 數 | m, k | a(m,0) … a(m,m−1)，並標出 a(m,k) |
| Stirling 數（第二類） | m, n | S(m,1) … S(m,n) |
| 加分題：物件分配 | m, n | m 個物件放入 n 個容器的 8 種情況 |

所有運算使用 JavaScript `BigInt`，結果為精確整數，沒有浮點誤差。調和數同時顯示精確分數。

## 約定

- 數列索引從 1 開始（Catalan 為 1, 2, 5, 14, …）。
- a(m,k) 為 m 的排列中恰有 k 個上升的個數。
- p(m,n) 為整數 m 恰好拆成 n 個正整數之和（不計順序）的方法數。
- 0^0 = 1。

## 本機執行

```bash
open index.html
```

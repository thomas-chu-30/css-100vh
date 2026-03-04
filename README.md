# 行動裝置上的 100vh 問題與現代視窗單位

前端在行動裝置上常遇到：**明明設定了 `100vh`，底部的按鈕或選單卻被瀏覽器的網址列（Address Bar）擋住。** 本專案以實際 HTML/CSS Demo 示範問題成因，以及如何用新版視窗單位（`svh`、`dvh`、`lvh`）解決。

---

## 為什麼 `100vh` 在手機上會壞掉？

在行動瀏覽器（如 iOS Safari、Chrome）中，網址列會隨捲動伸縮，**可視區域**不斷變化：

- **`100vh` 在行動端** 通常等於「網址列**縮小時**的最大高度」。
- 當網址列**顯示**時，瀏覽器並不會重新計算 `vh`。
- **後果**：Hero 區塊底端按鈕被遮住、出現多餘捲軸，或鍵盤彈出時畫面劇烈跳動。

---

## 現代 CSS 的救星：新版視窗單位

| 單位 | 名稱 | 說明 | 最佳使用情境 |
|------|------|------|--------------|
| **`svh`** | **Small** Viewport Height | **最小**可視高度（假設網址列始終存在）。最安全，內容不會被擋住。 | **Hero Section、首頁大圖**（穩定、不跳動） |
| **`dvh`** | **Dynamic** Viewport Height | **動態**可視高度（隨網址列伸縮即時改變）。 | **聊天室、全螢幕 Modal**（精確填滿） |
| **`lvh`** | **Large** Viewport Height | **最大**可視高度（假設網址列完全隱藏）。 | 特殊背景、較少用 |

---

## 實戰寫法

### 方案 A：最穩定的 Landing Page（Hero Section）

用 `svh` 並以 `vh` 當舊瀏覽器 fallback，避免跳動與被網址列遮擋：

```css
.hero {
  /* 舊瀏覽器 fallback */
  min-height: 100vh;
  /* 現代行動瀏覽器：不被網址列遮擋、不跳動 */
  min-height: 100svh;

  display: grid;
  place-items: center;
}
```

### 方案 B：全螢幕 App 或彈窗（Modal）

需要隨時填滿剩餘空間（含網址列消失時），用 `dvh`：

```css
.modal {
  position: fixed;
  inset: 0;
  height: 100dvh; /* 隨網址列伸縮動態調整 */
  overflow: auto;
}
```

### Fallback 原則

先寫 `100vh`，再寫 `100svh` / `100dvh`，讓不支援新單位的舊裝置仍能正常顯示。

---

## 如何本地預覽

在專案目錄下執行（需已安裝 Node.js）：

```bash
 npx serve -s . -l 3000
```

預設會在本機啟動靜態檔案伺服器（例如 `http://localhost:3000`），即可在瀏覽器開啟：

- `http://localhost:3000/index.html` — 建議寫法（svh / dvh）
- `http://localhost:3000/index-100vh.html` — 對照版（純 100vh）

若要指定埠號，例如 5000：

```bash
npx serve -l 5000
```

---

## 本專案 Demo

| 檔案 | 說明 |
|------|------|
| **`index.html`** | 使用 `svh` / `dvh` 的建議寫法：Hero + 全螢幕 Modal 範例。 |
| **`index-100vh.html`** | 僅使用 `100vh` 的對照版，可在手機上比較底部被擋、捲軸等問題。 |

建議在**實機**（或 Chrome DevTools 裝置模擬）開啟兩個頁面，捲動、縮放網址列比對差異。

---

## 總結

1. **不要只依賴 `100vh`**：在手機上它不等於「你看到的螢幕高度」。
2. **穩定首屏**：用 `svh`，避免底部按鈕被擋、畫面跳動。
3. **精確填滿**：用 `dvh`，適合 Dashboard、Web App、全螢幕 UI。
4. **記得 Fallback**：先寫 `vh` 再寫 `svh` / `dvh`。

---

## 參考

- [Why 100vh breaks on mobile and what to use instead](https://medium.com/@TusharKanjariya/why-100vh-breaks-on-mobile-and-what-to-use-instead-a4e65cb2797f) — Tushar Kanjariya, Medium

---
name: pros-cons-ppt
description: >
  Use this skill whenever the user wants to compare two things, list pros and cons, or generate
  a one-page PowerPoint showing advantages and disadvantages — for ANY topic. This includes
  tech products, tools, programming languages, frameworks, business decisions, strategies,
  career choices, policies, lifestyle options, or anything else. Triggers include:
  "pros and cons", "優缺點", "比較 X 和 Y", "幫我做一張比較的 PPT", "列出 X 的優缺點",
  "advantages and disadvantages", "X vs Y", "應不應該用 X", or any request to make a
  comparison slide. Always use this skill for comparison-style single-slide PPTX generation,
  regardless of the subject matter.
---

# Pros & Cons PPT Skill（通用版）

產生一張深色主題、專業設計的單頁 PowerPoint，適用於**任何主題**的優缺點分析或雙物件比較。

---

## 支援的主題類型

| 類別 | 範例 |
|------|------|
| 程式語言 / 框架 | Python vs JS、React vs Vue、用不用 TypeScript |
| 科技產品 / 工具 | Mac vs Windows、VS Code vs Vim、用不用 Docker |
| 商業決策 / 策略 | 自建 vs 外包、IPO vs 私募、進軍新市場 |
| 職涯 / 生活選擇 | 新創 vs 大公司、遠端 vs 辦公室 |
| 任何其他主題 | 電動車 vs 燃油車、移民 vs 留台… |

---

## 輸入格式

使用者可以提供：
- **單一物件**：分析它的 pros / cons（例如「分析遠端工作」）→ 左欄 PROS、右欄 CONS
- **兩物件比較**：左欄 A、右欄 B（例如「React vs Vue」）
- **語言**：跟著使用者語言走，預設繁體中文

如果使用者沒有提供足夠資訊，詢問：
1. 分析什麼？（一或兩個物件）
2. 各幾點？（預設 3 點，最多 4 點）

---

## 輸出規格

預設產生 **2 頁** PPT：

| 頁數 | 內容 |
|------|------|
| Slide 1 | Pros & Cons 卡片（3 點或 4 點模式） |
| Slide 2 | 多維度雷達圖 + 右側分數明細表 |

兩頁共用：深色背景 `0D1117`、標題列、頁碼指示器、底部 footer。

---

## 製作流程

### Step 1：判斷主題類型，選配色

根據主題從下表選色，**讓顏色呼應主題**：

| 主題 | 左欄 / A色 | 右欄 / B色 | 右欄文字 |
|------|-----------|-----------|----------|
| 程式語言 / 框架 | `0A6EBD` 藍 | `3FB27F` 綠 | `FFFFFF` |
| 科技 / 工具     | `0D9488` 青 | `7C3AED` 紫 | `FFFFFF` |
| 商業 / 策略     | `1F6FEB` 藍 | `F78166` 橘 | `FFFFFF` |
| 職涯 / 生活     | `059669` 綠 | `D97706` 琥珀 | `FFFFFF` |
| 通用 fallback   | `1F6FEB` 藍 | `6E40C9` 紫 | `FFFFFF` |

固定色（不變）：
```
背景：        0D1117
標題列底色：  161B22
卡片底色：    161B22
PROS 左邊框： 2EA043
CONS 左邊框： F85149
主文字：      C9D1D9
副文字：      8B949E
```

---

### Step 2：準備內容

**Slide 1 — Pros/Cons 條目**
每點控制在 **18 字以內**（中文），確保卡片不爆版。
根據使用者要求選擇 3 點或 4 點模式：

| 點數 | PROS卡片高度 | CONS卡片高度 | PROS卡片 y | CONS卡片 y |
|------|-------------|-------------|-----------|-----------|
| 3 點 | 1.30"       | 1.35"       | 1.50"     | 2.88"     |
| 4 點 | 1.52"       | 1.52"       | 1.50"     | 3.10"     |

**Slide 2 — 雷達圖維度**
為比較的兩物件設計 **5–7 個評分維度**（0–100 分），維度要有鑑別度（避免兩者分數相近）。
例如：學習曲線、生態系規模、效能、開發體驗、企業採用、行動端支援。

---

### Step 3：Slide 1 佈局（Pros & Cons）

```
標題列：    x:0    y:0     w:10   h:0.78
頁碼（1）： x:8.55 y:0.18  w:0.4  h:0.42  填色=主題色（亮）
頁碼（2）： x:9.05 y:0.18  w:0.4  h:0.42  填色=21262D（暗）
欄標頭：    y:0.88  h:0.52
左欄：      x:0.28  w:4.24
右欄：      x:5.48  w:4.24
分隔線：    x:4.88  y:0.82  h:4.55
PROS卡片：  y: 見上表
CONS卡片：  y: 見上表
Footer：    y:5.28  h:0.345
```

---

### Step 4：Slide 2 佈局（圖表頁）

```
標題列：    同 Slide 1（頁碼顏色互換：1暗 2亮）
雷達圖：    x:0.5  y:0.95  w:5.8  h:4.4
            chartColors: [左欄色, 右欄色]
            chartArea: { fill: { color: "161B22" }, border: { color: "21262D", pt: 1 } }
            showLegend: true, legendPos: "b"

右側分數表：x:6.55  y:0.92  w:3.15
  表頭列：  h:0.38，背景 161B22
  資料列：  h:0.52，交錯背景 161B22 / 12121A
  每列包含：
    - 維度名稱（左）
    - A 物件：進度條（bg:21262D，fill:左欄色）+ 數字
    - B 物件：進度條（bg:21262D，fill:右欄色）+ 數字
    進度條：w:0.82，bar寬 = 0.82 × score/100
```

參考 `/mnt/skills/public/pptx/pptxgenjs.md` 查閱 Radar chart API。

---

### Step 5：QA 檢查

```bash
python -m markitdown output.pptx
```

確認：所有 pros/cons 文字完整、圖表資料列正確、無截斷。

### Step 6：輸出

```bash
cp output.pptx /mnt/user-data/outputs/<主題名稱>-pros-cons.pptx
```

用 `present_files` 提供給使用者。

---

## 單物件模式（只分析一個東西）

當使用者只給一個物件（例如「分析微服務架構」）：
- Slide 1：左欄 PROS、右欄 CONS（欄標頭都顯示物件名稱）
- Slide 2：改用長條圖（BAR），顯示各維度「優勢分數」
- Footer 結語改為「如何揚長避短的建議方向」

---

## 常見錯誤

- ❌ `color: "#FFFFFF"` → ✅ `color: "FFFFFF"`（PptxGenJS 不接受 `#` 前綴）
- ❌ 重用同一個 shadow 物件 → ✅ 每次建立新物件 `{ type:"outer", blur:7, offset:2, angle:135, color:"000000", opacity:0.28 }`
- ❌ 每點超過 18 字導致卡片爆版 → ✅ 精簡文字
- ❌ `"•"` unicode bullet → ✅ `bullet: true`
- ❌ icon 圓形背景用 `21262D`（深灰）→ 深色背景下幾乎消失，✅ 改用主題色（如 `0A6EBD`）讓 icon 明顯跳出
- ❌ 雷達圖軸標籤（100/50/0）用預設色 → 深色背景下幾乎看不見，必須明確設定：
  ```
  valAxisLabelColor: "E6EDF3"
  catAxisLabelColor: "E6EDF3"
  valGridLine: { color: "4A5568", size: 1 }
  catGridLine: { color: "4A5568", size: 1 }
  legendColor: "C9D1D9"
  ```
- ❌ 右側分數表數字用 `8B949E`（暗灰）→ ✅ 改用 `E6EDF3`（亮白）+ `bold: true`
- ❌ 右側維度名稱用 `C9D1D9` → ✅ 改用 `E6EDF3` + `bold: true`

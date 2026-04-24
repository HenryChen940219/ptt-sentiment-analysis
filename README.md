# PTT 批踢踢論壇情感分析系統

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22c55e)
![NLP](https://img.shields.io/badge/NLP-SnowNLP%20%2B%20OpenCC-f97316)
![GUI](https://img.shields.io/badge/GUI-Tkinter-6366f1)

> 資料分析期末專題 ── 以自然語言處理技術分析 PTT 批踢踢論壇各版面的情感傾向

---

## 專案介紹

本專案透過爬取 **PTT 批踢踢論壇**六個熱門版面的文章標題與內文，結合 **OpenCC 繁簡轉換**與 **SnowNLP 情感分析模型**，對文字進行正面／負面／中立三分類，並提供：

- 互動式 **Tkinter GUI** 介面（支援「僅標題」或「標題 + 內文」兩種分析模式）
- 長條圖 + 圓餅圖雙圖表
- **文字雲**視覺化（全部／正面／負面）
- **跨版面批次比較**圖
- CSV／Excel／PDF 多格式匯出

**研究問題：** 不同主題的 PTT 版面，使用者的發文情感是否有顯著差異？

---

## 執行畫面

### GUI 主視窗
![GUI](screenshots/gui.png)

### PDF 報告範例
![PDF Report](screenshots/report_sample.png)

### 分析資料範例（CSV）
![Data Sample](screenshots/data_sample.png)


---

## 版面對應

| 看板代號 | 主題 | 首頁網址 |
|---------|------|---------|
| `HatePolitics` | 時事政治 | https://www.ptt.cc/bbs/HatePolitics/index.html |
| `Gossiping` | 八卦 | https://www.ptt.cc/bbs/Gossiping/index.html |
| `movie` | 電影 | https://www.ptt.cc/bbs/movie/index.html |
| `Baseball` | 棒球 | https://www.ptt.cc/bbs/Baseball/index.html |
| `MobileComm` | 手機科技 | https://www.ptt.cc/bbs/MobileComm/index.html |
| `joke` | 笑話 | https://www.ptt.cc/bbs/joke/index.html |

---

## 情感分析流程

```
PTT 看板列表頁（繁體中文標題）
        │
        ▼
  [可選] 進入各篇文章頁爬取主文
  div#main-content（移除表頭 / 推文 / 簽名，取前 600 字）
        │
        ▼
  合併「標題 + 內文」（或僅標題）
        │
        ▼
  OpenCC 繁 → 簡 轉換
  （提升 SnowNLP 對繁體的準確率）
        │
        ▼
  SnowNLP.sentiments（輸出 0.0 ~ 1.0）
        │
        ▼
  > 0.55  →  正面 Positive
  < 0.45  →  負面 Negative
  其他    →  中立 Neutral
```

---

## 技術棧

| 功能 | 工具 |
|------|------|
| 網頁爬蟲 | `requests` + `BeautifulSoup4`（無需 Selenium / ChromeDriver）|
| 情感分析 | `SnowNLP` + `opencc-python-reimplemented` |
| 資料視覺化 | `Matplotlib` + `WordCloud` |
| GUI 介面 | `Tkinter` |
| 資料處理 | `Pandas` |
| 報告產生 | `ReportLab` |

---

## 環境需求

- Python 3.10+
- Windows（字型使用微軟正黑體，Mac/Linux 需修改 `FONT_PATH`）

### 安裝依賴套件

```bash
pip install snownlp opencc-python-reimplemented requests beautifulsoup4 \
            matplotlib wordcloud pandas openpyxl reportlab
```

---

## 使用方式

### 方式一：Jupyter Notebook（推薦）

```bash
jupyter lab
# 或
jupyter notebook
```

開啟 `資料分析專題.ipynb`，依序執行各 Cell：

| Cell | 功能 | 說明 |
|------|------|------|
| **Cell 1** | 套件引入 & 全域設定 | ⚠️ 必須最先執行 |
| **Cell 2** | 爬蟲 & 分析工具函式 | ⚠️ 必須在 Cell 1 後執行 |
| **Cell 3** | 單版面快速測試 | 取消最後一行 `#` 後執行 |
| **Cell 4** | 批次分析全版面 | 結果存至 `results/` |
| **Cell 5** | 文字雲分析 | 需先有 `result` 物件 |
| **Cell 6** | 完整 GUI 應用程式 | 執行後開啟互動視窗 |

### 方式二：VS Code

直接開啟 `資料分析專題.ipynb`，選擇 Python 核心後逐 Cell 執行。

---

## 專案結構

```
資料分析期末專題/
├── 資料分析專題.ipynb    # 主程式（Jupyter Notebook）
├── results/              # 分析輸出（CSV / Excel 資料檔）
│   ├── movie_data.csv
│   ├── baseball_data.csv
│   └── ...
├── reports/              # PDF 報告輸出（範例）
│   ├── movie_sentiment_report.pdf
│   ├── baseball_sentiment_report.pdf
│   └── ...
├── README.md
├── LICENSE
└── .gitignore
```

---

## GUI 功能介紹

| 元件 | 功能 |
|------|------|
| 看板下拉選單 | 選擇要分析的 PTT 版面 |
| 頁數設定 | 每頁約 20 篇，建議 1~5 頁 |
| 含內文（較準確） | 勾選後進入每篇文章頁爬取主文，情感訊號更豐富（稍慢）|
| 開始分析 | 爬取選定版面並進行情感分析 |
| 繪製圖表 | 顯示長條圖 + 圓餅圖 |
| 匯出 CSV | 儲存完整分析資料 |
| 匯出 Excel | 儲存含統計摘要的 Excel（2 sheets）|
| 產生 PDF 報告 | 生成含圖表的 PDF 報告 |
| 文字雲 | 顯示全部／正面／負面文字雲 |
| 跨版面比較 | 批次分析所有版面並比較（可選是否含內文）|
| 推薦 | 基於分析結果的版面推薦 |

---

## 注意事項

- PTT 八卦版（Gossiping）需要通過年齡確認，程式已自動處理（`over18` Cookie）
- 建議每版面爬取 1~5 頁（每頁約 20 篇文章）
- **含內文模式**：每篇需額外發送 HTTP 請求，速度約 5~8 秒／頁；`僅標題` 模式約 1 秒／頁
- SnowNLP 原訓練於簡體中文語料，本專案透過 OpenCC 轉換以提升繁體準確率

---

## 授權

Copyright (c) 2026 CHI-YU, CHEN (HenryChen940219)

本專案採用 [MIT License](LICENSE) 授權。

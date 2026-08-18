# 🌟 AI 作品集 (AI Portfolio - Interactive Web Suite)

> 精選 3 款現代化純前端互動 Web 應用，涵蓋**商業智能數據分析**、**地理圖資旅遊探索**與**健康生活習慣打卡**。  
> 採用純前端架構、100% 響應式設計 (RWD)，免安裝後端，點擊即可暢快體驗！

---

## 📸 專案首頁特色

- 🎨 **現代玻璃擬態 (Glassmorphism)**：高質感深色科技風與明亮風格，支援一鍵深淺主題切換（自動記憶於 `localStorage`）。
- 📱 **全裝置 RWD 支援**：手機、平板、電腦螢幕自適應排版。
- 🔍 **即時分類與搜尋**：支援依「全部作品」、「數據分析」、「旅遊地圖」、「健康生活」分類及關鍵字即時篩選。
- 👁 **內嵌即時預覽視窗**：免跳出首頁即可快速體驗應用，並支援「桌面全寬 / 平板 / 手機」多種視窗尺寸切換。

---

## 🎮 收錄作品介紹

### 1. 📊 業績預算與訂單達成率分析儀表板 (`BusinessAnalysis_v01.html`)
* **類別**：商業智能 / 數據分析
* **技術棧**：`ECharts 5.4`、`SheetJS (xlsx)`、`Tailwind CSS`、`Lucide Icons`
* **功能亮點**：
  - KPI 目標達成率即時動態計算與視覺化圖表。
  - 各區域訂單多維度趨勢分析與即時條件篩選。
  - 支援 Excel 檔案匯入解析與報表資料匯出。

---

### 2. 🗺 台灣玩透透 | 互動旅遊地圖 (`TaiwanTouristMap_v01.html`)
* **類別**：旅遊探索 / 地理圖資
* **技術棧**：`Leaflet.js`、`OpenStreetMap`、`FontAwesome`、`Tailwind CSS`
* **功能亮點**：
  - 整合 Leaflet 互動地圖與全台各縣市景點標記。
  - 自然景觀、在地美食、人文古蹟等主題標籤快速篩選。
  - 景點詳細介紹卡片與旅遊路線導引。

---

### 3. 💧 每日喝開水統計與紀錄 (`hydroation_Tracker_v01.html`)
* **類別**：健康生活 / 習慣打卡
* **技術棧**：`Chart.js`、`Canvas Confetti`、`Tailwind CSS`、`Lucide Icons`
* **功能亮點**：
  - 趣味動態波浪水位即時視覺回饋。
  - 飲水目標達成時的彩花特效祝賀。
  - 每週/每日歷史補水量趨勢統計圖表與客製化目標設定。

---

## 📁 專案檔案結構

```plaintext
AI_Profolio/
├── index.html                  # 作品集首頁 (入口網頁)
├── BusinessAnalysis_v01.html   # 商業分析儀表板
├── TaiwanTouristMap_v01.html   # 台灣互動旅遊地圖
├── hydroation_Tracker_v01.html # 每日喝水紀錄打卡
├── .gitignore                  # Git 忽略設定檔
└── README.md                   # 專案說明文件
```

---

## 🚀 快速開始

本專案為**純前端 (Zero Backend)** 架構，無需安裝任何伺服器或編譯工具：

1. **直接開啟**：
   使用瀏覽器（Chrome / Edge / Firefox / Safari）雙擊打開 `index.html` 即可。
2. **本地靜態伺服器（可選）**：
   ```bash
   # 使用 Python 啟動本地伺服器
   python -m http.server 8000
   
   # 或使用 Node.js serve
   npx serve .
   ```
   瀏覽器造訪 `http://localhost:8000` 即可進入作品集。

---

## 🛠 技術規格

| 項目 | 規格 / 工具 |
| :--- | :--- |
| **結構與腳本** | HTML5, Modern JavaScript (ES6+) |
| **樣式框架** | Tailwind CSS (CDN), CSS Custom Variables |
| **字體與圖示** | Google Fonts (Noto Sans TC, Plus Jakarta Sans), Font Awesome 6.5 |
| **圖表與視覺** | Apache ECharts, Chart.js, Leaflet.js, Canvas Confetti |
| **資料處理** | SheetJS (Excel Parsing), Web Storage API (localStorage) |

---

## 📄 版權與授權

本專案僅供個人作品展示與學習交流使用。

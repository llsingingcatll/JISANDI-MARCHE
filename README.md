# 集散地 JISANDI MARCHE 🎪🌾

> **「不必特地安排，只是某個週末的午後，拐進市集，就遇見了一些值得的事。」**
> 收集台灣各地最有溫度的市集情報，帶你在喧囂的城市裡慢下來，重溫生活的美好。

![Project Stage](https://img.shields.io/badge/Stage-Frontend_Prototype-blue?style=flat-square)
![Bootstrap 5](https://img.shields.io/badge/CSS-Bootstrap_v5.3-7952b3?style=flat-square&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/JS-jQuery_v3.7-0769ad?style=flat-square&logo=jquery&logoColor=white)

「集散地 JISANDI MARCHE」是一個專為台灣市集愛好者設計的情報整合平台。網頁整體風格揉合了**日系極簡**與**古典人文襯線體**的美學，透過「吃、玩、學」三大生活切片，記錄職人、農夫與攤販的土地故事，並提供直覺的市集行事曆與線上擺攤申請入口。

---

## ✨ 網站亮點與核心特色

* **優雅人文視覺與雙語字型：**
  * 精選日本襯線體 `Shippori Mincho`（しっぽり明朝）與 `Noto Serif TC`（思源宋體），營造出溫暖、內斂且極具雜誌感的排版美學。
* **精緻的開場特效（Preloader）：**
  * 網頁載入時提供專屬的 Loading 畫面，結合豐富的市集元素 Icon（餐車、陽傘、購物袋、音樂、樹木）與流暢的進度條動態。
* **沉浸式主題體驗導覽（吃、玩、學）：**
  * **吃，是一種相遇：** 探索古早味傳統粿食、手沖島嶼咖啡、新鮮野菜午餐盒與排隊炸物。
  * **玩，在市集裡迷路：** 手作陶器、山林植物染、角落塔羅占卜。
  * **學，慢下來才看得見：** 食育教育、職人手藝展示、永續生活的實踐。
* **趣味互動——熊熊探頭特效（Bear Peek）：**
  * 當使用者滾動至「最近一場市集」卡片區塊時，左側會觸發彩蛋——一隻可愛的熊熊會悄悄探頭出來向訪客打招呼。
* **流暢的單頁式互動導覽：**
  * 側邊設有快速索引數字導覽列，滾動時會自動高亮（Scrollspy 功能），並支援一鍵平滑滾動（Smooth Scroll）返回頂部。

---

## 🛠️ 技術棧與外部資源

* **網頁架構：** HTML5 / 語意化標籤
* **樣式與圖標：**
  * `Bootstrap v5.3` (整合前端網頁佈局與手風琴 FAQ 元件)
  * `Bootstrap Icons v1.13.1` (高質感線性圖標)
  * 自訂樣式：`./css/Jisandi.css`
* **動態與核心套件：**
  * `jQuery v3.7.1` (DOM 操作、滾動事件與動畫監聽)
  * `Slick Carousel v1.8.1` (全螢幕首頁視覺淡入淡出輪播)
* **地圖整合：** Google Maps Embed API

---

## 📂 專案結構簡介

```檔案結構
├── index.html          # 網站主要核心單頁
├── css/
│   └── Jisandi.css     # 專案客製化核心樣式表
└── img/                # 圖片資源目錄（建議包含以下素材）
    ├── logo.jpg        # 品牌標誌
    ├── carousel1~3.jpg # 首頁 Hero 輪播主視覺
    ├── Hello.jpg       # 左側探頭互動熊熊
    ├── bubble1~2.jpg   # 最近一場市集花絮圓形圖
    ├── eating.jpg      # 「吃」區塊主視覺
    ├── playing.jpg     # 「玩」區塊主視覺
    ├── learning.jpg    # 「學」區塊主視覺
    └── p2-1.jpg ~ p12.jpg # 各攤位、職人與活動故事卡片配圖
```

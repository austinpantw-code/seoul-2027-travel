# THE ART OF TRAVEL — Seoul 2027

Ultra-luxury editorial 電子旅遊手冊（靜態網站，GitHub Pages 部署用）。

一家三口五天首爾家庭旅行：市場、在地生活、全程地鐵公車，與一場 K-pop 朝聖。

## 內容來源

- 唯一內容依據：Google Drive 文件「2027 首爾家庭旅行行程」全文（本地副本 `../source-itinerary.txt`）。
- 所有景點、時間、價格、注意事項逐項保留，未刪減、未捏造。
- 地址僅使用原文三處：THEBLACKLABEL（梨泰院路 214 號）、OA（漢南大路 10 街 6 號）、HYBE（漢江大路 42 號）；其餘地點以名稱查詢導航。

## 待定事項（TO BE CONFIRMED）

- 日期是否定 2027/8/23～8/27：待定
- 長榮航班（BR170 / BR159）票價：待定，未訂；2027 年班表待定
- 住宿（鍾路五街／東大門三人房）：待定，未訂
- KKday DMZ：待定，未訂
- JCB 卡別與貴賓室次數：待定
- 兒子專輯／手燈預算：待定
- 即時天氣：待定，出發前一週查（頁面為 8 月下旬氣候平均，非預報）
- 龍鬚糖小哥休假：2027/8/10 自動確認
- 專輯店比價：2027/8/15 自動比價
- 預算 NT$58,000～68,000 為估算，價格為目前行情，出發前複查

## 檔案

- `index.html` — 單檔網站（內嵌 CSS/JS；Google Fonts + Wikimedia Commons 照片）
- `README.md` — 本說明

## 功能

- 章節導覽 + Active Section Indicator、Smooth Scroll、Scroll To Top
- 每日獨立章節、垂直時間軸
- 每地點 Naver Map 主導航 + Google Maps「VIEW LOCATION ↗」（韓國 Google 不能步行／開車導航，頁面已註明）
- Interactive Checklist（打包／購物，localStorage 保存）
- 每日花費記錄（localStorage 保存，小計與總計即時計算）
- 手機優先（390px 基準、底部導航避開 iPhone Safe Area、無水平捲動）

## 設計規格

- 色彩：Warm Ivory `#F7F5F0`、Pure White `#FFFFFF`、Deep Forest `#263A32`、Charcoal `#282925`、Warm Taupe `#A69B8C`、Champagne Gold `#B49A70`、Soft Stone `#E9E5DC`、Muted Sage `#879184`
- 字體：Cormorant Garamond / Playfair Display + Inter + Noto Serif TC / Noto Sans TC

## 照片

實際載入照片來自 Wikimedia Commons（封面漢江夜景、廣藏市場、明洞、國立中央博物館眺望、首爾市場街景），出處標於頁面照片牆；原始文件的照片出處清單亦完整保留於頁面。其餘景點以編輯式版面呈現並標示「照片待補」，不使用未查證圖片；圖片載入失敗時自動切換為編輯式版面，不出現破圖。

## 如何更新

1. 先更新 Google Drive 原始文件與 `../source-itinerary.txt`，確認待定事項。
2. 編輯 `index.html` 對應章節（每日時間軸在 `id="day1"`～`id="day5"` 區塊；預算在 `id="budget"`；清單項目在頁尾 `<script>` 的 `LISTS`）。
3. 確認日期／航班／住宿後，移除封面與總覽的 `TO BE CONFIRMED` 標記並填入正式資訊。
4. 推送至 GitHub 後，GitHub Pages 會自動重新部署。

## 部署（GitHub Pages）

將 `index.html` 與 `README.md` 放在 repo 根目錄（或 `docs/`），於 repo Settings → Pages 選擇對應 branch / 資料夾即可。

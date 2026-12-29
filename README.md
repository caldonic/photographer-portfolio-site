# 葉光影像 Leaflight Studio 網站

網址：https://caldonic.github.io/photographer-portfolio-site/

葉光影像拍活動紀錄、到府親子、運動賽事、旅拍和商品，主要在台北、新北。網站讓客人先看作品和價格，再填需求單預約。

![電腦版首頁](screenshots/home.jpg)

## 內容

- 作品牆：依活動紀錄、寶寶親子、運動賽事、風景旅拍、商品靜物分類，點圖放大，可以用鍵盤左右切換
- 方案價格：小時紀錄、親子居家、賽事全日，加時與交通費寫在同一區
- 拍攝流程、常見問題（可展開）
- 預約需求單：稱呼、類型、日期、時數、地點、想拍的內容，送出後顯示填寫摘要
- 手機版收合選單，作品牆改兩欄

![作品牆](screenshots/gallery.jpg)
![手機版](screenshots/mobile.jpg)

## 技術

- HTML、CSS、原生 JavaScript，不需要編譯
- 作品圖由 `scene.js` 用 SVG 繪製；換成照片時，把 `index.html` 裡作品資料的 `src` 改成照片路徑
- 需求單目前只在頁面上顯示摘要，不會寄出；要收件可以接 Google 表單、Email 或 LINE 官方帳號

## 執行

純靜態檔案，直接用瀏覽器打開 `index.html`，或放到 GitHub Pages、Netlify 等任何靜態主機。

---
網站設計：Joseph

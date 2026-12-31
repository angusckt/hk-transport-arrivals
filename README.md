# 香港交通到站 | HK Transport Arrivals

一個手機優先的單一 HTML 網頁應用程式，顯示香港主要公共交通的即時到站時間。

A mobile-first, single-file HTML web app showing real-time arrivals for Hong Kong's main public transport.

## 功能 | Features

- 九巴／龍運、城巴路線搜尋、方向及特別班次選擇、站序及下三班到站時間
- 港鐵十條綫、車站搜尋及每個方向下四班列車（目的地、月台及延誤提示）
- 巴士路線小地圖：每站標記、起訖站及選中站不同顏色顯示；站與站之間的直線只表示站序，並非實際行車路線
- 收藏及最近使用項目（儲存在瀏覽器 localStorage）
- 繁體中文／English 切換
- 淺色／深色／跟隨系統主題
- 自動更新及手動重新整理

## 使用方法 | Usage

直接在瀏覽器開啟 `index.html`，或將本 repo 部署到任何靜態網站寄存服務（例如 GitHub Pages）。應用程式需要網絡連線以取得即時班次及地圖圖磚。

Open `index.html` in a browser, or deploy this repository to any static hosting service (such as GitHub Pages). An internet connection is required for live arrivals and map tiles.

## 安裝為 PWA | Install as a PWA

部署到 HTTPS（例如 GitHub Pages）後，可安裝到手機主畫面並以全螢幕開啟：

- Android Chrome：開啟網頁後按「安裝到主畫面」，或用瀏覽器選單的「安裝應用程式」
- iOS Safari：按「分享」→「加入主畫面」

When served over HTTPS (such as GitHub Pages), the app can be installed to the home screen and opens full-screen:

- Android Chrome: tap "Install" in the app, or "Install app" in the browser menu
- iOS Safari: Share → "Add to Home Screen"

## 資料來源 | Data sources

- 九巴／龍運即時到站：<https://data.gov.hk/en-data/dataset/hk-td-tis_21-etakmb>
- 城巴即時到站：<https://data.gov.hk/en-data/dataset/ctb-eta-transport-realtime-eta>
- 港鐵 Next Train：<https://data.gov.hk/en-data/dataset/mtr-data2-nexttrain-data>
- 地圖資料及圖磚：© [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors

即時班次由營運商提供，實際到站時間可能因交通情況而有所不同。

Live arrival data is provided by the operators; actual arrival times may vary with traffic conditions.

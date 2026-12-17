# 金門公車即時地圖 PWA

金門縣公車即時 GPS 位置、路線與到站預估。

- 資料來源：交通部 TDX 運輸資料流通服務（金門縣公車即時動態）
- 僅顯示 10 分鐘內有 GPS 回報的車輛；無回報或舊回報車輛不在地圖上
- 資料端點：`https://tdx-mcp-proxy.nqucsie01-59e.workers.dev/kinmen/buses`（公開唯讀，60 秒快取）
- 地圖：Leaflet + OpenStreetMap

固定連結：https://ccwu0918.github.io/kinmen-buses-map/

## 版本管理

每次發新版：更新 `sw.js` 的 `VERSION`，commit 並推送到 `main`，GitHub Pages 自動更新。

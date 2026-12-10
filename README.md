# Web Library 個人網頁收藏圖書館

書籤圖書館＋ACG 影音漫讀專區＋學習站內容包＋訂閱追更與 Web Push 推播。Node.js 原生 http 伺服器＋NeDB，前端不用打包工具。

## 在本機執行

```
npm install
node server.js
```

預設網址 http://localhost:8090。資料存在 `data/`（第一次執行自動建立，不會進 git）。

## 部署到 Render（免費方案）

1. Render 後台 → New → Blueprint，選這個倉庫，會讀取 `render.yaml`。
2. 在 Environment 填 `VAPID_PUBLIC_KEY`、`VAPID_PRIVATE_KEY`、`VAPID_SUBJECT`（用 `node scripts/gen-vapid.js` 產生）。
3. `AI_KEY_SECRET` 由 Render 自動產生，不要改（改了之後使用者存的 AI key 會全部失效）。

注意：免費方案每次部署或重啟都會清空 `data/`，帳號與書籤需要用網站的「完整帳號備份」手動還原。

## 環境變數

完整說明見 `.env.example`。常用：`PORT`、`OWNER_USER`（站長帳號，展示站請留空）、`ENABLE_SCHEDULER`（訂閱背景排程）、`AI_KEY_SECRET`／`AI_PROVIDERS`（AI 摘要）、`VAPID_*`（Web Push）。

## 健康檢查

`GET /api/health` → `{"ok":true}`（給 UptimeRobot 等監控用）。

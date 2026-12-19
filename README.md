# 請假條例機器人（Gemini 純前端版）

上傳請假與加班規定的 PDF，用 Gemini 免費版問答。回答以正式辦法為準，並點出 FAQ 與辦法不一致的地方。

- 純前端：沒有後台、沒有資料庫、不留任何紀錄
- API Key 只在瀏覽器分頁裡，直接送到 Google
- 「比對兩份文件差異」一鍵列出衝突清單

## 部署（GitHub + Vercel）

1. 在 GitHub 建一個新 repo，把這個資料夾裡的檔案全部上傳到 repo 根目錄：
   `index.html`、`style.css`、`app.js`、`vercel.json`、`README.md`
2. 到 Vercel → Add New → Project → 匯入這個 repo
3. Framework Preset 選 **Other**，Build Command 和 Output Directory 都留空
4. 不用設定任何環境變數，直接按 Deploy

## 使用

1. 到 Google AI Studio 建立新的 API Key（2026/5/28 之後新建的 Key 都是 auth key）
2. 貼上 Key；要不要「記住到關閉分頁為止」自己勾選
3. 上傳 PDF（辦法＋FAQ）
4. 先按「比對兩份文件差異」，再開始提問

## 安全設計

| 項目 | 做法 |
|---|---|
| Key 儲存 | 預設只在記憶體；勾選後放 sessionStorage，關閉分頁即清除 |
| Key 傳送 | 放在 `x-goog-api-key` header，不放網址 |
| 外部程式碼 | 不載入任何 CDN 或套件 |
| CSP | 只允許連線到 `generativelanguage.googleapis.com` |
| 紀錄 | 沒有後台、沒有分析工具，程式不印任何 log |

建議學員在 AI Studio 把 Key 限定只能用 Gemini API，並使用沒有綁信用卡的免費專案。

## 注意

免費版的內容可能被 Google 用來改善產品，請勿上傳真實的機密文件。

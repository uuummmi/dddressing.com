# 👗 AI 智慧穿搭顧問（網頁版）

上傳全身照，透過 Groq 視覺語言模型分析身形比例，產出整套穿搭建議與避雷指南。
邏輯搬自 Colab 筆記本「AI穿搭顧問_Groq文字版」：同樣的系統提示、JSON 格式、自動挑選模型與自動重試。

## 檔案

| 檔案 | 內容 |
|---|---|
| `index.html` | 網頁本體 |
| `style.css` | 版面樣式 |
| `app.js` | 照片前處理、呼叫 Groq、顯示與下載報告 |
| `prompt.js` | 系統提示與 JSON Schema（與筆記本一致） |
| `sample.js` | 「看範例報告」用的示意資料 |
| `config.js` | 代理網址設定（填了就不用 Key） |
| `worker/worker.js` | Cloudflare Worker 代理程式（貼到 Cloudflare，不需要上傳 GitHub） |

## 用 GitHub Pages 架站

1. 到 https://github.com/new 建立新的 repository，名稱例如 `ai-stylist`，選 **Public**，按 Create。
2. 在新 repo 頁面點 **uploading an existing file**，把上面 5 個檔案（加上這份 README）拖進去，按 **Commit changes**。
3. 進入 repo 的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
4. 等 1~2 分鐘，網址會出現在同一頁：`https://你的帳號.github.io/ai-stylist/`

## 讓訪客不用輸入 Key（Cloudflare Worker 代理）

Groq 的 Key 如果直接寫進公開的 GitHub repo，GitHub 的密鑰掃描會通知 Groq，Key 很快會被自動停用。
所以改成：Key 放在 Cloudflare Worker（免費）裡，網站呼叫 Worker，Worker 再幫忙呼叫 Groq。

1. 到 https://dash.cloudflare.com 註冊／登入（免費方案即可）。
2. 左側選 **Workers & Pages** → **Create** → 選 **Hello World** 範本，名稱取 `ai-stylist-proxy`，按 **Deploy**。
3. 按 **Edit code**，把編輯器裡的程式全部刪掉，貼上 `worker/worker.js` 的內容，按右上角 **Deploy**。
4. 回到這個 Worker 的 **Settings → Variables and Secrets**，按 **Add**：
   - `GROQ_API_KEY`，類型選 **Secret**，值貼你的 Groq Key。
   - （建議）`ALLOWED_ORIGIN`，類型選 **Text**，值填 `https://你的帳號.github.io`（不要加後面的 repo 名稱和斜線），這樣只有你的網站能用。
   按 **Deploy** 儲存。
5. 複製 Worker 的網址（像 `https://ai-stylist-proxy.xxx.workers.dev`），用瀏覽器打開，看到「穿搭顧問代理運作中」就成功了。
6. 回 GitHub repo，點 `config.js` → 鉛筆圖示編輯，把網址貼進 `PROXY_URL = ''` 的引號裡，Commit。
7. 等 1~2 分鐘重新整理網站，上方會顯示「已經可以直接使用，不需要 API Key」。

Worker 內建簡單的次數限制：每個 IP 每 10 分鐘最多分析 10 次（可在 `worker.js` 最上方的 `LIMIT_PER_IP` 調整），避免額度被刷光。
Cloudflare 免費方案每天 10 萬次請求，交作業綽綽有餘。

## API Key 安全

網站是純前端，**不要把 Groq API Key 寫進任何檔案上傳到 GitHub**。
沒設定代理時，使用者在網頁上方貼上自己的 Key，Key 只存在該裝置的瀏覽器（localStorage），直接送到 Groq。
展示時可以在自己的電腦先貼好 Key，取消勾選「記住在這台裝置」則關掉分頁就清除。

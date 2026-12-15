# 部署文件

> 版本 0.1 · 最後更新 2026-10-26
> 價格與方案會變動，部署前請以各平台官方頁面為準。

## 1. 架構拆分

| 元件                           | 性質               | 適合的平台                                  |
| ------------------------------ | ------------------ | ------------------------------------------- |
| `apps/web`（Next.js）          | 無狀態、短請求     | **Vercel**（或 Cloudflare Pages / Netlify） |
| `apps/game-server`（Colyseus） | **有狀態、長連線** | 支援長時間執行 Node 行程的主機              |
| Supabase                       | 託管 PostgreSQL    | Supabase 免費方案                           |

> ⚠️ **不要把 Colyseus 部署成 Vercel Serverless Function。**
> 遊戲房間是存在記憶體中的長連線物件，Serverless 的無狀態模型與執行時間上限
> 會讓房間在對局進行中消失。

## 2. 遊戲伺服器主機比較

| 平台        | 免費方案                                               | 休眠 / 冷啟動                      | 長連線                                                      | 注意事項                                                                |
| ----------- | ------------------------------------------------------ | ---------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Render**  | 有（每月 750 instance 小時）                           | 15 分鐘無流量即休眠，喚醒約 1 分鐘 | ✅ 自 2026-02 起，既有連線上的 WebSocket 訊息會重設閒置計時 | 休眠喚醒期間玩家會看到載入頁；記憶體內的房間在休眠時全部消失            |
| **Railway** | Free 方案 $0（1 vCPU / 0.5GB），另有 30 天 $5 試用額度 | 服務不休眠                         | ✅                                                          | 超出額度後需升級 Hobby（每月最低 $5，含 $5 額度）                       |
| **Fly.io**  | **無免費方案**，新帳號有 2 小時機器執行時間試用        | 可設定 autostop/autostart          | ✅                                                          | `shared-cpu-1x` 256MB 全天候約 $2.19/月，按秒計費；全球節點對延遲最有利 |
| 自架 VPS    | 無                                                     | 無                                 | ✅                                                          | 每月 $4～6，需自行處理 TLS、更新與監控                                  |

**建議**：

- **開發與小規模測試** → Render 免費方案。接受「第一個玩家可能要等一分鐘喚醒」。
- **要穩定可用** → Railway Hobby 或 Fly.io，每月約 $2～5，不休眠。
- **重視延遲** → Fly.io，把機器放在玩家所在區域。

共同限制（各平台皆同）：

- 免費／低價方案通常是共享 CPU，突發流量會被節流。
- 記憶體內的房間在部署、重啟、休眠時全部消失 —— 這是本專案目前的設計限制。
- 流量計費以**對外傳出**為主；本遊戲每局約數十 KB，流量不是瓶頸，連線數才是。

## 3. 部署步驟

### 3.1 遊戲伺服器

**Render（建議，已附 Blueprint）**

1. 登入 [Render](https://dashboard.render.com) → **New → Blueprint** → 選擇本 repo。
   Render 會讀取根目錄的 [`render.yaml`](../render.yaml)，建立 `xiangqi-arena-game-server`（免費方案、新加坡區）。
2. 依提示填入 `CORS_ORIGINS`（前端正式網址，例如 `https://xiangqi-arena.vercel.app`）。
   `SUPABASE_URL`、`SUPABASE_SERVICE_ROLE_KEY` 不記錄戰績可以留空。
3. 部署完成後，網址形如 `https://xiangqi-arena-game-server.onrender.com`；
   前端要填的是 `wss://xiangqi-arena-game-server.onrender.com`。
4. 開啟 `https://…onrender.com/healthz` 應回傳 `{"ok":true,…}`。

**其他平台（手動設定）**

```bash
# 建置
pnpm --filter @xiangqi-arena/game-server build   # 產出 apps/game-server/dist/index.js

# 平台設定
Build Command:  pnpm install --frozen-lockfile && pnpm --filter @xiangqi-arena/game-server build
Start Command:  node apps/game-server/dist/index.js
Health Check:   /healthz
```

環境變數：

```
PORT=                         # 由平台注入
CORS_ORIGINS=https://你的網域  # 逗號分隔；務必設定
SUPABASE_URL=                 # 選配
SUPABASE_SERVICE_ROLE_KEY=    # 選配，只能放這裡
```

### 3.2 前端（Vercel）

```
Framework Preset: Next.js
Root Directory:   apps/web
Install Command:  pnpm install --frozen-lockfile
```

環境變數：

```
NEXT_PUBLIC_GAME_SERVER_URL=wss://your-game-server.example.com
```

正式環境必須是 `wss://`（而非 `ws://`），否則 HTTPS 頁面會因 mixed content 被瀏覽器擋下。

### 3.3 Supabase

見 [`supabase/README.md`](../supabase/README.md)。

### 3.4 Supabase 保持活躍（避免免費方案被暫停）

Supabase 免費方案若 7 天沒有任何活動會自動暫停。`.github/workflows/supabase-keepalive.yml`
每天用 publishable（anon）key 對資料庫發一次唯讀查詢，讓專案保持活躍。

在 GitHub repo → Settings → Secrets and variables → Actions 新增：

| Secret                                      | 值                                                                               |
| ------------------------------------------- | -------------------------------------------------------------------------------- |
| `SUPABASE_URL`                              | `https://<project-ref>.supabase.co`                                              |
| `SUPABASE_PUBLISHABLE_KEY`                  | Dashboard → Project Settings → API Keys 的 publishable key（`sb_publishable_…`） |
| `MISTWOOD_SUPABASE_URL`（選填）             | 另一個專案 mistwood 的 URL                                                       |
| `MISTWOOD_SUPABASE_PUBLISHABLE_KEY`（選填） | mistwood 的 publishable key                                                      |

> 只能用 publishable / anon key，**不要**把 Service Role Key 放進這個 workflow。

設定好後到 Actions → Supabase keep-alive → Run workflow 手動跑一次確認是綠燈。
注意：GitHub 會在 repo 60 天沒有任何 commit 時自動停用排程 workflow。這個 workflow 的 `stay-enabled` job 每天會用 API 重新啟用 Supabase 與 Render 兩個保活排程；萬一還是被停用，到 Actions 頁面重新啟用即可。
若專案已經被暫停，要先在 Supabase Dashboard 按 Restore，排程無法喚醒已暫停的專案。

### 3.5 Render 遊戲伺服器保持清醒

Render 免費方案的 web service 閒置 15 分鐘就會休眠，下一個玩家連線要等 30–60 秒冷啟動。
`.github/workflows/render-keepalive.yml` 排程每 10 分鐘呼叫一次 `/healthz`，但有兩個限制：

- **GitHub 排程不準時**：實測這個 repo 的排程大約 4–7 小時才真正跑一次，中間服務照樣會休眠。
- **Render 可能回 HTTP 429**：GitHub Actions 的 IP 是大家共用的，Render 前端會限流。
  workflow 遇到 429 只會留 warning、不會讓 CI 變紅；429 不代表服務被停用。

**要真正不間斷，請把 Render 服務改成付費的 Starter 方案**（Render 後台 → 服務 → Settings →
Instance Type），付費方案不會休眠，這個 keep-alive workflow 也就不需要了。
不想付費的話，可以改用外部監控服務（例如 UptimeRobot、cron-job.org）每 5–10 分鐘打一次
`/healthz`，比 GitHub 排程準時，但仍受免費方案每月 750 小時上限限制。

- 預設網址是 `https://xiangqi-arena-game-server.onrender.com`。若 Render 給的網址不同，
  到 Settings → Secrets and variables → Actions → **Variables** 新增 `RENDER_GAME_SERVER_URL`
  （只填網域，例如 `https://xxx.onrender.com`，不用加 `/healthz`）。
- 免費方案每個 workspace 每月共 750 小時；一個服務全天候開著約 744 小時，剛好夠用，
  但同 workspace 若還有其他免費服務也要常駐就會超過。
- repo 是 public，Actions 分鐘數不計費。

## 4. 本機開發

```bash
pnpm install
pnpm dev          # 同時啟動 Next.js (3000) 與遊戲伺服器 (2567)
```

兩個瀏覽器分頁開 http://localhost:3000 即可雙人對戰。
用手機測試時，把 `NEXT_PUBLIC_GAME_SERVER_URL` 留空，前端會自動以目前網址的
hostname + 2567 連線（例如 `ws://192.168.1.20:2567`）。

模擬斷線：在 DevTools → Network 切換 Offline，或直接關閉遊戲伺服器再重新啟動。

## 5. 上線前檢查

- [ ] `CORS_ORIGINS` 已設為正式網域（不是 `*`）
- [ ] 前端使用 `wss://`
- [ ] Service Role Key 不在任何 `NEXT_PUBLIC_*` 變數中
- [ ] 遊戲伺服器的健康檢查指向 `/healthz`
- [ ] `pnpm test` 與 `pnpm test:e2e` 全數通過
- [ ] 已在實機手機上測過一局（含橫豎向切換）

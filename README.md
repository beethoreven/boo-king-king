# boo-king-king

## 中文

劇本殺預約系統的 meta repo：用 git submodule 把後端與前端掛在一起，一次 `clone` 就能拿到全部程式碼。這個 repo 本身**不會被部署**，兩個子系統各自從自己的 repo 部署（見下表）。各子系統的設計理由、檔案結構與本機開發方式，請看各自的 README。

整套系統用同一份程式碼服務好幾家店，每家店有自己的 Neon 資料庫、Google 登入用戶端與 Cloudflare 前端；正式店家共用一個 Render 後端服務，另外有一個 demo 服務當測試站。後端只有一條 `main`，店與店的差異放在各店資料庫裡的設定表；前端每家店一條分支，因為前端的差異是「這個畫面不該存在」，刪掉表達得了，開關表達不了。

### 子系統

| 子系統 | Repo | 部署／產出 |
|---|---|---|
| 後端 API | [`boo-king-king-backend`](https://github.com/beethoreven/boo-king-king-backend) | Render：正式店家共用 `boo-king-king-api`（手動部署）；demo 是另一個服務（push 就自動部署） |
| 前端網站 | [`boo-king-king-web`](https://github.com/beethoreven/boo-king-king-web) | Cloudflare Workers：每家店一個 Worker，各接自己的分支（demo 是 `main`） |
| 端對端測試 | [`boo-king-king-playwright`](https://github.com/beethoreven/boo-king-king-playwright) | 不部署。用 Playwright 在本機測網站與後端 |

### 使用方式

**第一次拿到全部程式碼：**

```bash
git clone --recurse-submodules https://github.com/beethoreven/boo-king-king.git
```

**已經 clone 過，只是要把子模組抓齊：**

```bash
git submodule update --init --recursive
```

**更新某個子模組到它自己 repo 的最新版本：**

```bash
cd boo-king-king-backend   # 或 boo-king-king-web
git pull origin main
cd ..
git add boo-king-king-backend
git commit -m "Update boo-king-king-backend submodule pointer"
```

最後這個 `git add` + `commit` 不能省略：沒做的話，子模組的本機檔案雖然是新的，這個 repo 記錄的「該指向哪個 commit」還是舊的，別人 `clone` 還是會抓到舊版本。

---

### 上線 SOP

★ 上線步驟刻意放在這裡，而不是各子系統的 README，因為它跨越兩邊：前端網址要填進後端的 `ALLOWED_ORIGINS` 與 Google OAuth，後端網址要填進前端的 `index.html` 與 `_headers`。這幾條交叉引用拆開之後，就沒有人能照著做完一次。

下面的 `<後端網址>`、`<前端網址>`、`<店家識別>` 換成實際的值。店家識別是每家店的代號（小寫英數與連字號），會出現在網址的 `/v/<店家識別>` 裡。

#### Part A. 建立 repo 與推送

三個 repo 都可以設 Private：前端用 Cloudflare Workers 部署，不需要公開（GitHub Pages 的免費方案只能從公開 repo 發佈，而且一個 repo 只能掛一個自訂網域，多店家會卡住）。

**順序不能反**：先推各個 submodule，再推 meta。meta 記錄的是 submodule 的 commit，反過來會指向 GitHub 上還不存在的 commit。

```bash
cd boo-king-king-backend
git remote add origin git@github.com:<帳號>/boo-king-king-backend.git
git branch -M main && git push -u origin main

cd ../boo-king-king-web
git remote add origin git@github.com:<帳號>/boo-king-king-web.git
git branch -M main && git push -u origin main

cd ..
git submodule set-url boo-king-king-backend git@github.com:<帳號>/boo-king-king-backend.git
git submodule set-url boo-king-king-web git@github.com:<帳號>/boo-king-king-web.git
git add .gitmodules && git commit -m "Point submodules at GitHub"
git remote add origin git@github.com:<帳號>/boo-king-king.git
git branch -M main && git push -u origin main
```

#### Part B. Neon 資料庫（每家店一個）

1. 登入 <https://neon.tech> → **Create project**
2. **Region 選 Singapore（ap-southeast-1）**，跟 Render 同區。★ 建好之後改不了，只能重建專案再搬資料。
3. 在專案首頁按 **Connect**，複製連線字串備用。★ 要用**直連**的那一個：把 Connection pooling 關掉，主機名稱裡沒有 `-pooler`。

不需要先建表：後端第一次連到這個資料庫時會自動建齊。

#### Part C. Google OAuth（每家店一個用戶端）

1. <https://console.cloud.google.com/auth/overview>（Google Auth Platform）→ 左上角選（或新增）這家店要用的專案，確認已經切換過去
2. 這個專案第一次進來，按 **Get started**：
   - App Information：App name 填店名（玩家登入時會看到），User support email 填店家的信箱
   - Audience 選 **External**
   - Contact Information 填店家的信箱
   - 勾選同意 Google 的使用者資料政策 → **Create**
   - Data Access（範圍）不用加：登入只用到基本的 email 與姓名
3. <https://console.cloud.google.com/auth/audience> → Publishing status 按 **Publish app**，狀態從 Testing 變成 In production。★ 停在 Testing 的話，只有列在測試使用者名單裡的帳號能登入
4. <https://console.cloud.google.com/auth/clients> → **Create client**：
   - Application type：**Web application**
   - Name：這家店的識別（例如 `tutor-arthur`），只是給自己分辨用
   - Authorized JavaScript origins：只填這家店的前端網址
     ```
     <前端網址>
     ```
   - Authorized redirect URIs：留空（用的是彈出式登入，不走重新導向）
5. 按 **Create**，複製 **Client ID**。後端的 `GOOGLE_CLIENT_ID` 與前端 `index.html` 的 `__GOOGLE_CLIENT_ID__` 填同一個值；Client Secret 用不到。

★ 來源只能是「協定＋網域＋埠號」：結尾不要斜線，也不能帶路徑。
★ 每家店（包括 demo）各用一個用戶端，不共用：共用的話，一家店的授權來源清單裡會有別家店的網址。
★ 正式用戶端不加 `http://localhost`：加了的話，任何人在自己電腦的 localhost 開一個頁面，都能拿這家店的 Client ID 叫出 Google 登入。本機測試另外用一個用戶端，見下一段。
★ Client ID 不是機密，本來就會出現在網頁原始碼裡；擋住別人盜用的是授權來源的白名單。
★ 六個月沒被用過（沒有人用它登入、設定也沒改過）的用戶端，Google 會自動刪除；刪掉之後 30 天內可以在 Clients 頁的 Deleted credentials 還原。很久沒人用的店（例如 demo）登入突然整個失敗時，先到 Clients 頁確認用戶端還在。

**本機測試用的用戶端**（整個專案共用一個）：

1. 在 demo 用的那個專案裡，<https://console.cloud.google.com/auth/clients> → **Create client**，Application type 選 **Web application**，名稱填 `boo-king-king-web-local`
2. Authorized JavaScript origins 填這兩個（Google 的設定說明寫明本機測試兩個都要加）：
   ```
   http://localhost
   http://localhost:5173
   ```
3. 本機後端的 `.env`（不進 git）把 `GOOGLE_CLIENT_ID` 設成這個用戶端的 Client ID；本機前端開 `http://localhost:5173/?googleClientId=<這個 Client ID>`。`?googleClientId=` 只在 localhost 有效，`index.html` 不用改，正式站也不會讀它
4. 半年沒用會被自動刪除（見上面）。要用時發現不見了：30 天內去還原；超過的話照第 1、2 步重建一個，`.env` 與網址裡的 Client ID 跟著換

#### Part D. Render 後端

正式店家共用一個服務，demo 另外一個。兩個的建法相同，差別在下表：

| | 正式店家共用 | demo |
|---|---|---|
| Name | `boo-king-king-api` | `boo-king-king-tutor-arthur-demo` |
| 環境變數 | 多店家寫法（Part G） | 單店寫法（Part G） |
| 自動部署 | 關：在 demo 確認過才手動部署 | 開：push `main` 就部署 |

1. <https://dashboard.render.com> → **New → Web Service** → 連 GitHub → 選 `boo-king-king-backend`
2. 照下表填：

   | 欄位 | 值 |
   |---|---|
   | Name | 見上表。★ 它決定 `<名稱>.onrender.com` 網址，建立之後改名，網址也不會變 |
   | Region | **Singapore** |
   | Branch | `main` |
   | Language | Python 3 |
   | Build Command | `pip install -r requirements.txt` |
   | Start Command | `gunicorn --workers 2 --threads 4 --timeout 60 --bind 0.0.0.0:$PORT app:app` |
   | Instance Type | Free |

3. **Environment Variables** 照 Part G 填（也可以建好之後在服務的 **Environment** 分頁加）
4. 按 **Deploy Web Service**
5. 正式店家共用的服務：建好之後到 **Settings → Build & Deploy → Auto-Deploy** 選 **Off**。一次部署會同時打到所有正式店家，關掉自動部署，才能先在 demo 確認過再部署

★ Start Command 要用 gunicorn，不要用 `python app.py`（那是開發用的伺服器）。
★ 每個 gunicorn worker 最多同時開 `DB_MAX_CONCURRENT` 條資料庫連線（預設 5），2 個 worker 最多 10 條，Neon 免費方案夠用。調高 worker 數要一起想這個數字。
★ 改 `--threads` 時，正式店家共用的服務要一起設 `MAX_REQUESTS_PER_TENANT`（執行緒數減一，預設 3）：每家店同時處理的請求留不到全部，別家店才永遠有一條執行緒可用。
★ **一個 workspace 只放一個免費服務。** 每月 750 小時與 5 GB 對外流量都是整個 workspace 共用的，一個服務整月醒著最多 744 小時，所以只放一個就用不完；放兩個的話加起來就可能超過，不保活的那一個也算——收到任何請求它就會醒。照 Render 的文件，超過的話整個 workspace 的免費服務會一起停用到下個月。

#### Part E. Cloudflare 前端（每家店一個 Worker）

左側 **Compute → Workers & Pages** → 右上角 **Create application** → 連 GitHub → 選 `boo-king-king-web`

★ Cloudflare 已經把 Pages 併進 Workers：畫面標題寫「Create a Worker」是對的，不要去找 Pages；網址是 `https://<Worker 名稱>.<帳號子網域>.workers.dev`，不是 `.pages.dev`。

| 欄位 | 值 |
|---|---|
| Project name | 跟那條分支 `wrangler.jsonc` 的 `name` 一樣（不一致會建置失敗） |
| Production branch | 這家店的分支（demo 是 `main`） |
| Build command | **留空**（沒有建置步驟） |
| Deploy command | `npx wrangler deploy`（預設值） |
| Enable Preview builds | **取消勾選**。勾著的話，推其他分支也會在這個 Worker 底下建預覽版 |
| Protect with Cloudflare Access | **不要勾**。勾了訪客要先登入 Cloudflare Access 才看得到網站 |
| API token | **Create new token**（讓它自動建，權限已經包含部署時會用到的 Workers KV） |
| Variable name / value | **留空**（要用的寫在 `wrangler.jsonc` 裡） |

★ 接上 Git 之後不會自己建置，要在那條分支再 push 一次（空 commit 也可以）：

```bash
git commit --allow-empty -m "Trigger Cloudflare build" && git push
```

#### Part F. 把三邊接起來

拿到兩個網址之後，回頭補這幾個地方。**少任何一個，登入或 API 都會失敗**：

1. **Render** 的 `ALLOWED_ORIGINS`（多店家寫法是 `<前綴>__ALLOWED_ORIGINS`）＝前端網址
2. **Google OAuth** 的 Authorized JavaScript origins 加上前端網址
3. 前端那條分支的 **`index.html`**，`<script type="application/json" id="site-config">` 那段設定：

   | 鍵 | 值 |
   |---|---|
   | `__BOO_KING_KING_SITE_NAME__` | 店名 |
   | `__BOO_KING_KING_API_HOST__` | 後端網址 |
   | `__BOO_KING_KING_VARIANT__` | 店家識別（跟 Render 上的一字不差） |
   | `__GOOGLE_CLIENT_ID__` | Part C 的 Client ID |

   同一條分支的 **`wrangler.jsonc`**，`vars` 的 `API_BASE` 填 `<後端網址>/v/<店家識別>`：公開的劇本簡介由後端推到這個站上，站上的 Worker 會拿票券回去問這個網址。放簡介的 KV 不用自己建，第一次部署時會自動建好。

   改完 push，Cloudflare 會自動重新部署。
4. 後端網址如果是新的主機，要加進前端 `_headers` 的 `connect-src`，否則瀏覽器會擋下所有 API 請求。共用服務與 demo 已經列了；前端的 `node --test` 會比對 `index.html`、`_headers` 與 `wrangler.jsonc`。

#### Part G. 環境變數總覽（Render）

兩種寫法擇一：

- **單店寫法**（一個服務一家店，demo 用這個）：設 `VARIANT`，加上下表沒有前綴的變數。
- **多店家寫法**（正式店家共用的服務）：不設 `VARIANT`，改設 `TENANTS`（逗號分隔的店家識別，例如 `store-a,store-b`）。下表標「每家店」的變數每家店各一組，名稱前面加前綴：店家識別轉大寫、連字號換底線、後面接兩個底線，例如 `STORE_A__DATABASE_URL`。鍵名寫錯、或漏把店家加進 `TENANTS`，服務會起不來並說是哪一個。

兩種寫法的完整說明在 backend 的 `.env.example` 與 `tenancy.py` 開頭。

★ 值不要加引號：Render 不會拿掉引號，服務會拒絕啟動。

| 變數 | 必填 | 每家店 | 說明 |
|---|---|---|---|
| `VARIANT` | 單店 ✅ | | 店家識別，決定後端接受哪個 `/v/<店家識別>` 前綴。沒設定啟動就失敗 |
| `TENANTS` | 多店家 ✅ | | 這個服務服務哪幾家店 |
| `DATABASE_URL` | ✅ | ✅ | Neon 直連字串（Part B）。沒設定啟動就失敗 |
| `GOOGLE_CLIENT_ID` | ✅ | ✅ | Part C 的 Client ID。沒設定的話 `/auth/login` 一律回 401 |
| `ALLOWED_ORIGINS` | ✅ | ✅ | 前端網址，逗號分隔、含 `https://`、不帶路徑。格式不對服務會起不來 |
| `JOB_TOKEN` | ✅ | ✅ | 排程端點、`/api/ready`、`/internal/idle-gap-stats` 的通行證。沒設定的話這幾支一律回 503 |
| `LINE_CHANNEL_SECRET`、`LINE_CHANNEL_ACCESS_TOKEN` | ⬜ | ✅ | 有用 LINE bot 的店才設，兩個都設才啟用 |
| `BREVO_API_KEY` | ⬜ | | 通知信。沒設定就不寄信，其他功能照常 |
| `SESSION_IDLE_DAYS` | ⬜ | | 預設 90。登入閒置多久失效（每次使用重新計時） |
| `AUTH_CACHE_TTL_SECONDS` | ⬜ | | 預設 30。停用帳號後最慢這麼久生效 |
| `PYTHON_VERSION` | ⬜ | | Python 版本，跟 backend 的 `.python-version` 一致 |

其他有預設值的設定（快取秒數、連線上限、限流）列在 backend 的 `.env.example`，不設也能跑。

產 `JOB_TOKEN`（每家店各產一組）：

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

#### Part H. 店家資料與第一個管理員

後端第一次連到這家店的資料庫時會建好所有資料表，其中 `settings` 表放店名、網址、寄件人這些會出現在使用者眼前的資料。下面這四個沒有預設值，一定要自己填。服務起來之後，到 Neon 這家店的專案 → 左側 **SQL Editor**，執行：

```sql
UPDATE settings SET value = '<店名>'          WHERE key = 'site_name';
UPDATE settings SET value = '<前端網址>'      WHERE key = 'site_url';
UPDATE settings SET value = '<寄件人名稱>'    WHERE key = 'sender_name';
UPDATE settings SET value = '<寄件人 email>'  WHERE key = 'sender_email';
```

★ 四個裡任何一個沒填，這家店的通知信一律不寄。後端啟動時與每次該寄信時，都會在 log 印出缺哪一個、怎麼補。
★ `site_url` 是通知信按鈕的目標，要填這家店前端的網址。填錯的話信照樣寄得出去，按鈕卻連到別的地方，而且不會有任何錯誤提醒你。
★ 寄件人 email 要是 Brevo 帳號裡驗證過的寄件人。

功能組態跟 demo 不同的話，同樣用 SQL 改 `functions` 表（每個值的意思見 backend 的 `db/functions.py`）。玩家的訂場上限（同時幾筆、一小時幾筆、最遠幾天）與每天的通知信上限也在這張表。

**第一個管理員**：自己註冊的帳號一律是一般玩家。先用店主的 Google 帳號在這家店的前端登入、填完註冊表單，再執行：

```sql
UPDATE users SET role = 1 WHERE lower(email) = lower('<店主的 Google email>');
```

最多 30 秒後重新整理頁面，就會出現管理員介面。之後其他人的角色由管理員在後台改。

#### Part I. 排程（cron-job.org）

每日與每週批次不會自己跑：Render 免費方案會讓服務休眠，睡著的行程裡沒有計時器會醒來，所以由外面的排程服務打 HTTP 觸發（設計理由見 backend 的 README）。

| 工作 | 誰要設 | URL | 方法 | 排程 | 標頭 |
|---|---|---|---|---|---|
| 每日批次 | 每家店 | `<後端網址>/v/<店家識別>/api/jobs/daily` | POST | `0 0 * * *` | `X-Job-Token: <這家店的 JOB_TOKEN>` |
| 每週遞減 | 每家店 | `<後端網址>/v/<店家識別>/api/jobs/weekly` | POST | `0 8 * * 1` | `X-Job-Token: <這家店的 JOB_TOKEN>` |

- 每日批次漏設不會有任何錯誤訊息，只會讓場次狀態慢慢失準、候補永遠不過期。
- 每週遞減讓每個人的異常點數減 1。沒有它，點數只增不減，偶爾誤觸的老客人遲早會被累進停權封鎖。
- ★ **保活不要放在這裡**，由前端站自己做：前端分支的 `wrangler.jsonc` 設 `triggers.crons`，推上去就生效（做法見 web 的 README「讓後端保持醒著」）。cron-job.org 的請求有時會被 Render 的入口直接回絕（403、429 或 503，沒有進到後端）；連續失敗超過 25 次它會自動停用那個工作，之後就再也沒有人叫醒後端。
- ★ 全天候保活每月 744 小時。要省時數就縮成營業時段，例如 `*/10 0-17,22-23 * * *`（UTC，台北 06:00–02:00，約 620 小時）。窗口要包住 00:00 的每日批次與每週遞減的時間：排在窗口外的請求會撞上冷啟動，cron-job.org 只等 30 秒，可能等不到。
- **不保活**的服務在 00:00 多半睡著，每日批次會撞上冷啟動。要避開的話，其中一條前端分支設 `"crons": ["55 15 * * *"]`（UTC，台北 23:55）先叫醒它；服務閒置 15 分鐘才休眠，00:00 打過來時還醒著。
- 付費方案（Starter 以上）的服務不休眠，保活與暖機都不用設。

所有店家的排程可以放在同一個 cron-job.org 帳號：它只存網址與 `JOB_TOKEN`，而這個 token 保護的端點都只動已經過去的資料、重跑安全，被提早觸發做的事跟 00:00 自己跑一樣。★ 哪天在 `JOB_TOKEN` 後面加了有破壞性的端點，這個結論要重新評估。

**cron-job.org 上怎麼填：**

1. 註冊並登入 <https://cron-job.org>（免費，工作數不限），確認帳號的時區是店家所在地
2. **Create cronjob**
3. **Title** 填得認得出是哪家店、哪個工作，例如 `<店名> · 每日批次`
4. **URL** 填上表的網址
5. **Schedule** 切到 expert mode，貼上表的 cron 字串
6. 展開 **Advanced**：
   - **Request method** 改成 `POST`
   - **Headers** 新增一列：名稱 `X-Job-Token`，值是 Render 上這家店的 `JOB_TOKEN`
   - 開啟失敗通知，寄到店家的信箱
7. 存檔，然後在工作的詳情頁手動執行一次，展開執行紀錄看回應

★ 手動執行要在第一次排程觸發之前做完，而且它驗的跟下面的 curl 不一樣：curl 驗「token 本身對不對」，手動執行驗「介面上填的 header 有沒有真的送出去」。header 名稱打錯、值前後多一個空白、method 忘了改，curl 都測不出來，排程只會告訴你「失敗」。

**驗證：**

```bash
curl -X POST <後端網址>/v/<店家識別>/api/jobs/daily \
  -H "X-Job-Token: <這家店的 JOB_TOKEN>"
```

預期拿到各步驟的筆數，例如：

```json
{"ended": 0, "cancelled": 0, "waitlist_expired": 0, "listing": 0, "audit_purged": 0,
 "stale_booked": 0, "intro_views_saved": 0, "intro_views_purged": 0, "published": 0}
```

```bash
curl -X POST <後端網址>/v/<店家識別>/api/jobs/weekly \
  -H "X-Job-Token: <這家店的 JOB_TOKEN>"
```

預期 `{"decayed_users": N}`，N 是這次被減點的人數。

- 回 **401** → token 跟 Render 上的不一致
- 回 **503** → Render 上沒設這家店的 `JOB_TOKEN`
- 兩支都可以重跑，手動測試不會弄壞資料

#### Part J. 驗證

```bash
curl <後端網址>/api/health
```

預期 `{"status":"ok"}`。這支刻意不碰資料庫，所以能分辨「服務掛了」與「資料庫比較慢」。

```bash
curl <後端網址>/v/<店家識別>/api/ready -H "X-Job-Token: <這家店的 JOB_TOKEN>"
```

預期 `{"status":"ok","database":"ok"}`。這支會連資料庫，所以要帶通行證：誰都能打的話，每 5 分鐘打一次就能讓那家店的 Neon 永遠不睡、把月額度用光。

CORS 是否設對：

```bash
curl -i -X OPTIONS <後端網址>/v/<店家識別>/api/mmg \
  -H "Origin: <前端網址>" \
  -H "Access-Control-Request-Method: GET"
```

回應要含 `access-control-allow-origin: <前端網址>`。沒有這一行，就是 `ALLOWED_ORIGINS` 裡沒有這個前端網址（拼錯，或填到別家店的變數）。

**瀏覽器端**：打開前端，在主控台執行

```js
fetch(`${window.__BOO_KING_KING_API_HOST__}/v/${window.__BOO_KING_KING_VARIANT__}/api/mmg`).then(r => r.status)
```

得到 **401 就是對的**：請求穿過 CORS 到達後端，只是沒帶登入憑證。得到 `Failed to fetch` 才是被擋（CORS，或 `_headers` 的 `connect-src` 沒有這個後端）。

最後用 Google 帳號實際登入一次，確認看得到預約畫面。

#### Part K. 之後每加一家店

後端程式碼不動，也不用開新的 Render 服務：新店家加進共用服務 `boo-king-king-api`。

1. 這家店的 Neon project（Part B）
2. 這家店的 Google OAuth 用戶端（Part C），授權來源填這家店的前端網址
3. 這家店的前端分支：從功能組態相同的那條分支分出來（跟 demo 一樣就從 `main` 分），只改 `index.html` 的設定（Part F 第 3 點）、`wrangler.jsonc` 的 `name`、`vars.API_BASE` 與 `triggers.crons`（共用後端寫 `[]`）、品牌（`style.css` 的 `:root` 配色、`brand-mark.png`、`favicon.png`）。`__BOO_KING_KING_API_HOST__` 填 `https://boo-king-king-api.onrender.com`；`_headers` 已經放行共用後端，不用改
4. 共用服務 `boo-king-king-api` 加環境變數（Part G 的多店家寫法）：`TENANTS` 後面加上店家識別，再加這家店的 `<前綴>__DATABASE_URL`、`<前綴>__GOOGLE_CLIENT_ID`、`<前綴>__ALLOWED_ORIGINS`、`<前綴>__JOB_TOKEN`（有用 LINE 再加兩個 LINE 變數）。★ 存檔會重新啟動服務，所有店家會斷線幾十秒，找沒人用的時間做。設定寫錯的話服務起不來（Render 會繼續跑舊版本），照錯誤訊息改就好
5. 這家店的 Cloudflare Worker（Part E），Production branch 選這家店的分支
6. 店家資料與第一個管理員（Part H）
7. cron-job.org 加這家店的每日、每週批次（Part I），網址帶 `/v/<店家識別>/`、標頭帶這家店的 `JOB_TOKEN`
8. 照 Part J 驗證

---

## English

The meta repo for a booking system for script-murder game venues. It wires the backend and the frontend together as git submodules, so one `clone` pulls the whole codebase. This repo itself **is never deployed**; each subsystem deploys from its own repo (see the table below). For each subsystem's design rationale, file layout and local development, see its own README.

One codebase serves several venues. Each venue has its own Neon database, its own Google sign-in client and its own Cloudflare frontend; the live venues share one Render backend service, and a separate demo service acts as staging. The backend has a single `main` — per-venue differences live in a settings table inside each venue's database. The frontend keeps one branch per venue, because its differences are screens that should not exist at all: deletion expresses that, a toggle does not.

### Subsystems

| Subsystem | Repo | Deployment / output |
|---|---|---|
| Backend API | [`boo-king-king-backend`](https://github.com/beethoreven/boo-king-king-backend) | Render: the live venues share `boo-king-king-api` (deployed manually); the demo is a separate service (deploys on every push) |
| Frontend | [`boo-king-king-web`](https://github.com/beethoreven/boo-king-king-web) | Cloudflare Workers: one Worker per venue, each tracking its own branch (the demo tracks `main`) |
| End-to-end tests | [`boo-king-king-playwright`](https://github.com/beethoreven/boo-king-king-playwright) | Not deployed. Runs the site and the backend locally with Playwright |

### Usage

**First time cloning everything:**

```bash
git clone --recurse-submodules https://github.com/beethoreven/boo-king-king.git
```

**Already cloned, just need the submodules:**

```bash
git submodule update --init --recursive
```

**Updating a submodule to the latest commit on its own repo:**

```bash
cd boo-king-king-backend   # or boo-king-king-web
git pull origin main
cd ..
git add boo-king-king-backend
git commit -m "Update boo-king-king-backend submodule pointer"
```

That final `git add` + `commit` cannot be skipped: without it the submodule's local files are current, but the commit this repo records for it is still the old one, so anyone cloning this repo still gets the old version.

---

### Setup Guide

★ The deployment steps deliberately live here rather than in each subsystem's README because they span both sides: the frontend URL goes into the backend's `ALLOWED_ORIGINS` and into Google OAuth, while the backend URL goes into the frontend's `index.html` and `_headers`. Split those cross-references apart and nobody can follow the procedure end to end.

Replace `<backend URL>`, `<frontend URL>` and `<venue id>` below with real values. A venue id is a venue's short name (lowercase letters, digits and hyphens); it appears in URLs as `/v/<venue id>`.

#### Part A. Create the repos and push

All three repos can be Private: the frontend deploys through Cloudflare Workers and does not need to be public (GitHub Pages on the free plan publishes only from public repos and allows one custom domain per repo, which would block the multi-venue setup).

**Order matters**: push the submodules first, then the meta repo. The meta repo records submodule commits; reversed, it would point at commits that do not exist on GitHub yet.

```bash
cd boo-king-king-backend
git remote add origin git@github.com:<account>/boo-king-king-backend.git
git branch -M main && git push -u origin main

cd ../boo-king-king-web
git remote add origin git@github.com:<account>/boo-king-king-web.git
git branch -M main && git push -u origin main

cd ..
git submodule set-url boo-king-king-backend git@github.com:<account>/boo-king-king-backend.git
git submodule set-url boo-king-king-web git@github.com:<account>/boo-king-king-web.git
git add .gitmodules && git commit -m "Point submodules at GitHub"
git remote add origin git@github.com:<account>/boo-king-king.git
git branch -M main && git push -u origin main
```

#### Part B. Neon database (one per venue)

1. Sign in at <https://neon.tech> → **Create project**
2. **Pick Singapore (ap-southeast-1) as the region**, the same as Render. ★ It cannot be changed afterwards; the only way out is a new project and a data migration.
3. On the project dashboard press **Connect** and copy the connection string. ★ Use the **direct** one: turn Connection pooling off, so the host name has no `-pooler`.

No need to create tables: the backend creates everything the first time it connects to the database.

#### Part C. Google OAuth (one client per venue)

1. <https://console.cloud.google.com/auth/overview> (Google Auth Platform) → pick (or create) the venue's project at the top left, and make sure it is now the active one
2. The first time in this project, press **Get started**:
   - App Information: App name is the venue's name (players see it when signing in); User support email is the venue's mailbox
   - Audience: **External**
   - Contact Information: the venue's mailbox
   - Tick the agreement to Google's user data policy → **Create**
   - Data Access (scopes): add none — sign-in only uses the basic email and name
3. <https://console.cloud.google.com/auth/audience> → under Publishing status press **Publish app** so the status goes from Testing to In production. ★ While it stays in Testing, only accounts on the test-user list can sign in
4. <https://console.cloud.google.com/auth/clients> → **Create client**:
   - Application type: **Web application**
   - Name: the venue's identifier (for example `tutor-arthur`), just so you can tell the clients apart
   - Authorized JavaScript origins: only the venue's frontend URL
     ```
     <frontend URL>
     ```
   - Authorized redirect URIs: leave empty (sign-in uses the popup flow, not redirects)
5. Press **Create** and copy the **Client ID**. The backend's `GOOGLE_CLIENT_ID` and the frontend `index.html`'s `__GOOGLE_CLIENT_ID__` take the same value; the client secret is not used.

★ An origin is scheme + host + port only: no trailing slash and no path.
★ Every venue (the demo included) has its own client; none are shared. A shared client would put one venue's URL in another venue's list of authorized origins.
★ Never add `http://localhost` to a live client: with it, anyone can open a page on localhost on their own computer and bring up Google sign-in with this venue's Client ID. Local testing uses a separate client, described next.
★ The Client ID is not a secret — it is visible in the page source anyway. What stops others from using it is the authorized-origins allowlist.
★ Google deletes a client automatically once it has gone six months unused (nobody signed in with it and its settings were not changed); for 30 days after that it can be restored under Deleted credentials on the Clients page. If sign-in suddenly fails for everyone at a venue nobody has used in a long while (the demo, say), first check on the Clients page that the client still exists.

**The local test client** (one, shared by the whole project):

1. In the project the demo uses, <https://console.cloud.google.com/auth/clients> → **Create client**, Application type **Web application**, named `boo-king-king-web-local`
2. Authorized JavaScript origins, these two (Google's setup guide says local testing needs both):
   ```
   http://localhost
   http://localhost:5173
   ```
3. The local backend's `.env` (never committed) sets `GOOGLE_CLIENT_ID` to this client's ID; open the local frontend as `http://localhost:5173/?googleClientId=<this Client ID>`. `?googleClientId=` works only on localhost, so `index.html` stays unchanged and the live sites never read it
4. It is deleted automatically after half a year without use (see above). If it is gone when you need it, restore it within 30 days; after that, create a new one with steps 1 and 2 and change the Client ID in `.env` and in the URL

#### Part D. Render backend

The live venues share one service; the demo has another. Both are created the same way, differing only as below:

| | Shared by live venues | Demo |
|---|---|---|
| Name | `boo-king-king-api` | `boo-king-king-tutor-arthur-demo` |
| Environment variables | Multi-venue format (Part G) | Single-venue format (Part G) |
| Auto-deploy | Off: deployed manually once the demo checks out | On: every push to `main` deploys |

1. <https://dashboard.render.com> → **New → Web Service** → connect GitHub → pick `boo-king-king-backend`
2. Fill in:

   | Field | Value |
   |---|---|
   | Name | See the table above. ★ It fixes the `<name>.onrender.com` URL; renaming the service later does not change the URL |
   | Region | **Singapore** |
   | Branch | `main` |
   | Language | Python 3 |
   | Build Command | `pip install -r requirements.txt` |
   | Start Command | `gunicorn --workers 2 --threads 4 --timeout 60 --bind 0.0.0.0:$PORT app:app` |
   | Instance Type | Free |

3. Fill **Environment Variables** from Part G (or add them afterwards on the service's **Environment** tab)
4. Press **Deploy Web Service**
5. For the shared service: afterwards go to **Settings → Build & Deploy → Auto-Deploy** and choose **Off**. One deploy reaches every live venue at once; with auto-deploy off, a change can be checked on the demo first

★ The start command must use gunicorn, not `python app.py` (that is the development server).
★ Each gunicorn worker opens at most `DB_MAX_CONCURRENT` database connections at a time (default 5), so two workers means at most ten, which the Neon free plan handles. Raising the worker count means revisiting that number.
★ When `--threads` changes, set `MAX_REQUESTS_PER_TENANT` on the service the live venues share as well (thread count minus one, 3 by default): one venue may never have every thread in use, so the others always have one available.
★ **One free service per workspace.** The 750 monthly hours and the 5 GB of outbound bandwidth are both shared by the whole workspace, and one service awake all month uses at most 744 hours — so a single one can never run out. Two together can, and the one not kept awake counts too: any request wakes it. Per Render's documentation, going over suspends every free service in the workspace until the next month.

#### Part E. Cloudflare frontend (one Worker per venue)

Sidebar **Compute → Workers & Pages** → **Create application** (top right) → connect GitHub → pick `boo-king-king-web`

★ Cloudflare has folded Pages into Workers: the screen titled "Create a Worker" is the right one, do not go looking for Pages; the URL is `https://<Worker name>.<account subdomain>.workers.dev`, not `.pages.dev`.

| Field | Value |
|---|---|
| Project name | Same as `name` in that branch's `wrangler.jsonc` (a mismatch fails the build) |
| Production branch | The venue's branch (`main` for the demo) |
| Build command | **Leave empty** (no build step) |
| Deploy command | `npx wrangler deploy` (default) |
| Enable Preview builds | **Uncheck**. Left on, pushing any other branch also builds a preview under this Worker |
| Protect with Cloudflare Access | **Leave unchecked**. Checked, visitors must sign in through Cloudflare Access before they see the site |
| API token | **Create new token** (let it generate one; its permissions already include the Workers KV access a deploy needs) |
| Variable name / value | **Leave empty** (what is needed is in `wrangler.jsonc`) |

★ Connecting Git does not trigger a build; push that branch once more (an empty commit will do):

```bash
git commit --allow-empty -m "Trigger Cloudflare build" && git push
```

#### Part F. Wire the three sides together

Once both URLs exist, go back and fill in these places. **Miss any one and sign-in or the API fails**:

1. **Render**'s `ALLOWED_ORIGINS` (`<PREFIX>__ALLOWED_ORIGINS` in the multi-venue format) = the frontend URL
2. **Google OAuth**'s Authorized JavaScript origins gains the frontend URL
3. In that frontend branch's **`index.html`**, the `<script type="application/json" id="site-config">` settings block:

   | Key | Value |
   |---|---|
   | `__BOO_KING_KING_SITE_NAME__` | The venue's name |
   | `__BOO_KING_KING_API_HOST__` | The backend URL |
   | `__BOO_KING_KING_VARIANT__` | The venue id (exactly as on Render) |
   | `__GOOGLE_CLIENT_ID__` | The Client ID from Part C |

   In **`wrangler.jsonc`** on the same branch, set `API_BASE` under `vars` to `<backend URL>/v/<venue id>`: the backend pushes public script intros to this site, and the site's Worker takes the ticket back to this URL to check it. The KV namespace that holds the intros needs no setup; the first deploy creates it.

   Push the change; Cloudflare redeploys automatically.
4. If the backend URL is a new host, add it to `connect-src` in the frontend's `_headers`, or the browser blocks every API request. The shared service and the demo are already listed; the frontend's `node --test` cross-checks `index.html`, `_headers` and `wrangler.jsonc`.

#### Part G. Environment variables (Render)

Pick one of two formats:

- **Single-venue format** (one service, one venue — what the demo uses): set `VARIANT` plus the unprefixed variables below.
- **Multi-venue format** (the service shared by live venues): no `VARIANT`; set `TENANTS` instead (comma-separated venue ids, e.g. `store-a,store-b`). Variables marked "per venue" below are set once per venue under a prefix: the venue id uppercased, hyphens turned into underscores, followed by two underscores — e.g. `STORE_A__DATABASE_URL`. A misspelt key or a venue missing from `TENANTS` stops the service from booting, with a message naming it.

Both formats are fully described in the backend's `.env.example` and at the top of `tenancy.py`.

★ Do not wrap values in quotes: Render keeps them, and the service refuses to start.

| Variable | Required | Per venue | Notes |
|---|---|---|---|
| `VARIANT` | Single ✅ | | Venue id; decides which `/v/<venue id>` prefix the backend accepts. Missing means it fails to start |
| `TENANTS` | Multi ✅ | | Which venues this service serves |
| `DATABASE_URL` | ✅ | ✅ | Neon direct connection string (Part B). Missing means it fails to start |
| `GOOGLE_CLIENT_ID` | ✅ | ✅ | The Client ID from Part C. Missing means `/auth/login` always returns 401 |
| `ALLOWED_ORIGINS` | ✅ | ✅ | Frontend URL; comma-separated, include `https://`, no path. A malformed value stops the service from booting |
| `JOB_TOKEN` | ✅ | ✅ | Credential for the scheduled-job endpoints, `/api/ready` and `/internal/idle-gap-stats`. Unset, those endpoints always return 503 |
| `LINE_CHANNEL_SECRET`, `LINE_CHANNEL_ACCESS_TOKEN` | ⬜ | ✅ | Only for venues that use the LINE bot; enabled only when both are set |
| `BREVO_API_KEY` | ⬜ | | Notification emails. Unset, no email is sent and everything else works as usual |
| `SESSION_IDLE_DAYS` | ⬜ | | Default 90. How long an idle sign-in lasts (the clock restarts on every use) |
| `AUTH_CACHE_TTL_SECONDS` | ⬜ | | Default 30. Longest delay before a deactivation takes effect |
| `PYTHON_VERSION` | ⬜ | | Python version; keep it the same as the backend's `.python-version` |

Other settings with defaults (cache lifetimes, connection caps, rate limits) are listed in the backend's `.env.example`; everything runs without them.

Generate a `JOB_TOKEN` (one per venue):

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

#### Part H. Venue details and the first admin

The first time the backend connects to a venue's database it creates every table, including `settings`, which holds what users see — the venue's name, its URL, the email sender. The four values below have no defaults and must be filled in. Once the service is up, open the venue's project in Neon → **SQL Editor** in the sidebar, and run:

```sql
UPDATE settings SET value = '<venue name>'    WHERE key = 'site_name';
UPDATE settings SET value = '<frontend URL>'  WHERE key = 'site_url';
UPDATE settings SET value = '<sender name>'   WHERE key = 'sender_name';
UPDATE settings SET value = '<sender email>'  WHERE key = 'sender_email';
```

★ While any of the four is empty, the venue sends no email at all. On startup and at every would-be email, the backend logs which one is missing and how to fill it in.
★ `site_url` is where the button in every notification email points, so it must be this venue's frontend URL. A wrong value still lets emails go out, but the button leads elsewhere and nothing reports an error.
★ The sender email must be a verified sender in the Brevo account.

If the venue's feature configuration differs from the demo's, change the `functions` table with SQL the same way (what each value means is in the backend's `db/functions.py`). The players' booking limits (how many at once, per hour, how many days ahead) and the daily email cap live in this table too.

**The first admin**: self-registered accounts are always ordinary players. Sign in on the venue's frontend with the owner's Google account and complete the registration form, then run:

```sql
UPDATE users SET role = 1 WHERE lower(email) = lower('<owner Google email>');
```

Within 30 seconds, reloading the page shows the admin screens. From then on, admins change other people's roles in the admin UI.

#### Part I. Scheduling (cron-job.org)

The daily and weekly batches do not run themselves: a free Render service spins down when idle, and a sleeping process has no timer that will wake up, so an outside scheduler triggers them over HTTP (the design reasoning is in the backend's README).

| Job | Who needs it | URL | Method | Schedule | Header |
|---|---|---|---|---|---|
| Daily batch | Every venue | `<backend URL>/v/<venue id>/api/jobs/daily` | POST | `0 0 * * *` | `X-Job-Token: <that venue's JOB_TOKEN>` |
| Weekly decay | Every venue | `<backend URL>/v/<venue id>/api/jobs/weekly` | POST | `0 8 * * 1` | `X-Job-Token: <that venue's JOB_TOKEN>` |

- A missing daily batch produces no error at all; session statuses just drift out of date and waitlist entries never expire.
- The weekly decay lowers everyone's abuse points by one. Without it points only ever rise, and a long-standing customer who misfires now and then is eventually locked out by escalating suspension.
- ★ **Do not put keep-alive here;** the frontend site does it: set `triggers.crons` in the frontend branch's `wrangler.jsonc` and it takes effect on push (see "Keeping the Backend Awake" in the web README). Render's edge sometimes rejects cron-job.org's requests outright (403, 429 or 503, without ever reaching the backend); after more than 25 failures in a row cron-job.org disables the job, and from then on nothing wakes the backend.
- ★ Round-the-clock keep-alive costs 744 hours a month. To save hours, narrow it to business hours, e.g. `*/10 0-17,22-23 * * *` (UTC; 06:00–02:00 in Taipei, about 620 hours). The window must cover the 00:00 daily batch and the weekly decay: a request outside it meets a cold start, and cron-job.org, which waits only 30 seconds, may give up first.
- A service that is **not** kept awake is usually asleep at 00:00, so the daily batch meets a cold start. To avoid that, set `"crons": ["55 15 * * *"]` (UTC; 23:55 in Taipei) on one of its frontend branches to wake it first; a service only sleeps after 15 idle minutes, so it is still awake when the 00:00 call arrives.
- On a paid plan (Starter and above) the service never sleeps; no keep-alive or warm-up is needed.

All venues' jobs can live in one cron-job.org account: it stores only URLs and `JOB_TOKEN`s, and the endpoints that token protects act solely on data already in the past and are safe to re-run, so an early trigger does exactly what 00:00 would have done. ★ If anything destructive is ever put behind `JOB_TOKEN`, this conclusion has to be re-evaluated.

**What to fill in on cron-job.org:**

1. Register and sign in at <https://cron-job.org> (free, no limit on the number of jobs); make sure the account's time zone is the venue's
2. **Create cronjob**
3. **Title**: name the venue and the job, e.g. `<venue name> · daily batch`
4. **URL**: from the table above
5. **Schedule**: switch to expert mode and paste the cron string from the table
6. Expand **Advanced**:
   - **Request method** → `POST`
   - **Headers** → add `X-Job-Token` with that venue's `JOB_TOKEN` from Render
   - Turn on failure notifications to the venue's mailbox
7. Save, then trigger a manual run from the job's detail page and open the execution history to read the response

★ Do the manual run before the first scheduled execution, and note it does not test the same thing as the curl below: curl checks that the token itself is right, the manual run checks that the header typed into the UI is actually sent. A misspelt header name, a stray space around the value, a method left unchanged — curl catches none of these, and the scheduler only reports "failed".

**Verification:**

```bash
curl -X POST <backend URL>/v/<venue id>/api/jobs/daily \
  -H "X-Job-Token: <that venue's JOB_TOKEN>"
```

Expect a count per step, e.g.:

```json
{"ended": 0, "cancelled": 0, "waitlist_expired": 0, "listing": 0, "audit_purged": 0,
 "stale_booked": 0, "intro_views_saved": 0, "intro_views_purged": 0, "published": 0}
```

```bash
curl -X POST <backend URL>/v/<venue id>/api/jobs/weekly \
  -H "X-Job-Token: <that venue's JOB_TOKEN>"
```

Expect `{"decayed_users": N}`, N being how many accounts lost a point.

- **401** → the token does not match the one on Render
- **503** → that venue's `JOB_TOKEN` is not set on Render
- Both endpoints are safe to re-run; manual tests do not damage data

#### Part J. Verification

```bash
curl <backend URL>/api/health
```

Expect `{"status":"ok"}`. This endpoint deliberately never touches the database, so it tells "the service is down" apart from "the database is slow".

```bash
curl <backend URL>/v/<venue id>/api/ready -H "X-Job-Token: <that venue's JOB_TOKEN>"
```

Expect `{"status":"ok","database":"ok"}`. This one hits the database, which is why it needs the token: left open, one request every 5 minutes would keep that venue's Neon awake and use up the month's allowance.

Whether CORS is right:

```bash
curl -i -X OPTIONS <backend URL>/v/<venue id>/api/mmg \
  -H "Origin: <frontend URL>" \
  -H "Access-Control-Request-Method: GET"
```

The response must contain `access-control-allow-origin: <frontend URL>`. Its absence means `ALLOWED_ORIGINS` does not contain this frontend URL (a typo, or set on another venue's variable).

**From the browser**: open the frontend and run in the console

```js
fetch(`${window.__BOO_KING_KING_API_HOST__}/v/${window.__BOO_KING_KING_VARIANT__}/api/mmg`).then(r => r.status)
```

**401 is the correct result**: the request cleared CORS and reached the backend, just without credentials. `Failed to fetch` is what a block looks like (CORS, or `_headers` `connect-src` missing this backend).

Finally, sign in once with a Google account and confirm the booking screen appears.

#### Part K. Adding each additional venue

The backend code does not change and no new Render service is needed: a new venue joins the shared service `boo-king-king-api`.

1. The venue's Neon project (Part B)
2. The venue's Google OAuth client (Part C), with the venue's frontend URL as an authorized origin
3. The venue's frontend branch: branch off the branch with the same feature configuration (off `main` if it matches the demo), changing only the `index.html` settings (Part F, item 3), `name`, `vars.API_BASE` and `triggers.crons` in `wrangler.jsonc` (`[]` on the shared backend), and the branding (the `:root` colours in `style.css`, `brand-mark.png`, `favicon.png`). Set `__BOO_KING_KING_API_HOST__` to `https://boo-king-king-api.onrender.com`; `_headers` already allows the shared backend
4. On the shared service `boo-king-king-api`, add environment variables (Part G, multi-venue format): append the venue id to `TENANTS`, then add the venue's `<PREFIX>__DATABASE_URL`, `<PREFIX>__GOOGLE_CLIENT_ID`, `<PREFIX>__ALLOWED_ORIGINS`, `<PREFIX>__JOB_TOKEN` (plus the two LINE variables if it uses LINE). ★ Saving restarts the service and every venue drops for tens of seconds, so do it when nobody is using it. A misconfiguration stops the service from booting (Render keeps running the old version); fix whatever the error names
5. The venue's Cloudflare Worker (Part E), with the production branch set to the venue's branch
6. Venue details and the first admin (Part H)
7. Add the venue's daily and weekly jobs on cron-job.org (Part I), with `/v/<venue id>/` in the URL and that venue's `JOB_TOKEN` in the header
8. Verify as in Part J

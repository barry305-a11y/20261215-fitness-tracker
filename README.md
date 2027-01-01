# 體能紀錄器 使用與部署說明

一個單一網頁的體能紀錄 App：記錄運動、喝水、睡眠、體重，資料存在 Supabase 雲端，電腦與手機開同一個網址、登入同一個帳號，看到的是同一份資料。

> 注意：`fitness-supabase.html`、`setup.sql`、`migrate.sql`、`import_backup.sql` 皆為在沒有連到真實 Supabase 專案的環境下撰寫與模擬測試，上線後請先用少量資料試用，再正式使用。

---

## 1. 功能總覽

| 區塊 | 說明 |
|---|---|
| 今日總覽 | 今日運動分鐘與筆數、今日喝水、最近睡眠、最近體重與 BMI |
| 今日目標 | 今天還要運動幾分鐘才跟得上本週進度、還要喝多少 ml、今天是否已記錄體重與睡眠、連續打卡是否快中斷 |
| 運動日曆 | 月曆顯示每天運動分鐘，顏色越深運動越多，可切換月份，點日期直接看當天日報 |
| 四個分頁 | 運動、喝水、睡眠、體重，點哪個就顯示哪個表單 |
| 運動 | 下拉預設 11 項（跑步、重訓、瑜伽、游泳、騎車、健走、籃球、羽球、登山、氣功、冥想），可新增／刪除自訂運動；可填開始與結束時間（分鐘會自動算）、強度、備註 |
| 喝水 | 快選 +150 / +250 / +500 ml、自訂 ml、可指定喝水時間（留空＝現在）、頁面內提醒 |
| 睡眠 | 填入睡與起床時間，自動算時數，可選睡眠品質 |
| 體重 | 日期、公斤；可設定身高（算 BMI）與目標體重 |
| 打卡 Streak | 連續運動天數、最長連續、最近 14 天格子、今天是否已打卡 |
| 本週提醒 | 本週目標（預設 1260 分鐘）、進度條、還差幾分鐘、還剩幾天、平均每天要動幾分鐘 |
| 運動報表 | 日報、週報、月報、年報四種，可切換上一期／下一期：運動總量、運動次數、有運動天數、平均喝水與達標天數、平均睡眠、體重變化、平均每次運動時間、運動分類（次數／分鐘／佔比）；日報另列當日運動明細（時間、項目、分鐘、強度）；週報與月報有每日運動長條圖，年報有每月長條圖 |
| 體重曲線 | 折線圖可選最近 14／30／90 筆或全部；每隔幾個點標示體重數值與日期（一定包含最新一筆），目標體重虛線，起訖變化與離目標差距；另有 7 日平均線 |
| 喝水目標 | 每日目標可改（預設 2000 ml），快選 1500 / 2000 / 2500 / 3000，進度條，還差幾 ml／幾杯 |
| 歷史紀錄 | 依類別篩選、刪除單筆、重新整理、匯出 CSV、匯出備份 JSON、清除全部；每筆可「編輯」（日期、項目、時間、分鐘、強度、備註、ml、體重等）或刪除 |

### 計算規則

- **BMI** = 體重(kg) ÷ 身高(m)²。小於 18.5 過輕、18.5 至未滿 24 正常、24 至未滿 27 過重、27 以上肥胖。
- **週**：週一到週日為一週。
- **Streak**：某天有至少一筆運動就算打卡。今天還沒運動時，連續天數從昨天往回算，不會因為還沒打卡而歸零。
- **還差幾杯**：以 250 ml 為一杯，向上取整。
- **平均每天要動幾分鐘**：還差分鐘數 ÷ 本週剩餘天數（含今天）。

---

## 2. 檔案清單

| 檔案 | 用途 |
|---|---|
| `pwa/index.html` | App 本體（與 `fitness-supabase.html` 內容相同） |
| `pwa/sw.js`、`pwa/manifest.json`、`pwa/icon-*.png` | 安裝成 App 與離線開啟所需的檔案（PWA），需與 `index.html` 放在同一層 |
| `setup.sql` | 在 Supabase 建立新資料表與權限規則（RLS） |
| `migrate.sql` | 把舊表 `fitness_records` 的資料複製到新表（只複製，不刪除） |
| `import_backup.sql` | 把 claude.ai 版備份（`fitness-backup-2026-12-15.json`）匯入新表，含重複比對 |
| `README.md` | 本說明文件 |

---

## 3. 系統架構

```
手機／電腦瀏覽器
      │  開啟 GitHub Pages 網址（index.html）
      ▼
 前端（純 HTML + JavaScript）
      │  supabase-js（登入 + 讀寫資料）
      ▼
 Supabase
   ├─ Authentication：Email + 密碼登入
   └─ Postgres：fitness_log、fitness_settings（皆啟用 RLS）
```

- 前端是靜態檔，沒有自己的伺服器。
- 登入後取得身分，資料庫依 `user_id` 只讓使用者存取自己的資料。
- 本機 `localStorage` 只存 `week_goal`、`water_goal`、`weight_goal` 作為快取，登入後以雲端的值為準。
- 每次回到頁面（切回分頁或 App）會自動重新讀取，讓手機與電腦保持一致。

---

## 4. 資料表

### `fitness_log`：每一筆紀錄

| 欄位 | 型別 | 說明 |
|---|---|---|
| `id` | uuid | 主鍵，自動產生 |
| `user_id` | uuid | 擁有者，預設為登入者 |
| `created_at` | timestamptz | 建立時間 |
| `kind` | text | `workout`、`water`、`sleep`、`weight` |
| `date` | date | 紀錄日期（睡眠為起床日期） |
| `sport` | text | 運動項目 |
| `minutes` | integer | 運動分鐘（需大於 0） |
| `start_time` / `end_time` | text | 運動開始／結束，格式 `HH:MM` |
| `intensity` | text | 強度：輕鬆、中等、激烈 |
| `note` | text | 備註 |
| `ml` | integer | 喝水量（需大於 0） |
| `at_time` | text | 喝水或量體重的時間 `HH:MM` |
| `bed_time` / `wake_time` | text | 入睡／起床 `HH:MM` |
| `sleep_minutes` | integer | 睡眠分鐘 |
| `sleep_quality` | text | 良好、普通、不佳 |
| `kg` | numeric(5,1) | 體重 |
| `height_cm` | numeric(4,1) | 身高 |
| `bmi` | numeric(4,1) | BMI |

### `fitness_settings`：每人一列的目標與偏好

| 欄位 | 預設 | 說明 |
|---|---|---|
| `user_id` | 登入者 | 主鍵 |
| `week_goal` | 1260 | 每週運動目標（分鐘） |
| `water_goal` | 2000 | 每日喝水目標（ml） |
| `weight_goal` | 空 | 目標體重（kg） |
| `height_cm` | 空 | 身高 |
| `water_reminder_on` | false | 喝水提醒開關 |
| `water_reminder_min` | 60 | 提醒間隔（分鐘） |
| `custom_sports` | 空陣列 | 自訂運動清單 |

目標存在雲端，所以換手機登入後不用重設。

---

## 5. 部署步驟

### 5.1 建立資料表

1. 登入 Supabase，進入專案。
2. 左側選 **SQL Editor**。
3. 貼上 `setup.sql` 全部內容，按 **Run**。
4. 若出現「是否啟用 RLS」的提示，選**啟用**。
5. 確認：Table Editor 內 `fitness_log`、`fitness_settings` 顯示 RLS 已啟用。

驗證權限規則：

```sql
select tablename, policyname, cmd
from pg_policies
where tablename in ('fitness_log', 'fitness_settings');
```

應各有一條 `own rows`。

### 5.2 設定前端

1. 打開 `fitness-supabase.html`，找到檔案開頭 script 內的這一行：

   ```js
   const SBU='https://xxxx.supabase.co',SBK='把 anon key 貼在這裡',...
   ```

2. 將 `SBU` 換成你的 Project URL，`SBK` 換成 anon key。兩者都在 Supabase 的 **Project Settings → API**。
3. **只能放 anon（public）key，不要放 service_role key。**

### 5.3 部署到 GitHub Pages

> 請把 `pwa` 資料夾內的 **6 個檔案**（`index.html`、`sw.js`、`manifest.json`、`icon-180.png`、`icon-192.png`、`icon-512.png`）都上傳到專案根目錄。少了 `sw.js` 或 `manifest.json`，只是不能安裝與離線使用，其他功能不受影響。

1. 在 GitHub 建立新的 repository。
2. 上傳 `fitness-supabase.html`，檔名改成 `index.html`。
3. 進入 repository 的 **Settings → Pages**，Source 選 Deploy from a branch，branch 選 `main`，資料夾選 `/ (root)`。
4. 等候幾分鐘，取得網址，例如 `https://帳號.github.io/repository名稱/`。

其他 Netlify、Vercel、Cloudflare Pages 也可以，只要把 HTML 檔上傳即可。

### 5.4 設定登入網址

到 Supabase 的 **Authentication → URL Configuration**，將 Site URL 設為你的 GitHub Pages 網址。這會影響註冊驗證信的連結。

### 5.5 首次使用

1. 開啟網址，輸入 Email 與密碼登入（沒有帳號可按「註冊新帳號」，並依信件驗證）。
2. 標題旁出現「☁️ 已同步」代表連線成功。
3. 在體重分頁填身高與目標體重，其他目標視需求調整。

### 5.6 安裝成 App（PWA）

- iPhone（Safari）：分享鈕 → 加入主畫面。必須用 Safari，其他瀏覽器在 iPhone 上不能安裝。
- Android（Chrome）：右上角選單 → 加到主畫面。
- 電腦（Chrome／Edge）：選單 → 投射、儲存和分享 → 建立捷徑（選單名稱依版本略有不同）。

---

### 5.7 離線使用

- **第一次需要連線**：開啟網頁並登入一次，瀏覽器才會把程式存起來。
- **離線時可以**：開啟 App、查看上次同步的資料與所有報表、新增／編輯／刪除紀錄、修改目標。
- **離線的資料先存在本機**：標題旁會顯示「📴 離線（N 筆待上傳）」。恢復連線後會自動依序上傳，完成後顯示「☁️ 已同步」。
- **離線時不能做的事**：登入、註冊、「清除全部」。還有待上傳的資料時，「登出」也會被擋下，避免資料遺失。
- **兩台裝置同時離線修改同一筆紀錄**：以最後上傳的那一台為準。
- **待上傳的資料存在這台裝置的瀏覽器裡**：在上傳完成前，清除瀏覽器資料或解除安裝 App，待上傳的資料會一併消失。
- **更新程式時**：重新上傳 `index.html` 後，第一次開啟（需連線）會載入新版；若畫面仍是舊版，關閉 App 再開一次。

## 6. 使用說明

### 記錄

- **運動**：選項目，填開始與結束時間就會自動算分鐘，也可以直接輸入分鐘；強度與備註可選。
- **喝水**：按快選鍵立即記錄；要補登時先填「喝水時間」再按。
- **睡眠**：填起床日期、入睡與起床時間；跨午夜會自動計算。
- **體重**：填日期與公斤，儲存後下方會顯示最近 5 筆。

### 自訂運動

運動分頁下方的管理區可以新增與刪除自訂運動。預設的 11 項不能刪除。

### 目標

| 目標 | 設定位置 |
|---|---|
| 本週運動目標 | 「本週提醒」區塊 |
| 每日喝水目標 | 「喝水目標」區塊，可用快選鈕 |
| 目標體重、身高 | 體重分頁，按「儲存身高與目標」 |
| 喝水提醒 | 喝水分頁 |

### 歷史紀錄與匯出

- **匯出 CSV**：全部紀錄，可用 Excel 開啟。
- **匯出備份 JSON**：含所有紀錄與目標，建議每月備份一次。
- **清除全部**：會刪除你在 `fitness_log` 與 `fitness_settings` 的所有資料，並清除本機快取。需要在視窗輸入「清除」兩字才會執行，無法復原，操作前請先匯出備份。

---

## 7. 舊資料搬移

### 7.1 從舊表 `fitness_records` 搬移

1. 先執行 `setup.sql`。
2. 在 SQL Editor 執行 `migrate.sql`。
3. 它只複製、不刪除舊表；沿用舊資料的 id，重複執行不會產生重複資料。
4. 舊表中分鐘為 0、ml 為 0、睡眠時數為 0 或沒有日期的資料，因新表不接受無效值，會被略過。
5. 最後一段查詢會列出新舊筆數供核對。舊表的運動類別叫 `exercise`，新表叫 `workout`，名稱不同是正常的。

對應關係：

| 舊表 | 新表 |
|---|---|
| `exercise`、`duration_min`、`time` | `sport`、`minutes`、`start_time` |
| 備註「結束 HH:MM」 | `end_time`，其餘備註留在 `note` |
| `water_ml`、`time` | `ml`、`at_time` |
| `time`（`02:00~08:00`）、`sleep_hours` | `bed_time`、`wake_time`、`sleep_minutes` |
| `weight_kg`、`height_cm`、`bmi` | `kg`、`height_cm`、`bmi` |
| `settings` 列的 JSON | `fitness_settings`（週目標、喝水目標、目標體重） |

### 7.2 從 claude.ai 版備份匯入

1. 在 claude.ai 版頁面按「匯出備份 JSON」取得備份檔。
2. 備份內容轉成 `import_backup.sql`（本專案已依 `fitness-backup-2026-12-15.json` 產生）。
3. 在 SQL Editor 執行，會先比對新表是否已有同一筆，才新增缺少的：
   - 運動：同一天、同運動、同分鐘視為同一筆。
   - 喝水：同一天、同 ml、時間相差 2 分鐘內視為同一筆。
   - 睡眠、體重：同一天已有就略過。
4. 目標設定會以備份內容覆蓋新表的設定。
5. 最後有兩段檢查查詢：各類別筆數，以及 2026-12-15 當天的紀錄。

之後若要再匯入其他備份，需要另外產生對應的 SQL。

---

## 8. 安全性

- **RLS（Row Level Security）**：兩張表都啟用，規則是 `auth.uid() = user_id`，只有本人能讀寫、修改、刪除自己的資料。
- **anon key 公開沒有問題**：它設計給前端使用，真正保護資料的是 RLS。
- **service_role key 不可放進網頁**，也不要傳給他人。
- **新註冊的人看不到別人的資料，也刪不到別人的資料**；「清除全部」只作用於登入者自己。
- **驗證方式**：可以另外註冊一個測試帳號，登入後應看到空白畫面。
- **關閉註冊（如果只給自己或家人用）**：到 Supabase 的 **Authentication** 設定，關閉「Allow new users to sign up」。關閉後網頁上的註冊按鈕會失敗，新增帳號需要在後台建立。
- 建議保持 Email 驗證開啟。

確認 RLS 已啟用：

```sql
select tablename, rowsecurity
from pg_tables
where schemaname = 'public'
  and tablename in ('fitness_log', 'fitness_settings');
```

`rowsecurity` 應為 `true`。

---

## 9. 備份與維護

- 每月至少匯出一次備份 JSON，存在自己的雲端硬碟。
- 免費版 Supabase 專案若長時間沒有使用，可能被暫停，請定期登入確認；實際政策以 Supabase 官方說明為準。
- 想修改程式時，直接編輯 `index.html` 重新上傳即可，資料不受影響。
- 「次數」在報表中指運動的次數（筆數），資料表沒有記錄「每次做幾下」的欄位。
- 歷史紀錄列表最多顯示最近 300 筆；更早的資料仍在資料庫，匯出 CSV 或 JSON 才是完整內容。

---

## 10. 常見問題

**Q：存了資料卻沒顯示？**
重新整理頁面，等標題旁出現「☁️ 已同步」。體重分頁儲存鈕下方會顯示儲存結果與最近紀錄；若顯示失敗訊息，請依訊息排查（多半是尚未登入或網路問題）。

**Q：標題旁顯示「請登入」或「尚未填入 anon key」？**
前者請登入；後者代表 `index.html` 裡的 `SBK` 還是預設文字，需要換成真正的 anon key。

**Q：登入後什麼資料都沒有？**
新表原本是空的，需要執行 `migrate.sql` 或 `import_backup.sql`。也請確認用的是原本的帳號。

**Q：喝水提醒為什麼沒有通知？**
提醒只在頁面開著時以頁內訊息顯示。網頁無法在關閉後推播，若需要真正的背景推播，必須改做 PWA 或原生 App。

**Q：離線時能記錄嗎？**
可以。資料會先存在本機，恢復連線後自動上傳，詳見 5.7。

**Q：舊程式還能用嗎？**
舊表 `fitness_records` 沒有被修改，舊程式不受影響。但建議之後只用新程式，避免資料分散。

**Q：重複匯入會產生重複資料嗎？**
`migrate.sql` 與 `import_backup.sql` 都以固定 id 與比對條件避免重複，可以重複執行。

---

## 11. 已知限制

- 喝水提醒僅限頁面開啟時。
- 離線暫存只保存在該裝置的瀏覽器；上傳前清除瀏覽器資料會遺失尚未上傳的紀錄。
- 相近時間的喝水比對（匯入時）有 2 分鐘的容許誤差，極少數情況可能把真實的相鄰兩筆當成同一筆。
- 預設運動項目不能刪除，自訂項目刪除後，過去已記錄的資料仍保留原運動名稱。
- 睡眠品質、運動強度的選項為固定選單。
- 免費方案的容量與流量以 Supabase、GitHub 的官方規定為準。

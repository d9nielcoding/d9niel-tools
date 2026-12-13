# android-screen-time

讓 Android 手機每天 23:55 自動把當天的螢幕使用時間 POST 到 Orca webhook。這裡只有手機端；webhook 和 Notion 寫入在 Orca 那邊。

做法：**Tasker** 的一個 Task，裡面一個 `Java Code` 動作，直接呼叫 Android 的 `UsageStatsManager`，算完用 OkHttp 送出。

| 檔案 | 用途 |
|---|---|
| [`screen-time-upload.bsh`](screen-time-upload.bsh) | 貼進 Tasker `Java Code` 動作的程式碼（BeanShell 語法的 Java） |
| [`sample-payload.json`](sample-payload.json) | 用 curl 測 webhook 的假資料 |

> **webhook URL 只存在手機的 Tasker 變數裡。** 不要寫進這個 repo、不要貼到任何檔案或聊天。Tasker 的備份和匯出檔會包含這個變數的值，所以備份檔也不要外流。

## 為什麼選 Tasker，不選 Automate

| | Tasker（`Java Code` 動作） | Automate（`App usage` block） |
|---|---|---|
| 資料來源 | 直接讀 `UsageEvents`，自己算每個 app 的前景時間，可以精準切在台北時間的午夜 | 讀系統彙總過的日／週／月統計，官方文件寫明回傳區間「可能落在指定時間之外」 |
| 解鎖次數 | 數 `KEYGUARD_HIDDEN` 事件就有 | 沒有對應的 block |
| 全部 app 一次拿 | 一段程式跑完 | 一次只輸出一個數字，要 `App list` 加迴圈逐一查，流程圖大很多 |
| 失敗補送 | 程式裡記住上次成功的日期，下次自動補 | 要自己用變數和分支畫出來 |
| 設定檔 | 程式是純文字，可以放 repo、可以在電腦上測 | `.flo` 是二進位檔，沒辦法手寫，也沒辦法在這裡產生 |
| 費用 | 付費（有試用期） | 30 個 block 以內免費 |

Tasker 的缺點是要付費，而且 `Java Code` 動作要 **Tasker 6.6.18（2026-02）以上**。

這裡沒有附可匯入的 `.tsk.xml`：`Java Code` 是新動作，它在 XML 裡的動作代碼和參數格式查不到可靠來源，用猜的寫出來的檔案匯入後可能壞掉或變成別的動作。改成手動建立，總共兩個動作。

## 設定步驟

2026-12-13 已在實機跑通一次：手動執行顯示 `OK sent`，Notion 出現當天那一列。還標著 ⚠️ 的是那次沒有驗證到、依文件或經驗推測的地方，請照實際畫面為準。Tasker 介面以英文為準；中文介面的名稱可能不同。

實機踩過的三個坑，先看：

1. **不要用聊天軟體的訊息傳程式碼。** 訊息會被截斷（只貼到最後一段），`||` 也會被吃掉。見第 4 步。
2. **Time Profile 只開 FROM。** 見第 4 步的 Profile。
3. **使用情況存取權在英文介面叫 App usage data**，位置在 Apps > Special app access。見第 2 步。

### 1. 安裝

1. 從 Play 商店安裝 **Tasker**。
2. 確認版本是 6.6.18 以上（Tasker 右上角選單 → More → About）。如果新增動作時搜不到 `Java Code`，就是版本太舊。

### 2. 給權限

1. **使用情況存取權**：系統設定 → Apps → Special app access → **App usage data** → Tasker → 允許。
   英文介面的名稱是 App usage data，不是 Usage access。中文介面是「應用程式 → 特殊應用程式存取權」底下的使用情況／使用記錄存取權；各廠牌用詞不同，找不到就在設定裡搜尋「usage」或「使用情況」。
2. **電池最佳化排除**：系統設定 → 應用程式 → Tasker → 電池 → 不受限制。
   ⚠️ 三星、小米、OPPO 等還有自己的「休眠 app」「自動啟動」清單，也要把 Tasker 排除，不然 23:55 可能不會觸發。
3. 如果 Tasker 跳出要求「鬧鐘和提醒」（精準鬧鐘）或通知權限，都允許。⚠️ 是否會跳出視 Android 版本而定。

### 3. 貼 webhook URL

URL 存在 Tasker 的全域變數 `%ScreenTimeWebhook`。

1. Tasker 主畫面切到 **VARS** 分頁。⚠️ 看不到這個分頁的話，先到 Preferences → UI 關掉 Beginner Mode。
2. 按右下角 **+**，名稱輸入 `ScreenTimeWebhook`（大小寫要一樣）。
3. 點這個變數，把 webhook URL 貼進去，儲存。

⚠️ 如果 VARS 分頁的操作跟上面不一樣，替代做法：建一個臨時 Task，加動作 Variables → **Variable Set**，Name 填 `%ScreenTimeWebhook`、To 貼 URL，按播放執行一次，然後把這個臨時 Task 刪掉。

先不貼 URL 也可以做第 5 步的試算。

### 4. 建立 Task 和 Profile

**Task**

1. TASKS 分頁 → **+** → 命名 `Screen Time Upload`。
2. 加第一個動作：按 **+**，在搜尋框打 `Java Code` 選它。不要選成 `Java Function`，那是另一個動作。
   - 程式碼欄位：把 [`screen-time-upload.bsh`](screen-time-upload.bsh) **整個檔案**貼進去。在手機瀏覽器打開這個檔案的 Raw 頁面，全選複製最快。**不要用聊天軟體的訊息傳程式碼**（Telegram、Discord、LINE 等）：實機上發生過兩次，一次訊息被截斷、只貼到最後一段，一次 `||` 被當成格式吃掉；真的要用聊天軟體，請把 `.bsh` 當成**檔案附件**傳，在手機上用文字編輯器打開再全選複製。重貼時先把欄位裡的舊內容全部清掉，再整份貼上（整份覆蓋，不用只改某幾行）。
   - **貼完檢查頭尾**：欄位第一行應該是 `/* Screen time uploader - START (this must be the first line in Tasker) */`，最後一行應該是 `return runAll();`。存檔後回到 Task 畫面，動作預覽（`Code` 後面那串字）應該以 `/* Screen time uploader - START` 開頭；如果是別的文字開頭，就是只貼到一部分。
   - **Return** 欄位：填 `%st_result`。
   - ⚠️ 第一次用 `Java Code` 時 Tasker 可能會跳出「可執行任意程式碼」的警告，確認即可。
3. 加第二個動作：Alert → **Flash**，Text 填 `%st_result`。這樣每次執行都會在畫面下方看到結果。
4. （選用）加第三個動作：Alert → **Notify**，Title 填 `螢幕時間上傳失敗`，Text 填 `%st_result`，勾選 If，條件設成 `%st_result` **Doesn't Match**（`!~`）`OK*`。這樣半夜失敗時隔天會看到通知。

**Profile**

1. PROFILES 分頁 → **+** → **Time**。
2. **只開 FROM**，設成 **23:55**；TO 不要開。返回。
3. 選剛剛的 `Screen Time Upload` 當這個 Profile 的 Task。
4. 確認 Profile 右邊的開關是開的，然後按上方的勾（✓）套用。

### 5. 手動測一次

在 TASKS 分頁打開 `Screen Time Upload`，按左下角的播放鍵。畫面下方會出現一行結果：

| 看到的訊息 | 意思 |
|---|---|
| `DRYRUN (ScreenTimeWebhook not set) 2026-12-13 total=312min apps=14 unlocks=47` | 還沒貼 URL。只試算今天、沒有送出。數字可以拿來跟「數位健康」對一下。 |
| `OK sent 2026-12-13=312min` | 送出成功。去 Notion 看有沒有這一筆。 |
| `OK sent 2026-12-12=280min 2026-12-13=312min` | 今天送出，順便補送了之前沒送成功的日子。 |
| `FAIL paste incomplete: the top of the code is missing, ...` | 程式碼只貼到後半段，前面不見了。清空欄位，整份重貼，照第 4 步檢查頭尾。 |
| 畫面顯示 `%st_result` 這幾個字本身 | 程式沒有回傳結果，多半是後半段沒貼到。同樣整份重貼。 |
| `FAIL no usage access: ...` | 第 2 步的使用情況存取權（App usage data）沒給到 Tasker。 |
| `FAIL 2026-12-13 HTTP 404 (will retry on next run)` | webhook 回了非 2xx。多半是 URL 貼錯。 |
| `FAIL 2026-12-13 network error (will retry on next run)` | 連不上（沒網路、URL 格式錯）。 |
| Tasker 自己的紅色錯誤訊息 | 程式在 Tasker 的 BeanShell 裡跑不過。請把錯誤訊息完整抄下來回報（訊息裡不會有 URL）。 |

建議順序：先不貼 URL 跑一次看 `DRYRUN` 的數字合不合理，再貼 URL 跑一次看 `OK`。

手動測試會送出一筆「今天到目前為止」的資料；23:55 會再送一次今天的完整資料。

## 行為說明

- **日期**固定用 Asia/Taipei 切日，不管手機時區設在哪。
- **total_minutes**：當天 00:00 到送出當下，所有 app 前景時間加總後四捨五入。因為在 23:55 送，最後 5 分鐘不會算進去；如果隔天有補送，補送的那筆是完整一天。
- **apps**：依時間由多到少。前景不到 30 秒（四捨五入後是 0 分鐘）的 app 不列出，但時間有算進 `total_minutes`。
- **桌面（launcher）和系統 UI 不計入**，跟「數位健康」的算法一致。想要計入的話，把程式碼最上面的 `EXCLUDE_LAUNCHER` 改成 `false`。
- **unlocks**：數當天的 `KEYGUARD_HIDDEN` 事件。Android 9 以下沒有這個事件，會送 `null`。
- **device**：`廠牌 型號`，例如 `Google Pixel 8`。
- **失敗補送**：每次成功都會把日期記在 `%ScreenTimeLastSent`。下次執行時，會把「上次成功之後、今天之前」沒送到的日子先補送（最多往回 3 天），再送今天。所以某天 23:55 失敗，隔天 23:55 會自動補上；手機那時剛好關機也一樣。
- 單次執行內，每筆最多試 2 次，中間等 15 秒。
- 同一天可能送超過一次（手動測試、補送），webhook 那邊需要以 `date` 為鍵覆寫，不能每次都新增一列。

## 已知問題紀錄

- **2026-12-13，`Class: AppOpsManager not found in namespace : at Line: 31`**。錯誤訊息裡程式碼的開頭是 `/* POSTs the JSON with OkHttp3`，那是檔案的第 191 行，而第 191 行往下數第 31 行正好是用到 `AppOpsManager` 的那一行。也就是 Tasker 裡只有檔案的後三分之一，前面 190 行（所有 `import`、設定值、計算函式）都沒貼進去，所以不是 Tasker 不認得 import。原因是程式碼用聊天軟體的訊息傳到手機，被截斷了。
  對應修改：(1) 所有 Android、OkHttp、org.json、`java.text`／`java.util` 類別都改寫成完整類別名稱，整份程式不再有任何 `import`；(2) 程式開頭加了一個標記，主程式一開始會檢查，缺了就回報 `FAIL paste incomplete`；(3) 上面第 4 步加了貼完檢查頭尾的說明。

- **2026-12-13，`Encountered "type" at line 111, column 39`**。檔案裡對應的位置其實是第 112 行第 41 欄，那一行是 `... EV_PAUSED || type == EV_STOPPED`，而且是整份程式第一個出現 `||` 的地方。欄位剛好少 2，代表 Tasker 拿到的程式碼裡 `||` 兩個字元不見了，兩個運算式黏在一起才解析失敗；`type` 本身不是保留字（前面第 108、109 行用到它都沒事）。原因同樣是用聊天軟體的訊息傳程式碼：`||文字||` 在 Telegram、Discord 是「隱藏文字」的格式，所以成對的 `||` 被吃掉。
  對應修改：(1) 整份程式不再出現 `||`，改用分開的 `if` 和布林旗標；同時確認沒有 `**`、`__`、`~~`、反引號、`%`、`?`（三元運算子）、Tab；(2) 變數 `type` 改名 `evType`；(3) 巢狀類別 `UsageEvents.Event` 改用 `Class.forName("android.app.usage.UsageEvents$Event").newInstance()` 取得，不靠解析器認 `Outer.Inner`；(4) 不再用 `finally`，也不依賴「在 try 或迴圈裡改外層變數」；(5) 主流程全部搬進函式 `runAll()`，最後一行變成 `return runAll();`。第 (4)(5) 點是用 BeanShell 1.3.0 重測時發現的：舊版在腳本最外層的迴圈裡賦值會遺失。

## 實機驗證狀態

程式邏輯在電腦上用 BeanShell 1.3.0 和 2.0b6 兩個版本、搭配假的 Android 類別跑過（前景時間計算、跨午夜、解鎖數、補送、HTTP 失敗，OkHttp 3 和 4 都測過）。

**已在實機確認（2026-12-13，手動執行一次）**

- 這份程式在 Tasker 的 `Java Code` 動作裡可以完整跑完，回傳 `OK sent`。
- Tasker 拿得到使用情況存取權，`queryEvents` 有資料，app 名稱、解鎖數都算得出來。
- webhook 收得到，Notion 出現當天那一列（113 分、解鎖 33）。

**還沒確認**

1. 23:55 的 Time Profile 自動觸發（目前只手動按過播放）、當下在省電模式（Doze）有沒有網路。沒送成功的話隔天會補。
2. 失敗補送在實機上的行為（只在電腦上測過）。
3. 事件量大的日子，直譯執行可能要跑比較久，不確定會不會碰到 Tasker 的動作逾時。
4. 算出來的數字跟「數位健康」會有一點差距（分割畫面、子母畫面、鎖定畫面上的 app 算法不同），差幾分鐘算正常，差很多請回報。
5. Tasker 內建的 BeanShell 是哪個版本查不到（官方文件只說語法接近 Java 5 以前、不支援泛型、lambda、Streams），所以改程式時請維持保守寫法：不用 `||`、`finally`、三元運算子、`Outer.Inner` 型別名稱，主流程留在函式裡。

送出的 `Content-Type` 實際是 `application/json; charset=utf-8`（OkHttp 會自動補上 charset）。

## 在電腦上測 webhook

不經過手機，直接送一筆假資料，確認 webhook 和 Notion 那段是通的。把 `<WEBHOOK_URL>` 換成真的 URL 再執行（在自己的終端機貼，不要存檔）：

```sh
curl -sS -X POST '<WEBHOOK_URL>' \
  -H 'Content-Type: application/json' \
  --data @sample-payload.json \
  -w '\nHTTP %{http_code}\n'
```

在 `android-screen-time/` 資料夾裡執行。看到 `HTTP 200`（或其他 2xx）就是通的。假資料的日期是 `2026-01-01`、裝置是 `TEST curl`，測完記得到 Notion 把那一筆刪掉。

不想用檔案的話，單行版本：

```sh
curl -sS -X POST '<WEBHOOK_URL>' -H 'Content-Type: application/json' \
  -d '{"date":"2026-01-01","total_minutes":187,"unlocks":null,"device":"TEST curl","apps":[{"name":"YouTube","package":"com.google.android.youtube","minutes":95}]}' \
  -w '\nHTTP %{http_code}\n'
```

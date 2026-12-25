# week833 Skill 與專案分類索引

依**功能**整理 week833 的所有 GitHub 儲存庫，以及會用到的 Skill（含外部上游的 Skill，以及依 week833 規則改寫或自寫的 Skill）。股票相關集中在 [`stock/`](stock/README.md)，其餘依功能各自分類。

> 外部 Skill 不複製原始檔，一律連回唯一來源（`ppt-master` 例外，連到本帳號的 Fork），避免多份副本內容不同步。依 week833 規則改寫或自寫的 5 個 Skill 放在本儲存庫的 [`skills/`](skills)，這裡就是它們的唯一來源；每一個都附 `NOTICE.md`，記錄出處、與上游的差異，以及驗證過和沒驗證的項目。

## 分類一覽

| 分類 | 任務用途（點選看速查） | 收錄內容 | 說明頁 |
|---|---|---|---|
| 📈 股票與交易 | [台股資料研究](#台股資料研究)、[公開市場情報與預測市場](#公開市場情報與預測市場)、[模擬交易、追蹤與通知](#模擬交易追蹤與通知)；程式：[次日 Top10、個股與 Telegram 報告](#全部儲存庫歸類) | 7 個 Skill（1 個自有、6 個來自外部上游 HKUDS/AI-Trader）＋2 個非 Skill 儲存庫（台股分析程式、三竹介面參考） | [stock/README.md](stock/README.md) |
| 🧪 量化研究與模型稽核 | [策略報酬歸因與模型稽核](#策略報酬歸因與模型稽核) | 2 個 Skill（1 個外部上游、1 個自有改寫） | [quant-research/README.md](quant-research/README.md) |
| 🛠️ 開發流程與程式品質 | [除錯、驗證、測試與變更審查](#除錯驗證測試與變更審查) | 4 個 Skill（2 個外部上游、2 個自有改寫） | [dev-workflow/README.md](dev-workflow/README.md) |
| 📝 文件與 Skill 查核 | [文件與 Skill 查核](#文件與-skill-查核) | 3 個 Skill（1 個外部上游、1 個自有改寫、1 個自有原創） | [docs-audit/README.md](docs-audit/README.md) |
| 📊 簡報製作 | [簡報製作與排版](#簡報製作與排版) | 1 個 Skill（Fork） | [presentation/README.md](presentation/README.md) |
| 🎮 遊戲製作、美術與生圖 | [角色立繪、動畫與多方向圖集](#角色立繪動畫與多方向圖集)、[像素道具與地圖圖塊](#像素道具與地圖圖塊)、[遊戲介面、分層場景與視覺特效](#遊戲介面分層場景與視覺特效)；程式：[用提示詞生成網頁遊戲](#全部儲存庫歸類) | 9 個外部 Skill（說明頁依 5 種美術用途分類）＋1 個非 Skill 儲存庫（網頁遊戲生成框架 OpenGame） | [game-art/README.md](game-art/README.md) |
| 🖥️ Windows 桌面自動化 | 程式：[操作錄製與受控重播](#全部儲存庫歸類) | 1 個工具專案（非 Skill） | [desktop-automation/README.md](desktop-automation/README.md) |
| 🗂️ 索引 | 全部分類與查核紀錄 | 本儲存庫（原 `week833/week833`），也放自有的 Skill（4 個改寫、1 個原創） | 本頁 |

## 全部 Skill 速查

安裝注意與完整限制寫在[分類一覽](#分類一覽)列出的說明頁，核對版本列在本頁最後兩張表；`skills/` 內 5 個 Skill 的安裝位置，以及第三方服務、金鑰與付費的主要提醒，見[補充注意事項](#補充注意事項)。

### 台股資料研究

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `finmind-twstock-research` | **用 FinMind 資料研究台股**（行情、籌碼、基本面、衍生品、總經）：選資料集、規劃查詢、檢查資料品質與時間點一致性 | 非 FinMind 官方；只供研究、不下單；連網前需使用者同意並安全提供 token | [finmind-twstock-research-skill](https://github.com/week833/finmind-twstock-research-skill/tree/main/skills/finmind-twstock-research) |

### 公開市場情報與預測市場

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `market-intel` | **唯讀市場情報**：財經事件看板、分組新聞、總經訊號與個股分析快照 | 不需 token；不支援台股；內容是 ai4trade.ai 產生的快照 | [HKUDS/AI-Trader/skills/market-intel](https://github.com/HKUDS/AI-Trader/tree/main/skills/market-intel) |
| `polymarket-public-data` | **讀取 Polymarket 公開市場資料**與訂單簿價格 | 讀取不需 token、直接查 Polymarket；發布模擬交易時才經 AI-Trader（需 token） | [HKUDS/AI-Trader/skills/polymarket](https://github.com/HKUDS/AI-Trader/tree/main/skills/polymarket) |

### 模擬交易、追蹤與通知

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `ai-trader` | **AI-Trader 平台主 Skill**：發布交易訊號、追蹤交易者、參加挑戰賽 | 需 token；模擬資金；不支援台股 | [HKUDS/AI-Trader/skills/ai4trade](https://github.com/HKUDS/AI-Trader/tree/main/skills/ai4trade) |
| `ai-trader-copytrade` | **跟單**：追蹤高手並自動複製其（模擬）部位 | 需 token；模擬資金；不支援台股 | [HKUDS/AI-Trader/skills/copytrade](https://github.com/HKUDS/AI-Trader/tree/main/skills/copytrade) |
| `ai-trader-tradesync` | **同步自己的部位與交易紀錄**給平台上的追蹤者 | 需 token；不支援台股；依上游程式碼，上傳的部位任何人都讀得到，不要上傳真實帳戶的部位 | [HKUDS/AI-Trader/skills/tradesync](https://github.com/HKUDS/AI-Trader/tree/main/skills/tradesync) |
| `ai-trader-heartbeat` | **定期輪詢平台通知與任務**（心跳機制） | 需 token；不支援台股；會回報上線狀態 | [HKUDS/AI-Trader/skills/heartbeat](https://github.com/HKUDS/AI-Trader/tree/main/skills/heartbeat) |

### 策略報酬歸因與模型稽核

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `residual-edge-analyzer` | **把策略報酬拆成基準曝險與殘差 alpha**：對自備的報酬序列做迴歸，輸出含 Newey-West t 值與滾動穩定性的報告 | 不抓資料、不連網、不授權交易；上游標示為測試版，附帶的測試沒有檢查 t 值，第一次使用要另外核對；多日報酬不論期間有沒有重疊，都要改設定 | [tradermonty/claude-trading-skills/skills/residual-edge-analyzer](https://github.com/tradermonty/claude-trading-skills/tree/main/skills/residual-edge-analyzer) |
| `shap-model-audit` | **稽核已訓練的 scikit-learn 模型用了哪些特徵與特徵組**：以 SHAP 解釋樣本外的預測，檢查可加性並以 permutation importance 交叉比對 | 自有改寫；須經同意另建裝有 shap 的環境；只描述模型行為，不是因果或交易證據 | [skills/shap-model-audit](skills/shap-model-audit) |

### 除錯、驗證、測試與變更審查

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `systematic-debugging` | **出錯時先找根因再修**：重現、比對近期變更、一次只驗證一個假設，連續三次修不好就停下來討論 | 只取單一資料夾，不要整包安裝；會自行加入診斷紀錄與測試；須明訂除錯輸出不得印出 token | [obra/superpowers/skills/systematic-debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) |
| `verification-before-completion` | **宣稱完成前先拿出證據**：重跑能證明該說法的指令並讀完輸出，才說完成、已修正或測試通過 | 只取單一資料夾，不要整包安裝；先指定可以安全重跑的指令 | [obra/superpowers/skills/verification-before-completion](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) |
| `trustworthy-tests` | **替研究程式寫可信的測試**：先看到測試因斷言失敗，才讓它通過；附 8 種前視（時間點正確性）測試樣式與可執行範例 | 自有改寫；不刪除既有程式；突變檢查會暫時改動程式檔，要先經同意 | [skills/trustworthy-tests](skills/trustworthy-tests) |
| `change-review` | **接受變更前做唯讀、附證據的審查**：預設看尚未提交的修改，對照需求、專案規則與八項研究程式檢核表（含前視、可重現性、機密） | 自有改寫；只在明確要求時使用，不修正任何東西；獨立審查需要子代理或另開工作階段 | [skills/change-review](skills/change-review) |

### 文件與 Skill 查核

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `doc-drift-check` | **找出程式改過後可能過期、要重新查核的文件**：依文件內的指紋（核對 commit 與監看路徑）用 git 唯讀比對 | 自有改寫；沒有寫入指紋的文件不會比對；只提示漂移、不判斷對錯 | [skills/doc-drift-check](skills/doc-drift-check) |
| `handoff-reader-test` | **測試交接文件能否讓只看過它的讀者接手**：讓不帶對話內容的讀者只憑文件作答，找出缺漏、含糊、矛盾與過期之處 | 自有原創；只在明確要求時使用，預設唯讀；需要子代理或另開工作階段 | [skills/handoff-reader-test](skills/handoff-reader-test) |
| `skill-consistency-check` | **找出 Skill 資料夾內互相矛盾的規則**：產出附檔名行號、原文引用與判定理由的報告，只讀不改 | 需要子代理；上游標示為須人工複核的預覽版，只記載整包安裝（6 個 Skill） | [kouko/monkey-skills/skill-dev-toolkit/skills/skill-consistency-check](https://github.com/kouko/monkey-skills/tree/main/skill-dev-toolkit/skills/skill-consistency-check) |

### 簡報製作與排版

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `ppt-master` | **從文件或主題生成可編輯 PPTX 簡報**，也能套範本、重建與美化既有簡報，或加旁白／動畫、輸出有旁白的影片 | Fork，沒有自有修改（`main` 8.1.0、`v6` 6.8.0）；新做簡報預設不先確認，還會自行找圖、生圖；需先 `pip install` 相依套件 | [week833/ppt-master/skills/ppt-master](https://github.com/week833/ppt-master/tree/main/skills/ppt-master) |

### 角色立繪、動畫與多方向圖集

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `assetelier` | 沿用角色定稿圖製作表情、姿勢與劇情插畫 | 需要生圖工具與 Node.js；變體共用定稿參考圖 | [Haruhiyuki/assetelier](https://github.com/Haruhiyuki/assetelier/blob/main/assetelier/skills/assetelier/SKILL.md) |
| `sprite-pipeline` | 從基準影格製作走路、待機或受擊動畫 | Codex 外掛；需要 `imagegen` Skill、Python 與 Pillow；要安裝整個 `game-studio` 外掛 | [openai/plugins](https://github.com/openai/plugins/blob/main/plugins/game-studio/skills/sprite-pipeline/SKILL.md) |
| `game-character-sprites` | 製作四方向或八方向角色動畫圖集 | 需要 Codex 的 `$imagegen`、角色參考圖、Python 與 Pillow；逐一製作各動作與方向 | [tachikomared/character-animation-creator-skill](https://github.com/tachikomared/character-animation-creator-skill/blob/main/SKILL.md) |
| `spriteforge` | 用同一個 Blender 模型產出東西南北四方向的角色與物件 | 需要 Blender 5.2 以上與 uv；repo 沒有授權聲明 | [luan/spriteforge](https://github.com/luan/spriteforge/blob/main/skills/spriteforge/SKILL.md) |

### 像素道具與地圖圖塊

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `generating-dot-assets` | 依文字描述生成道具圖，再處理成指定尺寸、背景透明的像素圖（PNG） | 需要生圖工具、Node.js 與 ImageMagick | [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills/blob/main/.agents/skills/generating-dot-assets/SKILL.md) |
| `tileset` | 製作可銜接的地形圖塊與自動拼接素材 | 需要 Python 3，不需要生圖工具；要安裝整個 `pixel-art` 外掛（Claude Code）；先指定引擎與圖塊格線 | [melodic-software/claude-code-plugins](https://github.com/melodic-software/claude-code-plugins/blob/main/plugins/pixel-art/skills/tileset/SKILL.md) |

### 遊戲介面、分層場景與視覺特效

| Skill | 一句話用途 | 注意 | 來源 |
|---|---|---|---|
| `layer-game-ui` | 製作成套技能圖示、按鈕與九宮格對話框 | 需要 Layer 帳號，生成以點數計費 | [layerai/skills](https://github.com/layerai/skills/blob/main/plugins/layer/skills/layer-game-ui/SKILL.md) |
| `layer-environments` | 將場景拆成可捲動的遠景、中景與前景 | 需要 Layer 帳號，生成以點數計費 | [layerai/skills](https://github.com/layerai/skills/blob/main/plugins/layer/skills/layer-environments/SKILL.md) |
| `layer-vfx` | 製作光效、煙霧與技能特效序列圖 | 需要 Layer 帳號，生成以點數計費 | [layerai/skills](https://github.com/layerai/skills/blob/main/plugins/layer/skills/layer-vfx/SKILL.md) |

### 補充注意事項

> ⚠️ **AI-Trader 的 6 個 Skill** 來自第三方專案 [HKUDS/AI-Trader](https://github.com/HKUDS/AI-Trader)，配合第三方平台 [ai4trade.ai](https://ai4trade.ai) 使用：**只支援美股、加密貨幣與 Polymarket，不支援台股**；交易使用平台的**模擬資金**（預設 10 萬美元）。需要註冊取得 token 的是 `ai-trader`、`ai-trader-copytrade`、`ai-trader-tradesync`、`ai-trader-heartbeat`；`market-intel` 只讀取平台快照，不需 token；`polymarket-public-data` 讀取時直接查 Polymarket 公開 API，只有要把模擬交易發布到 AI-Trader 時才需要 token。本帳號原有的 ai-trader Fork 已刪除，6 個 Skill 的來源一律連到上游。

> ⚠️ `finmind-twstock-research` 是 week833 自行整理的**非官方** Skill，與 FinMind 沒有隸屬或背書關係；要連 FinMind API 必須先經使用者明確同意並安全提供 token；**只供研究，不下單**。

> ⚠️ `systematic-debugging` 與 `verification-before-completion` 來自第三方專案 [obra/superpowers](https://github.com/obra/superpowers)：**只取這兩個資料夾，不要整包安裝**。整包會一次裝入全部 Skill（v7.1.0 為 15 個），在 Claude Code 上還會加一個每次開啟工作階段就注入規則的 hook；Codex 官方外掛市集收錄的版本較舊，除錯範例會印出機密值。單獨複製時可能不會自動觸發，直接點名使用最穩，見 [dev-workflow/README.md](dev-workflow/README.md)。

> `skills/` 裡的 `trustworthy-tests`、`change-review`、`doc-drift-check`、`handoff-reader-test`、`shap-model-audit` 依 week833 自己的規則寫成（繁體中文、只供研究不下單、token 只放 `.ENV`、先分析後修改、未驗證的事不寫成事實）。安裝時把整個資料夾複製到代理讀取 Skill 的位置：Codex 是 `~/.agents/skills/` 或專案的 `.agents/skills/`，Claude Code 是 `~/.claude/skills/` 或專案的 `.claude/skills/`。驗證過的只有腳本、範例、指令、文字與部分步驟，而且只在 Linux 上；五個都還沒有以 Skill 的形式在 Claude Code、Codex 或 Windows 上從頭到尾用過。

> ⚠️ `ppt-master` 的來源是本帳號的 Fork，沒有自有修改：`main` 是 `8.1.0`，`v6` 分支保留 `6.8.0`；用外掛市集安裝時裝到的是上游版本。`8.1.0` 新做簡報預設一次做完、不先確認，還會自行上網查資料、找圖、生圖，設定了生圖服務就會直接呼叫，可能產生費用；流程會要代理查看 `.env`，金鑰可能因此進入對話；要求加旁白時，會把講者備註的文字送到線上語音服務（預設是微軟）。想先看大綱，或想避開其中任何一項，寫法見 [presentation/README.md](presentation/README.md)。

> ⚠️ 三個 `layer-*` Skill 要連到第三方雲端服務 Layer 才能生圖，每次生成都會消耗點數，單次或整批的總價超過 20 點才會先詢問，參考圖也會上傳；同一來源的共用 Skill 要一起安裝，見 [game-art/README.md](game-art/README.md)。

> ⚠️ `OpenGame` 要自備模型 API 金鑰，沒有設定 `OPENAI_BASE_URL`，或沒有指定推理模型的供應商時，會把 `OPENAI_API_KEY` 送到阿里雲；無介面模式會自動允許寫檔與改檔，加上 `--yolo` 則任何指令都直接執行；使用統計預設開啟並傳到阿里雲。使用前先看 [game-art/README.md](game-art/README.md)。

## 全部儲存庫歸類

| 儲存庫 | 用途 | 型態 | 分類 | 核對版本 |
|---|---|---|---|---|
| [stock](https://github.com/week833/stock) | **台股分析與研究程式**（Windows 本機 `D:\stock` 工作區）：單股 H1 收盤估計與 H63 三個月相對強弱、次日 Top10、Telegram 報告傳送、資料驗證與環境設定；行情資料與全市場分析在 repo 外；不下單，報告僅供研究 | 程式（非 Skill） | 📈 股票與交易 | `9fb70c8` |
| [finmind-twstock-research-skill](https://github.com/week833/finmind-twstock-research-skill) | **FinMind 台股研究 Skill**（非 FinMind 官方） | Skill | 📈 股票與交易 | `5a8432c` |
| [stock-mitake-ui-reference](https://github.com/week833/stock-mitake-ui-reference) | **三竹股市介面**導航與操作安全參考（公開包 `2.1.0`，82 項）；不是 API、不下單 | 參考文件 | 📈 股票與交易 | `4caf213` |
| [ppt-master](https://github.com/week833/ppt-master) | **AI 簡報生成** Skill 工具包（`8.1.0`，沒有自有修改） | Fork（上游 [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)） | 📊 簡報製作 | `11f13e3`（`main`）、`5e8856b`（`v6`） |
| [OpenGame](https://github.com/week833/OpenGame) | **用一句提示詞生成網頁遊戲**的 AI 代理框架（指令列工具，沒有自有修改） | Fork（上游 [leigest519/OpenGame](https://github.com/leigest519/OpenGame)，非 Skill） | 🎮 遊戲製作、美術與生圖 | `c9bea37` |
| [windows-local-action-recorder](https://github.com/week833/windows-local-action-recorder) | **Windows 本機操作錄製與受控重播**：重播預設只試跑，未宣稱已在實機驗證 | 工具（非 Skill） | 🖥️ Windows 桌面自動化 | `f4694d2` |
| [skills-index](https://github.com/week833/skills-index) | **全部 Skill 與儲存庫的功能分類索引**（本儲存庫，原 `week833/week833`）；`skills/` 放自有的 Skill | 文件＋Skill | 🗂️ 索引 | — |

## 外部上游與核對版本

以下不屬於本帳號。外部 Skill 一律連回這些來源；`ppt-master` 與 `OpenGame` 連到本帳號的 Fork，表中列的是它們的上游。

| 上游 | 對應項目 | 核對版本 |
|---|---|---|
| [HKUDS/AI-Trader](https://github.com/HKUDS/AI-Trader) | 6 個 AI-Trader Skill（本帳號原有的 Fork 已刪除） | `011f891` |
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | `residual-edge-analyzer` | `592b7b3` |
| [obra/superpowers](https://github.com/obra/superpowers) | `systematic-debugging`、`verification-before-completion` | `522986d`（v7.1.0） |
| [kouko/monkey-skills](https://github.com/kouko/monkey-skills) | `skill-consistency-check` | `02b7581` |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | `ppt-master` Fork 的上游 | `11f13e3`（v8.1.0） |
| [leigest519/OpenGame](https://github.com/leigest519/OpenGame) | `OpenGame` Fork 的上游 | `c9bea37` |
| [Haruhiyuki/assetelier](https://github.com/Haruhiyuki/assetelier) | `assetelier` | `752b313` |
| [openai/plugins](https://github.com/openai/plugins) | `sprite-pipeline` | `7c21213` |
| [tachikomared/character-animation-creator-skill](https://github.com/tachikomared/character-animation-creator-skill) | `game-character-sprites` | `9ce98df` |
| [luan/spriteforge](https://github.com/luan/spriteforge) | `spriteforge` | `2666fe1` |
| [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills) | `generating-dot-assets` | `85d072d` |
| [melodic-software/claude-code-plugins](https://github.com/melodic-software/claude-code-plugins) | `tileset` | `464787e` |
| [layerai/skills](https://github.com/layerai/skills) | `layer-game-ui`、`layer-environments`、`layer-vfx` | `2832242` |

`skills/` 內 4 個改寫 Skill 依據的上游版本，以及 `handoff-reader-test` 的構想來源，記在各自的 `NOTICE.md`。

查核日期：2026-12-23，依上面兩張表的版本核對 GitHub 上的公開內容；`stock` 於 2026-12-25 依新版本重新核對。下列項目的來源自先前逐句核對後沒有變動，除了當時更正與補充的句子，沿用先前的結果：`residual-edge-analyzer`（2026-11-13），`finmind-twstock-research-skill`、`stock-mitake-ui-reference`、`windows-local-action-recorder` 與 AI-Trader 的 6 個 Skill（2026-10-30）。

# 🧪 量化研究與模型稽核

[← 回總覽](../README.md)

兩個 Skill 都用來檢驗自己的研究結果，不抓行情、不選股、不下單。台股資料與研究程式在 [stock/README.md](../stock/README.md)。

| Skill | 回答的問題 | 型態 |
|---|---|---|
| [`residual-edge-analyzer`](#residual-edge-analyzer) | 策略報酬扣掉大盤等基準之後，還剩多少？ | 外部上游 |
| [`shap-model-audit`](#shap-model-audit) | 已訓練的模型實際用了哪些特徵？ | 自有改寫 |

### `residual-edge-analyzer`

> **用途：檢查策略報酬有多少來自基準曝險、多少是殘差 alpha。** 以含截距的 OLS 迴歸，把自備的策略報酬序列（例如每日選股清單換算出的實現報酬）對事先宣告的基準報酬做拆解，輸出含 Newey-West（HAC）t 值、滾動穩定性、替代基準敏感度與情境分解的 JSON／Markdown 報告。

- 適用：手上已經有逐期報酬序列，想知道扣掉大盤、等權全體等基準之後還剩多少
- 不做：不抓資料、不連網、不需金鑰；腳本只用 Python 標準函式庫（Python 3.9 以上），讀一個 CSV 和一個 JSON 設定檔、寫出報告；報告的 `trade_authorization` 固定為 `NOT_AUTHORIZED`，並寫明不授權交易
- 輸入：CSV 每列一期，含 ISO 日期、策略報酬與每個基準的報酬，編碼須為 UTF-8；JSON 設定檔須為不帶 BOM 的 UTF-8
- 資料量：預設少於 60 期（或少於參數個數的 10 倍）時判定為 `INSUFFICIENT_EVIDENCE`；日頻的滾動穩定性檢查需要 74 期（視窗 63 期、至少 12 個視窗）；沒有提供替代基準模型時，判定會降為 `RESIDUAL_FRAGILE`
- ⚠️ 成熟度：上游把它標示為 `beta`、`research_only`；隨附的 25 個測試沒有任何一個檢查 HAC 標準誤或 t 值，第一次使用要用相同的落後期數與 n/(n−k) 小樣本修正另外核對一次
- ⚠️ 自填聲明：「基準事先宣告」「成本基礎一致」「樣本外」「時間點正確的股票池」都是寫在設定檔裡的聲明，腳本只依填寫的值判斷（沒填、填了事後才選的基準、樣本內或現行成分股、兩邊成本基礎不同時，都降為 `REVIEW_REQUIRED`），無法驗證真偽；`ELIGIBLE` 只代表證據齊備，不代表可以交易
- ⚠️ 適用範圍：自動落後期數為 floor(4·(n/100)^(2/9))（60 期為 3、252 期為 4、1,000 期為 6），日頻預設以 252 年化；腳本不檢查交易日有沒有缺漏
- ⚠️ 多日報酬（例如 63 日）不能直接用預設值：期間重疊時，要改用不重疊的序列或自訂 `hac_lags`；不論重不重疊，都要把 `annualization_factor` 改成每年的期數（63 日為 4），否則年化 alpha 會放大約 63 倍
- 報告語言：英文
- 安裝注意：只要這一個時，複製 `skills/residual-edge-analyzer/` 資料夾（上游記載的 Claude Code 位置是 `~/.claude/skills/` 或專案的 `.claude/skills/`）；上游另有 Codex 外掛路線（`codex plugin marketplace add tradermonty/claude-trading-skills` 後 `codex plugin add trading-skills-backtesting@claude-trading-skills`），但會一次裝入 18 個 Skill；`SKILL.md` 的交接段落提到同一個 repo 的 `backtest-expert`、`signal-postmortem`、`trade-performance-coach`，那只是文字指引、不是相依，不必連帶安裝。`SKILL.md` 的指令以上游 repo 根目錄為準，而且是 `python3` 與 bash 寫法，單獨複製後或在 Windows 上要改寫
- 來源：[tradermonty/claude-trading-skills/skills/residual-edge-analyzer](https://github.com/tradermonty/claude-trading-skills/tree/main/skills/residual-edge-analyzer)（入口 `SKILL.md`；MIT 授權）
- 核對版本：`592b7b3`（2026-12-23 提交）；這個資料夾的內容和 2026-11-13 逐句核對時的 `163ceb4` 相同

### `shap-model-audit`

> **用途：稽核已訓練的模型實際用了哪些特徵與特徵組。** 以 SHAP 在樣本外期間解釋 scikit-learn 模型，遵守時點規則，對模型自己的輸出檢查可加性，算出每個特徵與每組特徵的平均絕對 SHAP，再用 permutation importance 交叉比對；例如回答「開盤前模型到底有沒有用到前一晚的美股特徵」。

- 支援的模型：`HistGradientBoostingRegressor`、`HistGradientBoostingClassifier`、`Ridge`、`LogisticRegression`，以及含 `SimpleImputer` 與 `StandardScaler` 的 pipeline；每種的 explainer 寫法、解釋的輸出與單位都實測過
- 時點規則：只解釋訓練期之後的期間；背景資料只取第一個解釋日以前的列；標籤重疊時留間隔；固定種子、不打亂
- 可加性：容差固定為 atol=1e-6、rtol=1e-5，失敗就換方法，不放寬容差、不關掉檢查。實測發現以 float64 資料訓練的 `HistGradientBoosting*` 用 interventional TreeExplainer 時可加性不成立，而且在這次的樣本外測試中，shap 自己的檢查（容差 1e-2）沒有示警；Skill 內寫明此時的替代作法
- 交叉檢查：permutation importance 只需要 scikit-learn，在專案現有環境就能跑；兩種方法對某組特徵有沒有作用的判斷不一致時，回報並調查，不選邊
- 結果的意義：只描述模型在指定資料、期間與背景下的行為；不是因果證據、不是交易訊號，也不證明模型有效。報告固定附上這句聲明
- ⚠️ 環境：shap 不在專案環境裡，專案環境不可改動。要先問使用者，同意後才在儲存庫外另建環境，固定與專案相同的 numpy、pandas、scikit-learn、scipy 版本；不同意時只做 permutation importance
- ⚠️ 讀模型與特徵只用專案自己的程式；會寫快取、鎖檔或 receipt 的函式要先停下來問，不對來源不明的檔案 unpickle
- 範例：[examples/shap_time_ordered_example.py](../skills/shap-model-audit/examples/shap_time_ordered_example.py) 以合成的「日期 × 股票」資料示範，含一組刻意無效的「雜訊」特徵，兩種方法都判定接近零；只寫入指定的輸出資料夾、不連網
- 驗證狀態：在 Linux 的 Python 3.12.3 與 3.13.18、shap 0.54.1、numpy 2.5.1、pandas 2.3.3、scikit-learn 1.9.1、scipy 1.18.1 上，範例的 37 個測試全部通過；只用過合成資料，沒有在 Windows、Codex 或使用者的真實模型上執行過；Windows 上的中文字型顯示未測
- 來源：本儲存庫 [skills/shap-model-audit](../skills/shap-model-audit)（入口 `SKILL.md`；MIT 授權）
- 改寫自：[K-Dense-AI/scientific-agent-skills 的 shap](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/shap)（原名 claude-scientific-skills；`2d2065f`；MIT）。拿掉要求把廠商論文加進使用者報告並連線 arxiv.org 的「Citing Scientific Agent Skills」段落、`allowed-tools` 預先核准、執行時自動安裝套件的 `uv run --with` 指令、固定資料集的示範腳本，以及影像、文字與深度學習內容；版本依據改為 shap 0.54.1，詳見 [NOTICE.md](../skills/shap-model-audit/NOTICE.md)

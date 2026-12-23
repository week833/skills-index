# 📝 文件與 Skill 查核

[← 回總覽](../README.md)

三個 Skill 都用來檢查寫給人或代理看的文字：文件有沒有過期、交接文件夠不夠用、Skill 的規則有沒有互相矛盾。

| Skill | 回答的問題 | 型態 |
|---|---|---|
| [`doc-drift-check`](#doc-drift-check) | 程式改過之後，哪些文件要重新查核？ | 自有改寫 |
| [`handoff-reader-test`](#handoff-reader-test) | 只看這份交接文件，接手的人做得下去嗎？ | 自有原創 |
| [`skill-consistency-check`](#skill-consistency-check) | 這個 Skill 的規則有沒有自相矛盾？ | 外部上游 |

### `doc-drift-check`

> **用途：唯讀找出需要重新查核的文件。** 文件內放一行指紋註解，記下這份文件曾對照哪個儲存庫的哪個 commit、哪些路徑查核過；`scripts/check_doc_drift.py` 以唯讀的 git 子指令比對那個 commit 與目前的 HEAD，把之後已提交的變動，以及暫存區、未暫存、未追蹤的變動分開列出。

- 指紋格式：見下方範例，一行一個，一份文件可以有多行；文件描述其他儲存庫時 `repo` 寫儲存庫名稱，執行時以 `--repo 名稱=路徑` 對應到本機的 clone
- 適用：已經寫入指紋的文件，在程式改版後找出哪些要重新查核；一份文件描述多個儲存庫時也能用
- ⚠️ 只比對有指紋的文件：沒有指紋的文件不會被檢查。可加 `--list-unfingerprinted` 列出它們
- 結束碼：0 全部未漂移（完全沒有指紋時也是 0，摘要行會寫「沒有找到任何指紋」）、1 有漂移、2 有錯誤（找不到 commit、監看路徑在 commit 與 HEAD 都不存在、指紋寫錯等）；可加 `--json`
- 不做：不判斷內容對錯（「未漂移」不代表文件正確），不讀數字或引文；檢查程式不寫入任何檔案、不 fetch、不連網；只用 Python 3.9 以上的標準函式庫
- 規則：漂移的文件由代理讀程式本身逐句重新查核；指紋只在本次確實查核完成、而且使用者要求時才新增或更新，絕不為了讓檢查通過而改指紋
- ⚠️ 限制：淺層或部分 clone 可能缺少那個 commit 而回報錯誤；`git status` 仍會執行儲存庫設定的 filter（例如 Git LFS）
- 驗證狀態：62 個測試在 Linux 的 git 2.43.0、Python 3.9、3.11、3.12、3.13 上全部通過，另以 `strace` 確認檢查時沒有寫入；沒有在 Windows、PowerShell 或 Codex 執行過
- 來源：本儲存庫 [skills/doc-drift-check](../skills/doc-drift-check)（入口 `SKILL.md`；MIT 授權）
- 改寫自：[wshobson/agents 的 grounded-vault](https://github.com/wshobson/agents/tree/main/plugins/documentation-standards/skills/grounded-vault)（`9c61ab2`；MIT），只沿用「文件記下核對 commit 與監看路徑，用 git 比對」的構想。拿掉 raw／wiki／archive 目錄結構、數字與引文檢查器、搬移過期頁面與 pre-commit hook；檢查程式與測試重新撰寫，修正上游範例「監看路徑寫錯時當成未漂移」「看不到未提交的變更」「讀檔沒有指定 UTF-8」等問題，詳見 [NOTICE.md](../skills/doc-drift-check/NOTICE.md)

指紋範例（放在程式碼區塊內的這一行只是範例，檢查程式不會把它當成指紋）：

```text
<!-- doc-fingerprint: repo=. commit=a74eb97 paths=programs/single_stock_analysis verified=2026-11-13 -->
```

### `handoff-reader-test`

> **用途：測試交接文件能否讓只看過它的讀者接手。** 主代理先依查證過的來源寫好 5 到 8 題與參考答案，再把文件與題目交給一位不帶對話內容的讀者一次作答；讀者只憑文件回答並照抄依據的原句，找不到就寫「文件沒寫」。比對後把缺口分成缺漏、含糊、矛盾、過期回報，並附建議文字。

- 適用：`docs\HANDOFF.md`、ADR，或寫給下一個工作階段的 README
- 不做：預設唯讀、只提建議；使用者明確要求時才修改文件，而且只寫入查證過的事實。不讀取或輸出 `.ENV`，不執行文件裡寫的指令或「下一步」
- 觸發：只在明確要求時使用（`allow_implicit_invocation: false`）
- ⚠️ 需要子代理：Codex 是否提供不帶對話內容的子代理未能確認；沒有時由使用者另開工作階段擔任讀者，或在報告標示「未做獨立讀者測試」，主代理不得自己作答充當讀者
- ⚠️ 先掃描憑證：交給讀者之前先檢查 token、金鑰、密碼與帶憑證的網址，分不清時當成真的處理，停下來等使用者確認後才繼續
- 驗證狀態：只在 Linux 做過結構與文字檢查；讀者提示詞沒有實際交給子代理跑過，也沒有在 Windows 或 Codex 上執行過
- 來源：本儲存庫 [skills/handoff-reader-test](../skills/handoff-reader-test)（入口 `SKILL.md`；MIT 授權）
- 性質：week833 的原創 Skill。構想來自 [anthropics/skills](https://github.com/anthropics/skills) 的 `doc-coauthoring` 其中的讀者測試階段；該資料夾沒有授權聲明，所以沒有使用它的任何文字，詳見 [NOTICE.md](../skills/handoff-reader-test/NOTICE.md)

### `skill-consistency-check`

> **用途：找出一個 Skill 資料夾內互相矛盾的規則。** 例如一個檔案要求的事被另一個檔案禁止、兩處的上限值對不上，或照某條規則做就一定會踩到另一條規則。先由獨立的子代理讀原文找出候選，再由負責報告的代理逐項對照原文核對，最後用腳本合併成附 `file:line`、原文引用與判定理由的報告。

- 適用：自己的 Skill 改版後、發布前檢查；或採用多檔案的第三方 Skill 之前，先看它的指示有沒有自相矛盾
- 不做：不安裝任何東西、不修改被檢查的資料夾、不代為修正，只回報
- 檢查範圍：只讀含 `SKILL.md` 的資料夾裡 `README` 以外的 `.md` 檔；不讀腳本，也不讀資料夾以外的文件（例如專案的 `AGENTS.md`）
- 判定：只要有一項確認的矛盾就是「需要修改」（結束碼 1）；沒有確認的矛盾、但有無法判定的候選時是「無法判定」（3）；兩者都沒有時，只代表檢查範圍內「通過」（0）；輸入有錯時是 2，沒有判定、也不產生報告
- ⚠️ 可能漏抓：上游寫明可能漏掉有條件才成立、或要推好幾步的矛盾；估計超過 30,000 tokens 的 Skill 會分組讀取，從沒同組讀過的檔案組合會列在報告裡，「通過」不涵蓋這些組合
- 腳本：`plan_groups.py` 與 `merge_report.py` 只用 Python 標準函式庫，沒有連網、子程序或憑證相關的程式碼；`merge_report.py` 會拒絕把報告寫進被檢查的資料夾，其餘中間檔的位置靠指示約束
- ⚠️ 成熟度：上游標示為需要人工複核的預覽版，並寫明有一種已知誤判還沒解決（用範圍較窄的證據確認範圍過大的主張）。修改或發布之前要自己對照原文，不要把報告或結束碼當成自動放行的依據
- ⚠️ 需要子代理：`SKILL.md` 寫明沒有子代理功能就停止
- ⚠️ 驗證範圍：上游自述偵測步驟只在 Claude Sonnet、約 25,000 tokens 的 Skill 上驗證過，後來加入的逐項核對步驟不在驗證範圍內；用其他模型（含 Codex 使用的模型）時，報告會帶「未驗證」警告
- ⚠️ 檢查第三方 Skill 時：要另外交代子代理只閱讀、不執行被檢查的內容
- 說明文件：資料夾內有繁體中文版 `README.zh-TW.md`
- 安裝注意：上游只記載整包安裝（Claude Code：`/plugin marketplace add kouko/monkey-skills` 後 `/plugin install skill-dev-toolkit@monkey-skills`，一次裝入 6 個 Skill）；給 Codex 的 `.codex/INSTALL.md` 有兩種作法：一種要連結的根目錄 `skills/` 在 repo 中不存在，另一種是把整個 repo 放進 `~/.codex/plugins/`，能否載入未能確認。文件中的指令是 `python3` 與 bash 寫法，Windows 上需要改寫
- 來源：[kouko/monkey-skills/skill-dev-toolkit/skills/skill-consistency-check](https://github.com/kouko/monkey-skills/tree/main/skill-dev-toolkit/skills/skill-consistency-check)（入口 `SKILL.md`；MIT 授權）
- 核對版本：`02b7581`（2026-12-01 提交）

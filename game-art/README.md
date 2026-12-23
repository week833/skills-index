# 🎮 遊戲製作、美術與生圖

[← 回總覽](../README.md)

製作角色時，先用定稿圖確認造型，再製作多方向或逐格動畫。道具、地形與介面各有不同的交付規格，下表列出每個 Skill 的原作者指令檔與檢查重點。想從一句提示詞生成整個網頁遊戲，看 [OpenGame](#opengame)。

> 9 個 Skill 都是外部上游，本帳號不存副本；授權狀況列在[授權與核對版本](#授權與核對版本)。表中的「生圖工具」指代理內建或另外接上的 AI 生圖功能，費用與圖片會傳到哪裡，依所用的工具而定。

## 角色立繪與風格一致性

| Skill 與原作者 | 用途 | 使用條件與檢查重點 |
|---|---|---|
| [assetelier](https://github.com/Haruhiyuki/assetelier/blob/main/assetelier/skills/assetelier/SKILL.md) · Haruhiyuki | 沿用角色定稿圖製作表情、姿勢與劇情插畫 | 需要生圖工具（優先用代理內建的），沒有時只會提供素材規劃與提示詞；後製腳本需要 Node.js 20 以上，會複製一份到專案的 `scripts/`。變體共用定稿參考圖。比對髮型、服裝配色、人物比例與場景光源。 |

## 角色動畫與多方向圖集

| Skill 與原作者 | 用途 | 使用條件與檢查重點 |
|---|---|---|
| [sprite-pipeline](https://github.com/openai/plugins/blob/main/plugins/game-studio/skills/sprite-pipeline/SKILL.md) · openai | 從基準影格製作走路、待機或受擊動畫 | 是 Codex 外掛，需要 Python 與 Pillow；生圖交給另外的 `imagegen` Skill，外掛內沒有附。腳本放在 `game-studio` 外掛的 `scripts/`，不在 Skill 資料夾內，要整個外掛一起安裝。以相同畫格與腳底定位點播放整段，檢查角色是否晃動。 |
| [game-character-sprites](https://github.com/tachikomared/character-animation-creator-skill/blob/main/SKILL.md) · tachikomared | 製作四方向或八方向角色動畫圖集 | 需要 Codex 的 `$imagegen`、一張角色參考圖、Python 3.9 以上與 Pillow；驗收腳本一律不接受只有文字描述的結果，預設也不接受其他生圖方式。畫格支援 32、64、128 像素。逐一製作各動作與方向。逐方向檢查朝向、步態與配件，保留通過的影格。 |
| [spriteforge](https://github.com/luan/spriteforge/blob/main/skills/spriteforge/SKILL.md) · luan | 用同一個 Blender 模型產出東西南北四方向的角色與物件 | 需要 Blender 5.2 以上與 uv，輸出 MP4 時另需 FFmpeg。適合有非對稱裝備的角色。旋轉後確認裝備仍在正確一側。 |

## 像素道具與地圖圖塊

| Skill 與原作者 | 用途 | 使用條件與檢查重點 |
|---|---|---|
| [generating-dot-assets](https://github.com/abagames/agentic-gamedev-skills/blob/main/.agents/skills/generating-dot-assets/SKILL.md) · abagames | 依文字描述生成道具圖，再處理成指定尺寸、背景透明的像素圖（PNG），可指定共用色盤 | 需要生圖工具、Node.js 與 ImageMagick。腳本直接呼叫 `convert` 與 `identify`；Windows 內建的磁碟轉換工具也叫 `convert.exe`，使用前先確認兩個指令執行到的都是 ImageMagick（未實測）。以遊戲實際尺寸檢查輪廓，核對畫布大小、顏色數與透明邊角。 |
| [tileset](https://github.com/melodic-software/claude-code-plugins/blob/main/plugins/pixel-art/skills/tileset/SKILL.md) · melodic-software | 製作可銜接的地形圖塊與自動拼接素材 | 不需要生圖工具，由 Python 3 標準函式庫繪製，指令固定用 `python3`。是 Claude Code 外掛，腳本與參考檔在外掛根目錄，要安裝整個 `pixel-art` 外掛。先指定引擎與圖塊格線。以 3×3 重複鋪排檢查接縫，再用小地圖測試轉角。 |

## 遊戲介面與圖示

| Skill 與原作者 | 用途 | 使用條件與檢查重點 |
|---|---|---|
| [layer-game-ui](https://github.com/layerai/skills/blob/main/plugins/layer/skills/layer-game-ui/SKILL.md) · layerai | 製作成套技能圖示、按鈕與九宮格對話框 | 完整流程需使用 Layer（見下方說明）。調整對話框寬度時確認四角保有原形，再以背包的實際尺寸比對圖示留白。 |

## 場景背景與視覺特效

| Skill 與原作者 | 用途 | 使用條件與檢查重點 |
|---|---|---|
| [layer-environments](https://github.com/layerai/skills/blob/main/plugins/layer/skills/layer-environments/SKILL.md) · layerai | 將場景拆成可捲動的遠景、中景與前景 | 完整流程需使用 Layer（見下方說明）。捲動時檢查各層地平線、接縫與原本被前景遮住的區域。 |
| [layer-vfx](https://github.com/layerai/skills/blob/main/plugins/layer/skills/layer-vfx/SKILL.md) · layerai | 製作光效、煙霧與技能特效序列圖 | 完整流程需使用 Layer（見下方說明）。用加法混合預覽光暈，用透明度混合檢查煙霧的半透明邊緣。 |

> ⚠️ **Layer 是以點數計費的第三方雲端服務。** 三個 `layer-*` Skill 都透過 Layer 的 MCP 伺服器生圖，需要登入 Layer 帳號，參考圖會上傳到 Layer。每次生成都消耗點數（Creative Units）；視差背景按層計費，特效的每一格各算一次。Skill 的規則是先估價，單次或整批的總價超過 20 點才會先問你，沒超過就直接執行。
>
> 生圖流程與計價規則寫在同一來源的 `layer`，提示詞寫法在 `layer-image`（特效的動態部分在 `layer-video`），要一起安裝。安裝整個 `layer-ai` 外掛會一併設定 MCP 伺服器；只複製 Skill 資料夾時要自己加入。

## 從提示詞生成整個網頁遊戲（非 Skill）

### [OpenGame](https://github.com/week833/OpenGame)

> **用途：給一句提示詞，由 AI 代理從頭到尾做出可以在瀏覽器玩的網頁遊戲。** 以指令列執行，會選擇引擎範本、寫程式，再實際執行遊戲找出並修正錯誤。

- 型態：Fork（上游 [leigest519/OpenGame](https://github.com/leigest519/OpenGame)，作者為香港中文大學 MMLab 的研究團隊），沒有自有修改；`main` 與 `doc-links` 兩個分支都和上游相同。README 所說的「Game Skill」是程式內建的能力，repo 內沒有 `SKILL.md`
- 版本：`0.6.0`（commit `c9bea37`）；Apache-2.0 授權；代理核心來自 qwen-code
- 需求：Node.js 20 以上，從原始碼安裝與建置；要自備模型 API 金鑰（主要模型用 OpenAI 相容介面），推理與圖片模型的供應商和金鑰要另外設定，影片與音訊的可以省略
- 需求（路徑與系統）：不在 repo 的 `agent-test/games/` 底下執行時，要用環境變數 `GAME_TEMPLATES_DIR` 與 `GAME_DOCS_DIR` 指定範本與文件的絕對路徑；複製範本的指令是 bash 寫法，在 Windows 上會交給 `cmd.exe` 執行，未實測
- ⚠️ 金鑰會送到別家：`0.6.0` 的程式碼有兩處預設連到阿里雲。沒有設定 `OPENAI_BASE_URL` 時，主要模型會把 `OPENAI_API_KEY` 連同整段對話送過去（上游文件寫這項可省略、預設是 OpenAI，和程式碼不符）；沒有指定推理模型的供應商時，即使設了 `OPENAI_BASE_URL`，也會把這把金鑰連同遊戲描述送過去。第一次執行之前，先設定 `OPENAI_BASE_URL`，再依[設定說明](https://github.com/week833/OpenGame/blob/main/docs/users/configuration/api-keys.md)設定 `OPENGAME_REASONING_PROVIDER` 與對應的金鑰、網址和模型
- ⚠️ 執行權限：無介面模式會自動允許寫檔與改檔，但預設不能執行指令列指令，這時沒辦法複製範本、建置或試跑遊戲。README 的快速開始範例加了 `--yolo`，任何指令都會以你的帳號權限直接執行，放在獨立資料夾也擋不住；文件寫 `--yolo` 會自動開啟沙箱，`0.6.0` 的程式碼並沒有這樣做。要用 `--yolo` 時，請在虛擬機或容器內執行
- ⚠️ 使用統計預設開啟，會把工具名稱、模型名稱與執行時間等資料傳到阿里雲的收集端點。文件寫明不收集提示詞與檔案內容，但 `0.6.0` 的程式碼還會送出工具的錯誤訊息（可能含本機檔案路徑）、模型 API 位址與固定的安裝識別碼。第一次執行之前，先在 `~/.qwen/settings.json` 寫入 `{"privacy": {"usageStatisticsEnabled": false}}` 關閉；檔案已存在時只加入 `privacy` 這一項

## 授權與核對版本

| 來源 | 授權 | 核對版本（提交日期） |
|---|---|---|
| Haruhiyuki/assetelier | MIT | `752b313`（2026-06-15） |
| openai/plugins | `game-studio` 外掛的 `plugin.json` 標示 MIT；repo 根目錄與這個外掛都沒有授權檔 | `7c21213`（2026-12-22） |
| tachikomared/character-animation-creator-skill | README 寫 MIT，repo 沒有授權檔 | `9ce98df`（2026-05-09） |
| luan/spriteforge | 沒有授權聲明；內附的人體模型與動作庫另有各自的授權檔 | `2666fe1`（2026-10-09） |
| abagames/agentic-gamedev-skills | MIT | `85d072d`（2026-12-19） |
| melodic-software/claude-code-plugins | MIT | `464787e`（2026-12-23） |
| layerai/skills | MIT（Skill 文字）；Layer 服務另依其條款 | `2832242`（2026-12-23） |
| leigest519/OpenGame | Apache-2.0 | `c9bea37`（2026-09-03） |

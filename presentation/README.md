# 📊 簡報製作

[← 回總覽](../README.md)

### `ppt-master`

> **用途：用 AI 生成可直接編輯的 PPTX 簡報。** 可從文件或主題產生投影片，也能重建頁面視覺、建立可重用的品牌／風格／版型／簡報工作區、填入原生 PPTX 範本、美化既有簡報；還能為簡報加入旁白或動畫，或做成由簡報產生的旁白自動播放影片。

- 適用：建立、重建、重新設計、套範本、美化 PPT／PPTX 或教材；為簡報加旁白、動畫，或輸出旁白自動播放影片
- 版本：本帳號 Fork 停在 `6.8.0`（commit `5e8856b`，對應上游標籤 `v6.8.0`）；上游在 2026-12-23 發布了 `v8.1.0`，Fork 比它落後 314 個提交
- ⚠️ 版本差異：上游 README 說明 `v8.0` 改寫了核心流程與本機投影片引擎，並建議既有使用者升級；本頁其餘說明以 Fork 的 `6.8.0` 為準
- 來源：本帳號 [week833/ppt-master/skills/ppt-master](https://github.com/week833/ppt-master/tree/main/skills/ppt-master)（入口 `SKILL.md`），型態為 Fork，沒有自有修改；`main` 與 `v6` 兩個分支都停在同一個提交
- 上游：[hugohe3/ppt-master/skills/ppt-master](https://github.com/hugohe3/ppt-master/tree/main/skills/ppt-master)。上游沒有 `v6` 分支，那是本帳號 Fork 自己的分支
- 大小：Skill 資料夾 13,051 個檔案、約 37.7 MiB；其中範本 12,450 個檔案、約 24.4 MiB（21 個品牌、2 套簡報、7 種版型、14 種風格、圖表與表格 SVG、5 套圖示庫、3 個音效包），不建議完整 checkout
- 安裝注意：用 `.claude-plugin/marketplace.json` 安裝時會從上游 hugohe3/ppt-master 取得，不是從本帳號 Fork，所以裝到的會是上游目前的版本，不是 `6.8.0`；Python 腳本的相依套件要在含 `SKILL.md` 的資料夾執行 `pip install -r requirements.txt`（用外掛安裝時是安裝目錄下的 `ppt-master/`）
- ⚠️ 連線：上游 README 說明，除了 AI 模型呼叫，以及自行啟用的搜尋、生圖與語音服務，其餘都在本機執行。兩種情況要留意：只給主題，或提供的資料不足以支撐內容時，流程會自動上網查資料，不想連外就註明只用提供的素材；旁白預設用不需金鑰的 `edge-tts`，會把講稿文字送到微軟的線上語音服務
- 金鑰：指定供應商的生圖與其他語音服務要另外設定金鑰；圖片搜尋不設金鑰也能用

# 🖥️ Windows 桌面自動化

[← 回總覽](../README.md)

### [windows-local-action-recorder](https://github.com/week833/windows-local-action-recorder)

> **用途：錄製 Windows 本機操作，整理成可讓 AI（Codex）學習的工作流程，並在多重確認後受控重播。**

- 型態：工具（非 Skill；repo 內沒有 `SKILL.md`，「學習」步驟由使用者在 Codex 對話中說「學習最新錄製」觸發）
- 性質：獨立、非官方的本機工具，不是 OpenAI 產品；不需要 API key，工具本身不上傳錄製內容或工作流程資料。「學習」步驟會請 Codex 審閱該次錄製的事件紀錄，以及有勾選時的畫面截圖，這些內容會進入 Codex 對話
- 安裝位置：`D:\stock\record`（位於 stock 工作區資料夾內，但與 [stock](https://github.com/week833/stock) 是不同的儲存庫；stock 的 `.gitignore` 排除了 `/record/`）
- 需求：Windows 10/11、Python 3.12；安裝器不修改 PATH 或 registry
- 安全預設：只在本機運作、不上傳；畫面錄製與文字擷取預設關閉；重播預設為 dry-run，實際執行需通過核准、輸入工作流程指紋（內容雜湊值）與綁定目標視窗，`Ctrl+Alt+F12` 可隨時中止
- ⚠️ 不要錄製登入、付款、密碼或下單畫面：工具會拒絕 Windows 的 UAC 與帳密提示視窗，以及幾種密碼管理程式，但沒有針對券商或付款視窗的封鎖；畫面遮罩也無法保證完整
- 限制：實際重播只能用在錄製時的同一個視窗與程序，關閉或重開目標程式後就要重新錄製；測試只使用模擬（fake）的 UIA／輸入後端，作者沒有宣稱已在實機完成驗證

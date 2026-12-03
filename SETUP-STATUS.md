# Claude Code 懶人包 — 環境建置狀態

> 更新：2026-12-03
> 平台：Windows 10（OpenCode）

## 技能安裝（`~/.config/opencode/skills/`）

| # | 技能 | 狀態 |
|---|------|------|
| 1 | 00-env-setup | ✅ |
| 2 | 01-notebooklm | ✅ 技能已裝／待 Google 登入 |
| 3 | 02-github | ✅ 技能已裝／待 GitHub 授權 |
| 4 | 03-obsidian | ✅ 技能已裝／vault 已建立 |
| 5 | 04-second-brain | ✅ 技能已裝／結構已建立 |
| 6 | 04-supabase | ✅ 技能已裝／本次跳過 |
| 7 | 05-firebase | ✅ 技能已裝／待建立專案 |
| 8 | 06-ollama | ✅ 技能已裝／跳過模型下載 |
| 9 | 07-gemini | ✅ 技能已裝／待 API Key |
| 10 | 08-workspace | ✅ 技能已裝／資料夾已建立 |
| 11 | 09-draw | ✅ 技能已裝／待 OpenAI Key |

另裝：`draw`（生圖執行技能）、`startup`（開工）、`shutdown`（收工）

## 已完成的實際建置

- uv 0.13.10、Git 2.54.0、GitHub CLI 2.106.0、Node 24.16.0、Python 3.12.10
- notebooklm-mcp-cli 0.16.10（`nlm`）、mcpvault 0.18.9、openai 3.63.0
- OpenCode MCP：`notebooklm`、`obsidian`（已驗證 18 個工具可用）
- NotebookLM 匯出資料夾：`C:\Users\Daniel.Chou\Documents\NotebookLM\`
- Obsidian vault：`C:\Users\Daniel.Chou\Documents\secondbrain`
  - Clippings、知識庫、創作庫、每日筆記、Templates、教學素材、影片筆記
  - CLAUDE.md、3 個模板、index.md、log.md、歡迎筆記、測試筆記
- 每週知識重整排程：每週日 09:17（`aut_23c5243aa001c1xhdfoz3GJYUL`）
- 工作模式：`C:\Users\Daniel.Chou\Documents\my-classroom-tools`
  - CLAUDE.md、README.md、.gitignore、tools/
  - git repo 已初始化並完成第一次 commit
  - Obsidian 工作筆記已建立
- Ollama 0.40.19 已存在（記憶體 7.9GB，依建議不下載模型）

## 待完成（需手動）

1. GitHub 裝置授權（代碼 BD1A-9911）
2. Google 登入（`nlm login`）
3. Firebase 專案建立 + 登入
4. Gemini API Key
5. OpenAI API Key（生圖用）
6. 安裝 Obsidian 桌面版（可選，筆記已可由 MCP 讀寫）
7. git 全域 user.name / user.email

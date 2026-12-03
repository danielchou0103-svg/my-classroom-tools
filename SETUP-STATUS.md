# Claude Code 懶人包 — 環境建置狀態

> 更新：2026-12-04
> 平台：Windows 10（OpenCode）

## 技能安裝（`~/.config/opencode/skills/`）

| # | 技能 | 狀態 |
|---|------|------|
| 1 | 00-env-setup | ✅ |
| 2 | 01-notebooklm | ✅ 完成（登入 + 建立/刪除測試） |
| 3 | 02-github | ✅ 完成（Pages 驗證通過） |
| 4 | 03-obsidian | ✅ 完成（vault + MCP） |
| 5 | 04-second-brain | ✅ 完成 |
| 6 | 04-supabase | ⏭️ 本次跳過 |
| 7 | 05-firebase | ✅ 完成（MCP + CRUD 驗證） |
| 8 | 06-ollama | ✅ 已存在／跳過模型下載 |
| 9 | 07-gemini | ✅ 完成（API 驗證通過） |
| 10 | 08-workspace | ✅ 完成 |
| 11 | 09-draw | 🟡 已安裝／待 OpenAI Key |

另裝：`draw`、`startup`、`shutdown`

## 已完成

- uv 0.13.10、Git 2.54.0、GitHub CLI 2.106.0、Node 24.16.0、Python 3.12.10
- notebooklm-mcp-cli 0.16.10、mcpvault 0.18.9、openai 3.63.0
- OpenCode MCP：`notebooklm`、`obsidian`（18 工具）、`firebase`（19+ 工具）
- NotebookLM：`danielchou0103@gmail.com` 已登入，可列筆記本、建立與刪除
- NotebookLM 匯出資料夾：`C:\Users\Daniel.Chou\Documents\NotebookLM\`
- Obsidian 桌面版 1.15.1 已安裝，已開啟 vault：`C:\Users\Daniel.Chou\Documents\secondbrain`
- Obsidian vault：`C:\Users\Daniel.Chou\Documents\secondbrain`
- 每週知識重整排程：每週日 09:17（`aut_23c5243aa001c1xhdfoz3GJYUL`）
- 工作模式：`C:\Users\Daniel.Chou\Documents\my-classroom-tools`
  - repo：https://github.com/danielchou0103-svg/my-classroom-tools（public, main）
  - GitHub Pages 已驗證（測試 repo `github-test` 驗證後已刪除）
- Firebase：`my-teaching-tools-49aca`
  - Firestore 已啟用（asia-east1）
  - `firestore.rules` 白名單規則已部署（`wordcloud_words` 公開，其餘禁止）
  - MCP CRUD 測試通過（新增／查詢／刪除 test_collection）
- Gemini API Key 已設定於使用者環境變數，`gemini-2.5-flash` 驗證通過
- Git 全域身分：danielchou0103-svg / 322142409+danielchou0103-svg@users.noreply.github.com
- Ollama 0.40.19（記憶體 7.9GB，依建議不下載模型）

## 待完成（需手動）

1. OpenAI API Key（生圖，需儲值 US$5 + 組織驗證）

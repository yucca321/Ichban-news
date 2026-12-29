# MU一番賞動漫情報誌

一番賞排程發文部門的 HTML5 版，跟主房間同一套設計與功能：待審／進入排程／已發文分類、點標題看明細、新增情報、編輯標題與內文（草稿自動保留）、排程 IG 發文預覽＋humanizer 檢查、複製 IG／複製給安發脆、一鍵下載全部圖片、每一篇修復圖片、設定控制中心（協作 skill 可自行增加、來源管理、串接工具、紀錄）。

## 自動抓取（每 1 小時）

- GitHub Actions 每小時巡邏 workflow 已備好（本機 `.github/workflows/hourly-patrol.yml`），穆穆已於 2026-12-30 授權，但 Muse 的 GitHub App 仍沒有 workflows 寫入權限（推送回 403 `Resource not accessible by integration`），尚未啟用。穆穆需到 GitHub Settings → Applications → Installed GitHub Apps → Meta Muse AI → Configure 接受權限更新（若有）並確認 Ichban-news 已勾選；若沒有 workflows 選項，請在 repo 按 Add file → Create new file，檔名 `.github/workflows/hourly-patrol.yml`，貼上安給的內容 Commit，再到 Actions 分頁 Run workflow 跑第一次。啟用後每小時巡 `sources.json` 公開來源，變動才更新 `patrol-status.json`。
- 本頁開啟時每小時讀取巡邏紀錄顯示；手動按「更新情報」馬上檢查。
- 需登入或地區封鎖的來源不硬抓，交辦安人工巡邏；新套組由安巡邏寫入或按「＋ 新增情報」加入，不假裝靜態頁抓得到。

## 串接工具

- Gemini：設定裡填 API key（只存瀏覽器本機，不上傳）後查證重寫／寫手重擬會真的呼叫；沒填用本機檢查與模板。
- 系統分享（Web Share）、PWA 安裝到主畫面。
- 靜態頁不能自己登入 IG 自動發文：排程到期提醒＋複製 IG／複製給安發脆；主房間排程到期直接發、FB 由 IG 同步。

## 使用

開啟 GitHub Pages 網址即可使用，手機瀏覽器可「加入主畫面」當 App 使用（PWA）。情報內容以各官方來源為準，發文前請逐名查證；圖片版權屬各官方所有，本站僅作情報整理。

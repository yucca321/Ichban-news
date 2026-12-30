# MU一番賞動漫情報誌

一番賞排程發文部門的 HTML5 版，跟主房間同一套設計與功能：待審／進入排程／已發文分類、點標題看明細、新增情報、編輯標題與內文（草稿自動保留）、排程 IG 發文預覽＋humanizer 檢查、複製 IG／複製給安發脆、一鍵下載全部圖片、每一篇修復圖片、設定控制中心（協作 skill 可自行增加、來源管理、串接工具、紀錄）。

## 自動抓取（每 1 小時）

- 鬧鐘已改用 Cloudflare Workers Cron（worker `mu-cron-alarm`，每小時 17 分準時用 workflow_dispatch 叫 GitHub 的 `hourly-patrol.yml`；GitHub 自己的 schedule 會延遲甚至被丟掉，不再當鬧鐘）。還差穆穆親手兩步才會真的自動跑：①在 repo 按 Add file → Create new file，檔名 `.github/workflows/hourly-patrol.yml`，貼上安給的內容 Commit（Muse 的 GitHub App 沒有 workflows 寫入權限、推送回 403 `Resource not accessible by integration`，這步安代不了）；②在 Cloudflare 的 `mu-cron-alarm` → Settings → Variables and Secrets 新增 secret `GITHUB_TOKEN`，值用 GitHub fine-grained token（只勾 Ichban-news 與 Marian-stock-gardon、Actions 讀寫權限），token 不要貼在聊天裡。兩步做完到 Actions 分頁 Run workflow 跑第一次，之後每小時 17 分巡 `sources.json` 公開來源，變動才更新 `patrol-status.json`。
- 本頁開啟時每小時讀取巡邏紀錄顯示；手動按「更新情報」馬上檢查。
- 需登入或地區封鎖的來源不硬抓，交辦安人工巡邏；新套組由安巡邏寫入或按「＋ 新增情報」加入，不假裝靜態頁抓得到。

## 串接工具

- Gemini：設定裡填 API key（只存瀏覽器本機，不上傳）後查證重寫／寫手重擬會真的呼叫；沒填用本機檢查與模板。
- 系統分享（Web Share）、PWA 安裝到主畫面。
- 靜態頁不能自己登入 IG 自動發文：排程到期提醒＋複製 IG／複製給安發脆；主房間排程到期直接發、FB 由 IG 同步。

## 使用

開啟 GitHub Pages 網址即可使用，手機瀏覽器可「加入主畫面」當 App 使用（PWA）。情報內容以各官方來源為準，發文前請逐名查證；圖片版權屬各官方所有，本站僅作情報整理。

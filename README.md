# Kai Grade NEXT V1.5 — 可執行整合版

## 使用方式
1. 解壓縮 ZIP。
2. 將資料夾內的 `index.html` 上傳到 GitHub Repository `Billy1020110/Kai-grade-next`，取代該 repo 的 `index.html`。
3. 保留原本的 `manifest.webmanifest`、`sw.js`、`assets/` 等檔案。
4. 開啟 GitHub Pages 網址並重新整理。

## 已包含
- 總覽、成績、考試、錯題、任務、筆記、分析、資料中心。
- 完全手動的科目／冊別／單元管理。
- 單元進度：未開始、進行中、已完成。
- 成績可連結科目、冊別、單元。
- 本機自動保存、JSON 匯入匯出、CSV 匯出。
- GitHub Contents API 手動上傳、讀取檢查、還原。

## GitHub 雲端設定
在「雲端」頁面輸入 Fine-grained PAT。需限定 Repository `Kai-grade-next`，權限 `Contents: Read and write`、`Metadata: Read-only`。Token 只在目前分頁 session 中保留，重新整理需重輸。

## 注意
- 本版雲端同步為手動上傳／還原，沒有背景自動同步或自動三方合併。
- Repository 若為 Public，雲端 JSON 備份任何人都能讀取。
- 本版使用 localStorage 保存本機資料；若原本 V1.5 IndexedDB 中已有資料，請先用舊版匯出 JSON，再用新版資料中心匯入。
- 此 ZIP 是獨立整合版，並非已推送到 GitHub；GitHub Pages 必須由使用者上傳檔案後才會更新。

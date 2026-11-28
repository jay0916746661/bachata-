# Bachata 教學平台

> 📘 中文說明書（2026-11-28 整理）｜狀態：🟡 7 月後沒更新
> 全部 29 個 repo 的總表與封存建議：[repo 地圖](https://github.com/jay0916746661/jimframe-site/blob/main/docs/repo地圖與封存建議.md)

## 這是什麼
手機可看的 Bachata 學習平台：8 週學習路線、招數心智圖、16 個招數情境表、18 支教學影片、收藏與進度。單檔 `index.html`。

## 怎麼用／怎麼改
直接用瀏覽器開 `index.html`；改內容就改這個檔。

## 要注意
這是「跳舞學習平台」的三個版本之一（另外兩個：jimframe-site 的 `dance/`、`dance-video-website`）。之後要合併時以 jimframe-site `dance/` 為主。

### 怎麼修（不用 Claude 也做得到）
1. 小改字：在 GitHub 網頁打開檔案 → 右上角鉛筆 ✏️ → 改完按 Commit changes。
2. 大改：用 Antigravity（Gemini）開這個 repo，第一句貼：「先讀 README.md，照裡面的說明改，改完給我分支名＋PR 連結，不要直接改 main。」
3. 改壞了：GitHub 網頁 → Commits → 找到改壞前那一版 → 點 `<>` 看舊檔，複製回來。**不要刪 repo、不要 force push。**

## 封存建議（只是建議，沒有動任何東西）
可封存（等跳舞平台合併後）。

---

## 原本的 README（保留原文）

# Bachata Training

一個可直接用手機觀看的 Bachata 教學平台。

## 內容

- 8 週學習路線
- 招數心智圖與優先學習順序
- 16 個招數使用情境表
- 18 個 Bachata 教學影片與搜尋入口
- 收藏與練習進度紀錄

## 使用方式

開啟 `index.html` 即可使用。部署到 GitHub Pages 後，手機可直接用網址觀看。

## GitHub Pages

建議把 GitHub Pages 設定為：

- Source: `Deploy from a branch`
- Branch: `main`
- Folder: `/root`

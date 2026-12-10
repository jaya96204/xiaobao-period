# 小堡的經期 — 會更新的分享版

## 這是什麼
給男友看的只讀分享版。頁面（index.html）每次打開都會去抓 data.json 的最新內容，
所以小堡在原本的經期 App 記下新日期後，只要更新 data.json，他重新打開同一個連結就看得到，不用重新分享連結。

## 檔案
- `index.html` — 分享頁：排卵日／危險期小卡片、月曆、統計、過去經期清單（只顯示日期區間跟天數，不顯示流量）、耶比（有防護）
- `data.json` — 唯一的資料來源：18 次經期（2024-10-27 至 2026-12-02–12-06）、7 筆耶比（皆有防護）、下次預計 2026-12-28、排卵日 2026-12-14、危險期 2026-12-09–12-15、平均週期 26 天
- 資料來源：Apple Health 匯出檔（83 天流量紀錄，逐日對過）；2026-12-02 那次的結束日 12-06 是小堡本人補充的

## 怎麼上線（GitHub Pages）
1. 在 GitHub（帳號 jaya96204，已授權）開一個 repo，例如 `xiao-bao-period`
2. 把 `index.html` 和 `data.json` 放進去，開啟 Settings → Pages，選 main 分支
3. 得到的連結就是分享連結，例如 `https://jaya96204.github.io/xiao-bao-period/`

## 以後怎麼更新
小堡跟 Muse 說新的經期開始／結束日，Muse 改 `data.json` 裡的 `periods`、`last_period`、`next_period`、`ovulation`、`danger_period`，commit 上傳即可。男友重新打開連結就會看到新的。

## ⚠️ 隱私提醒（上線前一定要看）
GitHub Pages 在免費方案下只能用公開 repo。也就是說，repo 一公開，任何人找到這個 repo 都能看到 `data.json` 裡的全部經期與耶比紀錄，不只是拿到連結的男友。
如果覺得這樣不妥，替代做法：不要放 GitHub，改用 Muse 每次幫你把更新訊息傳給他，或等之後再做需要登入才能看的版本。

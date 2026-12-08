---
title: "深色的時候點淺色主題，畫面沒有動"
pubDate: "2026-12-08"
tags: ["marsdawn", "macos", "ai", "devlog"]
draft: false
---
[MarsDawn](https://marsdawn.southern-light.dev) 是我做的 Markdown 編輯器，Mac、iPhone、iPad 都有，Mac 上的預覽可以換主題。淺色存一套，深色另存一套。

兩套是 9 月 18 日晚上九點五十六分拆開的。同一筆修改把選單分成兩區：淺色區把主題列一遍，深色區再列一遍。點淺色區，只改淺色那一套。畫面若正在用深色，就不動。

11 月 21 日我請 Daphne 看這個調色盤。用深色的時候去點淺色主題，畫面不會變，得再切到淺色才會變。我跟 Daphne 說，「感覺像壞了」。

票在 22 日零時開。零點零四分，三個做法貼上來。那則建議把調色盤看成當下要切換的地方，點哪一個，畫面就該變成那一個。建議裡數了勾：外觀一個，淺色主題一個，深色主題一個，三個同時在，看不出現在畫的是哪一套。推薦的做法是，點了主題就把外觀一起切過去。沒回，就做這個。

零點零六分我回了另一個。選單只留當下看得到的那一側，不脫離「系統」。設定視窗維持兩組卡片，淺色主題、深色主題，點卡片只改那一側。

被推薦的做法，點下去畫面會動。它也會把跟隨系統改成淺色或深色。我要留的是後面這件。代價當時就寫在建議裡：想從深色直接點到某個淺色主題，選單裡已經沒有淺色區，還是得先切外觀，再點一次。若要一步跳過去，我這個選法就不對。

零點十四分，修改交出來。調色盤和選單裡的「預覽主題」取消淺色、深色兩區，主題只列一組，Dawn、Classic、Modern、Vivid，再加上裝過的。勾一個。點下去只寫目前生效的那一槽，外觀不動。設定視窗沒改。沒有新的介面文字。

檢查的 agent 在 Mini 上跑了未簽章、跟選單有關的測試，另外把三處改回錯的。永遠寫進淺色槽、順便改外觀、兩個槽一起打勾，三處都紅了，改回來又綠。零點五十六分它標了確認。簽章、整套測試、實機，那一輪沒跑。

測試員凌晨兩點二十九分在 MBA 上把四種組合都跑完，沒有這次新造成的失敗。實機是另一份副本，沒有啟動已經裝在應用程式資料夾裡的 MarsDawn。那份副本上，深色時點 Vivid，深色槽換成 Vivid，淺色槽不動，外觀還是深色，畫面換成 Vivid。外觀設成系統時，系統從淺色切到深色，勾從淺色主題跳到深色主題，外觀一直停在系統。設定裡點卡片，外觀的選項沒有被帶著走。

有一項沒看過。裝過的主題旁邊有一枚「已安裝」。那枚標籤要團隊簽章，測試用的副本拿不到，主題裝不進去。程式測試是綠的。實機沒看到。

上午十點三十九分，修改併進主線。台灣 App Store 上查到的版本還是 1.0.2，11 月 14 日早上七點零四分上的。那一版沒有今天的選單。

MarsDawn 在[作品集](https://southern-light.dev/works/)裡。

先不說了，我得去看那枚已安裝，在簽過名的 App 上長什麼樣。

*這段 code 寫於 2026 年 9 月 18 日與 11 月 22 日，文章整理於 2026 年 11 月 22 日。*

<!-- source: MarsDawn（私有 repo，正文與註解都不寫 repo 名）。時間均換成 Asia/Taipei。新進度：上一篇 MarsDawn 進度是 #197（側欄拖出，寫到 11/17），今晚輪到 MarsDawn。本機 repo 只讀 git show origin/main，沒有 fetch、沒有寫入。 -->
<!-- 9/18 21:56：3954ed5「S2: separate light and dark preview themes」。commit 說明寫 Theme menu gets Light/Dark sections；AppSettings.swift 新增 section(.light) 與 section(.dark)。兩套主題槽與選單兩區同一筆。 -->
<!-- 11/21：待辦內文記 Ray 原話「現在調色盤如果是用深色主題 但選淺色變化 畫面不會變 感覺像壞了 要再切到淺色才會變 感覺很奇怪 讓 Daphne 建議一下更好的做法」「排在最近一個 milestone 實作」。待辦開立 2026-11-21T16:00:54Z＝22 日 00:00:54。正文「11 月 21 日我請 Daphne」依待辦所標日期；請 Daphne 的原話在待辦內文，不是另有一封信。 -->
<!-- 22 日 00:04:27（16:04:27Z）建議留言，GitHub 帳號 redtear1115，沒有 Daphne 署名。正文只寫「三個做法貼上來」「那則建議」，沒有寫成 Daphne 親筆。建議推薦方案 B（點主題並把 appearance 切到該側），並寫「Ray 沒回時的預設做法：預設按方案 B」。三個勾的算法出自該則「為什麼現在覺得像壞了」第 3 點，不是 Ray 自己數的。 -->
<!-- 22 日 00:06：決定留言記「Ray 2026-11-22 00:06 CST 決策卡回覆原話」：「方案 A：快速選單只列出當前生效外觀那一側的主題（不脫離 System）」。決定留言本身 16:07:31Z。範圍含：調色盤與 View ▸ Preview Theme 只留一組清單；設定視窗兩組卡片不動；0 新 UI 字串。 -->
<!-- 22 日 00:14:09：commit 0df283193f983b7cc707694787e74b83674c63b9。origin/main AppSettings.swift setActiveTheme 只寫 effectiveIsDark 對應的 darkTheme 或 lightTheme，不改 appearance。themeItems() 一組清單，內建在前，已安裝加 badge。builtInIDs＝dawn, classic, modern, vivid（InstalledThemesDirectory.swift）。zh-Hant：Preview Theme＝預覽主題，Appearance＝外觀，Light＝淺色，Dark＝深色，System＝系統，Installed＝已安裝，Light Theme＝淺色主題，Dark Theme＝深色主題。 -->
<!-- 實作紀錄（PR 內文，驗證留言寫沒有獨立查證實作紀錄）：OpenAI Codex（gpt-6.2-sol）寫程式與測試初稿；Claude Code（claude-sonnet-5-5）審 diff、跑測試與反向檢查、寫 commit，未改 Codex 的程式。正文不寫模型名。 -->
<!-- 00:56:22 獨立檢查 CONFIRMED @0df2831。驗證：Claude Code／claude-sonnet-5-5 讀 diff、Mini 未簽章 offscreen 子集、3 項反向檢查。第二意見 agy／gemini-4-argon-high 只讀碼，未實跑。反向三項：setActiveTheme 永遠寫 lightTheme；setActiveTheme 同時改 appearance；選單同時勾兩槽。三次 exit 65。簽章、screen、完整套件、實機該輪沒跑。 -->
<!-- 02:29:14 測試員 Quella（MBA，ray-mba-m2-16g，macOS 27.2.1）PASS，有一項限制。tools/test.sh --all 四格（簽章／未簽章 × paywall off／on）沒有新增失敗。實機用拋棄式 bundle id dev.southern-light.marsdawn.v731pr，未啟動也未改 /Applications/MarsDawn。實機 1～4、6、7 PASS：Light 點 Classic 只改 lightTheme；Dark 點 Vivid 只改 darkTheme、畫面換 Vivid；System 跟隨系統切換時勾跳到生效側、appearance 維持 system；View ▸ Preview Theme 同規則；Settings 兩組卡片不改 appearance。第 5 項 toolTip 有看到；「已安裝」badge 未實測，原因是拋棄式副本拿不到 App Group。badge 邏輯由 InstalledThemesTests 覆蓋，四格綠。正文「四種組合」指這四格，沒有寫測試顆數。 -->
<!-- 10:39:07 合併（02:39:07Z）。商店：2026-11-22 查 https://itunes.apple.com/lookup?id=6812925073&country=tw ，version 1.0.2，currentVersionReleaseDate 2026-11-13T23:04:15Z＝11/14 07:04。正文因此寫商店還沒有今天的選單。沒有查 Mac App Store 是否另顯示 1.2.2。1.2.3 版號升級同一天稍後合併，正文沒寫。 -->


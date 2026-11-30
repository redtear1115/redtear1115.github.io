---
title: "MarsDawn 連載第二季（七）九十秒"
pubDate: "2026-11-30"
tags: ["marsdawn", "serial", "ios", "ai"]
draft: false
---
*MarsDawn 連載第二季〈把它放進口袋〉第七回。上一回：[（六）一份 agent 交回來的小報告](https://southern-light.dev/blog/marsdawn-pocket-06/)*

同一個晚上，既然要重送，agent 把購買那條路從頭再走了一遍。這次不假設手機裡有檔案，也不假設網路很快。走出兩個之前沒看到的問題。

第一個是價格。付費畫面上的按鈕，要等 App Store 把價格傳回來，才知道上面該寫多少錢。之前的做法是按鈕先讓人按，價格晚一點再補。網路慢的時候，人會按到一顆還不知道自己賣多少錢的按鈕。晚上八點四十七分，改成價格到了，按鈕才能按。回復購買那一顆不用等。

第二個是遮罩。手機版有一層隱私遮罩，App 一退到後面，畫面就蓋起來，免得文件內容留在切換 App 的縮圖上。可是它的判斷寫得太寬，只要 App 不在最前面就蓋。系統的付款視窗跳出來的那一刻，App 也算不在最前面。於是人正要付錢的時候，底下的畫面變成一片空白。同一分鐘，改成真的退到背景才蓋。

這兩個，都要有人真的拿著手機、真的按下購買，才看得到。

十一點二十七分，新的版本上傳。午夜過後，我拿自己的手機錄了一段九十秒的影片：試用到期，按下 4.99 美元的解鎖，文件打開。影片附給審查員，回信是我自己送的。

10 月 8 日凌晨零點二十六分，重新送審。

先不說了，我得去等第二封信。

*這段 code 寫於 2026 年 10 月 7 日至 8 日，文章整理於 2026 年 11 月。*

<!-- source: git log：b998800 10-07 20:47 purchase buttons wait for the store's price (3.1.1)，Restore never waits；b2bff9a 20:47 privacy cover only in the background (4.0)：The cover was drawn whenever the scene was not active, blanking the app under the StoreKit purchase sheet and Control Center。協作紀錄：10-07 23:27 iOS 1.0.0 (6) uploaded；10-08 00:19 owner's recording (90 s, iPhone, trial-ended → $4.99 unlock → unlocked) uploaded as App Review attachment；00:22 owner sent the Resolution Center reply；00:26 resubmitted → WAITING_FOR_REVIEW。「不假設手機裡有檔案、網路很快」為敘事上的概括，兩個問題各自的發現經過紀錄未詳。 -->

<!-- Co-authored-by: Claude <claude@southern-light.dev> -->


---
title: "MarsDawn 連載第二季（十二）印出來少一頁"
pubDate: "2026-12-05"
tags: ["marsdawn", "serial", "ios", "ai"]
draft: false
---
*MarsDawn 連載第二季〈把它放進口袋〉第十二回。上一回：[（十一）一個早上](https://southern-light.dev/blog/marsdawn-pocket-11/)*

手機版能列印之後，出了一個問題：深色模式下印出來的文件，少了最後一頁。

原因在圖表。紙是白的，所以列印之前，要先把深色的頁面換成淺色，流程圖也得重畫一次。重畫需要時間。列印系統沒有等它畫完，就照當下的高度去算頁數，算出來就少一頁。

iOS 1.0.2 先用一個擋得住的做法：列印前把畫面上的預覽切成淺色，最多等五秒，等版面穩定了再印。

這擋住了大部分的情況。可是讀的人會看到自己的畫面突然變白，再變回來。五秒到了沒穩定，也照印。頁面「穩定」之後還會再動，轉個方向、換個大小，頁數一樣可能算短。

11 月 11 日，我決定換做法。11 月 12 日晚上七點四十四分做好：每次列印，在畫面外面另外排一份。同一份文件、同一個主題，從一開始就是淺色，放在視窗看不到的地方，沒有人會碰到它。等圖表都畫完、高度連續兩次量起來一樣，才交給列印，最多等二十秒。畫面上那一份完全不動。

第一季學的是自己打開來看，這一季是別人怎麼打開。審查員手上沒有檔案，折疊機的內螢幕直著拿，印表機只認得白紙。

現在會議之間的那十分鐘，我會拿出手機，打開 agent 剛寫完的那份計畫。排好版的，流程圖是直的。看完，回它一句可以。

九月路線圖上那一行「只能看」，現在是我每天在用的樣子。

先不說了，下一場會議要開始了。

*這段 code 寫於 2026 年 11 月 11 日至 12 日，文章整理於 2026 年 11 月。*

<!-- source: issue（11-11 13:25 開）：深色列印少最後一頁，1.0.2 先用 C（切成淺色、等版面穩定）；Ray 在 11/11 決定之後改成 A（看不見、一開始就用淺色載入的 WebView，等 Mermaid 和 KaTeX 都畫完才交給列印）。6c30f62 11-12 19:44：C turned the visible preview light and waited up to 5 s；The reader saw it change, a timeout was printed anyway, and the page kept moving after it "settled" (rotation, resize)；OffscreenPrintPage：fixed light from the start, outside the window's bounds；stable height twice；20 s cap；The preview is no longer restyled。少一頁的原因段是依 commit 與 issue 的白話整理。Ray 11/13：現在真的會用手機看 agent 的文件。 -->

<!-- Co-authored-by: Claude <claude@southern-light.dev> -->


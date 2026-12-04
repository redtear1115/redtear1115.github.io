---
title: "MarsDawn 連載第二季（十一）一個早上"
pubDate: "2026-12-04"
tags: ["marsdawn", "serial", "ios", "ai"]
draft: false
---
*MarsDawn 連載第二季〈把它放進口袋〉第十一回。上一回：[（十）折起來，打開](https://southern-light.dev/blog/marsdawn-pocket-10/)*

上架之後，手機版比 Mac 版少的東西，一樣一樣被看出來。

第一個是大檔案。10 月 30 日凌晨零點二十七分，加了一道上限。之前的寫法是先把整個檔案讀進來，再檢查它有多大。手機的記憶體沒有 Mac 那麼寬裕，一份巨大的檔案，還沒檢查就先把記憶體吃光。改成最多只讀 2 MB 再多一點點，超過的話，不當成錯誤，照樣打開，只顯示開頭的一段，最上面放一行字：這份文件太大，無法預覽。

接著是 11 月 6 日的早上。

八點三十分，文件先照種類分流，替後面要加的格式鋪路。八點三十七分，預覽裡可以搜尋了。八點三十八分，可以打開 PDF，一樣能搜尋、列印、分享。八點三十九分，可以從別的 App 把檔案丟進來。在聊天軟體或信箱裡收到一份文件，選「用 MarsDawn 打開」就行。九點四十四分，補上一個邊角：前一份檔案還在等雲端下載的時候，又丟進來一份新的，就不等舊的了。

隔天凌晨，JSON 和 YAML 也能開，畫成一棵可以展開的樹。

一個早上，手機版追上了 Mac 版幾個星期的進度。

這跟九月那兩天是同一種快。差別是這一次我知道，進了商店以後，還有一個我看不見的人會把它打開。

先不說了，我得去找一份超過 2 MB 的文件，用手機開開看。

*這段 code 寫於 2026 年 10 月 30 日至 11 月 7 日，文章整理於 2026 年 11 月。*

<!-- source: git log：1339163 10-30 00:27 iOS: read at most 2 MB + 1 before opening a document; show an excerpt with a notice（之前 read the whole file and applied the 2 MB cap afterwards；excerpt 64 KB／2000 行；notice "This document is too large to preview."）；2d03640 11-06 08:30 route documents by kind；90f9a56 08:37 find in preview；372dea9 08:38 open PDFs, with find, print and share；11b114b 08:39 open files from other apps；69d4182 09:44 a newer file cancels the wait, and a lock ends an iCloud wait；6f3e978 11-07 01:20 JSON and YAML open as the kit's tree。提交時間是 commit 時間，實際開發可能跨前幾天。「聊天軟體或信箱」為舉例，末段感受為代寫，待 Ray 確認。 -->

<!-- Co-authored-by: Claude <claude@southern-light.dev> -->


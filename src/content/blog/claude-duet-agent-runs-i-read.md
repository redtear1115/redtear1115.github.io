---
title: "Claude Duet 會自己開 Claude Code，計畫還是要我先讀"
pubDate: "2026-12-15"
tags: ["marsdawn", "ai", "notes"]
draft: false
description: "主動式 agent 交回 plan 和 report 之後，人要先讀計畫、看證據，不能只看摘要。"
image: "/images/og/claude-duet-agent-runs-i-read.png"
---
Claude Duet 在 12 月 10 日取消候補名單。台灣的 Pro、Max、Ultra 訂閱者可以直接用，Team 方案 12 月 17 日起預設開啟。

我先看的是它能開 Claude Code 工作階段，也能傳訊息給已經在跑的那一個。連上信箱、行事曆之後，它會自己查看、自己在雲端的電腦上工作，關掉 App 它還繼續。寄信、付款這類動作，它會先回來問。

方案、用量、權限怎麼開，教學文已經有人整理好了。我在意的是另一件事：它交辦出去的東西，最後會變成 plan、report、改過的檔案，回到我這邊。誰來讀？

這一年我跟 agent 工作的方式沒什麼變。plan 先寫成 Markdown，我讀完才讓它跑。順序錯的先抓出來，指到那一行還回去。它說完成了，我要看它實際跑過的輸出，對上了才算完成。

原因很簡單，產出太快了。讀不懂就放行，之後出事，我連它當初為什麼這樣寫都說不出來。這種債，Addy Osmani 叫它 comprehension debt（理解債）。

Duet 不在我眼前跑，這件事只會更明顯。我拿到的會是結果，加上一段它自己寫的摘要。不知道的地方，語氣也一樣篤定。只看摘要，我其實沒有確認到任何東西。

所以我需要紀錄是讀得下去的：打算怎麼做、實際改了什麼、證據在哪裡。最好是一份文件，不要是聊天視窗裡往上捲就消失的訊息。

[MarsDawn](https://marsdawn.southern-light.dev) 是我做的 Mac App，專門讀 agent 寫的 Markdown。原文旁邊就是即時預覽，Mermaid 流程圖直接畫出來。agent 改檔的時候畫面跟著更新，我讀到的位置不丟。看到有問題的那幾行，用 Copy for AI 複製，貼回去給 agent，它拿到的是檔案路徑、行號和原文，不用我打字描述「就是中間那段」。

plan 放在 iCloud，人在外面，我用 iPhone 先讀完，再決定要不要放行。讀 agent 產出的做法，我寫在[這頁](https://marsdawn.southern-light.dev/reading-agent-output/)。

Duet 省下的是盯著它跑的時間。讀的時間省不掉，我也不打算省。

資料來源：[Anthropic 說明中心〈開始使用 Claude Duet〉](https://support.claude.com/zh-TW/articles/17631495-開始使用-claude-duet)


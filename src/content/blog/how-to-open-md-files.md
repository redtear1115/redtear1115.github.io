---
title: ".md 檔案怎麼開？我現在這樣開"
pubDate: "2026-12-16"
tags: ["marsdawn", "notes"]
draft: false
description: "Mac 上開 Markdown 的幾種方法，還有 CLAUDE.md 當索引用、逐步打開文件的做法。"
image: "/images/og/how-to-open-md-files.png"
---
.md 是 Markdown 檔，純文字。Mac 上點兩下，通常會用文字編輯打開，看到的是原始碼：井字號、星號、連結的括號都在。

只想看內容，這樣開有幾個方法。

第一個是按空白鍵。Finder 裡選到檔案，按空白鍵叫出 Quick Look，不用開任何 App。缺點是它顯示的還是原始碼，表格和流程圖不會畫出來。

第二個是丟進編輯器。VS Code 有預覽，GitHub 上傳上去也會渲染。寫文件的人多半這樣看，我以前也是。

問題是數量。agent 跑一輪工作，會留下 plan、report、好幾份筆記，全是 .md。我要先讀完 plan 才讓它跑，跑完還要看它寫的報告。檔案一份一份開，視窗越開越多，讀到哪裡也記不住。

編輯器還有另一個問題：它預設我要改。游標在那裡閃，我會順手想修句子。但這些檔案是 agent 寫的，我的工作是讀懂和挑錯，不是幫它潤稿。改了原文，之後對照就對不起來。

所以我現在分開：要改的檔案用編輯器，只讀的用閱讀器。這個後面再說，先講另一種每天都會碰到的 .md。

## CLAUDE.md 是什麼，怎麼寫

用 Claude Code 的話，專案根目錄可以放一份 CLAUDE.md。每次開工作階段，它會先讀這份檔案。等於是寫給 agent 的專案說明：這個專案怎麼跑、規矩是什麼、哪些事不要做。

其他工具也有類似的檔案，Codex 用 AGENTS.md，寫法差不多。

一開始很容易寫成一大份：架構、慣例、部署流程、資料庫規則，全部塞進去。問題是這份檔案每次工作階段都會被讀進去。不管今天是修一個按鈕顏色，還是改付款流程，它都先把所有細節載入一遍。讀的成本每次都付，重點還被稀釋，規矩寫越多，每一條被遵守的機率越低。

HumanLayer 寫過一篇 [Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)，他們自己的根目錄 CLAUDE.md 不到六十行。做法是把 CLAUDE.md 當索引，細節拆到別的檔案：

```text
agent_docs/
  building_the_project.md
  running_tests.md
  code_conventions.md
  service_architecture.md
  database_schema.md
```

CLAUDE.md 裡只列清單，每份文件一行，寫清楚什麼時候該讀它。agent 開始工作前，自己判斷這次任務跟哪幾份有關，先打開那幾份，其他的不要碰。

我照這個概念寫，大概長這樣：

```markdown
# 專案說明

## 指令
- 安裝：pnpm install
- 測試：pnpm test
- 型別檢查：pnpm typecheck

## 文件索引
開始工作前，先看任務跟哪份文件有關，只讀有關的：
- 改付款或訂單：docs/agent/payments.md
- 改資料庫或 migration：docs/agent/database.md
- 改畫面或元件：docs/agent/design-system.md
- 部署或環境變數：docs/agent/deploy.md

## 不要做
- 不要改已經上線的 migration
- 要刪檔案先問我
```

重點在索引那一段。做付款功能的時候，agent 才打開 payments.md，裡面寫金流串接的細節、測試卡號、退款流程。改按鈕顏色的時候，這些東西完全不用進來。文件可以寫得很細，因為平常不載入；CLAUDE.md 保持很短，因為它每次都載入。

有一個寫法上的坑：不要用 `@docs/agent/payments.md` 這種 import 語法寫索引。`@` 開頭的路徑會在每次工作階段直接把檔案內容載入，等於把細節又塞回來了。索引就用一般文字寫路徑，讓 agent 自己決定要不要打開。

另外兩個我照做的原則，也來自 HumanLayer 那篇。

第一，給指標，不要給複本。文件裡要引用程式碼，寫 `src/payments/checkout.ts:120` 這種位置，不要把程式碼貼進文件。貼進去的複本很快就過期，agent 照著舊複本做事，還做得很認真。

第二，只寫程式碼看不出來的事。目錄結構、用了什麼框架，agent 自己看得到。寫它看不出來的：為什麼這樣選、哪裡有坑、什麼事以前出過錯。Claude Code 的作者 Boris Cherny 的做法是，agent 每犯一次錯，就往 CLAUDE.md 加一條。檔案是這樣長出來的，不是一次寫完的。

還有一點：CLAUDE.md 是寫給 agent 讀的，但寫的人是我。它寫錯，我要負責。所以我會定期打開來讀一遍，過時的規矩刪掉。專案變了，檔案沒跟著變，agent 就會照舊規矩做事。

## 回到怎麼開

CLAUDE.md、agent_docs、plan、report，這些檔案的共同點是：大部分時間我只讀，不改。而且數量只會越來越多，索引指向的文件，每一份我都要能快速打開來看。

MarsDawn 是我做的 Mac App，專門讀 agent 寫的 Markdown。原文旁邊就是預覽，Mermaid 流程圖直接畫出來，表格也是表格。agent 改檔的時候畫面跟著更新，我讀到的位置不丟。看到有問題的那幾行，複製給 agent，附的是檔案路徑和行號。

人在外面，plan 放在 iCloud，我用 iPhone 先讀完，再決定要不要放行。

如果你只是偶爾收到一份 .md，空白鍵就夠了，不用裝任何東西。每天要讀十幾份，再考慮專門的閱讀器。

MarsDawn 在這裡：[marsdawn.southern-light.dev/zh-hant](https://marsdawn.southern-light.dev/zh-hant/)


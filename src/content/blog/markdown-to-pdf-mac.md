---
title: "Markdown 轉 PDF，我什麼時候用"
pubDate: "2026-12-20"
tags: ["marsdawn", "notes"]
draft: false
description: "列印存 PDF、pandoc 一行指令、還是先讀完再匯出，三種情況我這樣選。"
image: "/images/og/markdown-to-pdf-mac.png"
---
agent 交回來的 plan 和 report 都是 Markdown。我自己讀沒問題，要給別人看的時候，常常要轉成 PDF。不是每個人都有 Markdown 閱讀器，但每個人都能開 PDF。

這篇整理我實際用的方法，從最簡單的開始。

## 方法一：列印，存成 PDF

Mac 上最不用裝東西的方法：用瀏覽器或編輯器打開預覽，按 Cmd+P 列印，左下角選「儲存為 PDF」。

缺點是版面跟著那個工具的預覽走。表格太寬會被切掉，流程圖可能只剩一半。偶爾用一次可以，固定要交的文件不適合。

## 方法二：pandoc

要穩定輸出，我用 pandoc。一行指令：

```bash
pandoc report.md -o report.pdf --pdf-engine=weasyprint
```

pandoc 是命令列工具，Homebrew 裝得到。它把 Markdown 轉成很多格式，PDF 只是其中一種。版面可以用 CSS 控制，表格和標題的樣子固定下來，每次輸出都一樣。

缺點是 Mermaid 流程圖不會自己畫出來，要另外裝 filter。我的 plan 裡常有流程圖，這一步卡過我幾次。

## 方法三：先看再轉

轉 PDF 之前，我會先把整份讀一遍。理由很簡單：PDF 是交出去的版本，錯字、過期的數字、agent 寫錯的結論，印在 PDF 上就定型了。Markdown 還能改，PDF 改不了。

讀的時候我用 MarsDawn，它是我做的 Mac App，專門讀 agent 寫的 Markdown。原文旁邊就是預覽，Mermaid 流程圖直接畫出來，表格也是表格。讀完沒問題，直接從裡面匯出 PDF，流程圖和表格都照預覽的樣子出去，不用再處理 filter。

## 那 Quick Look 呢

Finder 裡選到 .md 檔按空白鍵，叫出 Quick Look，不用開任何 App。這是我找檔案時用的：先確認這份是不是我要的那份，再決定要不要打開。

macOS 內建的 Quick Look 顯示原始碼，表格和流程圖不會畫出來。MarsDawn 有附 Quick Look 擴充功能，裝了之後按空白鍵看到的是渲染好的頁面，流程圖和表格都在，跟 App 裡的預覽同一套。而且這個功能不被試用期鎖住，試用結束後還能繼續用。

所以我的用法是：Quick Look 先掃一遍，確認是這份、內容大致沒問題；要逐行讀、挑錯，再打開 MarsDawn。

整理一下我的分工：

- 找檔案、確認內容：空白鍵 Quick Look
- 自己讀 plan 和 report：MarsDawn
- 交給別人：轉 PDF，交出去之前先讀完

MarsDawn 的 PDF 匯出在[這頁](https://marsdawn.southern-light.dev/markdown-to-pdf/)，Quick Look 在[這頁](https://marsdawn.southern-light.dev/quicklook/)。


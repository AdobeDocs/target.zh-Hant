---
keywords: Adobe Target；同事；AI；技能；實驗；建議
title: Adobe Target的同事技能
description: 瞭解Adobe Target可用的同事技能，包括活動探索、測試建立、分析、對象構成和建議疑難排解。
feature: Overview
role: User
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
source-git-commit: becb999cbae913fa02a5dc3b72e7fc3a8306f049
workflow-type: tm+mt
source-wordcount: '848'
ht-degree: 2%
---

# Adobe Target的同事技能 {#coworker-skills}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;探索Adobe Target可用的同事技能，包括探索活動和對象、建立和設定測試、分析績效、撰寫對象和管理建議的技能。

>[!ENDSHADEBOX]

同事技能可協助Adobe Target從業人員使用自然語言來探索其測試和個人化方案、建立及設定活動、分析結果，以及解決傳遞問題。 在「同事聊天」中，說明工作，然後在採取動作之前檢閱傳回的建議、設定或分析。

[!DNL Adobe Target] MCP工具與同事分別記錄，並提供不同的功能：

* [目標MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)會記錄直接MCP伺服器公開的個別工具，包括其支援的活動型別、引數、許可權以及讀取或寫入範圍。
* [Co-worker](https://experienceleague.adobe.com/zh-hant/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences)提供獨立的自然語言協調層，可以結合功能並套用其他工作流程。

下表為相關功能的高階比較。

| 功能 | 目標MCP | Coworker |
|---|---|---|
| 列出執行中的實驗、對象、選件或最近變更的專案 | 是 | 是 |
| 建立 Automated Personalization 活動 | 無 | 無 |
| 建立Target對象 | 是 | 是 |
| 建立Target VEC活動、體驗鎖定目標活動或A/B測試 | 是 | 是 |
| 建立Target建議活動 | 是 | 是 |
| 在Target中建立HTML或JSON選件 | 是 | 是 |
| 尋找以簡單語言描述的頁面元素，並在儲存前預覽變更 | 無 | 是 |
| 在Target活動中使用AEM內容片段 | 無 | 是 |
| 建議目前運作和後續測試專案 | 沒有或一般建議 | 是 |

## Target外掛程式 {#target-plugin}

下列技能可在&#x200B;**Target**&#x200B;外掛程式下使用。

| 技能 | 作用 | 提示範例 |
|---|---|---|
| **瀏覽目標實體** | 提供Target實體（包括活動、對象、選件和相關設定）的唯讀探索、檢查和計數。 | 「列出我的作用中活動。」<br>「目前執行中的活動數目？」<br>「顯示此活動使用的對象和選件。」 |
| **目標活動裁決** | 使用顯著性計算和設定檢查來判斷活動是否已準備好出貨、應等待更多資料、應停止或需要修正。 | 「是否應傳送此測試？」<br>「此活動準備好停止嗎？」<br>「目前的活動設定是否有任何問題？」 |
| **管理目標實體** | 建立及設定活動和選件、產生QA URL，以及作者或最佳化選件內容。 | 「建立首頁的A/B測試。」<br>「建立回訪訪客體驗的選件。」<br>「產生此活動的QA URL。」 |
| **目標視覺化體驗撰寫器** | 使用預覽前後的內容，建立及編輯視覺化體驗撰寫器活動及其頁面傳送對象。 | &quot;建立首頁的VEC A/B測試。&quot;<br>&quot;在我的VEC活動中編輯主圖示題。&quot;<br>&quot;為此VEC活動建立頁面傳送閱聽眾。&quot; |
| **目標頁面** | 讀取網頁，尋找您描述的元素，並計畫在預覽前後變更，以及儲存前的核准。 | 「在`<URL>`上有什麼？」<br>「尋找主首頁CTA。」<br>「將主圖CTA文字變更為Shop Summer。」 |
| **設定Target活動** | 指南會完成A/B、體驗鎖定目標或視覺化體驗撰寫器活動的建立，包括先決條件、排程、QA和啟動。 | 「協助我建立第一個測試。」<br>「在建立體驗鎖定目標活動之前，我需要什麼？」<br>「逐步說明排程、QA和啟動此活動。」 |
| **目標智慧** | 稽核Target程式中的風險、衝突、設定錯誤、衛生問題和快速獲勝。 | 「稽核我的Target活動。」<br>「尋找我的活動中的衝突或設定風險。」<br>「哪些快速成功可以改善我的Target程式的衛生？」 |
| **目標策略** | 分析過去Target資料中的成功模式，並建議未來的測試。 | 「我接下來應該根據過去的結果進行哪些測試？」<br>「哪些模式出現在我效能最高的測試中？」<br>「建議根據此活動的結果進行後續測試。」 |
| **計算目標測試大小** | 針對轉換和收入量度，計畫A/B/n範例大小、持續時間和可偵測提升度，並針對多項比較採取Bonferroni校正。 | 「我需要什麼樣本大小？」<br>「這個A/B測試應該執行多久才能偵測到5%的提升度？」<br>「這個流量可以測量什麼可偵測的提升度？」 |
| **目標Portfolio報告** | 提供唯讀、整個方案的效能統計，以及活動趨勢和動向分析。 | 「哪些是我最好和最差的測試？」<br>「顯示我各個活動的效能趨勢。」<br>「哪些活動最近增加或失去動力？」 |
| **撰寫目標對象** | 從自然語言說明或明確規則建立或編輯目標原生對象。 | 「為回頭的行動訪客建立對象。」<br>「編輯此對象以包含來自自然搜尋的訪客。」<br>「為檢視定價頁面的訪客建立Target對象。」 |
| **管理目標建議** | 管理與使用Target Recommendations活動和設定。 | 「建立Recommendations活動。」<br>「顯示我的Recommendations活動和設定。」<br>「更新此Recommendations活動的設定。」 |
| **診斷目標建議** | 診斷Recommendations傳送、設定、目錄和摘要問題。 | 「為什麼我的建議沒有顯示？」<br>「診斷此Recommendations活動的摘要和目錄設定。」<br>「傳遞或設定問題是否會影響我的建議？」 |

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}

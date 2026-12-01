---
solution: Target
product: target
title: Adobe Target MCP伺服器的使用案例和逐步說明
description: 探索Adobe Target MCP伺服器的常見使用案例和逐步提示逐步解說。
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '925'
ht-degree: 1%
---
# [!DNL Adobe Target] MCP伺服器的使用案例和逐步說明 {#target-mcp-use-cases}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Adobe Target] MCP伺服器從自然語言提示執行哪些工作，包括範例提示和AI助理使用的工具。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>[!DNL Adobe Target] MCP伺服器可供&#x200B;**公用Beta**&#x200B;中的所有客戶使用。 目前在&#x200B;**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**&#x200B;和&#x200B;**ChatGPT**&#x200B;中支援。

[!DNL Adobe Target] MCP伺服器會處理以自然語言提示表示的工作，從快速查詢到多步驟分析和報告。

>[!IMPORTANT]
>
>模型內容通訊協定(MCP)是一種新興的開放原始碼標準，可能會帶來安全性或可靠性風險。 Adobe MCP伺服器整合和相關檔案係依「現況」提供，不提供任何形式的保證。
>
>將MCP使用者端或伺服器連線至Adobe產品是客戶選擇的組態，客戶需負責評估任何MCP整合的安全性和適用性。 Adobe對於因設定錯誤、誤用MCP、協力廠商實作中的漏洞，或透過啟用MCP的工作流程執行的意外動作所引起的問題，概不負責。
>
>為了降低風險，Adobe鼓勵您在有效使用之前在沙箱環境中測試整合，並在確認或依賴之前，仔細檢閱及驗證所有MCP啟動的動作和回應。

## 使用案例 {#mcp-use-cases}

下列範例提示涵蓋[!DNL Adobe Target] MCP伺服器的主要工作：

| 目標 | 範例提示 |
|---|---|
| **實驗狀態稽核** | 「哪些A/B測試目前在首頁上有效？ 顯示狀態、流量分配，以及每個專案的執行時間。」 |
| **效能檢閱** | 「顯示已達到統計顯著性的所有作用中測試 — 哪些體驗會獲勝？」 |
| **收入分析** | 「取得活動AT4821的訂單和收入報表，並總結哪些體驗是造成每位訪客收入最高的因素。」 |
| **A4T報告** | 「提取A4T報表以用於我的簽出最佳化測試，並彙總Analytics端的轉換資料。」 |
| **活動深入分析** | 「深入瞭解我的『夏季銷售橫幅』測試 — 效能是什麼樣子，是否有任何異常？」 |
| **對象管理** | 「列出所有以行動使用者為目標的對象，並向我顯示他們相關聯的活動。」 |
| **QA和預覽** | 「產生活動12345動的QA預覽URL，這樣我就能在啟用之前檢閱所有變體。」 |
| **實作稽核** | 「已設定哪個at.js版本，以及目前作用中的回應Token為何？」 |
| **變更稽核** | 「顯示過去30天內對活動98765數所做的所有變更，以及變更對象。」 |
| **建立A/B測試** | 「使用兩個體驗，建立名為『首頁主圖影像測試』的A/B測試：『Control』和『Variant』，將目標鎖定於首頁主圖mbox。」 |
| **建立選件** | 「使用『所有夏季專案20%優惠』促銷橫幅，建立名為『夏季優惠橫幅』的HTML優惠。」 |
| **建立對象** | 「在CA中建立名為『來自加州的行動訪客』的受眾，鎖定行動使用者。」 |
| **建立XT活動** | 「建立稱為『地理Personalization』的體驗鎖定目標活動，對來自不同地區的訪客顯示不同的主圖橫幅。」 |
| **排程活動** | 「更新活動12345動的時間表，使其從6月1日開始，到6月30日結束。」 |
| **啟動或暫停** | 「啟用活動12345」或「暫停首頁主圖測試」。 |
| **更新流量分割** | 「將活動12345的流量分割變更為70%控制和30%變體A。」 |
| **新增變體** | 「使用選件67890件12345，將名為&#39;Holiday Theme&#39;的新變體新增至A/B活動。」 |

<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->

## 使用案例逐步解說 {#mcp-use-case-walkthroughs}

每個逐步解說都會提示使用者輸入常見任務，以及AI助理用來完成任務的工具。

+++建立 A/B 測試

**提示：**
「使用兩個體驗建立名為『首頁主圖影像測試』的A/B測試：『Control』顯示目前的主圖，而『Variant』顯示全新夏季主題的主圖影像。 定位首頁mbox。」

AI助理使用`create_ab_activity`工具，以描述的設定建立活動。 此工具會傳回新活動的ID並確認已建立的體驗。

+++

+++檢查活動的效能

**提示：**
「顯示過去30天我的『結帳流程最佳化』活動的效能量度。」

AI助理會根據活動型別使用`get_ab_performance_report`或`get_xt_performance_report`來擷取指定時間範圍的轉換率、訪客計數和其他量度。

+++

+++管理優惠方案

**提示：**
「使用『所有夏季專案20%折扣』的促銷橫幅，建立名為『夏季促銷橫幅』的HTML優惠。」

AI助理使用`create_target_offer`工具建立具有指定HTML內容的選件，並傳回含有新選件ID的確認。

+++

+++建立對象

**提示：**
「建立名為『來自加州的行動訪客』的受眾，鎖定位於加州的行動裝置上的使用者。」

AI助理使用`create_target_audience`工具搭配從描述衍生的鎖定目標規則。

+++

+++產生QA預覽連結

**提示：**
「產生活動12345動的預覽URL，以便測試每個體驗。」

AI助理會使用`preview_activity`工具產生可點選的URL，略過對象鎖定目標，因此每個體驗都可以在瀏覽器中直接檢視。

+++

+++建立體驗鎖定目標活動

**提示：**
「建立稱為『地理Personalization』的體驗鎖定目標活動，對來自不同地區的訪客顯示不同的主圖橫幅。」

AI助理使用`create_xt_activity`來建置活動，其對象型體驗對應會依循所說明的區域。

+++

+++排程活動

**提示：**
「更新活動12345程表，使其從5月1日開始，到5月31日結束。」

AI助理使用`update_activity_schedule`工具將新的開始和結束日期套用至活動。

+++

## 相關資源 {#mcp-use-cases-related}

* [概觀](target-mcp.md)
* [開始使用](target-mcp-get-started.md)
* [MCP伺服器工具參考](target-mcp-tools-reference.md)
* [模型內容通訊協定檔案](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target]管理員API參考](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-use-cases.md}}

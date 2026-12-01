---
solution: Target
product: target
title: Adobe Target MCP伺服器概述
description: 瞭解Adobe Target MCP伺服器是什麼、其功用以及如何將Target連線至AI助理。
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
source-wordcount: '1057'
ht-degree: 0%
---
# [!DNL Adobe Target] MCP伺服器 {#target-mcp}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Adobe Target] MCP伺服器是什麼、它有什麼功能，以及它如何將[!DNL Target]連線到AI小幫手。

>[!ENDSHADEBOX]

[!DNL Adobe Target] MCP整合可讓AI助理直接存取A/B測試和個人化活動，以檢查、分析和管理它們。 [!DNL Target]的實驗和個人化資料可透過簡單語言的工作流程取得：稽核實驗組合、檢閱效能報表、探索對象和選件、建立活動及進行更新，而不需導覽UI或撰寫API呼叫。

>[!AVAILABILITY]
>
>**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**&#x200B;和&#x200B;**ChatGPT**&#x200B;目前支援[!DNL Adobe Target] MCP伺服器。 未來版本將新增對其他MCP相容應用程式的支援。

## 什麼是模型內容通訊協定？ {#mcp-overview}

行銷和最佳化團隊的日常工作越來越仰賴聊天式應用程式和開發人員工具，例如Anthropic Claude、OpenAI ChatGPT、Cursor和Microsoft Copilot Studio。 這些應用程式支援&#x200B;**模型內容通訊協定(MCP)**，這是開放標準，可讓應用程式以統一的方式將後端工具公開給大型語言模型(LLM)。

[!DNL Adobe Target]提供MCP伺服器，讓任何MCP相容應用程式都可以使用實驗與個人化作業。 [!DNL Adobe Target]充當決策和執行層，而AI助理會處理推理和解釋。 然後，團隊無需導覽數個產品熒幕或針對[!DNL Adobe Target] REST API撰寫查詢，即可獲得最佳化前瞻分析。

>[!IMPORTANT]
>
>模型內容通訊協定(MCP)是一種新興的開放原始碼標準，可能會帶來安全性或可靠性風險。 Adobe MCP伺服器整合和相關檔案係依「現況」提供，不提供任何形式的保證。
>
>將MCP使用者端或伺服器連線至Adobe產品是客戶選擇的組態，客戶需負責評估任何MCP整合的安全性和適用性。 Adobe對於因設定錯誤、誤用MCP、協力廠商實作中的漏洞，或透過啟用MCP的工作流程執行的意外動作所引起的問題，概不負責。
>
>為了降低風險，Adobe鼓勵您在有效使用之前在沙箱環境中測試整合，並在確認或依賴之前，仔細檢閱及驗證所有MCP啟動的動作和回應。

## 主要功能 {#mcp-capabilities}

[!DNL Adobe Target] MCP伺服器提供活動、對象、選件及實作組態的讀寫存取權。 整合支援下列工作：

* **檢查並稽核實驗**：取得任何活動的狀態、效能、變更記錄和QA預覽連結，而不需導覽UI。
* **分析結果**：擷取A/B、XT、AP和自動鎖定目標活動的效能、收入和A4T報表。
* **探索活動**：列出、檢查及分析A/B和XT活動。
* **建立和更新活動**：建立A/B和體驗鎖定目標活動、更新設定、管理流量分割、新增或移除變體，以及控制活動狀態（啟用、暫停、停用）。
* **探索及管理對象和選件**：清單、檢查、建立和更新對象、HTML選件和JSON選件。
* **管理Recommendations**：列出、檢查、建立及更新條件、集合、設計、促銷活動及排除專案，並搜尋產品目錄。 這需要[!DNL Target Premium]權益。
* **稽核實作**：檢閱at.js設定、回應Token和每個實體的修訂歷史記錄。

[!DNL Adobe Target] MCP伺服器會公開11個類別中的62種工具，從活動建立和報告，到對象管理、QA預覽和Recommendations設定。 如需完整的引數參考，請參閱[MCP伺服器工具參考](target-mcp-tools-reference.md)。

如需使用[!DNL Adobe Target] MCP伺服器的工作範例，包括逐步提示逐步說明，請參閱[使用案例和逐步說明](target-mcp-use-cases.md)。

若要將[!DNL Adobe Target] MCP伺服器連線到AI小幫手，包括先決條件、使用者端特定組態和疑難排解，請參閱[開始使用](target-mcp-get-started.md)。

## 常見問題集 {#mcp-faq}

+++支援哪些MCP使用者端？

[!DNL Adobe Target] MCP伺服器目前可用於&#x200B;**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**&#x200B;和&#x200B;**ChatGPT**。 未來版本可能會新增對其他MCP相容應用程式的支援。
+++

+++哪些[!DNL Adobe Target]物件可透過MCP使用？

MCP伺服器可讓您存取活動(A/B、XT、AP)、對象、選件、屬性、mbox、回應Token、at.js設定、A4T報表、實體的修訂歷史記錄，以及Recommendations設定（條件、集合、設計、促銷活動、排除和目錄搜尋）。 其62種工具涵蓋讀取和寫入作業。 Recommendations工具需要[!DNL Target Premium]權益，且無法用於其他帳戶。
+++

+++MCP伺服器可以建立或修改活動嗎？

是. MCP伺服器支援寫入操作，包括建立A/B和體驗鎖定目標活動、更新活動設定、管理流量分割、新增或移除變體，以及啟用、暫停和停用活動。 寫入操作需要編輯器角色或更高角色，而啟用和停用需要核准者角色。
+++

+++使用MCP伺服器是否需要開發人員存取權？

無. MCP伺服器是專為行銷和技術人員所設計。 行銷人員透過任何受支援MCP使用者端中的自然語言提示與其互動，而開發人員可在克勞德程式碼或游標等工具中使用它。
+++

+++[!DNL Adobe Target]資料是否傳送至MCP使用者端提供者？

提交提示時，MCP使用者端可能會將相關內容（包括MCP伺服器傳回的[!DNL Adobe Target]資料）傳送至其模型以進行處理。 在連線到生產資料之前，請檢閱MCP使用者端提供者的隱私權和資料處理原則。 Adobe的資料處理受[Adobe隱私權原則](https://www.adobe.com/tw/privacy.html)和[資料保護條款](https://www.adobe.com/go/dpt-ww)所規範。
+++

+++寫入操作是否會對已上線的活動造成非預期的變更？

寫入工具包括安全註解和確認閘道，因此除非使用者明確確認，否則不會執行任何狀態變更動作。 Adobe建議您在生產中使用寫入工具之前，先在沙箱環境中測試整合，並在確認之前，仔細檢閱所有MCP啟動的動作。
+++

+++[!DNL Adobe Target]需要哪些許可權？

**觀察者**&#x200B;角色或更高版本授與所有唯讀工具的存取權。 寫入工具（建立、更新）需要&#x200B;**編輯器**&#x200B;角色或更新的版本。 狀態變更工具（啟用、停用）需要&#x200B;**核准者**&#x200B;角色。 若對目前的存取層級有任何疑問，請連絡[!DNL Adobe Target]管理員。
+++

+++MCP伺服器可以在數個Target組織或屬性間運作嗎？

MCP伺服器會將作業限制在與已驗證Adobe IMS憑證關聯的組織。 `list_target_properties`工具可存取該組織內的數個屬性，因此會列出這些屬性，並可依屬性篩選下列請求。
+++

## 相關資源 {#mcp-related}

* [開始使用](target-mcp-get-started.md)
* [使用案例和逐步說明](target-mcp-use-cases.md)
* [MCP伺服器工具參考](target-mcp-tools-reference.md)
* [模型內容通訊協定檔案](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target]管理員API參考](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [游標檔案](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}

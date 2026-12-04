---
keywords: Analytics 追蹤伺服器;A4T;analytics 區段;報表套裝;不正確資料;孤立;sdid;VisitorAPI.js;mboxMCSDID;虛設;未指定
description: 探索客戶將Analytics用於[!DNL Target] (A4T)時經常遇到的問題。
title: 針對 Analytics 和 [!DNL Target] 整合 (A4T) 進行疑難排解
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: c04999d0bbdbac0ce3d84af43bf39c591aa757e4
workflow-type: tm+mt
source-wordcount: '1011'
ht-degree: 23%
---
# 針對 Analytics 和 [!DNL Target] 整合 (A4T) 進行疑難排解 {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何解決使用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源時發生的常見問題。

>[!ENDSHADEBOX]

此頁面說明A4T遇到的常見問題，以及針對每個問題執行的原因或檢查。 以下每個問題都以簡短答案開頭。 展開問題以取得詳細資料。


+++ Analytics中的活動會列為「未指定」

**分類未完成、報表套裝尚未有點選，或分類呼叫失敗。**

導致資料顯示為「未指定」有幾個原因：

* [!DNL Target]中的分類尚未完全處理。 分類通常需要在首次儲存後的24到72小時內完成。
* 報表套裝不含任何資料，但[!DNL Target]已嘗試將點選分類。 [!DNL Target] 要直到第一次點閱發生時才能夠分類。 確保報表套裝已至少有一次點閱。
* 從 [!DNL Target] 至 [!DNL Analytics] 的分類呼叫失敗。 [請聯絡客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)以取得協助。

如果「未指定」列依&#x200B;**[!UICONTROL Analytics for Target]**&#x200B;維度劃分，且未列出任何活動ID，所有專案都會正確分類。 如果列出活動ID，則會顯示分類問題。

>[!NOTE]
>
>資料有時在報表中正確顯示，但接著回覆成「未指定」，因為新增的活動尚未完成分類。 分類通常需要在首次儲存後的24到72小時內完成。
>
>列為「未指定」時不會遺失任何資料。 分類執行之後，資料會適當地指派給適當的活動或體驗。

+++

+++ A4T活動報表中有許多事件的「未指定」列

**此為未特定於[!DNL Target]的量度所預期。**

根據用來顯示資料的量度，報表中可以顯示&#x200B;**[!UICONTROL 未指定]**&#x200B;事件列。

一般而言，在報表中選取不是[!DNL Target]專屬的通用量度時（例如，**[!UICONTROL 頁面檢視次數]**、**[!UICONTROL 造訪次數]**&#x200B;或&#x200B;**[!UICONTROL 不重複訪客]**），就會顯示此列。 在此情況下，**[!UICONTROL 未指定]**&#x200B;列會包含所有未與[!DNL Target]活動相關聯的頁面檢視、造訪和不重複訪客。

該列沒有[!DNL Target]相關的資訊（例如，沒有訪客、造訪次數或曝光數）。 如需詳細資訊，請參閱報告[&#128279;](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=zh-Hant)中的「未指定」、「無」、「其他」和「未知」。

在報表中選取[!DNL Target]特定量度時，**[!UICONTROL 未指定]**&#x200B;列不會顯示。 避免報表中出現該列的唯一方法是在從該頁面傳送的每個要求上設定[!DNL Target]呼叫，這既不常見，也非必要。

+++

+++ 預估收入成長量度未顯示正確資料

**提升度和可信度僅在[!DNL Target]報告中可用。**

[!DNL Analytics]中沒有提升度和信賴度詳細資料。 但是，它們可以在[!DNL Target]報表中使用。

+++

+++ 活動未出現在Analytics報表中

**必須指定[!DNL Analytics]追蹤伺服器。**

A4T活動需要指定[!DNL Analytics]追蹤伺服器。 請參閱[使用Analytics追蹤伺服器](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server)以確定追蹤伺服器設定正確。

>[!NOTE]
>
>使用at.js 0.9.1版（或更新版本）建立活動時，不需要指定追蹤伺服器。 at.js程式庫會自動傳送追蹤伺服器值給[!DNL Target]，因此&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上的&#x200B;**[!UICONTROL 追蹤伺服器]**&#x200B;欄位可以在活動建立期間保留空白。

+++

+++ Analytics區段未出現在Target中

**檢查許可權以及對[!DNL Analytics]和[!DNL Target]的存取權。**

建立A4T活動之前，請確定您具備下列許可權：

* [!DNL Adobe Analytics]中Web服務存取群組的成員資格，以便能夠使用[!DNL Analytics]做為[!DNL Target]的報告來源。
* 一或多個可存取[!DNL Analytics]和[!DNL Target]的[!DNL Experience Cloud]群組的成員資格。
* [!DNL Analytics]和[!DNL Target]會出現在左側導覽的「行銷應用程式」區段中。

如需詳細資訊，請參閱[A4T的許可權](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)。

+++

+++ 跳出率、跳出率和退出量度在報表中會顯示為正數

**這是已知問題。 提升度的顯示方式就像量度是正數一樣。**

這些在報表中顯示為正值的量度為已知問題。

雖然這些量度是負值，但提升度在[!DNL Target]報表中會顯示為正值。 例如，即使目標是使用較低的跳出率，但會顯示較高的跳出率為具有最高提升度的獲勝者。 根據報告進行決策時，請注意這些和類似的量度，以及是偏好增加還是減少。

+++

+++ 必要的報表套裝未顯示

**僅列出為A4T設定的報表套裝。**

在 [!DNL Target Standard/Premium] 中出現的報表套裝清單，就是已設定 [!DNL Analytics] 當作 [!DNL Target] (A4T) 的報告來源的報表套裝清單。 並非每個可用報告套裝都一定會列出。

使用多個報表來源時，在[!DNL Target]中設定的預設報表來源中也必須有報表套裝。 如果報表套裝不在預設報表來源中，則不會顯示報表套裝。

如果報表套裝仍未列出，請連絡[客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)以啟用它。

+++

+++ 報表中的資料比預期少

**在[!DNL Target]和[!DNL Analytics]呼叫中，補充資料識別碼必須相符。**

檢閱實作，尤其是訪客有資格使用體驗的頁面，並確定[!DNL Target]和[!DNL Analytics]呼叫中的補充資料ID相符。

* **at.js 1.x**：在 [!DNL Target] 呼叫中，補充 ID 包含在 `mboxMCSDID` 參數中。 在 [!DNL Analytics] 呼叫中，補充 ID 包含在 `sdid` 參數中。
* **at.js 2.x**：在 [!DNL Target] 呼叫中，HTTP 標頭中會傳回補充 ID 當作 `experienceCloud.analytics.supplementalDataId` 的值。 在 [!DNL Analytics] 呼叫中，補充 ID 包含在 `sdid` 參數中。

使用[!DNL Adobe Experience Platform Debugger]最容易檢查補充識別碼。 如果未安裝除錯程式，請參閱[Adobe Experience Platform Debugger簡介](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=zh-Hant)。

![Debugger](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

如果 [!DNL Target] 呼叫中沒有補充資料 ID，請確認 [!DNL VisitorAPI.js] 檔案是在 [!DNL at.js] 之前載入。 如果 [!DNL Analytics] 呼叫中沒有補充 ID，請確認 [!DNL Target] 呼叫在 [!DNL Analytics] 呼叫之前執行。

如需詳細資訊，請參閱 [Analytics for Target 實作](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation)，或聯絡[客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}

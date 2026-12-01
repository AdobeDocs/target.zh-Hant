---
keywords: analytics追蹤伺服器；A4T；Adobe Experience Cloud Debugger；Adobe Experience Platform Debugger；報表來源；開發人員工具
description: 瞭解如何為使用Analytics for [!DNL Target] (A4T)與舊版at.js的活動指定Analytics追蹤伺服器。
title: 使用 Analytics 追蹤伺服器
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# 使用[!DNL Analytics]追蹤伺服器 {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解何時必須為A4T活動指定[!DNL Analytics]追蹤伺服器、如何識別該伺服器，以及在何處輸入伺服器。

>[!ENDSHADEBOX]

使用[!DNL Adobe Analytics] for [!DNL Adobe Target] (A4T)搭配舊版at.js的活動需要[!DNL Analytics]追蹤伺服器。 為確保來自[!DNL Target]的資料進入[!DNL Analytics]中的正確位置，A4T要求在所有從[!DNL Target]呼叫Modstats時傳送[!DNL Analytics]追蹤伺服器。 對於使用多個追蹤伺服器的實作，請使用瀏覽器的[!DNL Adobe Experience Platform Debugger]或開發人員工具來決定活動的正確追蹤伺服器。

>[!NOTE]
>
>使用at.js 0.9.1版（或更新版本）建立活動時，不需要指定追蹤伺服器。 at.js程式庫會自動傳送追蹤伺服器值給[!DNL Target]，因此&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上的&#x200B;**[!UICONTROL 追蹤伺服器]**&#x200B;欄位可以在活動建立期間保留空白。

[!DNL Target]團隊同時支援at.js 1.*x*&#x200B;和at.js 2.*x*。 升級至任一主要版本的at.js最新更新，以確保支援的版本正在執行中。 如需詳細資訊，請參閱[&#x200B; at.js 版本詳細資訊](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}。

## 追蹤伺服器型別 {#tracking-server-types}

要求的主機名稱可識別追蹤伺服器。 下表說明追蹤伺服器的型別。

| 類型 | 如何辨識它 | 範例 |
|---|---|---|
| 第一方追蹤伺服器 | 要求的主機名稱符合頁面的網域。 | 在`adobe.com`上，`adobe.com`是第一方追蹤伺服器。 |
| 協力廠商追蹤伺服器 | 主機名稱通常是`[company].sc.omtrdc.net`，其中公司是公司的名稱，且一律以`sc.omtrdc.net`結尾。 | `[company].sc.omtrdc.net` |
| CNAME實施 | CNAME第一方追蹤伺服器。 | https （安全）要求的`sstats.adobe.com`。 http （不安全）頁面的`stats.adobe.com`。 |

## 尋找追蹤伺服器 {#find-tracking-server}

在傳送活動的頁面上檢視追蹤伺服器，以確保選取正確的追蹤伺服器。 也可以為每個帳戶指定預設追蹤伺服器。 請連絡客戶服務來指定或修改預設值。

### 使用除錯程式 {#use-debugger}

1. 從建立活動的頁面，開啟[!DNL Adobe Experience Platform Debugger]。

   如果未安裝除錯程式，請參閱[Adobe Experience Platform Debugger概觀](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=zh-Hant)。

1. 按一下左側導覽功能表中的&#x200B;**[!UICONTROL Analytics]**。 在Debugger的&#x200B;**[!UICONTROL 主機名稱]**&#x200B;區段中找到[!DNL Analytics]追蹤伺服器。

   ![Screen_DebuggerTrackServ影像](assets/Screen_DebuggerTrackServ.png)

### 使用瀏覽器開發人員工具 {#use-developer-tools}

1. 從建立活動的頁面，開啟瀏覽器的開發人員工具。 在Google Chrome中，按一下右上角的三個垂直點> **更多工具** > **開發人員工具**。

   ![Chrome開發人員工具](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. 按一下「**[!UICONTROL 網路]**」標籤。

1. 篩選`/ss,`以顯示[!DNL Analytics]個請求。 追蹤伺服器是要求的主機名稱。

   ![使用/ss search的Chrome開發人員工具](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## 輸入追蹤伺服器 {#enter-tracking-server}

識別追蹤伺服器後，請在活動的設定中輸入。

1. 複製欄位的整個內容。

1. 在活動的&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面的&#x200B;**[!UICONTROL 報告設定]**&#x200B;區段中，將追蹤伺服器資訊貼到&#x200B;**[!UICONTROL 追蹤伺服器]**&#x200B;欄位中。

   >[!NOTE]
   >
   >Select **[!UICONTROL Analytics]**&#x200B;作為活動的&#x200B;**[!UICONTROL 報告Source]**，以便&#x200B;**[!UICONTROL 追蹤伺服器]**&#x200B;欄位可用。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}

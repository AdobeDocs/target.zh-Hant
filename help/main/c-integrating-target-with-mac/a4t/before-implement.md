---
keywords: 推薦
description: 瞭解Analytics for [!DNL Target] (A4T)的實作需求，以及在實作此整合之前需要考量的事項。
title: 使用at.js實作A4T之前
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '924'
ht-degree: 8%
---
# 使用at.js實作Analytics for Target (A4T)之前 {#before-implement-a4t}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解使用at.js實作[!DNL Analytics for Target] (A4T)之前，需要檢閱的程式庫版本、布建步驟和資料收集變更。

>[!ENDSHADEBOX]

啟用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源會變更資料收集程式的幾個方面。 檢閱下列章節有助於決定是否使用整合，以及評估其對報表程式的影響。

>[!NOTE]
>
>本頁僅適用於at.js實作。 如需有關使用[!DNL Adobe Experience Platform Web SDK]實作&#x200B;**[!UICONTROL Analytics for Target]** (A4T)的資訊，請參閱Experience Platform Web SDK[&#128279;](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html?lang=zh-Hant){target=_blank}中的Adobe Analytics for Target (A4T)登入。

## 實作需求 {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

A4T整合需要下列程式庫版本或更新版本。 所需版本視重新導向選件是否搭配A4T使用而定，而列則依照作業順序排列。

| 庫 | 沒有重新導向選件 | 使用重新導向選件 |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] (visitorAPI.js) | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] (at.js) | 0.9.1 | 1.6.2 |
| Adobe Analytics (appMeasurement.js) | 1.7.0 | 2.1 |

at.js 1.8.0+ 和 at.js 2.x+ 不再搭配使用 2.5.0 之前的訪客 API 版本以傳遞 Adobe Audience Manager (AAM) 參數。

>[!NOTE]
>
>列出的版本為實作A4T所需的&#x200B;**最少**&#x200B;個at.js版本。 [!DNL Target]團隊只會維護兩個版本的[!DNL at.js]：最新版本和次新版本。 視需要升級[!DNL at.js]以執行支援的版本。 如需每個版本的詳細資訊，請參閱[at.js版本詳細資料](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}。

在[Analytics for Target實作](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)中可以使用程式庫的下載和部署指示。 如需使用[!DNL Platform Web SDK]實作A4T的相關資訊，請參閱[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hant){target=_blank}。

## 佈建 {#provisioning}

選取[!DNL Analytics]作為報表來源時，會在新活動上啟用整合。 進行此頁面上所述的實作變更後，現有的活動不受影響。

將[!DNL Analytics]設定為[!DNL Target]的報告來源包括數個實作步驟，然後是布建步驟。 建議您在實作前先閱讀整個程式。 完成步驟後，為帳戶啟用整合後，[!DNL Analytics]即可作為報表來源。

>[!IMPORTANT]
>
>必須先布建帳戶以進行整合，才能使用A4T。 若要請求布建，請使用[Marketing Cloud整合布建表單](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}。 佈建程序最多可能需要五個工作天。

### 共用對象 {#shared-audiences}

布建表單包含&#x200B;**[!UICONTROL 共用對象]**&#x200B;選項，位於「**[!UICONTROL 您請求布建哪些功能]**？」下。 填寫表單前請先注意下列資訊。

![要求表單](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

請求&#x200B;**[!UICONTROL 共用對象]**&#x200B;可讓&#x200B;**[!UICONTROL Target]**&#x200B;和&#x200B;**[!UICONTROL Adobe Audience Manager]** (AAM)共用資訊，在此案例中是對象。

>[!IMPORTANT]
>
>**[!UICONTROL Target]**&#x200B;與AAM之間的整合需要額外付費。 AAM中的每個&#x200B;**[!UICONTROL Target]**&#x200B;呼叫都要計費。

## 資料收集變更 {#data-collection-changes}

以下章節說明整合如何影響訪客身分識別、[!DNL Analytics]資料的延遲以及A4T所依賴的補充ID。

### 訪客 ID 服務 {#visitor-id-service}

[!DNL Visitor ID service]會建立跨[!DNL Adobe Experience Cloud]的共用[!DNL Visitor ID]。 它不會取代[!DNL Target] mboxPC ID或[!DNL Audience Manager] UUID，但會取代[!DNL Analytics]識別新訪客的方式。 正確設定服務後，也會以舊[!DNL Analytics] ID識別回訪的[!DNL Analytics]訪客。 此外，[!DNL Target] mboxPCid會維持不變，所以升級至[!DNL Visitor ID service]時不會遺失[!DNL Target]個訪客設定檔資料。

[!DNL Visitor ID service]必須在[!DNL Analytics]和[!DNL Target]頁面代碼之前執行。 請確定`VisitorAPI.js`出現在所有其他[!DNL Experience Cloud]解決方案的標籤上方。

### 延遲性 {#section_9489BE6FD21641A4844E591711E3F813}

啟用整合後，[!DNL Analytics]延遲會額外增加5至10分鐘。 增加可讓來自[!DNL Analytics]和[!DNL Target]的資料儲存在相同的點選上，因此可以依頁面和網站區段劃分活動。

此增加會反映在所有[!DNL Analytics]服務和工具中（包括即時資料流和即時報表），並適用於下列情況：

* 對於即時資料流、即時報表和API請求，以及流量變數的目前資料，只有具有補充資料ID的點選會延遲。
* 如需轉換量度、最終完成的資料和資料摘要的目前資料，所有點選都會額外延遲5至7分鐘。

即使未完全實作整合，延遲增加也會在[!DNL Experience Cloud]訪客ID服務實作後開始。

### 補充 ID {#section_2C1F745A2B7D41FE9E30915539226E3A}

為了讓A4T正常運作，A4T活動用來傳遞內容或記錄目標量度的每個[!DNL Target]呼叫都必須有共用補充ID的對應[!DNL Analytics]點選。

同時包含來自[!DNL Analytics]和[!DNL Target]之資料的點選具有補充資料ID。 此ID會顯示在[Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html?lang=zh-Hant)中，做為`sdid`引數，例如`sdid=2F3C18E511F618CC-45F83E994AEE93A0`。 ID會在符合下列條件時產生：

* 訪客ID服務已實作。

當[疑難排解](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)時，請確認[!DNL Analytics]點選上有補充ID。

## 使用者端分析記錄 {#client-side}

當at.js、[!DNL Experience Cloud Visitor ID Service]和appMeasurement.js位於頁面上時，只要頁面中包含正確的補充ID，[!DNL Analytics]和[!DNL Target]就會在後端正確地拼接事件，以用於報告和分析目的。 A4T不需要進行其他作業即可正常運作。

在某些情況下，可能需要更好地控制將與[!DNL Target]相關的分析資料傳送到[!DNL Analytics]的時間和方式。 例如，內部分析工具可用於內部用途，而資料也必須透過該工具傳送至[!DNL Analytics]，以便組織的其他成員可以繼續使用[!DNL Analytics]作為視覺報表來源。 如需詳細資訊，請參閱在at.js的[實作步驟](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277)中參照所有網頁上at.js的步驟。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}

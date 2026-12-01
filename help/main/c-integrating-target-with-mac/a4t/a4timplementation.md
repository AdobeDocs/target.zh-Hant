---
keywords: A4T；Adobe Analytics；Analytics型活動；Analytics報表套裝；報表套裝；Analytics Target整合；設定報表套裝；at.js；atjs；adobe experience platform web sdk；aep web sdk；platform web sdk
description: 瞭解在Adobe [!DNL Target]和Adobe Analytics中為[!DNL Target] (A4T)實作Analytics所需的步驟。
title: Analytics for [!DNL Target]實作
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 4%
---
# Analytics for [!DNL Target]實作 {#a4t-implementation}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解使用[!DNL Adobe Experience Platform Web SDK]或at.js實作[!DNL Analytics for Target] (A4T)的步驟。

>[!ENDSHADEBOX]

將[!DNL Adobe Analytics]實作為[!DNL Adobe Target] (A4T)的報告來源需要幾個步驟。 步驟取決於A4T是使用[[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=zh-Hant)實作，還是使用at.js。

## ![Adobe Experience Platform Web SDK badge](/help/main/assets/platform.png)適用於Adobe Experience Platform Web SDK的實作步驟 {#platform}

下列步驟會將整合部署至使用Platform Web SDK的網站。

1. 要求布建[!DNL Analytics]和[!DNL Target]。 必須在實作A4T之前布建帳戶。 [使用此表單來要求布建](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}。

1. 設定使用者許可權。 必須符合使用者帳戶需求，才能在[!DNL Target]中建立基於[!DNL Analytics]的活動。 請參閱[使用者權限需求](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)。

1. 使用邊緣設定工具在[!DNL Adobe Experience Platform]中建立Edge設定。 如需設定，請參閱[建立和設定資料串流](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=zh-Hant)。

1. 在網站頁面上[安裝](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=zh-Hant)及[設定](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=zh-Hant)平台網頁SDK。 SDK提供[!DNL Target]個體驗，並套用[!DNL Analytics]以用於追蹤和分析。

1. 啟用報表選項。 在[!DNL Target] UI中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 報表]**，然後選擇每個活動的&#x200B;**[!UICONTROL Select]**&#x200B;或&#x200B;**[!UICONTROL Adobe Analytics]**。

   * 每個活動&#x200B;**[!UICONTROL Select]**&#x200B;允許在建立每個活動時在[!DNL Target]和[!DNL Analytics]之間進行選擇。
   * **[!UICONTROL Adobe Analytics]**&#x200B;已將[!DNL Analytics]設定為所有已建立活動的報表來源。

## ![at.js badge](/help/main/assets/atjs.png)針對at.js的實作步驟 {#section_73961BAD5BB4430A95E073DE5C026277}

下列步驟會將整合部署至使用at.js的網站。 必要的程式庫版本列在[實作需求](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A)中。

1. 要求布建[!DNL Analytics]和[!DNL Target]。 將[!DNL Analytics]實作為[!DNL Target]的報告來源之後，必須布建帳戶。 [使用此表單來要求布建](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}。

1. 設定使用者許可權。 必須符合使用者帳戶需求，才能在[!DNL Target]中建立[!DNL Analytics]型活動。 請參閱[使用者權限需求](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)。

1. 實作Experience Cloud訪客ID服務，該服務可識別[!DNL Adobe Experience Cloud]解決方案中的使用者。 實作或移轉至必要的Experience Cloud訪客ID版本。

   如需設定指示，請參閱&#x200B;*Experience Cloud訪客ID服務*&#x200B;檔案中的[實作Experience Cloud ID服務（適用於Target）](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=zh-Hant)。

1. 更新 AppMeasurement for JavaScript 或 s_code。 實作或移轉至必要的appMeasurement.js版本。

   如需新的實作，請參閱&#x200B;*JavaScript實作指南*&#x200B;中的[Analytics實作概觀](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=zh-Hant)。 如需移轉，請參閱同一指南中的[移轉至JavaScript的AppMeasurement](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=zh-Hant)。

1. 下載並更新at.js。 使用生產帳戶實作或移轉至必要的at.js版本。 不需要在程式碼中進行修改。

1. 託管at.js。 如果先前已部署at.js，請以更新版本取代現有檔案。 否則，請連同訪客ID服務以及JavaScript檔案的AppMeasurement一起託管檔案。 這些檔案必須裝載於網站所有頁面都能存取的網頁伺服器上。 下一步需要這些檔案的路徑。

1. 在所有網頁上參照at.js。 將at.js加到VisitorAPI.js之下，請在每個頁面的標籤中新增下列這行程式碼：

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   VisitorAPI.js必須在at.js之前載入。 更新現有的at.js檔案時，請驗證載入順序。

   根據預設，從頁面傳遞的SDID會在後端自動將[!DNL Target]和[!DNL Analytics]要求拼接在一起。 也可以控制與[!DNL Target]相關的分析資料傳送至[!DNL Analytics]進行報告的方法和時機。 若要選擇退出預設拼接，請使用下列其中一種方法。 2.1以下的at.js版本不支援這些功能。

   +++ 為每個請求傳送裝載（全域設定）

   透過&#x200B;**window.targetGlobalSettings**&#x200B;設定&#x200B;**analyticsLogging = client_side**。

   例如：

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   此設定具有全域效果： at.js發出的每個呼叫都會在[!DNL Target]要求中傳送&#x200B;**analyticsLogging： &quot;client_side&quot;**，而且會為所有要求傳回分析裝載。 傳回的承載格式如下：

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   然後可透過[資料插入API](https://helpx.adobe.com/tw/analytics/kb/data-insertion-api-post-method-adobe-analytics.html)將裝載轉送至[!DNL Analytics]。 對於自動分配和自動鎖定目標活動，亦必須轉送sessionId。 如需詳細資訊，請參閱&#x200B;*Adobe Target SDK*&#x200B;指南中的[Analytics for Target (A4T)報告](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=zh-Hant){target=_blank}。

   +++

   +++ 傳送單一呼叫的裝載（隨選）

   如果不需要全域設定，且偏好使用更隨需提供的方法，請使用at.js函式[getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html){target=_blank}並傳遞&#x200B;**analyticsLogging： &quot;client_side&quot;**。 只會針對此呼叫傳回分析裝載，且[!DNL Target]後端不會將裝載轉送至[!DNL Analytics]。 使用此方法時，只有在指定裝載時才會傳回裝載，而不是預設為每個at.js [!DNL Target]要求傳回裝載。

   例如：

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   此呼叫會叫用回應，可從中擷取分析裝載。 回應如下所示:

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   然後可透過[資料插入API](https://helpx.adobe.com/tw/analytics/kb/data-insertion-api-post-method-adobe-analytics.html)將裝載轉送至[!DNL Analytics]。

   +++

1. 驗證實作。 更新JavaScript程式庫後，載入頁面以確認[!DNL Target]呼叫中的`mboxMCSDID`引數值符合[!DNL Analytics]頁面檢視呼叫中的`sdid`引數值。 在單頁應用程式(SPA)中，確認比對尤其重要，因為呼叫順序並不一定可預測。

   >[!NOTE]
   >
   >A4T需要這些值的相符專案才能正常運作。

1. （選用）移除先前的整合程式碼。 Adobe建議您移除先前的整合，以簡化實作，也不必解決系統之間的差異。 可移除先前為SC與T&amp;T整合所部署的任何程式碼，包括`mboxLoadSCPlugin`。

1. 啟用報表選項。 在[!DNL Target] UI中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 報表]**，然後選擇每個活動的&#x200B;**[!UICONTROL Select]**&#x200B;或&#x200B;**[!UICONTROL Adobe Analytics]**。

   * 每個活動&#x200B;**[!UICONTROL Select]**&#x200B;允許在建立每個活動時在[!DNL Target]和[!DNL Analytics]之間進行選擇。
   * **[!UICONTROL Adobe Analytics]**&#x200B;已將[!DNL Analytics]設定為所有已建立活動的報表來源。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}

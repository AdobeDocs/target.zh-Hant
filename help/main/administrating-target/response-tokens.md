---
keywords: 回應Token；Token；外掛程式；外掛程式；at.js；回應；平台web sdk；google analytics
description: 瞭解如何在Adobe [!DNL Target]中使用回應Token來輸出特定資訊，以便偵錯並與協力廠商工具整合。
title: 回應 Token
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: d0c1e914-3172-466d-9721-fe0690abd30b
TQID: https://experienceleague.adobe.com/Fm2VW0HmAPjf0ZCDawI-s1nPl3c-wjU-evhq-tSAKqA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1693'
ht-degree: 9%
---
# 回應 Token {#response-tokens}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解回應Token如何將[!DNL Target]資訊輸出至頁面、如何啟用並讀取其值、如何傳送資料至Google Analytics以及如何除錯。

>[!ENDSHADEBOX]

回應Token會自動將[!DNL Adobe Target]的特定資訊輸出至品牌的網頁。 此資訊可包含有關活動、選件、體驗、使用者設定檔、地理資訊等詳細資訊。 這些詳細資料提供額外的回應資料，可和內部或協力廠商工具共用，或用於偵錯。

回應Token可讓您選擇要在[!DNL Target]回應中傳送哪些變數（在索引鍵值配對中）。 變數使用交換器啟用，然後會與[!DNL Target]個回應一併傳送，以供在網路呼叫中驗證。 回應Token也可在&#x200B;**[!UICONTROL 預覽]**&#x200B;模式下運作。

外掛程式和回應Token的主要差異在於，外掛程式會將JavaScript傳送至傳送時執行的頁面，而回應Token會傳送物件，然後事件接聽程式即可讀取該物件並據以執行。 回應Token方法比較安全，而且更容易開發和維護協力廠商整合。

{{permissions-update}}

## 要求 {#requirements}

回應Token適用於[!DNL Platform Web SDK]版本2.6.0或更新版本，以及at.js版本1.1或更新版本。

| 鎖定SDK | 建議的動作 |
|---|---|
| [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hant){target=_blank} | 使用[!DNL Platform Web SDK]版本2.6.0或更新版本。 如需有關下載最新版本的資訊，請參閱[安裝SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=zh-Hant){target=_blank}。 如需每個版本中新功能的詳細資訊，請參閱[發行說明](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=zh-Hant)。 |
| [at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=zh-Hant){target=_blank} | 使用at.js 1.1版或更新版本。 如需有關下載最新版本的資訊，請參閱[下載at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-without-a-tag-manager.html?lang=en){target=_blank}。 如需每個版本中新功能的相關資訊，請參閱[at.js版本詳細資料](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}。<br>建議使用at.js的客戶使用回應Token，而不要使用外掛程式。 mbox.js （現已棄用）中有部分外掛程式所依賴的內部方法，但at.js中卻沒有，雖然可以傳送這些外掛程式，但卻會失敗。 |

## 使用回應Token {#using-response-tokens}

回應Token只有在[!DNL Target]啟動後才會與回應一併傳送，因此其值可在網路呼叫中驗證，並供內部或協力廠商工具使用。

1. 請確定符合下列要求： [!DNL Platform Web SDK]版本2.6.0 （或更新版本）或at.js版本1.1 （或更新版本）。

1. 在[!DNL Target]中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 回應權杖]**。

   s![一般設定區段](assets/response_token_create.png)

1. 啟用所需的回應Token，例如`activity.id`和`offer.id`。

   依預設有下列參數可用:

   <table>
   <thead><tr><th>類型</th><th>參數</th><th>附註</th></tr></thead>
   <tbody>
   <tr><td rowspan="9">內建的輪廓</td><td><code>profile.activeActivities</code></td><td>傳回訪客合格的<code>activityIds</code>陣列。 這會隨著使用者合格而增加。 例如，在包含兩個[!DNL Target]請求（傳送兩個不同的活動）的頁面上，第二個請求會包含兩個活動。</td></tr>
   <tr><td><code>profile.isFirstSession</code></td><td>傳回 "true" 或 "false"。</td></tr>
   <tr><td><code>profile.isNewSession</code></td><td>傳回 "true" 或 "false"。</td></tr>
   <tr><td><code>profile.daysSinceLastVisit</code></td><td>傳回訪客上次造訪後所經過的天數。</td></tr>
   <tr><td><code>profile.tntId</code></td><td>傳回訪客的tntID。</td></tr>
   <tr><td><code>profile.marketingCloudVisitorId</code></td><td>傳回訪客的Experience Cloud訪客ID。</td></tr>
   <tr><td><code>profile.thirdPartyId</code></td><td>傳回訪客的第三方ID。</td></tr>
   <tr><td><code>profile.categoryAffinity</code></td><td>傳回訪客最喜愛的類別。</td></tr>
   <tr><td><code>profile.categoryAffinities</code></td><td>以字串形式傳回訪客前5名類別的陣列。</td></tr>
   <tr><td>活動</td><td><code>activity.name</code><br><code>activity.id</code><br><code>experience.name</code><br><code>experience.id</code><br><code>offer.name</code><br><code>offer.id</code></td><td>目前活動的詳細資料。<br>請注意，優惠引數的值是在體驗層級上評估的。</td></tr>
   <tr><td>地理</td><td><code>geo.country</code><br><code>geo.countryCode</code><br><code>geo.state</code><br><code>geo.city</code><br><code>geo.zip</code><br><code>geo.dma</code><br><code>geo.domainName</code><br><code>geo.ispName</code><br><code>geo.connectionSpeed</code><br><code>geo.mobileCarrier</code></td><td>請參閱<a href="/help/main/c-target/c-audiences/c-target-rules/geo.md">地理</a>，以取得在活動中使用地理鎖定目標的詳細資訊。</td></tr>
   <tr><td rowspan="2">流量分配方法<br> （僅適用於<b>[!UICONTROL 自動鎖定目標]</b>和<b>[!UICONTROL Automated Personalization]</b>活動。）</td><td><code>experience.trafficAllocationId</code></td><td>如果訪客從「控制」流量中收到體驗，則傳回0；如果訪客從「已鎖定目標」流量分佈中收到體驗，則傳回1。</td></tr>
   <tr><td><code>experience.trafficAllocationType</code></td><td>傳回「控制」或「已鎖定目標」。</td></tr>
   </tbody>
   </table>

   使用者輪廓屬性和客戶屬性也顯示在清單中。

   >[!NOTE]
   >
   >含特殊字元的參數不會顯示在清單中。 僅支援英數字元和底線。

1. 如有需要，請新增尚未透過[!DNL Target]要求傳遞且尚未載入[!DNL Target] UI的設定檔引數，以將其用作回應Token。 按一下&#x200B;**[!UICONTROL [新增回應Token]]**，提供Token名稱，然後按一下[啟動]&#x200B;**&#x200B;**。
1. 建立活動。

## 接聽回應並讀取回應Token {#listen}

接聽[!DNL Target]回應和讀取回應Token的程式會視實作使用[!DNL Platform Web SDK]或at.js而有所不同。

### 使用Handle物件類別的![Adobe Experience Platform Web SDK badge](/help/main/assets/platform.png) [!DNL Platform Web SDK] {#platform-web-sdk}

使用Handle物件類別（具有中繼資料物件與資料物件）接聽[!DNL Target]回應並讀取回應Token。

下列回應範例直接將[!DNL Platform Web SDK]自訂事件處理常式新增至HTML頁面。 此表格說明程式碼中使用的物件。

| 物件 | 資訊 |
|---|---|
| 型別 — Personalization.decision | 決定是由[!DNL Target]或Offer Decisioning提供者所做。 |
| DecisionProvider - TGT | TGT-[!DNL Target]。 [!DNL Target]提供回應Token中繼資料和值給頁面。 |
| Meta | 傳遞至頁面的中繼資料。 |
| 資料 | 傳遞給頁面的中繼資料值。 |

```html
<html>

<head>
 ...
 <script src="alloy.js"></script>
 <script>
  {
   "requestId": "4d0a7cfd-952c-408c-b3b8-438edc38250a",
   "handle": [{
    "type": "personalization:decisions",
    "payload": [{
     "id": "....",
     "scope": "__view__",
     "scopeDetails": {
      "decisionProvider": "TGT",
      "activity": {
       "id": "..."
      },
      "experience": {
       "id": "...."
      }
     },
     "items": [{
      "id": "123",
      "schema": "https://ns.adobe.com/personalization/dom-action",
      "meta": {
       "activity.id": "...",
       "activity.name": "...",
       "profile.foo": "...",
       "profile.bar": "..."
      },
      "data": {
       "id": "123",
       "type": "setHtml",
       "selector": "#foo",
       "prehidingSelector": "#foo",
       "content": "<div>Hello world</div>"
      }
     }]
    }]
   }]
  }
  });
 </script>
</head>

<body>
 ...
</body>

</html>
```

### 使用自訂事件的![at.js badge](/help/main/assets/atjs.png) at.js {#atjs-custom-events}

使用[at.js自訂事件](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/atjs-custom-events.html?lang=en){target=_blank}接聽[!DNL Target]回應並讀取回應Token。

下列程式碼範例直接將 [!DNL at.js] 自訂事件處理常式新增至 HTML 頁面:

```html
<html> 
  <head> 
    .... 
    <script src="at.js"></script> 
    <script> 
      document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) { 
        console.log("Request succeeded", e.detail); 
      }); 
    </script> 
  <head> 
  <body> 
  ... 
  </body> 
</html>
```

## 回應Token FAQ {#response-token-faqs}

+++ 啟用或停用回應Token需要哪個角色？

回應權杖只能由具有[!DNL Target] **[!UICONTROL 管理員]**&#x200B;角色的使用者啟用或停用。

+++

+++ 如果我執行[!DNL Platform Web SDK] 2.6.0 （或更舊版本），會發生什麼事？

無法存取回應Token。

+++

+++ 如果我執行at.js 1.0 （或較舊版本），會發生什麼事？

可以看到回應Token，但at.js無法使用。

+++

+++ 我可以同時啟用[!DNL Target Classic]外掛程式和回應Token嗎？

外掛程式和回應Token可同時使用。 不過，外掛程式未來將停止使用。

+++

+++ 回應Token是透過所有[!DNL Target]回應傳遞，還是僅透過[!DNL Target]回應傳遞活動？

回應Token僅能透過傳遞活動的[!DNL Target]個回應來傳遞。

+++

+++ 我的[!DNL Target Classic]外掛程式包含JavaScript。 如何使用回應Token來復寫其功能？

移轉至回應Token時，此型別的JavaScript必須保留在程式碼基底或標籤管理解決方案中。 程式碼可透過[!DNL Platform Web SDK]或[!DNL at.js]個自訂事件觸發，將回應Token值傳遞至JavaScript函式。

+++

+++ 為什麼我的設定檔或客戶屬性引數未顯示在回應Token清單中？

[!DNL Target]通常會每15分鐘重新整理一次引數。 重新整理取決於使用者的動作，只有在檢視回應Token頁面時才會重新整理資料。 當引數未顯示在回應權杖清單中時，[!DNL Target]尚未重新整理資料。

當引數包含英數字元和底線以外的字元時，也不會出現在清單中。 目前僅支援英數和底線字元。

+++

+++ 如果回應Token使用已刪除的設定檔指令碼或設定檔引數，仍會傳遞內容嗎？

回應 Token 會從使用者設定檔中擷取資訊，然後傳送該資訊。 刪除設定檔指令碼或引數不會從使用者設定檔中移除資訊，這些設定檔中仍會有與設定檔指令碼對應的資料。 回應Token會繼續傳遞內容。 對於沒有將該資訊儲存在其設定檔中的使用者，或新訪客，由於資料不存在於其設定檔中，因此不會傳送Token。

[!DNL Target]不會自動關閉權杖。 當刪除設定檔指令碼且應該不再傳送Token時，請將Token切換為關閉。

+++

+++ 我已重新命名我的設定檔指令碼。 為何使用該指令碼的Token仍以舊名稱啟用？

如上一個答案所述，回應Token適用於為使用者儲存的設定檔資訊。 即使重新命名個人資料指令碼，造訪過網站的使用者也會將舊的個人資料指令碼值儲存在其個人資料中，而Token會繼續擷取該舊值。 若要以新名稱傳送內容，請關閉上一個權杖，然後開啟新權杖。

+++

+++ 何時會從清單中移除已變更的屬性？

[!DNL Target]會定期重新整理屬性，而所有未切換的屬性會在下次重新整理時移除。 不過，已切換且已移除的屬性會保留在屬性清單中，直到切換完為止。 例如，當做權杖使用之後移除的設定檔指令碼會保留在清單中，直到權杖切換為關閉為止。 刪除或重新命名時，[!DNL Target]只會從清單中移除已切換的屬性。

+++

## 傳送資料至Google Analytics {#google-analytics}

以下章節說明如何將[!DNL Target]資料傳送至Google Analytics 4。 回應Token傳送的資料也可傳送至其他協力廠商整合。

### ![AEP badge](/help/main/assets/platform.png)透過Platform Web SDK傳送資料至Google Analytics {#ga-platform-web-sdk}

將下列程式碼新增至Google Analytics頁面，即可透過[!DNL Platform Web SDK] 2.6.0版（或更新版本）將資料傳送至HTML。

>[!NOTE]
>
>請確定回應Token機碼值組位於`alloy("sendEvent"`物件下。

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>
<script type="text/javascript">
    alloy("sendEvent", {
 
 
    })
    .then(({ renderedPropositions, nonRenderedPropositions }) => {
        // concatenate all the propositions
        const propositions = [...renderedPropositions, ...nonRenderedPropositions];
        // extractResponseTokens() extract the meta from item -> meta
        const tokens = extractResponseTokens(propositions);
        const activityNames = [];
        const experienceNames = [];
        const uniqueTokens = distinct(tokens);
    
    
        uniqueTokens.forEach(token => {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });
 
        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });
</script>
```

### ![at.js badge](/help/main/assets/atjs.png)透過at.js傳送資料給Google Analytics {#ga-atjs}

將下列程式碼新增至Google Analytics頁面，即可透過at.js將資料傳送至HTML：

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>

<script type="text/javascript">
    document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) {
        var tokens = e.detail.responseTokens;

        if (isEmpty(tokens)) {
            return;
        }

        var activityNames = [];
        var experienceNames = [];
        var uniqueTokens = distinct(tokens);

        uniqueTokens.forEach(function(token) {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });

        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });

    function isEmpty(val) {
        return (val === undefined || val == null || val.length <= 0) ? true : false;
    }

    function key(obj) {
        return Object.keys(obj)
        .map(function(k) { return k + "" + obj[k]; })
        .join("");
    }

    function distinct(arr) {
        var result = arr.reduce(function(acc, e) {
            acc[key(e)] = e;
            return acc;
        }, {});

        return Object.keys(result)
        .map(function(k) { return result[k]; });
    }
</script>
```

## 除錯 {#debugging}

可以使用[透過at.js傳送資料至Google Analytics](#ga-atjs)中的程式碼，以Google Analytics除錯回應Token。

將下列程式碼新增至HTML頁面，即可建立等同於ttMeta的外掛程式作為偵錯用途：

```javascript
<script type="text/javascript" > 
  document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function (e) { 
    window.ttMETA= typeof(window.ttMETA)!="undefined" ? window.ttMETA : []; 
 
    var tokens=e.detail.responseTokens; 
 
    if (isEmpty(tokens)) { 
      return; 
    } 
     
    var uniqueTokens = distinct(tokens); 
 
    uniqueTokens.forEach(function(token) { 
      window.ttMETA.push({ 
        'CampaignName': token["activity.name"], 
        'CampaignId' : token["activity.id"], 
        'RecipeName': token["experience.name"], 
        'RecipeId': token["experience.id"], 
        'OfferId': token["offer.id"], 
        'OfferName': token["offer.name"], 
        'MboxName': e.detail.mbox}); 
      console.log(ttMETA); 
    }); 
  }); 
 
  function isEmpty(val){ 
    return (val === undefined || val == null || val.length <= 0) ? true : false; 
  } 
 
  function key(obj) { 
     return Object.keys(obj) 
    .map(function(k) { return k + "" + obj[k]; }) 
    .join(""); 
  } 
 
  function distinct(arr) { 
    var result = arr.reduce(function(acc, e) { 
      acc[key(e)] = e; 
      return acc; 
    }, {}); 
   
    return Object.keys(result) 
    .map(function(k) { return result[k]; }); 
  } 
</script>
```

## 訓練影片 {#training-video}

+++ 回應Token和at.js自訂事件

以下影片說明如何使用回應Token和at.js自訂事件，共用從[!DNL Target]到協力廠商系統的設定檔資訊。

[!DNL Target] **[!UICONTROL 管理]**&#x200B;功能表UI （先前稱為&#x200B;**[!UICONTROL 安裝程式]**）已經過重新設計，可提供改良的效能、縮短發布新功能所需的維護時間，並改善整個產品的使用者體驗。 視訊中的資訊正確，但選項的位置稍有不同。 影片中提到`option.name`和`option.id`，已分別以`offer.name`和`offer.id`取代。

>[!VIDEO](https://video.tv.adobe.com/v/23253/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-response-tokens.md}}

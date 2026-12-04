---
keywords: json選件；建立json選件
description: 瞭解如何在[!DNL Adobe Target]中建立JSON選件，以及如何在頁面或應用程式中擷取其內容。
title: 建立 JSON 選件
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# 建立 JSON 選件 {#create-json-offers}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在[!DNL Adobe Target]中建立JSON選件，以及如何在頁面或應用程式中擷取其內容。

>[!ENDSHADEBOX]

JSON選件是在[!DNL Adobe Target]的&#x200B;**[!UICONTROL 選件資料庫]**&#x200B;中建立，以用於&#x200B;**[!UICONTROL 表單式體驗撰寫器]**。 在表單式活動中，它們支援使用案例，其中[!DNL Target]決策必須以JSON格式傳送選件，以用於SPA架構或伺服器端整合中的使用。

## JSON考量事項

下列資訊適用於JSON選件：

* JSON選件目前僅適用於&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動。
* JSON選件只能用於[表單式活動](/help/main/c-experiences/form-experience-composer.md)。
* 可直接使用[伺服器端API以及Mobile Node.js、Java、.NET和Python SDK](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/server-side/server-side-overview){target=_blank}擷取JSON選件。
* 在瀏覽器中，只有使用at.js 1.2.3或更新版本，透過[getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}，篩選`setJson`動作上的動作才能擷取JSON選件。
* JSON 產品建議是以原生 JSON 物件提供，而不是字串。 這些物件的取用者不再需要將其當成字串來處理，並將其轉換為JSON物件。
* 不像其他選件（例如HTML選件），JSON選件不會自動套用，因為它們不是視覺化的。 開發人員必須撰寫程式碼，明確取得具有[getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}的選件。

## 建立JSON選件 {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

JSON選件包含[!DNL Target]決策傳送至SPA框架或伺服器端整合的JSON內容。

1. 按一下&#x200B;**[!UICONTROL 選件]** > **[!UICONTROL 代碼選件]**。

1. 按一下&#x200B;**[!UICONTROL 建立選件]** > **[!UICONTROL JSON選件]**。

   ![變更重新導向選件對話方塊，選取一個重新導向選件並新增按鈕](assets/json_offer.png)

1. 輸入優惠的名稱。

1. （視條件而定）若為[[!DNL Target Premium] 帳戶](/help/main/c-intro/intro.md#premium)，請選取[工作區](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)。
1. （條件式）Select設定檔屬性。

   Real-Time CDP設定檔屬性可與[!DNL Target]共用，以用於HTML和JSON選件。 請參閱[與 [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes)共用Real-Time CDP設定檔屬性。

1. 在&#x200B;**[!UICONTROL 代碼]**&#x200B;方塊中鍵入或貼上JSON代碼。

   ![使用名稱和Workspace欄位建立JSON選件對話方塊、使用Adobe Experience Platform和Adobe Target資料夾的設定檔屬性清單，以及程式碼方塊](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. 按一下&#x200B;**[!UICONTROL 建立]**。

若要在&#x200B;**[!UICONTROL 選件]**&#x200B;資料庫中僅顯示JSON選件，請按一下&#x200B;**[!UICONTROL 顯示篩選器]**&#x200B;圖示（ ![顯示篩選器圖示](/help/main/assets/icons/Filter.svg) ），然後選取&#x200B;**[!UICONTROL JSON選件]**&#x200B;核取方塊。

## 動作陣列的結構 {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

只有使用[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)建立的活動才支援JSON選件。 目前，您只能透過直接API或SDK呼叫使用JSON選件。

傳遞給success回呼的動作是物件陣列。 例如，單一JSON選件可以有下列內容：

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

然後動作陣列會有以下結構：

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

若要擷取JSON選件，請逐一檢視動作、尋找含有`setJson`動作的動作，然後查一檢視內容陣列。

## 範例：存取屬性 {#section_85B07907B51A43239C8E3498EF58B1E5}

在此範例中，下列JSON選件會傳送至網頁：

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

下列程式碼存取`greeting`屬性：

```javascript
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}

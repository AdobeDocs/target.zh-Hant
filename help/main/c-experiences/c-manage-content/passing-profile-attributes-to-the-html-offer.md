---
keywords: 動態資料;資產;資料;產品建議;個人化產品建議;個人化產品建議;token 取代
description: 瞭解如何在具有[!DNL Adobe Target]在伺服器端取代的動態值的選件中顯示訪客和活動資訊。
title: 將動態資料傳遞至選件
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 12%
---
# 將動態資料傳遞至選件 {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在具有[!DNL Adobe Target]在伺服器端取代的動態值的選件中顯示訪客和活動資訊。

>[!ENDSHADEBOX]

選件可顯示儲存在[!DNL Adobe Target]設定檔中的訪客資訊。 活動資訊（例如活動或體驗的名稱）的使用方式相同。 然後，單一選件會根據每個訪客的興趣、過去行為和整體設定檔，傳回個人化內容。

訪客的偏好設定、行為和狀態可以儲存在設定檔中，以便下次造訪時可重複此訊息。 動態選件也會調整：活動中的單一選件會顯示所有訪客的個人化訊息。 當訪客的意向有所變更時，網站內容會自動反映這些變更。

## 業務案例

* 促銷折扣產品以「重新裝滿」或「補充」最後一個購買的產品。 一個包含動態文字的選件會從設定檔讀取「上次購買的產品」，並在選件中顯示連結，而不是為目錄中的每個專案個別提供選件。
* 訪客使用`keyword=world cup`到達登陸頁面。 選件會顯示字詞&#x200B;*世界盃*。
* 使用資訊個人化建議標籤，例如(1)最後一個新增至訪客購物車的專案(Nike Air Max 1000s)、(2)訪客的顏色偏好（黑色），以及(3)訪客最喜愛的非鞋類別（連帽上衣）。 範例:「運用這些酷炫的黑色『連帽上衣』裝飾您的『Nike Air Max 1000s』!」

## 範例

使用at.js 2.x時，設定檔引數會以[targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html)傳遞至頁面載入請求：

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

選件接著會使用引數：

* HTML選件代碼： `Get your ${profile.keyword} information here!`
* 向訪客顯示的文字：在這裡取得您的世界盃資訊！

## 代號替代可用的值 {#token-values}

下列值可由其在選件中的內容取代：

| 值 | 範例 |
|--- |--- |
| In-mbox 描述檔參數 | `${profile.age}` |
| 指令碼輪廓參數 | `${user.lifetimeSpend}` |
| mbox 參數 | `${mbox.favoriteColor}` |
| 促銷活動資訊 | `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}`, 和 `${campaign.recipe.trafficType}` |
| 不重複訪客識別碼 | `${user.pcId}` |
| 唯一工作階段 ID | `${user.sessionId}` |
| 訪客的第一個工作階段（true或false） | `${user.isFirstSession}` |
| 過去行為 | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

為了偵錯目的，可在主控台中記錄資訊，例如`${campaign.name}`、`${campaign.id}`、`${campaign.recipe.name}`、`${campaign.recipe.id}`、`${offer.name}`和`${offer.id}`。

有關[!DNL Recommendations]設計，請參閱[設計概覽](/help/main/c-recommendations/c-design-overview/design-overview.md)中的其他範例。

## 實施

傳入mbox的設定檔引數會使用以下語法：

```text
${profile.parameter}
```

以設定檔指令碼建立的設定檔引數會使用以下語法：

```text
${user.parameter}
```

在[!DNL Recommendations]設計中，動態屬性只會在貨幣符號( $ )前以反斜線( \ )正確轉譯：

```text
\${user.endpoint.lastViewedEntity}
```

這些變數在伺服器端會取代為其值，因此顯示時不需要使用引號或其他JavaScript。

使用下列語法，選件公開的值也可以有預設值：

```text
${user.testAttribute default="All Items!"}
```

當`testAttribute`不存在或為空白時， 已寫出。 當空白屬性值有效且必須寫出而不是預設值時，使用：

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

顯示的值也可以逸出和未逸出。 例如，帶有撇號的值可以逸出，這樣就不會破壞頁面上的JavaScript：選件是以JavaScript撰寫的，因此單撇號可能與引號混淆。 例如：

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

在體驗層級評估優惠內容中使用的優惠引數(`offer.name`， `offer.id`)。 當選件為體驗上設定的數個選件之一時，引數會採用上次新增選件的值。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}

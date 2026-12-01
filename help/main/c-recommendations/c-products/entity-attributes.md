---
keywords: 實體;實體屬性;傳遞資訊至推薦;行為資料;資料計數器;定義相對 URL;顯示庫存量;定義價格;定義利潤;自訂屬性
description: 瞭解如何使用實體屬性將產品或內容資訊傳遞至[!DNL Target] Recommendations。
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
title: 如何使用實體屬性？
feature: Recommendations
role: Developer
level: Intermediate, Experienced
exl-id: 4ed5fad3-b8b6-4675-a741-9f85cf73fcf1
TQID: 'https://experienceleague.adobe.com/GXQOxQxTV0vTYsWy9Ky9wPNEqoRSAhIA5zlBd4Cr4Ec'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
source-git-commit: 1a728b8cbedd47b1ecd6f3030d4853b444f5791b
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 28%
---
# 實體屬性 {#entity-attributes}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解哪些實體屬性會將產品或內容資訊傳遞至[!DNL Adobe Target Recommendations]，以及如何定義每個屬性。

>[!ENDSHADEBOX]

使用實體屬性將產品或內容資訊傳遞至[!DNL Adobe Target Recommendations]，可在其中顯示資訊並用於包含規則、集合和排除專案。 實體是您想要建議的專案，例如產品、內容（文章、幻燈片、影像、電影和電視節目）、工作清單、餐廳等。 [!DNL Recommendations]會傳送演演算法中所使用的`productId`或`productPurchasedId` （在程式碼中稱為`entity.id`）。

考慮以下事項：

* `entity.id`必須符合傳送至訂購確認頁面的`productPurchasedId`以及在[!DNL Adobe Analytics]產品報告中使用的`productId`。
* 您傳遞至[!DNL Recommendations]的實體屬性值會在61天後過期。 Adobe建議您針對目錄中的每個專案，每個月至少傳送一次每個實體屬性的最新值至[!DNL Recommendations]。

大部分預先定義的引數僅接受單一值，且新值會覆寫舊值。 `categoryId`引數為例外狀況（請參閱[entity.categoryId](#entity-category-id)）。

一般而言，如果您使用at.js 1.*x*&#x200B;搭配`mboxCreate`，顯示資訊mbox看起來會像下面的範例。 所有實體引數屬性都區分大小寫。

如果您使用的是at.js 2.*x*，則不再支援`mboxCreate` （如下列範例所使用）。 若要使用at.js 2.*x*&#x200B;將產品或內容資訊傳遞至[!DNL Recommendations]，請使用[targetPageParams](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html){target=_blank}。 如需範例，請參閱[計畫和實作建議](https://experienceleague.adobe.com/docs/target-dev/developer/recommendations.html?lang=zh-Hant){target=_blank}。

+++ 傳遞實體屬性的mbox範例

```javascript
<div class="mboxDefault"></div><script language="JavaScript1.2"> 
 
mboxCreate('productPage', 
 
'entity.id=67833', 
 
'entity.name=GIANTS VS ROCKIES 5/12', 
 
'entity.categoryId=BASEBALL, GIANTS, SF BAY AREA', 
 
'entity.pageUrl=/help/baseball/giants-tix/giantsvrockies5.12.2000-67833', 
 
'entity.venue=AT&T PARK', 
 
'entity.secondary=ROCKIES', 
 
'entity.thumbnailUrl=/help/baseball/giants-tix/giants-136px.gif', 
 
'entity.message=FAMILY SPECIAL', 
 
'entity.value=15.99', 
 
'entity.inventory=1' 
 
); 
 
</script>
```

+++

>[!NOTE]
>
>`pageUrl` 和 `thumbnailUrl` 最好使用相對 URL 而非絕對 URL，因為建議會接收從您網站上所有環境傳出的資料。 使用相對 URL 會避免硬式編碼連結至開發用伺服器或程式開發伺服器。

如果mbox位於產品頁面上，您可以同時包含產品ID和類別ID。 所選的演演算法會決定要顯示的專案。 產品 ID 用於相關性演算法，類別 ID 用於類別演算法。

## 可用變數

下表列出可用的變數。 表格後的子區段會針對所需的變數提供詳細資訊。

| 變數 | 值 | 說明 | 範例 |
|---|---|---|---|
| `entity.id` | 僅限單一值。 必要。 | 識別產品。 請參閱[entity.id](#entity-id)。 | `'entity.id=67833'` |
| `entity.name` | 僅限單一值。 | 建議產品時網站上顯示的產品名稱。 | `'entity.name=Giants& vs& Rockies& 5/12'` |
| `entity.categoryId` | 多值（逗號分隔清單）。 | 目前頁面的類別。 請參閱[entity.categoryId](#entity-category-id)。 | `'entity.categoryId=womens:sweaters'` |
| `entity.brand` | 僅限單一值。 | 顯示項目的品牌名稱。 | `'entity.brand=brandxyz'` |
| `entity.pageUrl` | 僅限單一值。 | 定義了可購買項目的頁面的相對 URL。 | `'entity.pageUrl=baseball/giants-tix/giantsvrockies5.12.2000-67833'` |
| `entity.thumbnailUrl` | 僅限單一值。 | 定義了與項目一同顯示的縮圖影像的相對 URL。 | `'entity.thumbnailUrl=baseball/giants-tix/giants-136px.gif'` |
| `entity.message` | 僅限單一值。 | 關於建議中所顯示產品的訊息，例如「特價」或「出清」。 訊息通常較產品名稱更詳細。 使用`entity.message`定義要與範本中的產品一起顯示的其他資訊。 | `'entity.message=Family&nbsp;special'` |
| `entity.inventory` | 僅限單一值。 需要整數或 Long 值。 | 顯示項目的庫存水平。 請參閱[entity.inventory](#entity-inventory)。 | `'entity.inventory=1'` |
| `entity.value` | 僅限單一值。 | 定義項目的價格或價值。 僅支援十進位格式（例如15.99）。 不支援逗號格式(15,99)。 | `'entity.value=15.99'` |
| `entity.margin` | 僅限單一值。 | 項目的利潤率或其他值。 | `'entity.margin=1.00'` |
| `entity.`*custom* | 多值（JSON陣列）。 | 提供有關專案的其他資訊的自訂變數。 請參閱[實體。*自訂*](#entity-custom)。 | `'entity.secondary=Rockies'` |
| `entity.event.detailsOnly` | 僅限單一值。 | 防止mbox呼叫遞增演演算法的行為資料計數器。 請參閱[entity.event.detailsOnly](#entity-event-details-only)。 | `'entity.event.detailsOnly=true'` |

### entity.id {#entity-id}

所有使用的[!DNL Adobe Experience Cloud]產品（包括[!DNL Analytics]）的英數字元ID必須相同，以便各種產品識別專案並共用相關資料。

`entity.id`值必須&#x200B;*不*&#x200B;包含空格、斜線、&amp;符號、問號、百分比符號、逗號，或其他在REST API呼叫中傳送時需要URL編碼的標點符號字元。 允許連字型大小和底線。 `entity.id`[!DNL Recommendations] 值包含無效標點符號，會造成部分 功能無法使用。

### entity.categoryId {#entity-category-id}

`entity.categoryId`值可包含多個類別，例如羊毛衫子區段（例如，`womens`、`womens:sweaters`、`womens:sweaters:cardigans`）。 多個類別必須以逗號分隔。 新的`categoryId`值不會覆寫現有值，而是在實體更新期間附加。 `categoryId`值限製為250個字元。

>[!NOTE]
>
>若要根據&#x200B;**[!UICONTROL 類別]**&#x200B;頁面顯示建議，只能將一個`categoryId`傳遞至用於顯示該特定建議的mbox。 `categoryId`的值必須與&#x200B;**[!UICONTROL 產品詳細資料]**&#x200B;頁面上傳遞之`entity.categoryId`的值完全相符。

範例:

* 產品詳細資料頁面範例： `womens`， `womens:sweaters`， `womens:sweaters:cardigans`
* 類別頁面毛衣範例： `womens:sweaters`
* 類別頁面Cardigans範例： `womens:sweaters:cardigans`

若使用類別型建議，請使用逗號分隔類別值。 以逗號區隔的值都會成為類別。 您也可以使用不同的分隔符號來定義子類別，例如冒號 (:)，用以區隔類別值中的子類別。

例如，在以下程式碼中，女性類別分為幾個子類別：

```javascript
mboxCreate('mboxName', 'entity.id=343942-32', 'entity.categoryId= Womens, Womens:Outerwear, Womens:Outerwear:Jackets, Womens:Outerwear:Jackets:Parka, Womens:Outerwear:Jackets:Caban', 'entity.thumbnailUrl=...', 'entity.message=...');
```

針對 mbox 傳送，將使用最長的屬性名稱做為索引鍵。 如果出現平手狀況，將使用最後一個屬性。 在上述範例中，類別索引鍵是`Womens:Outerwear:Jackets:Caban`。

### entity.inventory {#entity-inventory}

**空庫存屬性處理：**&#x200B;對於傳遞，如果您有包含規則、集合規則或條件設定，其中`entity.inventory` > 0或`entity.inventory` = 0，而且產品未設定庫存，[!DNL Target]會將此值評估為TRUE，並包含未設定庫存的產品。 因此，含有未設定庫存的產品會顯示在建議結果中。

同樣地，如果您有一個全域排除規則，其中 `entity.inventory` = 0 且未設定 `entity.inventory`，則 [!DNL Target] 會將此規則評估為 TRUE，並排除該產品。

>[!NOTE]
>
>**已知問題：**&#x200B;產品搜尋與未設定的存貨值屬性的傳遞不一致。 例如，對於具有`entity.inventory` = 0的規則，產品搜尋不會顯示未設定庫存值的產品。

### 實體。*自訂* {#entity-custom}

您最多可以定義100個自訂變數。 您可為各個自訂屬性指定任何未使用的屬性名稱。 例如，您可以建立名為`entity.genre`的自訂屬性，以定義書籍或電影。 票務廠商可為次要參與者的活動場地建立屬性，例如體育活動中的客隊或音樂會中的開場表演。

限制:

* 您無法對自訂實體屬性使用預先定義的實體屬性名稱。
* 屬性 `entity.environment` 由系統保留，並且無法用於自訂實體屬性。 嘗試使用`targetPageParams`、摘要或API來傳遞`entity.environment`會被忽略。

範例:

`'entity.venue=AT&T&nbsp;Park'`

`'entity.secondary=Rockies'`

自訂實體屬性支援多個值。 若要瞭解字元和值限制，請參閱[自訂實體屬性](/help/main/c-recommendations/c-products/custom-entity-attributes.md#limits)。

範例: `'entity.secondary=["band1",&nbsp;"band2"]'`

多值自訂實體屬性需要有效的 JSON 陣列。 如需正確語法資訊，請參閱[自訂實體屬性](/help/main/c-recommendations/c-products/custom-entity-attributes.md)。

### entity.event.detailsOnly {#entity-event-details-only}

使用此引數可防止mbox呼叫遞增演演算法的行為資料計數器。

在下列範例中，第一個mbox呼叫會更新目錄和行為資料。 第二個mbox呼叫只會更新目錄。

```javascript
mboxCreate('myMbox', 'profile.geo.city = new york', 'profile.geo.state = new york', 'entity.id = 123', 'entity.inventory = 4' )
mboxCreate('myMbox', 'profile.geo.city = new york', 'profile.geo.state = new york', 'entity.id = 123', 'entity.inventory = 4', 'entity.event.detailsOnly=true' )
```

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-entity-attributes.md}}

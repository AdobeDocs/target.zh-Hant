---
keywords: 相關性;類別相關性
description: 瞭解[!DNL Adobe Target]中的類別相關性，其會自動擷取使用者造訪的類別，然後計算使用者與此類別的相似性，以便進行定位與細分。
title: 什麼是類別相關性？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '961'
ht-degree: 16%
---
# 類別親和性 {#category-affinity}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解類別相關性如何擷取訪客檢視的類別、如何計算相關性分數，以及如何根據相關性分數鎖定訪客。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的類別相關性功能會自動擷取使用者造訪的網站類別，然後計算每個類別的使用者相關性，以便進行定位與細分。 類別相關性有助於確保內容可定位給最有可能對該資訊採取行動的訪客。

## 何時使用類別相關性 {#when-to-use}

訪客在某個工作階段中的活動（例如檢視次數最多的類別），可用於在後續的造訪中鎖定目標。 系統會擷取訪客在工作階段期間檢視的每個類別頁面，並根據造訪間隔和頻率模型計算訪客的「最愛」類別。 然後，每次訪客返回首頁時，主圖影像區域可以定位為顯示與該使用者最喜愛的類別相關的內容。

例如，一家樂器的線上銷售商想要將貝斯吉他銷售促銷活動鎖定於過去曾對吉他感興趣的訪客。 使用類別相關性，可建立只對具有此類別相似性的訪客顯示的選件。

## 傳遞類別相關性資訊至[!DNL Target] {#pass-category-information}

每當使用者造訪網站時，這位訪客專屬的設定檔引數即會記錄在[!DNL Target]資料庫中。 此資料會繫結至使用者的Cookie。 一個有用的引數是`user.categoryId`，這是在產品頁面上指派的mbox引數。 當訪客繼續瀏覽或返回另一個工作階段時，就可以記錄特定使用者檢視的產品類別。 也可以透過以下其中一種方式傳遞類別資訊來記錄類別資訊：

* 作為任何mbox （包括巢狀mbox）中的mbox引數`user.categoryId`。
* 作為URL引數`user.categoryId`。
* 在包含全域mbox的[!DNL Target]頁面引數中。

請洽詢客戶代表以取得詳細資訊。

使用逗號分隔類別，以在多個類別中包含某個項目。 例如:

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

根據產品類別的造訪頻率和造訪間隔，會記錄使用者的類別相關性（如果有的話）。 類別相關性可用於針對活動定位母體。

在設定檔指令碼中使用`user.categoryAffinities[]`可傳回訪客已填入的相似性陣列。 如需詳細資訊，請參閱設定檔屬性[&#128279;](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects)中物件與方法下的user.categoryAffinities。

>[!IMPORTANT]
>
>用於類別相關性演演算法的`user.categoryId`屬性與用於[!DNL Adobe Target Recommendations]&#39;產品和內容建議的`entity.categoryId`屬性不同。 需要`user.categoryId`才能追蹤使用者最喜愛的類別。 需要`entity.categoryId`，才能讓建議以目前頁面或目前專案的類別為依據。 將這兩個值傳遞給[!DNL Target]以使用這兩個功能。

## 類別相關性演演算法 {#algorithm}

類別相關性演算法的運作方式如下:

* 第一個類別檢視能獲得10點
* 在第一次瀏覽後所點按的每個類別會各獲得5點
* 每點擊一個新類別，系統會從先前點擊過的所有類別中扣除 1 點
* 如果類別已經點選（檢視）過，再點選一次它就不會從所有其他類別中扣除1
* 如果點擊第六個新類別，前五個類別中得分最低的類別會排除在計算之外
* 在工作階段結束時，所有值都會除以2

>[!NOTE]
>
>在單一mbox呼叫中傳遞多個類別時，`categoryAffinities`中的類別順序無法保證。 系統會先記錄任意類別，並計分10分。

### 範例: 類別相關性演算法 {#algorithm-example}

在第一個工作階段中，使用者依序檢視`mens-clothing`類別、`accessories`、`jewelry`，然後再次檢視`accessories`。 工作階段結束且使用者稍後返回網站時，分數會減半：

| 類別 | 工作階段結束時的分數 | 計算 | 減半後的分數 |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 - 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 - 1 - 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

在下一個工作階段中，使用者接著依序檢視`jewelry`、`accessories`、`beauty`、`shoes`和`womens-clothing`。 工作階段結束且使用者稍後返回網站時，分數會再次減半：

| 類別 | 工作階段結束時的分數 | 計算 | 減半後的分數 |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4.5 + 5 - 1 - 1 - 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2.5 + 5 - 1 - 1 - 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 - 1 | 2 (4/2) |
| `beauty` | 3 | +5 - 1 - 1 | 1.5 (3/2) |

`mens-clothing`類別會在最後點按`womens-clothing`之後捨棄，成為分數為1 (4 - 1 - 1 - 1)的最低分數類別。

## 使用類別相關性來鎖定目標 {#targeting}

在活動中使用類別相關性對象來鎖定目標。

### 建立對象來使用類別相關性 {#create-audience}

建立受眾，根據訪客最常檢視的類別鎖定目標訪客。

1. 選擇下列其中一個選項：

   * **建立新對象：**&#x200B;從&#x200B;**[!UICONTROL 對象]**&#x200B;清單，按一下&#x200B;**[!UICONTROL 建立對象]**。
   * **複製現有對象：**&#x200B;從&#x200B;**[!UICONTROL 對象]**&#x200B;清單中，將游標移至所需對象上，然後按一下&#x200B;**[!UICONTROL 複製]**&#x200B;圖示。 接著，您就可以編輯復本以建立類似的對象。

1. 輸入描述性的對象名稱。

1. 按一下「**[!UICONTROL + 新增規則]** > **[!UICONTROL 訪客設定檔]**」。

1. 從&#x200B;**[!UICONTROL 「訪客設定檔」]**&#x200B;下拉式清單中，選取&#x200B;**[!UICONTROL 「類別相關性」]**。

   ![訪客輪廓 > 類別相關性](assets/affinity.png)

1. Select所需的類別：最喜愛的類別、第一個類別、第二個類別、第三個類別、第四個類別或第五個類別。 「最喜愛的類別」和「第一個類別」選項相當好。

   ![類別相關性 > 類別](assets/affinity-category.png)

1. 選擇求值器：「包含」（不區分大小寫）、「不包含」（不區分大小寫）或「等於」。

1. 在單獨的一行上指定每個新值（例如，「鞋子」）。

1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

### 在活動中使用類別相關性對象 {#use-in-activity}

類別相關性對象可用於任何活動。 在三步驟引導式工作流程期間，在&#x200B;**[!UICONTROL 目標]**&#x200B;步驟上，選擇所需的對象。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}

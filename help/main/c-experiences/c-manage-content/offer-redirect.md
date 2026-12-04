---
keywords: 重新導向選件；建立重新導向選件；新增html選件；在重新導向中傳遞所有URL引數
description: 瞭解如何建立將訪客傳送至不同頁面的重新導向選件，以及如何在活動中套用這些選件。
title: 建立重新導向選件
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# 建立重新導向選件 {#create-redirect-offers}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立將訪客傳送至不同頁面的重新導向選件，以及如何在活動中套用這些選件。

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>在啟動使用重新導向選件的測試之前，請先洽詢實作顧問。

重新導向選件會將訪客傳送至不同頁面，而非變更頁面中的內容片段。 它適合兩個完全不同頁面的比較，其中A/B測試會比較頁面A與頁面B。**[!UICONTROL A/B測試]**&#x200B;活動有兩個體驗：一個指向預設頁面A，另一個使用重新導向選件將訪客傳送至頁面B。

重新導向選件會執行可重新導向瀏覽器的JavaScript程式碼。 程式碼使用`window.location.replace();`方法，所以訪客被重新導向的來源頁面不會儲存在瀏覽器記錄中。 因此，訪客仍可使用瀏覽器的後退按鈕。 若要傳遞登入頁面的反向連結值，請使用HTML選件，而非重新導向選件。

>[!NOTE]
>
>* 可在&#x200B;**[!UICONTROL 選件]** > **[!UICONTROL 代碼選件]**&#x200B;頁面或[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)中建立重新導向選件。 無法在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)中建立或套用這些內容，因為內容會插入到[!DNL Target]要求位置，而此位置很可能不適合全域[!DNL Target]要求。
>
>* 重新導向選件無法用於AJAX mbox (`mboxUpdate`)。
>
>* 使用[**[!UICONTROL Analytics做為報表來源]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的活動中，重新導向選件需要符合最低要求的實作，且適用其他重要資訊。 請參閱[重新導向選件 — A4T常見問題集](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)。
>
>* 若要設定可重新導向的體驗，請參閱[重新導向至URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url)。


## 重新導向URL和選項 {#redirect-url-and-options}

重新導向選件的URL和選項會定義傳送訪客的位置，以及傳送至目的地頁面的資訊。 此頁面上的兩個建立程式都會使用它們。

重新導向URL必須是絕對URL。

>[!NOTE]
>
>如果重新導向URL也符合相同活動的訪客資格，重新導向選件會導致無限回圈。 若要防止回圈，請將查詢引數新增至重新導向URL （例如`?redirect=true`），然後簽入活動對象或範本規則中不存在此引數。 在重新導向後，訪客不會重新符合活動的資格。

下列選項可自訂重新導向選件：

* **[!UICONTROL 包含所有URL引數]：**&#x200B;將上一頁存在的所有URL引數傳播到重新導向的頁面。

  例如，從男士頁面重新導向至男士襯衫類別頁面，可保留URL的動態引數，以追蹤訪客是透過電子郵件、橫幅廣告、搜尋廣告還是自然前往網站。 啟用此選項後，在URL方塊中只輸入`https://www.mycompany.com/mensShirts.html`時，頁面`https://www.mycompany.com/mens.html?emailId=123`上的重新導向選件會自動變成`https://www.mycompany.com/mensShirts.html?emailId=123`。

* **[!UICONTROL 傳遞mbox工作階段識別碼]：**&#x200B;在重新導向中自動包含`sessionId`。 此選項是重新導向至不同網域所必需，但僅限於測試來自電子郵件的點按或從某個網域點按至另一個網域時。 `sessionId`符合訪客的Cookie，因此會繼續追蹤訪客並顯示適當的內容。

  透過第一方和第三方Cookie設定，跨網域時不需要傳遞mbox工作階段ID。 ID會保留在第三方Cookie上，因此在URL中並非必要。

## 從[!UICONTROL 代碼選件]頁面建立重新導向選件 {#create-from-code-offers}

在&#x200B;**[!UICONTROL 代碼選件]**&#x200B;頁面上建立的重新導向選件會將訪客傳送到不同頁面，例如比較A/B測試中兩個完全不同的頁面。

1. 按一下&#x200B;**[!UICONTROL 「選件」]**，然後選取&#x200B;**[!UICONTROL 「代碼選件」]**&#x200B;索引標籤。

1. 按一下&#x200B;**[!UICONTROL 建立選件]** > **[!UICONTROL 重新導向選件]**。

   ![在「建立選件」功能表開啟且反白顯示「重新導向選件」的情況下，於「選件」頁面的「代碼選件」索引標籤](assets/offer_redirect_1.png)

1. 輸入優惠方案的描述性名稱。

   描述性名稱可協助使用者在&#x200B;**[!UICONTROL Assets]**&#x200B;資料庫中快速找到選件。

1. （視條件而定）若為[[!DNL Target Premium] 帳戶](/help/main/c-intro/intro.md#premium)，請選取[工作區](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)。

1. 輸入要重新導向之內容或目的地的絕對URL。

1. Select提供可自訂重新導向選件的選項。 請參閱[重新導向URL與選項](#redirect-url-and-options)。

   ![使用「名稱」、「Workspace」和「重新導向URL」欄位，以及「包含所有URL引數」和「傳遞mbox工作階段ID」切換來建立「重新導向選件」對話方塊，強調顯示](assets/offer_redirect_2.png)

1. 按一下&#x200B;**[!UICONTROL 建立]**。

## 在[!UICONTROL 表單式體驗撰寫器]中建立重新導向選件 {#create-from-form-composer}

在[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)中建立活動時，也可以建立重新導向選件，將該活動中某個位置的訪客傳送至其他頁面。

1. 建立活動時，請選取位置以顯示&#x200B;**[!UICONTROL 內容]**&#x200B;區段。

1. 按一下&#x200B;**[!UICONTROL 內容]**&#x200B;下拉式清單，按一下&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg) ），然後按一下&#x200B;**[!UICONTROL 變更重新導向選件]**。

   ![表單式體驗撰寫器中某個位置的內容功能表，其中醒目提示變更重新導向選件](assets/offer_redirect_3.png)

1. 按一下&#x200B;**[!UICONTROL 建立選件]** > **[!UICONTROL 重新導向選件]**。

   ![變更重新導向選件對話方塊，其中已開啟[建立選件]功能表並反白顯示重新導向選件](assets/offer_redirect_4.png)

1. 輸入優惠方案的描述性名稱。

   描述性名稱可協助使用者在&#x200B;**[!UICONTROL Assets]**&#x200B;資料庫中快速找到選件。

1. 輸入要重新導向之內容或目的地的絕對URL。

1. Select提供可自訂重新導向選件的選項。 請參閱[重新導向URL與選項](#redirect-url-and-options)。

   ![使用「名稱」、「Workspace」和「重新導向URL」欄位，以及「包含所有URL引數」和「傳遞mbox工作階段ID」切換來建立「重新導向選件」對話方塊，強調顯示](assets/offer_redirect_2.png)

1. 按一下&#x200B;**[!UICONTROL 建立]**。

## 在活動中使用重新導向選件 {#use-redirect-offers}

重新導向選件已套用至[[!UICONTROL 表單式體驗撰寫器]](/help/main/c-experiences/form-experience-composer.md)，這是用來建立體驗和選件的非視覺化介面。 當&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;無法使用或不實用的情況下，撰寫器在&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL 體驗鎖定目標]** (XT)、**[!UICONTROL Automated Personalization]** (AP)及&#x200B;**[!UICONTROL Recommendations]**&#x200B;活動中相當實用，例如建立使用重新導向選件的體驗。 目前無法在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)中套用重新導向選件。

1. 在&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;中建立或編輯活動。

   如需詳細逐步指示，請參閱[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)。

1. 指定位置並新增任何必要的對象細分。

1. 按一下&#x200B;**[!UICONTROL 內容]**&#x200B;下拉式清單，按一下&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg) ），然後按一下&#x200B;**[!UICONTROL 變更重新導向選件]**。

   ![表單式體驗撰寫器中某個位置的內容功能表，其中醒目提示變更重新導向選件](assets/offer_redirect_3.png)

1. 在&#x200B;**[!UICONTROL 變更重新導向選件]**&#x200B;對話方塊中Select重新導向選件，然後按一下&#x200B;**[!UICONTROL 新增]**。

   ![變更重新導向選件對話方塊，選取一個重新導向選件並新增按鈕](assets/offer_redirect_5.png)

1. 完成活動的設定。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}

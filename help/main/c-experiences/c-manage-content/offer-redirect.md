---
keywords: 重新導向選件；建立重新導向選件；新增html選件；在重新導向中傳遞所有URL引數
description: 瞭解如何建立重新導向選件，以順暢地引導瀏覽器瀏覽新頁面。
title: 如何建立重新導向選件？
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
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '1191'
ht-degree: 24%
---
# 建立重新導向產品建議

瞭解如何建立重新導向選件，以順暢地引導瀏覽器瀏覽新頁面。

您可能擁有兩個完全不同的測試頁面，而非只是改變同一頁面中的某部分內容。 在此案例中，您的A/B測試會比較頁面A與頁面B。使用兩個體驗來設定[!UICONTROL A/B測試]活動：一個指向預設頁面A，另一個重新導向至頁面B。選件已設定為將訪客重新導向至不同頁面。

>[!NOTE]
>
> * 可以在[!UICONTROL 選件] > [!UICONTROL 代碼選件]頁面或[Forms體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)中建立重新導向選件。 您無法在[!UICONTROL 視覺化體驗撰寫器] (VEC)中建立或套用重新導向選件。 內容會插入[!DNL Target]要求位置，因此這些位置可能不適合全域[!DNL Target]要求。
>
>* 您無法在AJAX mbox (`mboxUpdate`)中使用重新導向選件。
>
>* 對於使用[[!UICONTROL Analytics做為報表來源]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的活動中的重新導向選件，您的實作必須符合特定的最低需求。 此外，還有需要您知道的重要資訊。 請參閱[重新導向選件 — A4T常見問題集](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md#concept_21BF213F10E1414A9DCD4A98AF207905)。
>
>* 如需設定可重新導向的體驗的相關資訊，請參閱[重新導向至 URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url)。

重新導向產品建議會執行 JavaScript 程式碼來重新導向瀏覽器。 此產品建議會使用 `window.location.replace();` 方法，所以訪客被重新導向的來源頁面不會儲存在瀏覽器記錄中。 此程式可讓訪客在其瀏覽器中使用「上一步」按鈕。

>[!NOTE]
>
>如果您想要傳遞登入頁面的反向連結值，請使用HTML選件，而非重新導向選件。

## 從[!UICONTROL 代碼選件]頁面建立重新導向選件

1. 按一下&#x200B;**[!UICONTROL 「選件」]**，然後選取&#x200B;**[!UICONTROL 「代碼選件」]**&#x200B;索引標籤。
1. 按一下&#x200B;**[!UICONTROL 建立選件]** > **[!UICONTROL 重新導向選件]**。
1. 為選件提供描述性名稱。

   描述性名稱可協助您和其他人在[!UICONTROL 資產]資料庫中快速尋找選件。

1. （視條件而定）如果您有[Target Premium帳戶](/help/main/c-intro/intro.md#premium)，請選取所需的[工作區](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC)。

1. 指定唯一內容或您要重新導向的目的地URL。 此URL必須是絕對URL。

   >[!NOTE]
   >
   >如果重新導向 URL 也會讓使用者符合相同活動的資格，重新導向產品建議會導致無窮迴圈。 若要避免此問題，請將查詢引數新增至重新導向URL （例如，`?redirect=true`）。 然後，在活動對象或範本規則中，檢查此查詢引數是否不存在。 這可確保重新導向使用者後，使用者不會重新取得活動的資格。

1. 選取需要的選項來自訂您的重新導向產品建議:

   * **[!UICONTROL 包含所有URL引數]：**&#x200B;如果您要所有出現在上一頁的URL引數皆傳播到重新導向的頁面，請啟用此選項。

     例如，您要將使用者直接從男性頁面重新導向至男性襯衫類別頁面。 您也想要傳遞URL中的動態引數，因為此方法可追蹤使用者是否透過電子郵件、橫幅廣告、搜尋廣告或自然前往您的網站。 啟用此選項後，當您在URL方塊中所輸入的是`https://www.mycompany.com/mensShirts.html`時，頁面`https://www.mycompany.com/mens.html?emailId=123`上的重新導向選件會自動變成`https://www.mycompany.com/mensShirts.html?emailId=123`。

   * **[!UICONTROL 傳遞mbox工作階段識別碼]：**&#x200B;必須重新導向至其他網域。 如果您希望`sessionId`自動包含在重新導向中，請滑動切換以啟用此選項。 只有在測試來自電子郵件的點按或從某個網域到另一個網域的點按時，才需要此選項。 `sessionId` 會比對訪客的 Cookie，這樣就可以繼續追蹤訪客，並顯示正確的內容。

     如果您使用第一方和第三方Cookie設定，則跨網域時不需要傳遞mbox工作階段ID。 它會在第三方 Cookie 中持續存在，所以不需要出現在 URL 中。

1. 按一下&#x200B;**[!UICONTROL 建立]**。

>[!IMPORTANT]
>
>在啟動這些測試之前，請洽詢您的實作顧問。

## 使用[!UICONTROL 表單式體驗撰寫器]建立重新導向選件

1. 使用[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)建立活動時，請選取位置以顯示&#x200B;**[!UICONTROL 內容]**&#x200B;區段。
1. 按一下&#x200B;**[!UICONTROL 內容]**&#x200B;下拉式清單，按一下&#x200B;**[!UICONTROL 清單]**&#x200B;圖示（![清單](/help/main/assets/icons/MoreSmallList.svg) ），然後按一下&#x200B;**[!UICONTROL 變更重新導向選件]**。
1. 按一下&#x200B;**[!UICONTROL 建立選件]** > **[!UICONTROL 重新導向選件]**。
1. 為選件提供描述性名稱。

   描述性名稱可協助您和其他人在[!UICONTROL 資產]資料庫中快速尋找選件。

1. 指定唯一內容或您要重新導向的目的地URL。 此URL必須是絕對URL。

   >[!NOTE]
   >
   >如果重新導向 URL 也會讓使用者符合相同活動的資格，重新導向產品建議會導致無窮迴圈。 若要避免此問題，請將查詢引數新增至重新導向URL （例如，`?redirect=true`）。 然後，在活動對象或範本規則中，檢查此查詢引數是否不存在。 這可確保重新導向使用者後，使用者不會重新取得活動的資格。

1. 選取需要的選項來自訂您的重新導向產品建議:

   * **[!UICONTROL 包含所有URL引數]：**&#x200B;如果您想要將上一頁顯示的所有URL引數傳播到重新導向的頁面，請滑動切換以啟用此選項。

     例如，您要將使用者直接從男性頁面重新導向至男性襯衫類別頁面。 您也想要傳遞URL中的動態引數，因為此方法可追蹤使用者是否透過電子郵件、橫幅廣告、搜尋廣告或自然前往您的網站。 啟用此選項後，當您在URL方塊中所輸入的是`https://www.mycompany.com/mensShirts.html`時，頁面`https://www.mycompany.com/mens.html?emailId=123`上的重新導向選件會自動變成`https://www.mycompany.com/mensShirts.html?emailId=123`。

   * **[!UICONTROL 傳遞mbox工作階段識別碼]：**&#x200B;必須重新導向至其他網域。 如果您希望`sessionId`自動包含在重新導向中，請滑動切換以啟用此選項。 只有在測試來自電子郵件的點按或從某個網域到另一個網域的點按時，才需要此選項。 `sessionId` 會比對訪客的 Cookie，這樣就可以繼續追蹤訪客，並顯示正確的內容。

     如果您使用第一方和第三方Cookie設定，則跨網域時不需要傳遞mbox工作階段ID。 它會在第三方 Cookie 中持續存在，所以不需要出現在 URL 中。

1. 按一下&#x200B;**[!UICONTROL 建立]**。

>[!IMPORTANT]
>
>在啟動這些測試之前，請洽詢您的實作顧問。

## 在活動中使用重新導向選件

使用[[!UICONTROL 表單式體驗撰寫器]](/help/main/c-experiences/form-experience-composer.md)套用重新導向選件。 您目前無法使用[!UICONTROL 視覺化體驗撰寫器] (VEC)套用重新導向選件。

[!DNL Adobe Target] [!UICONTROL 表單式體驗撰寫器]是一種非視覺化體驗和選件建立介面，適合在[!UICONTROL 視覺化體驗撰寫器]無法使用或不實用的情況下，用於建立可供[!UICONTROL A/B測試]、[!UICONTROL 體驗鎖定目標] (XT)、[!UICONTROL Automated Personalization] (AP)及[!UICONTROL Recommendations]活動使用的體驗。 例如，您可以使用[!UICONTROL 表單式體驗撰寫器]，建立使用重新導向選件的體驗。

1. 在[!UICONTROL 表單式體驗撰寫器]中建立或編輯活動。

   如需詳細逐步指示，請參閱[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)。

1. 指定所需位置，並視需要新增任何對象細分。

1. 按一下&#x200B;**[!UICONTROL 內容]**&#x200B;下拉式清單，按一下&#x200B;**[!UICONTROL 清單]**&#x200B;圖示（![清單](/help/main/assets/icons/MoreSmallList.svg) ），然後按一下&#x200B;**[!UICONTROL 變更重新導向選件]**。
1. 從[!UICONTROL Select重新導向選件]對話方塊中Select所需的重新導向選件，然後按一下&#x200B;**[!UICONTROL 新增]**。
1. 完成活動的設定。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}

---
keywords: 客群;客群規則;合併客群;排除;新增排除項目;隨選客群
description: 瞭解如何立即結合多個對象（包括Adobe Experience Cloud對象和[!DNL Target]對象）以建立隨選對象。
title: 我可以合併多個對象以建立新對象嗎？
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '927'
ht-degree: 11%
---
# 合併多個客群 {#combine-audiences}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何即時合併多個對象以建立隨選對象，以及在何處開始活動中的合併。

>[!ENDSHADEBOX]

即時合併多個對象（包括[!DNL Adobe Experience Cloud]、[!DNL Adobe Experience Platform]和[!DNL Target]對象）以建立隨選對象。 您也可以建立排除規則，並從規則中排除對象。

>[!NOTE]
>
>使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hant){target=_blank}的所有[!DNL Target]客戶都可使用[!DNL Adobe Experience Platform]來源。 來自[!DNL Adobe Experience Platform]的可用對象可以如原樣使用，或與現有對象結合，如本頁所述。
>
>如需詳細資訊，請參閱[使用來自Adobe Experience Platform的對象](/help/main/c-target/c-audiences/audiences.md#aep)。

例如，「新訪客」受眾和「Chrome使用者」受眾在特定活動中可結合，以使用Chrome瀏覽器鎖定新訪客。 在活動建立期間或編輯現有活動時，可以結合這兩個對象，而不是建立第三個對象並將其儲存在&#x200B;**[!UICONTROL 對象]**&#x200B;資料庫中。

再舉一例，若要鎖定所有忠誠客戶，可包含特定的[!DNL Audience Manager]個忠誠度狀態對象，然後將其與目前工作階段中加入忠誠度計畫的人所組成的[!DNL Target]個對象合併。 結合這兩個對象比建立第三個永久對象容易。

使用AND和OR運運算元可結合最多20個對象。 您可以在[!DNL Target] UI中的不同位置建立並使用合併的對象。

## 結合對象 {#combine}

結合&#x200B;**[!UICONTROL 新增對象]**&#x200B;頁面上的對象，以建立未儲存在&#x200B;**[!UICONTROL 對象]**&#x200B;資料庫的隨選對象。 關於開啟此頁面的位置，請參閱[開啟[新增對象]頁面](#open-add-audience)。

1. 在&#x200B;**[!UICONTROL 新增對象]**&#x200B;頁面上，按一下右上角的&#x200B;**[!UICONTROL 合併多個對象]**。

   ![步驟結果](assets/combine_multiple_audiences2.png)

1. 拖放您要合併的&#x200B;**[!UICONTROL 對象]**。

   ![步驟結果](assets/combine_multiple_audiences1.png)

1. 提供已合併對象的描述性名稱，然後按一下&#x200B;**[!UICONTROL 完成]**。

### 新增對象至區段 {#add-to-section}

使用拖放功能，將現有區段中的對象新增為第2層建置區塊。

例如，若要將Safari使用者納入前一個範例的合併對象中，請搜尋「Safari瀏覽器」對象並將其拖曳至右側的「Firefox瀏覽器」方塊中（如下列範例所示）：

![combine_multiple_audiences3圖片](assets/combine_multiple_audiences3.png)

兩個瀏覽器型別對象之間的運運算元是&quot;AND&quot;。 Select **[!UICONTROL 和]**&#x200B;下拉式清單，並將其變更為「或」，即可針對使用Firefox或Safari的新訪客建立新的合併對象。 請小心，避免建立規則來排除所有可能的客群成員。 例如，某人無法同時使用 Firefox 與 Safari 來造訪頁面。

>[!NOTE]
>
>合併對象時，運運算元（AND或OR）必須保持相同。 運運算元不能混合使用。

### 將排除專案新增至規則 {#add-exclusion}

若要將排除專案新增至規則，請按一下[排除]。**&#x200B;**

![combine_multiple_audiences3a影像](assets/combine_multiple_audiences3a.png)

拖放對象。 例如，若要從新訪客中排除美國訪客，請將「市場：美國」對象拖曳至方塊中。

此合併對象包含使用Safari或Firefox的網站所有新訪客（排除來自San Francisco的新訪客）。

### 從規則中排除對象 {#exclude-audience}

若要從規則中排除對象，請按一下&#x200B;**[!UICONTROL 排除專案]** > **[!UICONTROL 排除此對象]**。

例如，合併的對象可以包含網站的所有新訪客，但不包括使用Firefox的新訪客。 使用Firefox排除訪客比建立明確包含多個瀏覽器（Safari、Chrome和Internet Explorer）但不包含Firefox的合併受眾更簡單快速。

## 開啟[!UICONTROL 新增對象]頁面 {#open-add-audience}

**[!UICONTROL 新增對象]**&#x200B;頁面會從活動中的多個位置開啟。 開啟後，繼續進行[合併對象](#combine)。

### 建立活動時 {#open-creating}

在三步驟引導式工作流程期間，可以在活動的&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;頁面上建立隨選合併的對象。

1. 建立[活動](/help/main/c-activities/activities.md)時，請在&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;頁面上按一下三個垂直的點，然後按一下&#x200B;**[!UICONTROL 取代對象]**。

   ![步驟結果](assets/edit_audience.png)

### 用於量度鎖定目標 {#open-metric}

可以在活動的&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上建立隨選合併的對象，以用於量度鎖定目標。 下列步驟會使用合併的對象，根據轉換建立鎖定目標。

1. 編輯或建立[活動](/help/main/c-activities/activities.md)時，請在&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上選取&#x200B;**[!UICONTROL 轉換]**&#x200B;作為成功量度，然後選取&#x200B;**[!UICONTROL 已檢視Mbox]**&#x200B;作為動作。

1. 在&#x200B;**[!UICONTROL 「搜尋 Mbox」]**&#x200B;欄位中選取所需的 Mbox。

   ![combine_multiple_audiences4影像](assets/combine_multiple_audiences4.png)

1. 按一下齒輪圖示，然後按一下&#x200B;**[!UICONTROL 「新增對象鎖定目標」]**。

1. 按一下&#x200B;**[!UICONTROL 新增對象/目標狀況]**&#x200B;連結，以顯示&#x200B;**[!UICONTROL 新增對象]**&#x200B;對話方塊。

   ![combine_multiple_audiences5圖片](assets/combine_multiple_audiences5.png)

### 用於報告中 {#open-reporting}

可以在活動的&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上建立隨選合併的對象，以用於報表。

1. 編輯或建立[活動](/help/main/c-activities/activities.md)時，請在&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上按一下&#x200B;**[!UICONTROL 新增對象]**&#x200B;圖示，以顯示&#x200B;**[!UICONTROL 新增對象]**&#x200B;頁面。

   ![combine_multiple_audiences6圖片](assets/combine_multiple_audiences6.png)

### 編輯活動時 {#open-editing}

您可以在編輯現有活動時建立隨選合併的對象。

1. 透過下列其中一種方式開啟活動以進行編輯：

   * 在&#x200B;**[!UICONTROL 「活動」]**&#x200B;頁面中，暫留在所需的活動上，然後按一下&#x200B;**[!UICONTROL 「編輯」]** 圖示。
   * 按一下所需的活動以開啟，然後按一下&#x200B;**[!UICONTROL 「編輯活動」]**。

1. 按一下&#x200B;**[!UICONTROL 設定]** > **[!UICONTROL 對象]** > **[!UICONTROL 多個對象]**。

   ![設定 > 客群 > 多個客群](assets/combine_multiple_audiences7.png)

1. 按一下活動目前對象旁的更多選項圖示（三個垂直的點），然後按一下&#x200B;**[!UICONTROL 變更對象]**。

   ![變更客群](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}

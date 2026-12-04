---
keywords: 內容; 資產; 管理內容; 產品建議; 管理資產; 進入選擇模式; 選擇模式
description: 瞭解如何管理[!DNL Adobe Target]的[!UICONTROL 選件]資料庫中的程式碼和影像選件。
title: 開始使用優惠方案
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 5%
---
# 開始使用優惠方案 {#manage-offers}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何管理[!DNL Adobe Target]的&#x200B;**[!UICONTROL 選件]**&#x200B;資料庫中的程式碼和影像選件：瀏覽、篩選和搜尋選件，以及對其執行快速動作。

>[!ENDSHADEBOX]

若要顯示&#x200B;**[!UICONTROL 選件]**&#x200B;資料庫，請按一下[!DNL Target] UI頂端的&#x200B;**[!UICONTROL 選件]**&#x200B;標籤。

![產品建議頁面](assets/offers-page-new.png)

**[!UICONTROL 選件]**&#x200B;資料庫包含透過[!DNL Target Standard/Premium]、[!DNL Target Classic]、[!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services] (AMS)和API設定的選件。 在 [!DNL Target Classic] 或其他解決方案中建立的產品建議，都可以在 [!DNL Target Standard/Premium] 中編輯。 透過[!DNL Adobe Target] API或[!DNL Adobe Target] MCP伺服器建立的選件也可在[!DNL Target] UI中編輯。

程式庫提供所有程式碼和影像選件的概觀，其中包含下列在熒幕擷取畫面中編號的元素：

1. **左側導覽邊欄**：在&#x200B;**[!UICONTROL 代碼選件]**&#x200B;和&#x200B;**[!UICONTROL 影像選件]**&#x200B;的顯示之間切換。
1. **[!UICONTROL 顯示資料夾] / [!UICONTROL 隱藏資料夾]**&#x200B;圖示（ ![顯示篩選器/隱藏篩選器圖示](/help/main/assets/icons/RailLeft.svg) ）：切換選件資料夾結構的顯示。 如需詳細資訊，請參閱[建立選件資料夾](/help/main/c-experiences/c-manage-content/create-content-folder.md)。
1. **[!UICONTROL 顯示篩選器]**&#x200B;圖示（ ![顯示篩選器圖示](/help/main/assets/icons/Filter.svg) ）：依&#x200B;**[!UICONTROL 型別]**、**[!UICONTROL Source]**&#x200B;和&#x200B;**[!UICONTROL AEM型別]**&#x200B;篩選選件。 如需詳細資訊，請參閱[篩選選件資料庫](#filters)。
1. **搜尋欄位**： **[!UICONTROL 在]**&#x200B;欄位中搜尋，可快速尋找優惠方案或減少資料庫中顯示的優惠方案數目。 搜尋涵蓋&#x200B;**[!UICONTROL 選件名稱]**、**[!UICONTROL AEM路徑]**&#x200B;和&#x200B;**[!UICONTROL AEM標籤]**。 搜尋選項會持續工作階段。
1. **[!UICONTROL 建立資料夾]**：建立資料夾以存放程式碼選件、影像選件和其他資料夾，這會建立子資料夾結構。 如需詳細資訊，請參閱[建立選件資料夾](/help/main/c-experiences/c-manage-content/create-content-folder.md)。
1. **[!UICONTROL 建立選件]**：建立選件。 如需每種選件型別的詳細資訊，請參閱：

   * HTML 購買選項
   * [json選件](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [重新導向購買選項](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [遠端購買選項](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **大量作業核取方塊** （ ![大量作業圖示](/help/main/assets/icons/Rectangle.svg) ）： Select所有選件或特定選件可對其執行大量作業。 可用的動作取決於許可權和選件狀態。 如需詳細資訊，請參閱[執行快速動作](#quick-actions)。
1. **[!UICONTROL 名稱]**：每個選件的名稱。 按一下表格標題，依名稱的字母遞增或遞減順序排序清單。 每個名稱旁有兩個圖示：

   * **[!UICONTROL 快速資訊]**&#x200B;圖示（![快速資訊圖示](/help/main/assets/icons/InfoOutline.svg) ）會在快顯示卡片中顯示選件的詳細資訊。
   * **[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg) ）會開啟快速動作的功能表： **[!UICONTROL 編輯]**、**[!UICONTROL 複製]**、**[!UICONTROL 刪除]**&#x200B;以及&#x200B;**[!UICONTROL 移動]**，視許可權和選件狀態而定。

   如需詳細資訊，請參閱[執行快速動作](#quick-actions)。

1. **[!UICONTROL 型別]**：選件型別： **[!UICONTROL HTML選件]**、[[!UICONTROL 重新導向選件]](/help/main/c-experiences/c-manage-content/offer-redirect.md)、[[!UICONTROL 遠端選件]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)和[[!UICONTROL JSON選件]](/help/main/c-experiences/c-manage-content/create-json-offer.md)。
1. **[!UICONTROL Source]**：建立選件的位置： [!DNL Adobe Target]、[!DNL Adobe Target Classic]或[!DNL Adobe Experience Manager]。
1. **[!UICONTROL 上次更新時間]**：上次修改優惠方案的日期與時間，以及修改者。 按一下表格標題，依日期以遞增或遞減順序排序清單。

## 篩選優惠資料庫 {#filters}

**[!UICONTROL 顯示篩選器]**&#x200B;圖示（![顯示篩選器圖示在選件頁面](/help/main/assets/icons/Filter.svg) ）依下列類別篩選選件：

* **[!UICONTROL 型別]**： **[!UICONTROL HTML選件]**、[[!UICONTROL 重新導向選件]](/help/main/c-experiences/c-manage-content/offer-redirect.md)、[[!UICONTROL 遠端選件]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)和[[!UICONTROL JSON選件]](/help/main/c-experiences/c-manage-content/create-json-offer.md)。
* **[!UICONTROL Source]**： [!DNL Adobe Target]、[!DNL Adobe Target Classic]和[!DNL Adobe Experience Manager]。
* **AEM型別**： [內容片段](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md)和[體驗片段](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)。 如需片段型別的詳細資訊，請參閱[AEM體驗片段和內容片段概觀](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)。

篩選器是工作階段持續性的。

## 執行快速動作 {#quick-actions}

可透過每個選件旁的圖示使用快速動作。

### 快速資訊 {#section_6B059DD121434E6292CAB393507D010E}

選件名稱旁的&#x200B;**[!UICONTROL 快速資訊]**&#x200B;圖示（![快速資訊圖示](/help/main/assets/icons/InfoOutline.svg) ）會在快顯示卡中顯示選件的定義，而不開啟選件。 卡片會顯示下列資訊，而可用的選項取決於選件型別（**[!UICONTROL HTML選件]**、[[!UICONTROL JSON選件]](/help/main/c-experiences/c-manage-content/create-json-offer.md)、[[!UICONTROL 重新導向選件]](/help/main/c-experiences/c-manage-content/offer-redirect.md)或[[!UICONTROL 遠端選件]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)）：

* **[!UICONTROL 名稱]**
* **[!UICONTROL 選件ID]**
* **[!UICONTROL 類型]**
* **[!UICONTROL 上次修改時間]**

卡片的&#x200B;**[!UICONTROL 檢視完整詳細資料]**&#x200B;連結會顯示代碼選件的屬性以及參考它的活動，包括&#x200B;**[!UICONTROL 已上線活動]**&#x200B;和&#x200B;**[!UICONTROL 非使用中活動]**。 此資訊有助於避免在編輯選件時對其他活動造成影響。 不適用於影像選件。

### 更多動作

**[!UICONTROL 代碼選件]**&#x200B;和&#x200B;**[!UICONTROL 影像選件]**&#x200B;的可用動作稍有不同。

#### [!UICONTROL 代碼選件]選項

選件名稱旁的&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg) ）會開啟快速動作功能表。 下列動作可供使用，視許可權和選件狀態而定：

* **[!UICONTROL 編輯]**
* **[!UICONTROL 副本]**
* **[!UICONTROL 刪除]**
* **[!UICONTROL 移動]**：若要將一或多個專案移至資料夾，請按一下專案旁的&#x200B;**[!UICONTROL 移動]**、按一下資料夾，然後按一下&#x200B;**[!UICONTROL 移動]**。

許可權會決定要顯示哪些選項。 例如，具有&#x200B;**[!UICONTROL 觀察者]**&#x200B;許可權的使用者無權使用&#x200B;**[!UICONTROL 複製]**&#x200B;選項。

如需有關選件和資料夾可用工作的詳細資訊，請參閱[使用資料庫中的內容](/help/main/c-experiences/c-manage-content/assets-working.md)。

#### [!UICONTROL 影像選件]選項

在&#x200B;**[!UICONTROL 影像選件]**&#x200B;索引標籤上，暫留在影像選件或資料夾上，然後按一下工作的圖示。 可使用下列選項:

* **[!UICONTROL Select]**
* **[!UICONTROL 下載]**
* **[!UICONTROL 檢視屬性]**
* **[!UICONTROL 更多動作]**
* **[!UICONTROL 編輯]**
* **[!UICONTROL 註釋]**
* **[!UICONTROL 副本]**

如需有關選件和資料夾可用工作的詳細資訊，請參閱[使用資料庫中的內容](/help/main/c-experiences/c-manage-content/assets-working.md)。

>[!NOTE]
>
>影像選件不是[企業使用者許可權](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)模型的一部分。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}

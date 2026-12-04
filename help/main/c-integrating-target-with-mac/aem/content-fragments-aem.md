---
keywords: 體驗;JSON;AEM;Adobe Experience Manager;匯出至 Adobe Target;內容片段;片段;CF;cf;無頭;個人化;實驗
description: 瞭解如何在[!DNL Adobe Target]活動中使用[!DNL Adobe Experience Manager] [!UICONTROL 內容片段]。
title: AEM [!UICONTROL 內容片段]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# AEM [!UICONTROL 內容片段] {#aem-content-fragments}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定[!DNL Adobe Experience Manager] (AEM) **[!UICONTROL 內容片段]**，以及如何在[!DNL Target]活動中使用這些片段。

>[!ENDSHADEBOX]

在[!DNL Adobe Experience Manager] (AEM)中建立的&#x200B;**[!UICONTROL 內容片段]** (CF)可用於[!DNL Target]活動，以協助Headless個人化和實驗。

如需支援&#x200B;**[!UICONTROL 體驗片段]**&#x200B;和&#x200B;**[!UICONTROL 內容片段]**&#x200B;的活動型別和撰寫器，以及如需這兩個片段型別的詳細資訊，請參閱[AEM體驗片段和內容片段概觀](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability)。

## 要求 {#requirements}

此功能需要[!DNL Adobe Experience Manager as a Cloud Service]客戶帳戶，因此必須使用[[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=zh-Hant){target=_blank}。 客戶代表可協助確保符合使用此功能的需求。

請連絡[Adobe Target客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)以啟用整合，並取得驗證詳細資料。

## 在[!DNL AEM]中設定[!UICONTROL 內容片段] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

若要匯出&#x200B;**[!UICONTROL 內容片段]**&#x200B;以用於[!DNL Target]活動，必須在[!DNL AEM]中執行一些初步步驟。 以下檔案提供相關說明：

| 任務 | 文件 |
|---|---|
| 正在將&#x200B;**[!UICONTROL 內容片段]**&#x200B;匯出至[!DNL Target] | [將內容片段匯出至Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=zh-Hant){target=_blank} |
| 設計、建立、組織及發佈&#x200B;**[!UICONTROL 內容片段]** | [[!UICONTROL 內容片段]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=zh-Hant){target=_blank}和[使用內容片段](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=zh-Hant){target=_blank} |

## 在[!DNL Target]個活動中使用[!UICONTROL 內容片段] {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

執行上述工作後，**[!UICONTROL 內容片段]**&#x200B;會顯示在[!DNL Target]的&#x200B;**[!UICONTROL 選件]**&#x200B;頁面上。

### 匯入行為 {#import-behavior}

以下幾點說明&#x200B;**[!UICONTROL 內容片段]**&#x200B;如何匯入[!DNL Target]：

* [!DNL Target]目前每十分鐘會尋找要匯入的&#x200B;**[!UICONTROL 內容片段]**。 匯入的&#x200B;**[!UICONTROL 內容片段]**&#x200B;應該會在10分鐘內於[!DNL Target]內提供，但此時間範圍應會縮短。
* **[!UICONTROL 內容片段]**&#x200B;已匯入至[!DNL Target]做為JSON選件。 **[!UICONTROL 內容片段]**&#x200B;的「主要」版本仍保留在[!DNL AEM]中。 無法在[!DNL Target]中編輯&#x200B;**[!UICONTROL 內容片段]**。
* 無法使用[!DNL Adobe I/O]建立&#x200B;**[!UICONTROL 內容片段]**。 使用AEM建立&#x200B;**[!UICONTROL 內容片段]**，如上所述。
* 如果&#x200B;**[!UICONTROL 內容片段]**&#x200B;在AEM中更新，則必須將其發佈並再次匯出到[!DNL Target]，以便[!DNL Target]可以使用最新的變更。

### 在Target中檢視內容片段 {#view-fragments}

優惠方案清單可由&#x200B;**[!UICONTROL HTML XF]**、**[!UICONTROL JSON XF]**&#x200B;和&#x200B;**[!UICONTROL 內容片段]**&#x200B;篩選和搜尋，以區別匯出至[!DNL Target]的不同優惠方案型別。

![依據內容片段類型進行篩選：Target UI 中的 HTML 或 JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

若要檢視有關&#x200B;**[!UICONTROL 內容片段]**&#x200B;的其他資訊，請在清單中將滑鼠游標停留在它上，然後按一下&#x200B;**[!UICONTROL 檢視]**&#x200B;圖示![資訊圖示](/help/main/assets/icons/InfoOutline.svg)。 此資訊包括&#x200B;**[!UICONTROL 名稱]**、**[!UICONTROL 型別]**、**[!UICONTROL 選件ID]**、**[!UICONTROL 選件路徑]**&#x200B;和最後的修改。 按一下&#x200B;**[!UICONTROL 檢視完整詳細資料]**&#x200B;以檢視參考此優惠方案的活動。

### 在活動中使用內容片段 {#consume-fragments}

**[!UICONTROL 內容片段]**&#x200B;僅能在[!DNL Target]個使用[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)的活動中使用。 *無法*&#x200B;在使用&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)的[!DNL Target]活動中使用，因為&#x200B;**[!UICONTROL 內容片段]**&#x200B;會匯出為[!DNL Target]中的JSON，且無法在使用[VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)建立的活動中使用。

>[!TIP]
>
>使用包含&#x200B;**[!UICONTROL 內容片段]**&#x200B;的人工智慧、機器學習與建議：
>
>* 若要充分利用[!DNL Target] AI和ML功能，請在建立&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動時選取[自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)或[自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。
>
>* **[!UICONTROL 在[!DNL Recommendations]活動中不支援內容片段]**。 不過，若要使用&#x200B;**[!UICONTROL 內容片段]**&#x200B;提供建議，請建立&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動（包括&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**）或&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動，以及[包含建議作為選件](/help/main/c-recommendations/recommendations-as-an-offer.md)。

下列步驟會將&#x200B;**[!UICONTROL 內容片段]**&#x200B;插入&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;中的體驗。

1. 在[!DNL Target]中，在[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)中建立或編輯體驗時，請在頁面上選取要插入[!DNL AEM]內容的位置，然後選取「**[!UICONTROL 變更內容片段]**」以顯示「**[!UICONTROL 變更內容片段]**」清單。

   **[!UICONTROL 內容片段]**&#x200B;清單顯示在[!DNL AEM]中建立的內容，現在可從[!DNL Target]中以原生方式使用。

1. Select所需的&#x200B;**[!UICONTROL 內容片段]**，然後按一下&#x200B;**[!UICONTROL 儲存]**。

1. 完成活動的設定。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}

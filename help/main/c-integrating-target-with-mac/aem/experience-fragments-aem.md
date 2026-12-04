---
keywords: 體驗；JSON；AEM；Adobe Experience Manager；匯出至 Adobe Target；體驗片段；片段；XF
description: 瞭解如何在[!DNL Adobe Target]活動中使用[!DNL Adobe Experience Manager] [!UICONTROL 體驗片段]。
title: AEM [!UICONTROL 體驗片段]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# AEM [!UICONTROL 體驗片段] {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定[!DNL Adobe Experience Manager] (AEM) **[!UICONTROL 體驗片段]**，以及如何在[!DNL Target]活動中使用這些片段。

>[!ENDSHADEBOX]

在[!DNL Adobe Experience Manager] (AEM)中建立的&#x200B;**[!UICONTROL 體驗片段]** (XF)可用於[!DNL Target]個活動，以輔助最佳化和個人化。

如需支援&#x200B;**[!UICONTROL 體驗片段]**&#x200B;和&#x200B;**[!UICONTROL 內容片段]**&#x200B;的活動型別和撰寫器，以及如需這兩個片段型別的詳細資訊，請參閱[AEM體驗片段和內容片段概觀](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability)。

## 要求 {#requirements}

此功能需要[!DNL Adobe Experience Manager] (AEM)客戶帳戶。 必須在[!DNL Target]內布建&#x200B;**[!UICONTROL 體驗片段]**&#x200B;功能，且必須使用[!DNL AEM] as a Cloud Service或[!DNL AEM] 6.5 （或更新版本）。 客戶代表可協助確保符合以下需求以使用此功能：

| 產品 | 需求 |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service或[!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | [!DNL Adobe Target Standard] 或 [!DNL Adobe Target Premium] 帳戶 |

請連絡[Adobe Target客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)以啟用整合，並取得驗證詳細資料。

## 在[!DNL AEM]中設定[!UICONTROL 體驗片段] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

若要在[!DNL Target]中使用[!DNL AEM] **[!UICONTROL 體驗片段]**，必須執行下列步驟。

### 步驟 1：將 [!DNL AEM] 和 [!DNL Target] 整合

整合的說明請參閱以下檔案：

| 版本 | 文件 |
|---|---|
| [!DNL AEM] as a Cloud Service | [與Adobe Target整合](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [使用Adobe I/O與Adobe Target整合](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=zh-Hant){target=_blank} |
| [!DNL AEM] 6.5 | [選擇使用Adobe Analytics和Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=zh-Hant){target=_blank} |

### 步驟 2：建立體驗片段

**[!UICONTROL 體驗片段]**&#x200B;是在[!DNL AEM]中建立。 如需詳細資訊，請參閱下列檔案：

| 版本 | 文件 |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL 體驗片段]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=zh-Hant){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL 體驗片段]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=zh-Hant){target=_blank} |

### 步驟3：設定[!DNL AEM]與[!DNL Target]共用[!UICONTROL 體驗片段]

下列步驟假設組織中有人已建立[!DNL Adobe Target]組態。

1. 從[!DNL AEM]中，選取所需的&#x200B;**[!UICONTROL 體驗片段]**&#x200B;或其收納資料夾，然後按一下&#x200B;**[!UICONTROL 內容]**。

1. 按一下&#x200B;**[!UICONTROL 雲端服務]**&#x200B;標籤，然後從&#x200B;**[!UICONTROL Cloud Service設定]**&#x200B;下拉式清單中，選取&#x200B;**[!UICONTROL Adobe Target]**。

1. 按一下&#x200B;**[!UICONTROL 「儲存並關閉」]**。

### 步驟4：發佈[!UICONTROL 體驗片段]並將其匯出至[!DNL Target]

逐步指示取決於[!DNL AEM]版本：

| 版本 | 文件 |
|---|---|
| [!DNL AEM] as a Cloud Service | [將[!UICONTROL 體驗片段]匯出至Adobe Target](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [將體驗片段匯出至目標](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=zh-Hant){target=_blank} |

## 在[!DNL Target]個活動中使用[!UICONTROL 體驗片段] {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

執行上述工作後，**[!UICONTROL 體驗片段]**&#x200B;會顯示在[!DNL Target]的&#x200B;**[!UICONTROL 選件]**&#x200B;頁面上。

### 匯入行為 {#import-behavior}

以下幾點說明&#x200B;**[!UICONTROL 體驗片段]**&#x200B;如何匯入[!DNL Target]：

* [!DNL Target]目前每十分鐘會尋找要匯入的&#x200B;**[!UICONTROL 體驗片段]**。 匯入的&#x200B;**[!UICONTROL 體驗片段]**&#x200B;應該會在10分鐘內於[!DNL Target]內提供，但日後所需時間會縮短。
* **[!UICONTROL 體驗片段]**&#x200B;會以HTML或JSON選件的形式匯入至[!DNL Target]。 **[!UICONTROL 體驗片段]**&#x200B;的「主要」版本仍保留在[!DNL AEM]中。 無法在[!DNL Target]中編輯&#x200B;**[!UICONTROL 體驗片段]**。
* 無法使用[!DNL Adobe Developer]建立&#x200B;**[!UICONTROL 體驗片段]**。 使用AEM建立&#x200B;**[!UICONTROL 體驗片段]**，如上所述。
* 如果&#x200B;**[!UICONTROL 體驗片段]**&#x200B;在AEM中更新，則必須將其發佈並再次匯出到[!DNL Target]，以便[!DNL Target]可以使用最新的變更。

### 在Target中檢視體驗片段 {#view-fragments}

選件清單可由&#x200B;**[!UICONTROL HTML XF]**&#x200B;和&#x200B;**[!UICONTROL JSON XF]**&#x200B;篩選和搜尋，以區別匯出至[!DNL Target]的&#x200B;**[!UICONTROL 體驗片段]**&#x200B;型別。

![依據體驗片段類型進行篩選：Target UI 中的 HTML 或 JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

若要檢視有關&#x200B;**[!UICONTROL 體驗片段]**&#x200B;的其他資訊，請在清單中將滑鼠游標停留在它上，然後按一下&#x200B;**[!UICONTROL 檢視]**&#x200B;圖示![資訊圖示](/help/main/assets/icons/InfoOutline.svg)。 此資訊包括&#x200B;**[!UICONTROL 名稱]**、**[!UICONTROL 型別]**、**[!UICONTROL 選件ID]**、**[!UICONTROL 選件路徑]**&#x200B;和最後的修改。 按一下&#x200B;**[!UICONTROL 檢視完整詳細資料]**&#x200B;以檢視參考此優惠方案的活動。

![體驗片段資訊快顯視窗](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### 在活動中使用體驗片段 {#consume-fragments}

**[!UICONTROL 體驗片段]**&#x200B;可在[!DNL Target]個活動中使用[視覺化體驗撰寫器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)和[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)。

>[!TIP]
>
>使用包含&#x200B;**[!UICONTROL 體驗片段]**&#x200B;的人工智慧、機器學習與建議：
>
>* 若要充分利用[!DNL Target] AI和ML功能，請在建立活動時選取[自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)或[自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。
>
>* **[!UICONTROL 體驗片段]**&#x200B;在[!DNL Recommendations]活動中不受支援。 不過，若要使用&#x200B;**[!UICONTROL 體驗片段]**&#x200B;提供建議，請建立&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動（包括&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**）或&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動，以及[將建議作為選件](/help/main/c-recommendations/recommendations-as-an-offer.md)。

#### 使用VEC取用體驗片段 {#consume-vec}

1. 在[!DNL Target]中，在[視覺化體驗撰寫器](/help/main/c-experiences/experiences.md#experiences-overview)中建立或編輯體驗時，請按一下頁面上要插入[!DNL AEM]內容的位置，然後按一下&#x200B;**[!UICONTROL 取代內容]** > **[!UICONTROL 體驗片段]**&#x200B;以顯示&#x200B;**[!UICONTROL 體驗片段]**&#x200B;對話方塊。

   **[!UICONTROL 體驗片段]**&#x200B;對話方塊會顯示在[!DNL AEM]中建立的內容，這些內容現在可從[!DNL Target]中以原生方式使用。

   >[!NOTE]
   >
   >**[!UICONTROL 取代內容]**&#x200B;選項不適用於影像。 若要將此選項用於影像，請按一下包含所需影像的容器元素。

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Select所需的&#x200B;**[!UICONTROL 體驗片段]**，然後按一下&#x200B;**[!UICONTROL 新增]**。

1. 完成活動的設定。 設定取決於活動型別：

   | 活動類型 | 文件 |
   |---|---|
   | **[!UICONTROL A/B 測試]** | [建立 A/B 測試](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL 自動分配]** | [自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL 自動鎖定目標]** | [自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [建立Automated Personalization活動](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL 體驗鎖定]** (XT) | [建立體驗鎖定目標活動](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **[!UICONTROL A/B測試]**&#x200B;或&#x200B;**[!UICONTROL XT]**&#x200B;活動中的&#x200B;**建議** | [Recommendations作為選件](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>在[!DNL Target]中匯出為JSON的&#x200B;**[!UICONTROL 體驗片段]**&#x200B;無法用於使用VEC建立的活動。 VEC型活動中只支援HTML **[!UICONTROL 體驗片段]**。 若要使用JSON **[!UICONTROL 體驗片段]**，請在使用[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)建立的活動中使用這些片段。

#### 使用表單式體驗撰寫器取用體驗片段 {#consume-fbec}

1. 在[!DNL Target]中，在[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)中建立或編輯體驗時，在頁面上選取要插入[!DNL AEM]內容的位置，按一下&#x200B;**[!UICONTROL 更多詳細資料]**&#x200B;圖示（![更多詳細資料圖示](/help/main/assets/icons/MoreSmall.svg)），然後選取&#x200B;**[!UICONTROL 變更體驗片段]**&#x200B;以顯示&#x200B;**[!UICONTROL 變更體驗片段]**&#x200B;對話方塊。

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   **[!UICONTROL 體驗片段]**&#x200B;對話方塊會顯示在[!DNL AEM]中建立的內容，這些內容現在可從[!DNL Target]中以原生方式使用。

1. Select所需的&#x200B;**[!UICONTROL 體驗片段]**，然後按一下&#x200B;**[!UICONTROL 新增]**。

1. 完成活動的設定。

## 從匯出至[!DNL Target]的[!UICONTROL 體驗片段]中移除clientlibs和無關的HTML {#remove-clientlibs}

當&#x200B;**[!UICONTROL 體驗片段]**&#x200B;選件在AEM傳送的頁面上與[!DNL Target]搭配使用時，目標頁面已包含必要的使用者端資料庫。 選件中也不需要無關的HTML元素。

有時整個HTML頁面會包裝&#x200B;**[!UICONTROL 體驗片段]**&#x200B;並導致問題。 請確定&#x200B;**[!UICONTROL 體驗片段]**&#x200B;是HTML的一小部分，而不是具有HTML、HEAD、BODY等的完整HTML頁面。

如需詳細資訊，請參閱[AEM 6.5：從匯出至Target](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}的[!UICONTROL 體驗片段]移除clientlibs。

## 訓練影片：將AEM [!UICONTROL 體驗片段]與[!DNL Adobe Target]搭配使用 {#training-video}

下列影片說明如何設定和使用&#x200B;**[!UICONTROL 體驗片段]**：

>[!VIDEO](https://video.tv.adobe.com/v/22383)

>[!NOTE]
>
>已移除在4:54討論的[!DNL AEM]深層連結功能。

如需詳細資訊，請參閱[搭配Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=zh-Hant)使用[!UICONTROL 體驗片段]。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}

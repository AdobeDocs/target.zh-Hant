---
keywords: 表單式體驗撰寫器; 表單式撰寫器; 細分
description: 瞭解如何使用Adobe [!DNL Target]表單式體驗撰寫器來建立非視覺體驗。 當VEC無法使用或不實用的情況下，使用此撰寫器。
title: 如何使用表單式體驗撰寫器？
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# 表單式體驗撰寫器 {#form-experience-composer}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用[!DNL Adobe Target] **[!UICONTROL 表單式體驗撰寫器]**&#x200B;為活動建立體驗和選件。

>[!ENDSHADEBOX]

**[!UICONTROL 表單式體驗撰寫器]**&#x200B;是建立活動體驗與選件的非視覺化介面。 當&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)無法使用或不實際時（例如，在電子郵件、資訊站和語音助理中傳送體驗和選件），請將其用於&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL 體驗鎖定目標]**、**[!UICONTROL Automated Personalization]**&#x200B;和&#x200B;**[!UICONTROL Recommendations]**&#x200B;活動。

**[!UICONTROL Recommendations]**&#x200B;活動不包含體驗。 請改為選取條件和設計。 選取數個條件或設計時，[!DNL Target]會自動產生體驗。

## 開啟撰寫器

從活動建立對話方塊開始，以開啟&#x200B;**[!UICONTROL 表單式體驗撰寫器]**。

1. 按一下&#x200B;**[!UICONTROL 建立活動]**，然後選取活動型別： **[!UICONTROL A/B測試]**、**[!UICONTROL 體驗鎖定目標]**、**[!UICONTROL Automated Personalization]**&#x200B;或&#x200B;**[!UICONTROL 建議]**。

1. 在&#x200B;**[!UICONTROL 建立活動]**&#x200B;對話方塊中，選取&#x200B;**[!UICONTROL 表單]**。

   ![](assets/form_1.png)

1. （視條件而定）針對[!DNL Target Premium]客戶，從&#x200B;**[!UICONTROL 選擇Workspace]**&#x200B;下拉式清單中選取[工作區](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。

   **[!UICONTROL 選擇Workspace]**&#x200B;選項是[[!DNL Target Premium]](/help/main/c-intro/intro.md#premium)功能，可能不會以[!DNL Target Standard]授權顯示。

1. Select a屬性。

1. 按一下&#x200B;**[!UICONTROL 建立]**。

   撰寫器隨即開啟。 **[!UICONTROL Recommendations]**&#x200B;活動的畫面不同，因為該活動型別沒有體驗。

## 設定活動

每個活動都需要名稱、至少一個位置以及合格對象。

1. 按一下「**[!UICONTROL 重新命名]**」圖示（「![重新命名」圖示](/help/main/assets/icons/MoreSmallListVert.svg)）、按一下「**[!UICONTROL 重新命名]**」、輸入活動的名稱，然後按一下「**[!UICONTROL 儲存]**」。

   {{activity-name-rules}}

1. 從&#x200B;**[!UICONTROL Select位置]**&#x200B;下拉式清單中，從可用位置清單中選取位置。

   您也可以輸入未列出的位置，例如尚未在頁面上建立或檢視mbox時。 請謹慎輸入地點名稱：如果拼字或大寫與mbox呼叫不同，則活動不會傳送。 手動輸入的位置會儲存到該活動的位置清單中，以便從&#x200B;**[!UICONTROL Select位置]**&#x200B;下拉式清單中再次選取。

   >[!NOTE]
   >
   >手動輸入的位置僅會儲存在活動內容中。 它是在進行內容傳遞呼叫時建立。 之後，它便可在其他活動、對象和其他位置下拉式清單中使用。

   ![](assets/form_2.png)

1. 按一下&#x200B;**[!UICONTROL 新增對象細分]**，選取一或多個[對象](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)，然後按一下&#x200B;**[!UICONTROL 完成]**。

   在&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;中，完整的對象功能已取代細分。 現有活動的微調已移轉至[僅限於此活動的對象](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483)。

## 將內容新增至位置 {#add-content}

從&#x200B;**[!UICONTROL Content]**&#x200B;區段的進階功能表（![進階功能表圖示](/help/main/assets/icons/MoreSmallList.svg)）中，選取要在位置中傳送的內容型別，然後指定該內容。 可用的選項取決於活動型別。

![](assets/form_3.png)

### Select現有內容

使用這些選項來傳遞[!DNL Target]中已存在的內容。

* **[!UICONTROL 變更HTML選件]**：選取現有的HTML選件。
* **[!UICONTROL 變更JSON選件]**：選取現有的JSON選件。
* **[!UICONTROL 變更影像選件]**：選取儲存在[!DNL Target]內容資料庫中的影像。 若要新增連結至影像（點進、目的地、登陸頁面等）：

  1. 按一下&#x200B;**[!UICONTROL 「變更影像選件」]**。
  1. Select影像，然後按一下&#x200B;**[!UICONTROL 編輯連結]**。
  1. 輸入URL或選取網站頁面，然後按一下[更新]。**&#x200B;**

* **[!UICONTROL 變更體驗片段]**：選取體驗片段。 請參閱[體驗片段](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)。
* **[!UICONTROL 變更內容片段]**：選取內容片段。 請參閱[內容片段](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md)。
* **[!UICONTROL 變更重新導向選件]**：選取現有的重新導向選件。 請參閱[建立重新導向選件](/help/main/c-experiences/c-manage-content/offer-redirect.md)。
* **[!UICONTROL 變更遠端選件]**：選取現有的遠端選件。 請參閱[建立遠端選件](/help/main/c-experiences/c-manage-content/about-remote-offers.md)。

### 建立新內容

使用這些選項為位置建立新的代碼選件。

**建立HTML選件：**

1. 在&#x200B;**[!UICONTROL 內容]**&#x200B;區段的進階功能表（![進階功能表圖示](/help/main/assets/icons/MoreSmallList.svg)）中，按一下&#x200B;**[!UICONTROL 建立HTML選件]**。
1. 輸入選件名稱。
1. 在&#x200B;**[!UICONTROL 代碼]**&#x200B;方塊中輸入或貼上HTML代碼。
1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

**建立JSON選件：**

1. 在&#x200B;**[!UICONTROL 內容]**&#x200B;區段的進階功能表（![進階功能表圖示](/help/main/assets/icons/MoreSmallList.svg)）中，按一下&#x200B;**[!UICONTROL 建立JSON選件]**。

1. 輸入選件名稱。

1. 在&#x200B;**[!UICONTROL 代碼]**&#x200B;方塊中輸入或貼上JSON代碼。

1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

### 新增建議或優惠決定

* **[!UICONTROL 新增建議]**：可用於&#x200B;**[!UICONTROL 建議]**&#x200B;活動。 在Select中指定頁面型別，然後依照介面的步驟操作。 所選條件卡片也包含編輯這些條件的直接連結。 請參閱[建立建議活動](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)。
* **[!UICONTROL 新增優惠決定]**：僅適用於手動&#x200B;**[!UICONTROL A/B測試]**&#x200B;和&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動，可在三步驟引導式工作流程的&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;頁面上取得。 將在[!DNL Adobe Journey Optimizer]中建立的選件新增至活動，以透過Offer Decisioning提供最佳的動態選件和體驗。 請參閱[使用優惠決定](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md)。

## 完成活動

定義內容後，視需要新增更多位置，並繼續活動工作流程。

1. （選擇性，適用於&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL Automated Personalization]**&#x200B;和&#x200B;**[!UICONTROL 體驗鎖定目標]**&#x200B;活動）若要在其他位置傳送內容，請按一下&#x200B;**[!UICONTROL 新增位置]**，然後設定位置和內容。

1. 按一下「下一步&#x200B;**&#x200B;**」，然後完成活動型別的其餘步驟：

   * [建立 A/B 測試](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [建立體驗鎖定目標活動](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [建立推薦活動](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## 訓練影片：表單式撰寫器![教學課程徽章](/help/main/assets/tutorial.png)

此影片示範下列主題：

* 使用&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;建立活動。
* 瞭解何時使用&#x200B;**[!UICONTROL 表單式體驗撰寫器]**，而非&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**。
* 使用細分來鎖定位置。

>[!VIDEO](https://video.tv.adobe.com/v/3507889?captions=chi_hant)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}

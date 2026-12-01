---
keywords: 體驗；JSON；AEM；Adobe Experience Manager；匯出至 Adobe Target；體驗片段；片段；XF
description: 瞭解如何在[!DNL Adobe Target]活動中使用[!DNL Adobe Experience Manager] [!UICONTROL 體驗片段]。
title: 如何使用[!DNL Adobe Experience Manager] (AEM) [!UICONTROL 體驗片段]？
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1449'
ht-degree: 28%
---
# AEM [!UICONTROL 體驗片段]

在[!DNL Target]個活動中使用[!DNL Adobe Experience Manager] (AEM)中建立的[!UICONTROL 體驗片段] (XF)來協助最佳化和個人化。

## 考量事項

當您在[!DNL Target]中使用AEM [!UICONTROL 體驗片段]時，請考量下列事項：

* 您需為 [!DNL Adobe Experience Manager] (AEM) 客戶才能使用此功能。 如需詳細資訊，請參閱下方的[要求](#requirements)。
* [!UICONTROL 體驗片段]和[!UICONTROL 內容片段]可用於下列活動型別：

  * [[!UICONTROL A/B 測試]](/help/main/c-activities/t-test-ab/test-ab.md)
  * [[!UICONTROL 自動分配]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
  * [[!UICONTROL 自動鎖定目標]](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
  * [[!UICONTROL Automated Personalization] (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md)
  * [[!UICONTROL 體驗鎖定] (XT)](/help/main/c-activities/t-experience-target/experience-target.md)

* [!UICONTROL 體驗片段]和[!UICONTROL 內容片段]不適用於下列活動型別：

  * [[!UICONTROL 多變數測試] (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)
  * [[!UICONTROL 推薦]](/help/main/c-recommendations/recommendations.md)

* 您可以使用[視覺化體驗撰寫器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)和[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)，在[!DNL Target]個活動中使用[!UICONTROL 體驗片段]。

若要深入瞭解AEM [!UICONTROL 體驗片段]和[!UICONTROL 內容片段]，請參閱[AEM [!UICONTROL 體驗片段]和內容片段概觀](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)。

## 要求 {#requirements}

您必須在[!DNL Target]中布建[!UICONTROL 體驗片段]功能。 此外，您必須使用 [!DNL AEM] as a Cloud Service 或 [!DNL AEM] 6.4 (或更新版本)。 您的客戶代表可協助確認您是否符合使用此功能的要求。

* [!DNL Adobe Experience Manager] as a Cloud Service
* [!DNL Adobe Experience Manager] 6.5
* [!DNL Adobe Experience Manager] 6.4
* [!DNL Adobe Target Standard] 或 [!DNL Adobe Target Premium] 帳戶

[!DNL Adobe Experience Manager] 6.3 和 6.4 的生命週期已結束，不再受支援 (購買了延長支援的客戶除外)。

請和 [Adobe Target 客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)聯絡，以啟用整合並取得驗證的詳細資訊。

## 在[!DNL AEM]中建立和設定[!UICONTROL 體驗片段] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

若要在[!DNL Target]中使用[!DNL AEM] [!UICONTROL 體驗片段]，您必須執行下列步驟：

### 步驟 1：將 [!DNL AEM] 和 [!DNL Target] 整合

如需詳細資訊，請參閱：

* **AEM as a Cloud Service**： [在&#x200B;*Adobe Target as a Cloud Service*&#x200B;指南中與Experience Manager](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank}整合。
* **Adobe Developer**： [使用&#x200B;*管理使用手冊*&#x200B;檔案中的Adobe I/0](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=zh-Hant){target=_blank}與Adobe Target整合。
* **[!DNL AEM]6.5**： [在&#x200B;*Adobe Analytics 6.5*&#x200B;檔案中選擇使用Adobe Experience Manager和Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=zh-Hant){target=_blank}。
* **[!DNL AEM]6.4**： [在&#x200B;*Adobe Analytics 6.4*&#x200B;檔案中選擇使用Adobe Experience Manager和Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-release-information/aem-release-updates/previous-updates/aem-previous-versions.html?lang=zh-Hant){target=_blank}。

### 步驟 2：建立體驗片段

[!UICONTROL 體驗片段]是在[!DNL AEM]中建立。 如需詳細資訊，請參閱：

* **AEM as a Cloud Service**： *Experience Manager as a Cloud Service*&#x200B;指南中的[[!UICONTROL 體驗片段]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=zh-Hant){target=_blank}。
* *Adobe Experience Manager 6.5*&#x200B;檔案中的&#x200B;**[!DNL AEM]6.5**： [[!UICONTROL 體驗片段]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=zh-Hant){target=_blank}。
* *Adobe Experience Manager 6.4*&#x200B;檔案中的&#x200B;**[!DNL AEM]6.4**： [[!UICONTROL 體驗片段]](https://experienceleague.adobe.com/docs/experience-manager-64/authoring/authoring/experience-fragments.html?lang=zh-Hant){target=_blank}。

### 步驟3：設定[!DNL AEM]與[!DNL Target]共用[!UICONTROL 體驗片段]

1. 從[!DNL AEM]中，選取所需的[!UICONTROL 體驗片段]或其收納資料夾，然後按一下&#x200B;**[!UICONTROL 內容]**。
2. 按一下&#x200B;**[!UICONTROL 雲端服務]**&#x200B;標籤，然後從&#x200B;**[!UICONTROL Cloud Service設定]**&#x200B;下拉式清單中，選取&#x200B;**[!UICONTROL Adobe Target]**。

   上一步假設您的組織中有人已建立 [!DNL Adobe Target] 設定。

3. 按一下&#x200B;**[!UICONTROL 「儲存並關閉」]**。

### 步驟4：發佈[!UICONTROL 體驗片段]並將其匯出至[!DNL Target]

依據您的 [!DNL AEM] 版本的不同，請參閱以下連結以取得逐步說明：

* **AEM as a Cloud Service**： [在&#x200B;*Adobe Target as a Cloud Service*&#x200B;指南中，將[!UICONTROL 體驗片段]匯出至Experience Manager](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank}。
* **[!DNL AEM]6.5**： [在&#x200B;*Adobe Experience Manager 6.5*&#x200B;檔案中，將體驗片段匯出至Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=zh-Hant){target=_blank}。
* **[!DNL AEM]6.4**： [在&#x200B;*Adobe Experience Manager 6.4*&#x200B;檔案中，將體驗片段匯出至Target](https://experienceleague.adobe.com/docs/experience-manager-64/administering/integration/experience-fragments-target.html?lang=zh-Hant){target=_blank}。

## 在[!DNL Target]個活動中使用[!UICONTROL 體驗片段] {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

執行先前的工作後，[!UICONTROL 體驗片段]會顯示在[!DNL Target]的[!UICONTROL 選件]頁面上。

[!DNL Target]目前每十分鐘會尋找要匯入的[!UICONTROL 體驗片段]。 匯入的[!UICONTROL 體驗片段]應該會在10分鐘內於[!DNL Target]內提供，但日後所需時間會縮短。

[!UICONTROL 體驗片段]會以HTML或JSON選件的形式匯入至[!DNL Target]。 [!UICONTROL 體驗片段]「主要」版本仍保留在[!DNL AEM]中。 您無法在[!DNL Target]中編輯[!UICONTROL 體驗片段]。

您可以依[!UICONTROL HTML XF]和[!UICONTROL JSON XF]進行篩選和搜尋，以協助您區分匯出至[!DNL Target]的[!UICONTROL 體驗片段]型別。

![依據體驗片段類型進行篩選：Target UI 中的 HTML 或 JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

您可以將滑鼠停留在清單中的[!UICONTROL 體驗片段]上，然後按一下[!UICONTROL 檢視]圖示![資訊圖示](/help/main/assets/icons/InfoOutline.svg)來檢視有關[!UICONTROL 體驗片段]的其他資訊，包括其[!UICONTROL 名稱]、[!UICONTROL 型別]、[!UICONTROL 選件ID]、[!UICONTROL 選件路徑]和上次修改資訊。 按一下[!UICONTROL [!UICONTROL 檢視完整詳細資料]]以檢視參考此優惠方案的活動。

![體驗片段資訊快顯視窗](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

您可以使用[視覺化體驗撰寫器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)和[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)，在[!DNL Target]個活動中使用[!UICONTROL 體驗片段]。

>[!TIP]
>
>使用包含[!UICONTROL 體驗片段]的人工智慧、機器學習與建議：
>
>* 若要充分利用 [!DNL Target] AI 和 ML 功能，您可以在建立活動時選取[自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)或[自動個人化](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。
>
>* [!UICONTROL 體驗片段]在[!DNL Recommendations]活動中不受支援。 不過，若要使用[!UICONTROL 體驗片段]提供建議，您可以建立[!UICONTROL A/B測試]活動（包括[!UICONTROL 自動分配]和[!UICONTROL 自動鎖定目標]）或[!UICONTROL 體驗鎖定目標] (XT)活動，以及[包含建議作為選件](/help/main/c-recommendations/recommendations-as-an-offer.md)。

**使用VEC使用[!UICONTROL 體驗片段]：**

1. 在[!DNL Target]中，在[視覺化體驗撰寫器](/help/main/c-experiences/experiences.md#experiences-overview)中建立或編輯體驗時，按一下頁面上您要插入[!DNL AEM]內容的位置，然後按一下&#x200B;**[!UICONTROL 取代內容]** > **[!UICONTROL 體驗片段]**&#x200B;以顯示[!UICONTROL 體驗片段]對話方塊。

   [!UICONTROL 體驗片段]對話方塊會顯示在[!DNL AEM]中建立的內容，這些內容現在可從[!DNL Target]中以原生方式使用。

   >[!NOTE]
   >
   >[!UICONTROL 取代內容]選項不適用於影像。 如果您想將此選項用於影像，請按一下包含所需影像的容器元素。

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Select所需的[!UICONTROL 體驗片段]，然後按一下&#x200B;**[!UICONTROL 新增]**。
1. 完成活動的設定。

   如需有關設定各種活動類型的詳細資訊，請參閱下列主題:

   * **A/B 測試:** [建立 A/B 測試](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * **自動分配:** [自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)
   * **自動鎖定目標：**&#x200B;[自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
   * **Automated Personalization (AP):**&#x200B;[建立 Automated Personalization 活動](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity)
   * **體驗鎖定目標 (XT):** [建立體驗鎖定目標活動](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * **A/B 測試或 XT 活動中的建議：**&#x200B;[產品建議形式的建議](/help/main/c-recommendations/recommendations-as-an-offer.md)

   在[!DNL Target]中匯出為JSON的[!UICONTROL 體驗片段]無法用於使用VEC建立的活動；在VEC型活動中只支援HTML [!UICONTROL 體驗片段]。 如果您想要使用JSON [!UICONTROL 體驗片段]，請在使用[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)建立的活動中使用它們。

**使用[!UICONTROL 表單式體驗撰寫器]使用[!UICONTROL 體驗片段]：**

1. 在[!DNL Target]中，在[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)中建立或編輯體驗時，在頁面上選取您要插入[!DNL AEM]內容的位置，按一下&#x200B;**[!UICONTROL 更多詳細資料]**&#x200B;圖示（![更多詳細資料圖示](/help/main/assets/icons/MoreSmall.svg)），然後選取&#x200B;**[!UICONTROL 變更體驗片段]**&#x200B;以顯示[!UICONTROL 變更體驗片段]對話方塊。

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   [!UICONTROL 體驗片段]對話方塊會顯示在[!DNL AEM]中建立的內容，這些內容現在可從[!DNL Target]中以原生方式使用。

1. Select所需的[!UICONTROL 體驗片段]，然後按一下&#x200B;**[!UICONTROL 新增]**。
1. 完成活動的設定。

## 其他資訊

* [!DNL Target]目前每十分鐘會尋找要匯入的[!UICONTROL 體驗片段]。 匯入的[!UICONTROL 體驗片段]應該會在10分鐘內於[!DNL Target]內提供，但日後所需時間會縮短。
* [!UICONTROL 體驗片段]會以HTML或JSON選件的形式匯入至[!DNL Target]。 [!UICONTROL 體驗片段]「主要」版本仍保留在[!DNL AEM]中。 您無法在[!DNL Target]中編輯[!UICONTROL 體驗片段]。
* 您無法使用[!DNL Adobe Developer]建立[!UICONTROL 體驗片段]。 使用AEM建立[!UICONTROL 體驗片段]，如上所述。
* 如果您在AEM中更新[!UICONTROL 體驗片段]，[!UICONTROL 體驗片段]必須發佈並再次匯出到[!DNL Target]，以便[!DNL Target]可以使用最新的變更。

## 正在移除匯出至[!UICONTROL Target]的[!UICONTROL 體驗片段]中的clientlibs和無關HTML

在AEM傳送的頁面上使用[!UICONTROL 體驗片段]選件搭配[!DNL Target]時，目標頁面已包含必要的使用者端資料庫。 另請注意，產品建議中無關的 HTML 元素也不是必要的。

有時整個HTML頁面會包裝[!UICONTROL 體驗片段]並導致問題。 請確定[!UICONTROL 體驗片段]是HTML的一小部分，而不是具有HTML、HEAD、BODY等的完整HTML頁面。

如需詳細資訊，請參閱下列部落格： [AEM 6.5：從[[!UICONTROL 匯出至Target]](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}的體驗片段]移除clientlibs。

## 訓練影片：將AEM [!UICONTROL 體驗片段]與[!DNL Adobe Target]搭配使用

下列影片說明如何設定和使用[!UICONTROL 體驗片段]：

>[!VIDEO](https://video.tv.adobe.com/v/22383)

>[!NOTE]
>
>已移除在4:54討論的[!DNL AEM]深層連結功能。

如需詳細資訊，請參閱&#x200B;*AEM Sites影片和教學課程*&#x200B;頁面上的[搭配Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=zh-Hant)使用[!UICONTROL 體驗片段]。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}

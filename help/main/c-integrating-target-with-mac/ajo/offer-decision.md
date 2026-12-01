---
keywords: 視覺化體驗撰寫器選項；體驗撰寫器選項；體驗選項；優惠決定；優惠決定；ajo；journey optimizer
description: 瞭解如何將在[!DNL Adobe Journey Optimizer]中建立的優惠決定新增至活動。
title: 使用報價決策
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="舊版" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 3%
---
# 使用報價決策 {#offer-decision}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將在[!DNL Adobe Journey Optimizer]中建立的優惠決定新增至[!DNL Target]活動，包括需求、範例使用案例和限制。

>[!ENDSHADEBOX]

具有[!DNL Adobe Journey Optimizer]個優惠決定的[!DNL Adobe Target]會決定並向網頁和行動裝置上的訪客傳遞下一個最佳優惠。

在[!DNL Adobe Journey Optimizer]中建立的優惠決定，可使用&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)或&#x200B;**[!UICONTROL 表單式撰寫器]**，新增至[!DNL Target]活動（手動&#x200B;**[!UICONTROL A/B測試]**&#x200B;或&#x200B;**[!UICONTROL 體驗鎖定目標]**），以測試並傳遞個人化優惠給由[!DNL Target]提供支援之傳入頻道上的訪客。

如需[!DNL Adobe Journey Optimizer]和優惠決定的詳細資訊，請參閱[開始使用Journey Optimizer](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=zh-Hant)和[關於決定管理](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=zh-Hant)。

## 要求 {#requirements}

下列要求適用於[!DNL Target]中優惠決定的使用。

| 需求 | 詳細資料 |
|---|---|
| 實施 | 使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hant){target=_blank}實作的[!DNL Adobe Target Standard]或[!DNL Adobe Target Premium]。 使用at.js或其他[!DNL Target] SDK實作[!DNL Target]時，此功能無法使用。 |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning)，或[!DNL Adobe Experience Platform]和&#x200B;**[!UICONTROL Offer Decisioning]**&#x200B;應用程式服務附加元件。 |
| 活動類型 | [!DNL Target]/[!DNL Adobe Journey Optimizer]整合僅支援[手動&#x200B;**[!UICONTROL A/B測試]**](/help/main/c-activities/t-test-ab/test-ab.md#types)和[**[!UICONTROL 體驗鎖定目標]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活動。 此功能不適用於其他活動型別。 |

## 範例使用案例 {#sample-use-cases}

下列範例顯示如何使用[!DNL Target]/[!DNL Adobe Journey Optimizer]整合在[!DNL Target]活動中傳遞優惠決定。

### 運動產品銷售

體育聯盟行銷人員想要個人化首頁（案頭和行動網站）上的內容。 內容會根據多個維度進行個人化，並提供商店相關加盟商品的優惠方案。 維度包括：

* 訪客最喜愛的團隊
* 最近的運動員或玩家活動（例如，團隊移動、合約更新或受傷）

例如，個人化體驗適用於以下每個區域：多特蒙德、法蘭克福和波鴻姆，以及這些團隊的內隱和明確粉絲的使用者。 行銷人員會以量度方式審視商品網站的造訪次數和點按次數。

行銷人員設計預設體驗與個人化體驗（包括優惠決定，以及每個地區和團隊的優惠）之間的&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動（50/50分割）。 此活動會決定個人化體驗與控制體驗的轉換和提升度。

### 遊戲串流平台

遊戲組織的行銷人員想要為來自不同地理位置（德國、法國、墨西哥和巴西）的桌上型電腦和行動使用者提供遊戲串流平台的個人化優惠。 當訪客從其中一個地區存取桌上型電腦或行動網站時，將會以當地語言提供遊戲串流優惠，並以當地貨幣提供對應的價格。

在[!DNL Adobe Journey Optimizer]中，可以為每個目標地理區域建立個人化首頁主圖優惠，以及包含預設首頁主圖的遞補優惠。 接著可以建立包含這些優惠及其適用性規則的優惠決定。 然後，在[!DNL Target]中可以建立[!DNL Experience Targeting] (XT)活動，而且可以將優惠決定插入案頭或行動網站，為訪客提供個人化體驗。

## 建立使用優惠決定的體驗 {#create-experience}

若要測試並傳遞個人化優惠，請將優惠決定新增至[!DNL Target]活動的體驗。

1. 在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)中編輯或建立手動&#x200B;**[!UICONTROL A/B測試]**&#x200B;或&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動時，按一下頁面元素以顯示[選項功能表](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)。

   視覺化體驗撰寫器中的![選項功能表](assets/options-menu1.png)

   >[!NOTE]
   >
   >也可以在[**[!UICONTROL 表單式體驗撰寫器]**](/help/main/c-experiences/form-experience-composer.md)中建立使用&#x200B;**[!UICONTROL 優惠決定]**&#x200B;的體驗。

1. 按一下&#x200B;**[!UICONTROL 取代內容]**，然後按一下&#x200B;**[!UICONTROL 優惠決定]**。

   編輯或建立[手動&#x200B;**[!UICONTROL A/B測試]**](/help/main/c-activities/t-test-ab/test-ab.md#types)或[**[!UICONTROL 體驗鎖定目標]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活動時，才可使用&#x200B;**[!UICONTROL &#x200B;優惠決定&#x200B;]**&#x200B;選項。 此選項不適用於其他活動型別。 選單中的可用選項會依所選元素而有所不同。

   視覺化體驗撰寫器中的![選項功能表](assets/options-menu.png)

1. 在VEC右側的&#x200B;**[!UICONTROL 新增優惠決定]**&#x200B;邊欄中，選取所需的沙箱，然後按一下&#x200B;**[!UICONTROL Select優惠決定]**。

   [!DNL Adobe Experience Platform]中的[沙箱](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=zh-Hant){target=_blank}會將執行個體分割到虛擬環境中。 例如，生產環境和預備環境可以存在。 [!DNL Adobe Journey Optimizer]中的[位置](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=zh-Hant){target=_blank}有助於確保正確的優惠方案內容顯示在正確位置。

   ![新增優惠決定對話方塊中的「沙箱」和「位置」下拉式清單](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Select所需的優惠位置和優惠決定，然後按一下&#x200B;**[!UICONTROL 新增]**。

   ![Select優惠決定對話方塊](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. 網站會顯示在VEC中，其中新建立的優惠決定會顯示在&#x200B;**[!UICONTROL 修改]**&#x200B;邊欄中。 可以按一下&#x200B;**[!UICONTROL 優惠決定]**&#x200B;邊欄底部的&#x200B;**[!UICONTROL 優惠預覽]**&#x200B;下的優惠來檢查優惠決定。

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![優惠預覽](assets/offer-preview2.png)

1. 完成三步驟引導式工作流程的&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;和&#x200B;**[!UICONTROL 目標與設定]**&#x200B;步驟，以完成活動的建立。

   >[!IMPORTANT]
   >
   >若要確保[!DNL Target]活動已個人化，請確定目前活動的開始和結束日期與[!DNL Adobe Journey Optimizer]中優惠決定的開始和結束日期同步。 如果[!DNL Target]開始和結束日期在優惠決定的日期範圍之外，則會向訪客顯示預設[!DNL Target]內容。

## 附註和限制 {#limitations}

處理優惠決定時，請考量下列資訊：

* 在活動中使用優惠方案決定時，無法使用[[!UICONTROL Analytics做為報告來源]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)。 如果在活動中使用優惠決定，請在活動設定期間選擇[!DNL Target]作為活動設定中&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上的報告來源。
* 具有文字/html內容型別的選件不支援deliveryURL內容傳送。 只有[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)才支援deliveryURL，使用者端負責明確擷取及撰寫內容。
* [!DNL Target]報告不提供優惠決定層級報告。
* 將包含優惠決定之[!DNL Target]體驗的[QA連結](/help/main/c-activities/c-activity-qa/activity-qa.md)視覺化，會影響[!DNL Adobe Journey Optimizer]中針對這些優惠決定所設定的頻率上限。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}

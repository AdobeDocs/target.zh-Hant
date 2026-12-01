---
keywords: customer journey analytics；customer journey analytics for target；customer journey analytics報告來源；customer journey analytics作為target的報告來源；cja中的目標報告；Customer Journey Analytics中的目標報告
description: 在[!DNL Adobe Customer Journey Analytics]中使用[!DNL Target]報告以根據[!DNL Customer Journey Analytics]轉換量度和對象區段建立活動，並使用[!DNL Customer Journey Analytics]報告來檢查結果。
title: Adobe Customer Journey Analytics中的Target報表
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3cce74b6ae449bda324bab63fe06889b44df3417
workflow-type: tm+mt
source-wordcount: '1868'
ht-degree: 10%
---
# 在[!DNL Adobe Customer Journey Analytics]中進行[!DNL Target]報告 {#target-reporting-in-cja}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用[!DNL Customer Journey Analytics]做為[!DNL Target]活動的報告來源，包括需求、支援的活動型別、連線和資料檢視設定，以及活動報告。

>[!ENDSHADEBOX]

[Adobe Customer Journey Analytics](https://experienceleague.adobe.com/zh-hant/docs/customer-journey-analytics){target=_blank}與[!DNL Target]之間的整合為最佳化程式提供了強大的分析與省時的工具。

使用 [!DNL Customer Journey Analytics] 作為 [!DNL Target] 的報告來源的主要優點如下：

* 市場行銷人員可隨時動態地將 [!DNL Customer Journey Analytics] 成功量度套用至 [!DNL Target] 活動報告。 執行活動之前完全不需要指定。
* 行銷人員可利用[!DNL Customer Journey Analytics]功能（例如[Experimentation面板](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}）來進一步分析其網站個人化。
* 行銷人員可以有[!DNL Adobe Journey Optimizer]和[!DNL Target]的單一報表來源。 兩個個人化產品都可以連線至[!DNL Customer Journey Analytics]，以更全面地檢視Web個人化。

>[!IMPORTANT]
>
>此整合與Target [&#128279;](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的Adobe Analytics不同。 實作和支援的活動型別不同，而且整合不包含如A4T之類的預先建立報表。 活動報告必須在[!DNL Customer Journey Analytics]中建置。 在對[!DNL Target]個活動使用此整合前，請先徹底閱讀此頁面。

## 開始之前 {#before-you-begin}

使用[!DNL Customer Journey Analytics]做為[!DNL Target]活動的報告來源之前，必須符合下列要求。

| 需求 | 詳細資料 |
|---|---|
| 存取 | 使用者和公司都必須有[!DNL Customer Journey Analytics]和[!DNL Target]的存取權。 若要取得任一解決方案的存取權，請聯絡組織的管理員或客戶代表。 |
| [!DNL Target]角色 | 需要[!DNL Target]中的&#x200B;**[!UICONTROL 核准者]**&#x200B;或&#x200B;**[!UICONTROL 編輯者]**&#x200B;角色，才能建立具有[!DNL Customer Journey Analytics]報告的[!DNL Target]活動。 若為[Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905)帳戶，請參閱[指定角色和許可權](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)。 若為[Target Premium](/help/main/c-intro/intro.md#premium)帳戶，請參閱[角色和許可權](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions)。 |
| [!DNL Adobe Experience Platform]角色 | 使用者必須屬於[!DNL Adobe Experience Platform]中的角色，才能設定以[!DNL Customer Journey Analytics]作為報告來源的[!DNL Target]活動。 如需詳細資訊，請參閱[在 [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/zh-hant/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank}中新增角色 |
| 實施 | 慣用的實作方法是透過[[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}實作[[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/zh-hant/docs/experience-platform){target=_blank}和[!DNL Target]。 |

如果[!DNL Adobe Experience Platform Web SDK]目前未實作，則可建立[[!DNL Adobe Analytics] 來源連線](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics)以將資料匯入[!DNL Adobe Experience Platform]。 使用此方法時，必須連同用於[!DNL Customer Journey Analytics]的[!DNL Adobe Experience Platform]沙箱一起選取[!DNL Analytics]報告套裝。

![報告設定對話方塊中的沙箱選項](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

>[!NOTE]
>
>使用[!DNL Adobe Analytics]來源連線時，[!DNL Adobe Analytics]和[!DNL Customer Journey Analytics]中都有報告可用。 不過，由於這兩個解決方案中的演演算法不同，因此結果可能並不相符。

## 支援的活動類型 {#supported-activities}

使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}或[at.js](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank} JavaScript資料庫時，支援下列活動型別：

| 活動類型 | 支援? | 支援資料檢視？ |
|--- |--- |--- |
| [使用手動流量分割的 A/B 活動](/help/main/c-activities/t-test-ab/test-ab.md) | 是 | 是 |
| [使用自動分配的 A/B 活動](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 是 | 是 |
| [使用自動鎖定目標的 A/B 活動](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 無 | 否 |
| [體驗鎖定 (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | 是 | 無 |
| [多變數測試 (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 是 | 無 |
| [Automated Personalization (AP) 活動](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 無 | 否 |
| [推薦活動](/help/main/c-recommendations/recommendations.md) | 是 | 無 |

**[!UICONTROL 自動鎖定目標]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活動尚未支援[!DNL Customer Journey Analytics]做為報表來源。

## 考量事項 {#considerations}

使用[!DNL Customer Journey Analytics]與[!DNL Target]整合前，請先考慮下列資訊：

* 根據設定，可依活動或組織層級變更報告。 請參閱[Reporting Cloud解決方案](/help/main/administrating-target/reporting.md#solution)。
* 使用某個報告來源或其他報告來源。 無法將單一活動的資料收集至多個報表來源。
* 當[!DNL Customer Journey Analytics]設定為報告來源時，系統會提示要求輸入用於報告的沙箱。 對於具有手動流量分割或&#x200B;**[!UICONTROL 自動分配]**&#x200B;的A/B活動，也可以在[!DNL Target]中選取資料檢視和[!DNL Customer Journey Analytics]量度。 這些選取選項不適用於&#x200B;**[!UICONTROL 體驗鎖定目標]**、**[!UICONTROL 多變數測試]**&#x200B;或&#x200B;**[!UICONTROL Recommendations]**&#x200B;活動。 在設定期間，只會顯示使用者有權存取的沙箱和資料檢視。
* 任何現有的[!DNL Target]活動會繼續使用[!DNL Target]資料集合，且不受啟用此整合的影響。
* 如需關於時間的任何問題，請參閱[延遲考量事項](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank}。

## 建立使用 [!DNL Customer Journey Analytics] 作為報告來源的活動 {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

建立使用 [!DNL Customer Journey Analytics] 作為報告來源的 [!DNL Target] 活動與設定一般的 [!DNL Target] 活動類似。 此工作流程適用於前述表格中所有支援的活動型別，包括&#x200B;**[!UICONTROL 自動分配]** A/B測試。

[!DNL Target]也可以設定為在帳戶中建立的所有活動（**[!UICONTROL 管理]** > **[!UICONTROL 報告]** > **[!UICONTROL 報告Experience Cloud解決方案]**）的[!DNL Customer Journey Analytics]中使用報告。 如需詳細資訊，請參閱[在 [!DNL Target]](/help/main/administrating-target/reporting.md#solution)中設定報告。

1. 從&#x200B;**[!UICONTROL 活動]**&#x200B;清單中，按一下&#x200B;**[!UICONTROL 建立活動]**，然後選取活動型別（根據[支援的活動型別](#supported-activities)）並開始設定活動。

1. 在三部分活動建立工作流程的&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上，選取&#x200B;**[!DNL Customer Journey Analytics]**&#x200B;作為報告來源。

   ![Customer Journey Analytics 作為報告來源的選項](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >[!DNL Target] 活動上線後，報告來源無法再變更。

1. Select符合[!DNL Customer Journey Analytics]報告所使用資料的[!DNL Adobe Experience Platform]沙箱。 下拉式清單僅顯示使用者有權存取的沙箱。 如果清單中缺少一個或多個可存取的沙箱，請驗證對沙箱的存取權。 如果問題仍然存在，請聯絡[客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

   ![選取沙箱的選項](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. 針對具有手動流量分割或&#x200B;**[!UICONTROL 自動分配]**&#x200B;的A/B活動，請選取&#x200B;**[!UICONTROL 資料檢視]**。 資料檢視的功能類似於[!DNL Customer Journey Analytics]報告的[!DNL Analytics]報告套裝。 系統只會顯示所選沙箱中使用者有權存取的資料檢視。

   **[!UICONTROL 自動分配]**&#x200B;活動需要資料檢視。 若為使用手動流量分割的A/B活動，此為選用。

   如需詳細資訊，請參閱[資料檢視](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-dataviews/data-views)。

1. 指定目標量度。 選擇下列其中一個選項：

   * **[!UICONTROL 轉換]**：選擇對象必須採取的動作，以指出已達成目標。 [進一步瞭解成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md)。

   * **[!UICONTROL 使用Customer Journey Analytics量度]**：僅適用於具有手動流量分割或&#x200B;**[!UICONTROL 自動分配]**&#x200B;的A/B活動。 從選取的資料檢視中選擇[!DNL Customer Journey Analytics]量度或計算量度。 此量度可作為最佳化標準。 模型會在[!DNL Customer Journey Analytics]資料上執行，並以用於[!DNL Customer Journey Analytics]報告的相同步調重新整理效能資料。

     **[!UICONTROL 自動分配]**&#x200B;活動需要量度。 若為使用手動流量分割的A/B活動，此為選用。 選擇量度時，也必須選擇資料檢視。

     ![使用目標量度下的 Customer Journey Analytics metric 選項](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. 按一下&#x200B;**[!UICONTROL 「儲存並關閉」]**。

## 設定 [!DNL Customer Journey Analytics] 連線 {#set-up-connection}

建立[!DNL Target]活動後，[!DNL Customer Journey Analytics]必須設定為提取資料以供報告。 安裝程式遵循標準[!DNL Customer Journey Analytics]連線工作流程。 可以使用現有的連線，在此情況下，請跳至[設定資料檢視](#set-up-data-views)。

1. 在[!DNL Customer Journey Analytics]中，移至&#x200B;**[!UICONTROL 資料管理]** > **[!UICONTROL 連線]**，然後按一下&#x200B;**[!UICONTROL 建立新連線]**。

   ![在[!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png)中建立新的連線連結

1. 使用正確的資訊設定[連線和資料設定](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-connections/overview){target=_blank}，包括針對活動選取的相同[!DNL Adobe Experience Platform]沙箱。

1. 新增設定資料流時使用的事件資料集。

1. 新增&#x200B;**[!UICONTROL Adobe Target分類事件]**&#x200B;查詢資料集，然後按一下&#x200B;**[!UICONTROL 下一步]**。

   ![Customer Journey Analytics 中的「新增資料集」對話框](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. 設定事件資料集。

   如需詳細資訊，請參閱[新增及設定資料集](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank}。

1. 使用&#x200B;**[!UICONTROL 索引鍵]**&#x200B;欄位設定查詢資料集，將其設定為「key」，並使用&#x200B;**[!UICONTROL 比對索引鍵]**&#x200B;欄位設定為以下路徑：

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Customer Journey Analytics 中的「Adobe Target 分類事件」對話框](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. 按一下&#x200B;**[!UICONTROL 新增資料集]**，然後在下一個畫面中按一下&#x200B;**[!UICONTROL 儲存]**，以完成連線。

## 設定資料檢視 {#set-up-data-views}

[!DNL Customer Journey Analytics]中指向連線的資料檢視可確保來自連線的資料可正確用於分析和&#x200B;**[!UICONTROL Experimentation]**&#x200B;面板。

1. 設定資料檢視，並確定檢視指向已建立的連線。

   如需詳細資訊，請參閱[建立或編輯資料檢視](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank}。

1. 若要在[!DNL Customer Journey Analytics]中正確檢視[!DNL Target]資料，請從查詢資料集中新增下列欄位作為維度（包括&#x200B;**[!UICONTROL 體驗ID]**&#x200B;和&#x200B;**[!UICONTROL 活動ID]**）：

   * **[!UICONTROL 體驗名稱]**
   * **[!UICONTROL 體驗ID]**
   * **[!UICONTROL 活動名稱]**
   * **[!UICONTROL 活動ID]**

     ![Customer Journey Analytics 中的名稱和 ID 選項](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. 若要確保[!DNL Customer Journey Analytics]在訪客歷程中將量度歸因於正確的[!DNL Target]體驗，請為&#x200B;**[!UICONTROL 活動名稱]**&#x200B;和&#x200B;**[!UICONTROL 活動識別碼]**&#x200B;維度設定持續性。

   若未設定持續性，[!DNL Customer Journey Analytics]只會連結與[!DNL Target]體驗在相同事件上發生的量度。 例如，如果訪客在首頁上看到[!DNL Target]體驗，該訪客在稍後頁面上購買的收入量度不會歸因於[!DNL Target]活動。

   如需持續性的詳細資訊，請參閱[持續性](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}。

1. 若要在&#x200B;**[!UICONTROL Experimentation]**&#x200B;面板中使用[!DNL Target]維度，請設定下列內容標籤：

   * 對於&#x200B;**[!UICONTROL 活動名稱]**，請使用「實驗中的實驗」。
   * 對於&#x200B;**[!UICONTROL 體驗名稱]**，請使用「Experimentation Variant」。

     ![實驗面板中的內容標籤](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. 完成設定任何其他欄位，然後按一下[儲存]並繼續&#x200B;**。**

## 在[!DNL Customer Journey Analytics]中建立和檢視活動報告 {#view-reports}

在活動上線且連線和資料檢視設定完成之後，報告資料可在[!DNL Customer Journey Analytics]中使用。 從[!DNL Target]中活動的&#x200B;**[!UICONTROL 報表]**&#x200B;索引標籤，使用Customer Journey Analytics中的&#x200B;**[!UICONTROL 檢視]**&#x200B;開啟[!DNL Customer Journey Analytics]進行分析。 目前，此連結會重新導向至[!DNL Customer Journey Analytics]首頁登陸頁面。

![CJA報告連結](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

選取&#x200B;**[!UICONTROL 使用Customer Journey Analytics量度]**&#x200B;作為活動的目標量度時，不必預先定義成功量度。 設定&#x200B;**[!UICONTROL Experimentation]**&#x200B;面板時選取成功量度，並從選取的[!DNL Customer Journey Analytics]量度計算提升度和信賴度。

1. 在[!DNL Customer Journey Analytics]中，建立Experimentation面板，然後從&#x200B;**[!UICONTROL Experiment]**&#x200B;下拉式功能表中選取活動。

   如需詳細資訊，請參閱[實驗面板](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank}。

   Customer Journey Analytics中的![實驗面板](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >如果活動未出現在&#x200B;**[!UICONTROL 實驗]**&#x200B;下拉式清單中，請確認已選取正確的資料檢視，且[!DNL Target]維度包含必要的內容標籤（請參閱[設定資料檢視](#set-up-data-views)中的步驟4）。

1. 按一下&#x200B;**[!UICONTROL 「建立」]**。

   **[!UICONTROL Experimentation]**&#x200B;面板會傳回一組豐富的資料和視覺效果，以協助瞭解實驗的執行方式。 如需詳細資訊，請參閱[[!UICONTROL 面板輸出]](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank}。

   ![實驗中](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

如果&#x200B;**[!UICONTROL Experimentation]**&#x200B;面板的成功量度顯示0、**[!UICONTROL 轉換]**、**[!UICONTROL 提升度]**&#x200B;和&#x200B;**[!UICONTROL 信賴度]**&#x200B;欄，則成功量度可能不會在與[!DNL Target]活動相同的事件中發生。 檢閱是否已為[!DNL Target]維度啟用[持續性](#set-up-data-views)，以及它是否適合使用案例。 如需詳細資訊，請參閱[持續性](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}

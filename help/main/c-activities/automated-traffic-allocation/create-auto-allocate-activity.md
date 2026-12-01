---
keywords: 建立自動分配； A/B測試；自動分配活動；新a/b活動；自動分配；自動分配至最佳體驗；分配；自動分配
description: 瞭解如何使用[!UICONTROL 視覺化體驗撰寫器] (VEC)來建立[!UICONTROL 自動分配] A/B測試活動。
title: 如何建立[!UICONTROL 自動分配]活動？
feature: Auto-Allocate
role: User
level: Intermediate
exl-id: 30bc95e0-4f5e-4d1f-bad2-7b20b8f3c7d2
TQID: 'https://experienceleague.adobe.com/dInypDH72qyoj5UygbEt-BWpq1gZkbxJiSXSheNPO54'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1172'
ht-degree: 10%
---
# 建立[!UICONTROL 自動分配]活動 {#create-auto-allocate-activity}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)中建立&#x200B;**[!UICONTROL 自動分配]**&#x200B;活動。 您可以建立體驗、設定目標定位，並選擇自動分配流量分配方法，然後設定目標與設定。

>[!ENDSHADEBOX]

在[!DNL Adobe Target]中使用&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)，直接在啟用[!DNL Target]的頁面上建立您的&#x200B;**[!UICONTROL 自動分配]** **[!UICONTROL A/B測試]**&#x200B;活動，以及在[!DNL Target]內修改頁面的部分。

>[!NOTE]
>
>除了&#x200B;**[!UICONTROL 自動分配]** **[!UICONTROL A/B測試]**&#x200B;活動（本文中討論）之外，[!DNL Target]還提供另外兩種型別的&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動： **[!UICONTROL 手動（預設）]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**。 檢視&#x200B;*A/B測試總覽*&#x200B;中的[A/B測試活動型別](/help/main/c-activities/t-test-ab/test-ab.md#types)。

活動會遵循VEC中的三步驟引導式工作流程：

1. [建立體驗](#build-experiences)
1. [設定目標定位和流量分配](#set-targeting)
1. [設定目標與設定](#configure-goals-and-settings)

## 步驟1：建立體驗 {#build-experiences}

建立活動，然後設計您要針對控制項測試的替代體驗。

### 建立活動 {#create-activity}

開啟您要在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;中測試的頁面，並命名活動。

1. 在&#x200B;**[!UICONTROL 活動]**&#x200B;清單中，按一下&#x200B;**[!UICONTROL 建立活動]** > **[!UICONTROL A/B測試]**。

   ![](../assets/create-ab-1.png)

1. 從&#x200B;**[!UICONTROL 建立A/B測試活動]**&#x200B;對話方塊中，選擇您的體驗撰寫器：

   * **[!UICONTROL 視覺]**。
   * **[!UICONTROL 表單式體驗撰寫器]**，如需詳細資訊，請參閱[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)。

   >[!NOTE]
   >
   >除了VEC和&#x200B;**[!UICONTROL 表單式體驗撰寫器]**，[!DNL Target]還提供&#x200B;**[!UICONTROL 單頁應用程式]** VEC。 如需各種撰寫器的詳細資訊，請參閱[體驗和產品建議](/help/main/c-experiences/experiences.md)。
   >
   >如需VEC的疑難排解資訊，請參閱[疑難排解視覺化體驗撰寫器](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)。

1. （視條件而定）如果您是[Target Premium客戶](/help/main/c-intro/intro.md#premium)，請從&#x200B;**[!UICONTROL 選擇Workspace]**&#x200B;下拉式清單中選擇[工作區](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。

1. 在&#x200B;**[!UICONTROL 輸入活動URL]**&#x200B;方塊中，指定您的[活動URL](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-activity-url.md)。

   如果您的帳戶[設定了預設的 URL](/help/main/administrating-target/visual-experience-composer-set-up.md)，該 URL 依預設會顯示。 您可以視需要將預設URL變更為其他URL。

1. 按一下&#x200B;**[!UICONTROL 建立]**。 **[!UICONTROL 「可視化體驗撰寫器」]**&#x200B;隨即開啟，顯示 URL 中指定的頁面。

1. 若要為活動命名，請按一下&#x200B;**[!UICONTROL 編輯]**&#x200B;圖示（![編輯圖示](/help/main/assets/icons/Edit.svg)）並指定活動的描述性名稱，然後按一下&#x200B;**[!UICONTROL 儲存]**。

   {{activity-name-rules}}

   ![](../assets/create-ab-2.png)

### 設計體驗 {#design-experiences}

建立新體驗，透過變更頁面上的元素。

建立新活動後，**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;在左側顯示兩個標籤：體驗A和體驗B。

* **體驗A**&#x200B;是控制體驗。 如果您不想將預設網站體驗納入選項，可以將其刪除。
* **體驗B**&#x200B;是您新增至測試的替代體驗。 您的焦點在此標籤上，您可以視需要修改此標籤。

若要新增更多體驗至測試，請按一下&#x200B;**[!UICONTROL 新增]**&#x200B;圖示（ ![新增圖示](/help/main/assets/icons/Add.svg) ）。

![](../assets/create-ab-3.png)

如需在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;中新增及修改體驗的詳細資訊，請參閱[新增體驗](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-add-experience.md#ab-add-experience)。

## 步驟2：設定目標定位和流量分配 {#set-targeting}

存取&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;功能表後，流程圖表隨即開啟。

![A/B 測試鎖定目標步驟](/help/main/c-activities/t-test-ab/t-test-create-ab/assets/ab_flow-new-ui.png)

流程圖表會引導您指派對象及其流量百分比、選取流量分配方法，以及指定活動中每個體驗的流量分配。

1. （視條件而定）按一下&#x200B;**[!UICONTROL 所有訪客]**&#x200B;控制項以選取活動的其他對象。

   **[!UICONTROL 所有訪客]**&#x200B;對象已設定為預設值。 如果您選取其他對象，其名稱會顯示在最左側的控制項中。 例如，您可將項目限制為所有訪客的 50%，或「加州人」客群的 45%。

   +++ 選取不同對象的步驟

   右側框架隨即顯示，可讓您新增或刪除對象，以及指派活動的訪客百分比。

   1. 若要變更對象，請按一下右側框架中的&#x200B;**[!UICONTROL 取代]**&#x200B;圖示（ ![取代圖示](/help/main/assets/icons/Retweet.svg)）。
   1. 在&#x200B;**[!UICONTROL 新增對象]**&#x200B;對話方塊中，[選取所需的對象](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-audience.md)，然後按一下&#x200B;**[!UICONTROL 指派對象]**。

      若要建立結合多個對象的對象，請按一下&#x200B;**[!UICONTROL 結合對象]**。 如需詳細資訊，請參閱[合併多個對象](/help/main/c-target/combining-multiple-audiences.md)。

      若要建立不在&#x200B;**[!UICONTROL 對象庫]**&#x200B;中的新對象，請按一下&#x200B;**[!UICONTROL 建立對象]**。 在[建立對象工作流程](/help/main/c-target/c-audiences/audiences.md)中，選擇下列其中一個選項：

      * **[!UICONTROL 對象庫]**：建立儲存至&#x200B;**[!UICONTROL 對象庫]**&#x200B;的隨選對象，並可在其他活動中重複使用。
      * **[!UICONTROL 僅此活動]**：建立未儲存至&#x200B;**[!UICONTROL 對象庫]**&#x200B;且僅能用於目前活動的[活動特定對象](/help/main/c-target/creating-activity-only-audience.md)。

   1. 按一下右側框架中的&#x200B;**[!UICONTROL 訪客百分比]**，然後選擇符合您要讓其進入活動之訪客的百分比。

   +++

1. 按一下&#x200B;**[!UICONTROL 流量分配]**&#x200B;控制項，然後在右窗格中選擇所需的流量分配方法。 在此案例中，按一下&#x200B;**[!UICONTROL 自動分配至最佳體驗]**。

   ![流量分配方法設定](/help/main/c-activities/automated-traffic-allocation/assets/auto-allocate-to-best-exp.png)

   +++ 流量分配方法

   | 方法 | 作用 |
   |---|---|
   | **[!UICONTROL 手動（預設）]** | 指定您希望在各體驗上看見的加入者百分比。 您可以在所有體驗之間分割百分比，或對每個體驗指定較高或較低的百分比。 所有體驗的總計必須等於 100%。 |
   | **[!UICONTROL 自動分配至最佳體驗]** | 系統會自動將多數活動加入者導向表現較佳的體驗。 有些訪客會被分配至所有體驗，以保持能夠利用體驗並且可識別效能趨勢中的變更。 如需詳細資訊，請參閱[**[!UICONTROL 自動分配&#x200B;]**&#x200B;總覽](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)。 |
   | **[!UICONTROL 針對個人化體驗自動鎖定目標]** | [!DNL Target]使用進階機器學習來個人化內容，並透過識別多個高效能、行銷人員定義的體驗，然後根據訪客的個別客戶設定檔與類似訪客先前的行為，提供訪客量身打造的最佳體驗，藉此促進轉換。 如需詳細資訊，請參閱[自動鎖定目標總覽](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。 |

   +++

1. 按一下右窗格中的&#x200B;**[!UICONTROL 體驗]**，然後指定每個體驗所需的流量分配。

1. 在您滿意您的對象、體驗選擇和流量配置選擇後，請按一下[下一步] **[!UICONTROL 移至三步驟引導式工作流程的第三個步驟。]**

## 步驟3：設定目標與設定 {#configure-goals-and-settings}

在&#x200B;**[!UICONTROL 目標與設定]**&#x200B;頁面上，您指示[!DNL Target]如何測量活動。 可用的設定視您使用[!DNL Target]或[Analytics做為報表來源](/help/main/c-integrating-target-with-mac/a4t/a4t.md)而定。

1. 指定活動的[目標與設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)。 檢閱頁面的區段並設定您需要的專案。

   | 區域 | 您設定的專案 |
   |---|---|
   | **[!UICONTROL 活動設定]** | 選擇性目標&#x200B;**[!UICONTROL 優先順序]** （用於數個活動共用一個位置和一個對象時）和&#x200B;**[!UICONTROL 期間]** （開始和結束日期）。 |
   | **[!UICONTROL 報表設定]** | 報表來源、目標量度（例如&#x200B;**[!UICONTROL 轉換]**&#x200B;量度）、其他量度、報表對象和統計方法。 |
   | **[!UICONTROL 進階設定]** | 成功量度之間的相依性、訪客達到目標量度後會發生什麼情況，以及計數如何增加。 |
   | **[!UICONTROL 其他中繼資料]** | 對您或其他專案團隊成員有用的活動附註。 |

   >[!NOTE]
   >
   >如果您想要將[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)與此活動搭配使用，請參閱[自動分配和自動鎖定目標活動](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)的A4T支援中的重要資訊。
   >
   >如果您想要將[[!DNL Target] 報告功能用於 [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)，請參閱[此頁面](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source)。

1. 按一下&#x200B;**[!UICONTROL 儲存並關閉]**&#x200B;或&#x200B;**[!UICONTROL 儲存]**。

建立活動後，**[!UICONTROL 總覽]**&#x200B;索引標籤會顯示有關活動的資訊，包括活動的圖表。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-automated-traffic-allocation-create-auto-allocate-activity.md}}

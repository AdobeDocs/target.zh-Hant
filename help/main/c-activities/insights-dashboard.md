---
keywords: 活動；活動；見解儀表板
description: '[!UICONTROL Adobe Target儀表板]提供貴組織如何隨著時間使用[!DNL Target]的高階檢視，一眼即可掌握採用程度、活動量和實驗使用情形。'
title: Adobe Target見解控制面板
feature: Activities
role: User, Leader
level: Beginner
exl-id: 042befcd-025b-4592-a6b2-5dc0b952b031
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '858'
ht-degree: 1%
---
# Adobe Target見解控制面板 {#insights-dashboard}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何閱讀&#x200B;**[!UICONTROL Adobe Target儀表板]**：如何選取時間範圍，以及顯示哪些KPI、活動型別劃分、A/B測試量度和活動隨時間變化的圖表。

>[!ENDSHADEBOX]

**[!UICONTROL Adobe Target儀表板]**&#x200B;提供貴組織如何隨著時間使用[!DNL Adobe Target]的高層級檢視。 它有助於團隊一眼就瞭解採用、活動量和實驗用法。

儀表板是專為想要快速瞭解[!DNL Target]使用情況的從業人員與利害關係人設計的，無需深入瞭解個別活動報告。

檢閱此控制面板時，請記住下列事項：

* 量度可能包括在所選時間範圍之前開始或之後結束的活動。
* 根據其生命週期（例如，已發佈及已完成），活動可在多個量度中計算。
* 儀表板專注於使用和採用，而不是績效結果。

如需詳細的結果、提升度或統計效能，請參閱[!DNL Adobe Target]內的[個別活動報告](../c-reports/reports.md)。

![](assets/insights-1.png)

## [!UICONTROL Experimentation Accelerator]

儀表板上的橫幅可讓您直接存取&#x200B;**[!UICONTROL Experimentation Accelerator]**，這是一個輕量型的進入點，可讓您存取簡化實驗工作流程、簡化實驗設定、分析和決策的工具。

## 時間範圍選取

若要設定控制面板上顯示的資料範圍，請選取時間範圍，例如上週、去年或所有時間。 選取的時間範圍會一致地套用至控制面板上的所有量度和圖表。

![](assets/insights-2.png)

解譯所選時間範圍內的量度時，請牢記下列事項：

* 有些量度會反映此時間範圍內任何時間點上線的活動。

* 其他則反映在該時間範圍內建立、發佈或完成的活動。

* 因此，各量度的總計可能不會完全相加。 例如，許多活動可在相同的時間範圍內開始和完成。

您也可以從進階功能表中選取&#x200B;**[!UICONTROL 下載為PNG]**，以匯出儀表板的快照。

![](assets/insights-3.png)

## 量度

儀表板將其量度組織為四個互補的檢視，每個檢視都回答有關您[!DNL Target]使用情況的不同問題： [KPI](#kpis)提供活動計數的一覽摘要，[活動型別劃分](#activity-type-breakdown)顯示您最依賴的功能，[A/B測試量度](#ab-testing-metrics)放大實驗使用，以及[隨著時間的活動](#activities-over-time)顯示所選時間範圍內的趨勢。

### KPI

頁面頂端的KPI卡片會一目瞭然地摘要所選時間範圍內的關鍵活動計數。 每張卡片都會聚焦於活動生命週期的不同階段、即時、已修改、已結束或已發佈，因此您可以快速評估整體使用情況和動向。

![](assets/insights-4.png)

**[!UICONTROL 已上線活動總數]**&#x200B;量度會詳細列出所選時間範圍內任何時間點已上線的活動數目。 如果活動主動提供流量，即使活動在所選期間之前或之後開始，仍會視為已上線。 使用此量度來：

* 瞭解在這段期間內如何使用[!DNL Target]。
* 評估個人化和測試工作的整體規模。

**[!UICONTROL 已上線或修改的活動]**&#x200B;量度代表貴組織在選取的時間範圍內已上線、建立或修改的活動總數。 使用此量度來：

* 瞭解[!DNL Target]活動程式庫的整體大小，以及使用中的活動數目。

* 追蹤您的實驗與個人化方案的長期成長。

**[!UICONTROL 已結束的活動]**&#x200B;量度代表在選取的時間範圍內達到完成或停止日期的活動數目。 使用此量度來：

* 瞭解在該時段內完成的活動數。
* 追蹤一段時間的完成量。

**[!UICONTROL 已發佈活動]**&#x200B;量度詳細說明了在選取的時間範圍內已發佈的活動數目。 活動首次上線時會被視為已發佈。 如果活動上線、停止，然後再次上線，此量度中只會計算第一次發生次數。 使用此量度來：

* 測量已啟動的新活動數。
* 瞭解活動的建立和發佈速度。

### 活動型別劃分

![](assets/insights-5.png)

**[!UICONTROL 活動型別]**&#x200B;圖表顯示所選時間範圍內依型別的已上線活動分佈，包括：

* **[!UICONTROL A/B 測試]**
* **[!UICONTROL 體驗鎖定目標]**
* **[!UICONTROL 推薦]**
* **[!UICONTROL 自動個人化]**
* **[!UICONTROL 多變數測試]**

使用此圖表來識別貴組織最仰賴的[!DNL Target]功能，並找出機會，以擴大您執行的活動型別組合。

### A/B測試量度

![](assets/insights-6.png){align="center"}

本節強調與&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動相關的使用方式。

**[!UICONTROL 即時A/B測試活動總數]**&#x200B;量度會顯示所選時間範圍內任何時間點即時的&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動數目。

已發佈的&#x200B;**[!UICONTROL 總A/B測試]**&#x200B;顯示所選時間範圍內已發佈的&#x200B;**[!UICONTROL 個A/B測試]**&#x200B;活動數。

使用這些量度來瞭解A/B測試的使用頻率，並追蹤一段時間內的實驗量和採用情況。

### 一段時間內的活動 {#activities-over-time}

![](assets/insights-7.png){align="center"}

**[!UICONTROL 特定期間的活動]**&#x200B;圖表會追蹤在選取的時間範圍內建立、修改和發佈的活動數量，因此您可以在實驗方案中識別趨勢、尖峰或靜默期。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-insights-dashboard.md}}

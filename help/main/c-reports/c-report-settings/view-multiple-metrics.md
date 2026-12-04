---
keywords: Target；報表；報表設定；多個量度；量度；顯示的量度；隱藏的量度
description: 瞭解如何使用Adobe Target選取要在報表中檢視的多個量度。
title: 如何在報表中檢視多個量度？
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# 在報表中檢視多個量度 {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何選取要在報告中顯示的多個量度，以及如何在表格和圖形檢視中檢視它們。

>[!ENDSHADEBOX]

您可以選取要在[!DNL Adobe Target]報表中檢視的多個量度。 選取的量度會同時顯示在報表的&#x200B;**[!UICONTROL 表格檢視]**&#x200B;和&#x200B;**[!UICONTROL 圖表檢視]**&#x200B;中。

## 考量事項

在報表中使用多個量度時，請注意下列資訊:

* 只有[A/B測試](/help/main/c-activities/t-test-ab/test-ab.md)、[自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)、[自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)和[體驗鎖定目標](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活動才可檢視多個量度。
* 對於使用[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)的活動，您無法將超過20個量度新增到報告中。 對於&#x200B;*不*&#x200B;使用A4T的活動，您可以新增活動中的量度數量與新增量度數量相同。
* 如果您已選取多個量度，則無法使用[下載選項](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)將報表下載為CSV。 您必須選取單一量度以啟用&#x200B;**[!UICONTROL 下載]**&#x200B;選項。
* 您無法針對2015年7月[!DNL Target]版本（2015年7月30日）之前建立的活動檢視多個量度。

## Select量度 {#select-multiple-metrics}

要從報表的&#x200B;**[!UICONTROL 報表量度]**&#x200B;下拉式清單中選取要顯示的量度。

1. 若要顯示報表，請按一下&#x200B;**[!UICONTROL 「活動」]**，從清單按一下需要的活動，然後按一下&#x200B;**[!UICONTROL 「報表」]**&#x200B;索引標籤。
1. 按一下&#x200B;**[!UICONTROL 「報表量度」]**&#x200B;下拉式清單，以顯示&#x200B;**[!UICONTROL 「顯示量度」]**&#x200B;和&#x200B;**[!UICONTROL 「隱藏量度」]**&#x200B;清單。

   您可以使用&#x200B;**[!UICONTROL 搜尋]**&#x200B;方塊，快速找到可新增至&#x200B;**[!UICONTROL 顯示量度]**&#x200B;清單的可用量度。 您可以在報表的&#x200B;**[!UICONTROL 資料表檢視]**&#x200B;和&#x200B;**[!UICONTROL 圖表檢視]**&#x200B;中選取多個量度。

   ![含有顯示量度和隱藏量度清單的「報表量度」下拉式清單](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. 將所需的量度從&#x200B;**[!UICONTROL 隱藏的量度]**&#x200B;清單移至&#x200B;**[!UICONTROL 顯示的量度]**。

1. （選擇性）將&#x200B;**[!UICONTROL 顯示量度]**&#x200B;清單中的量度拖放至所需的順序。 選取的順序會反映在&#x200B;**[!UICONTROL 資料表檢視]**&#x200B;和&#x200B;**[!UICONTROL 圖表檢視]**&#x200B;中。 若要從&#x200B;**[!UICONTROL 「顯示量度」]**&#x200B;清單中移除量度，請將滑鼠指標移至量度上，然後按一下 **X** 圖示。

1. 完成時，按一下&#x200B;**[!UICONTROL 「儲存」]**。

## 檢視量度 {#view-the-metrics}

儲存選取專案後，報表會顯示選取的量度。 您處理方式取決於檢視。

### 表格檢視

在&#x200B;**[!UICONTROL 表格檢視]**&#x200B;中檢視報告時，將滑鼠指標停留在任何量度的欄標題上，即可顯示藍色箭頭。 按一下箭頭以展開表格以顯示該量度的&#x200B;**[!UICONTROL 提升度]**&#x200B;和&#x200B;**[!UICONTROL 信賴度]**。 您一次只能展開一個量度（欄）。

### 圖表檢視

在&#x200B;**[!UICONTROL 圖表檢視]**&#x200B;中檢視報告時，您可以從下拉式清單中選取個別量度以顯示。

![含有量度下拉式清單的圖形檢視](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}

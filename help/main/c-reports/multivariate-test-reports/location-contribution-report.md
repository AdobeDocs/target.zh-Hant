---
keywords: mvt;多變數測試;位置貢獻報表
description: 瞭解如何針對Adobe [!DNL Target] [!UICONTROL 體驗鎖定目標]活動使用位置貢獻報表，以顯示每個元素和每個選件的效能。
title: 如何針對[!UICONTROL 多變數測試]活動使用[!UICONTROL 位置貢獻]報表？
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# [!UICONTROL 位置貢獻]報表(MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何閱讀多變數測試的&#x200B;**[!UICONTROL 位置貢獻]**&#x200B;報告，包括其元素表格和選件表格。

>[!ENDSHADEBOX]

**[!UICONTROL 位置貢獻]**&#x200B;報表會顯示每個元素及多變數測試(MVT)活動之每個選件的效能。 報表頂端會顯示量度、開始和結束日期，以及報表中使用的對象。 您可以變更任何係數。

若要顯示報表，請按一下活動「**[!UICONTROL 報表]**」標籤上的&#x200B;**[!UICONTROL 位置貢獻]** （ ![位置貢獻圖示](/help/main/assets/icons/LocationContribution.svg) ）圖示。 如需其他檢視與報告，請參閱[顯示報告](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。

## 考量事項

使用&#x200B;**[!UICONTROL 位置貢獻]**&#x200B;報表時，請記住下列資訊：

* 對象和量度選擇器僅在將[!DNL Analytics]用作報表來源(A4T)時才可用。
* 報表的資料是從[!DNL Target]後端擷取，即使活動設定為使用&#x200B;**[!UICONTROL Analytics做為報表來源]** (A4T)亦然。
* 即使在[!DNL Target]帳戶層級定義了不同的預設環境，也會為「生產」環境擷取報表的資料。

## 報表表格

**[!UICONTROL 位置貢獻]**&#x200B;報表包含兩個表格。

### 元素表格

第一個表格顯示每一個元素的相對影響。 它會顯示您已新增選件的元素中哪些元素的轉換率最高。

![位置貢獻報表，包含影響圖表和元素表](/help/main/c-reports/assets/locationcontributiontop.png)

### 選件表格

第二個表格提供產品建議層級報表。 它會顯示每個元素中每個選件的轉換率、提升度和信賴度。 此表格可協助您判斷哪些選件最成功。 第二欄顯示優惠和標準化的所選量度的值（轉換率、RPV、AOV、訂單或參與量度）。

![位置貢獻報表與選件表格](/help/main/c-reports/assets/locationcontributionbottom.png)

## 訓練影片: 建立 MVT 測試

此影片示範如何使用[!DNL Target]三步驟引導式工作流程建立多變數測試。 **[!UICONTROL 位置貢獻]**&#x200B;報表的說明開始於8:45。

>[!VIDEO](https://video.tv.adobe.com/v/17395)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}

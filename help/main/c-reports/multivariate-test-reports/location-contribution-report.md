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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 35%
---
# [!UICONTROL 位置貢獻]報表(MVT)

[!UICONTROL 位置貢獻]報表會顯示每個元素和每個選件的效能。

報表頂端會顯示報表中使用的量度、開始和結束日期，以及對象。 您可以變更任何係數。

>[!NOTE]
>
>使用[!UICONTROL 位置貢獻]報表時，請記住下列資訊：
>
>* 對象和量度選擇器僅在將[!DNL Analytics]用作報表來源(A4T)時才可用。
>
>* 已從[!DNL Target]後端擷取[!UICONTROL 位置貢獻]報告的資料，即使活動設定為使用[!UICONTROL Analytics做為報告來源] (A4T)亦然。
>
>* 即使已在[!DNL Target]帳戶層級中定義不同的預設環境，「生產」環境也會擷取[!UICONTROL 位置貢獻]報告的資料。

[!UICONTROL 位置貢獻]報表包含兩個表格。

第一個表格顯示每一個元素的相對影響。 此表格顯示您已新增選件的元素中，哪些元素的轉換次數最多。

第二個表格提供產品建議層級報表。 這指出每一個元素中每一個產品建議的轉換率、提升度和信賴度。 此表格可協助您判斷哪些選件最成功。 第二欄顯示產品建議的所選量度 (轉換率、RPV、AOV、訂購或參與量度) 的值，以及一個標準化。

## 訓練影片: 建立 MVT 測試

此影片示範如何使用[!DNL Target]三步驟引導式工作流程建立多變數測試。 8:45 開始說明「位置貢獻」報表。

>[!VIDEO](https://video.tv.adobe.com/v/17395)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}

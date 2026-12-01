---
keywords: 活動變更記錄；變更記錄
description: 存取Adobe [!DNL Target]中的活動變更記錄，以檢視誰變更了您的活動以及在何時變更的記錄。
title: 我如何才能看到活動變更記錄？
feature: Activities
role: User, Developer
level: Beginner
exl-id: 72a901c1-4fba-4044-b72b-393cab56b936
TQID: 'https://experienceleague.adobe.com/YmadzVwbj4Hy1bk3Q7a0hp9oZ7-lSgl12ImQaEsiDwU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 10%
---
# 活動變更記錄 {#change-log}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何檢視在活動上執行的動作、執行者以及執行時間。

>[!ENDSHADEBOX]

[!DNL Adobe Target] **[!UICONTROL 變更記錄]**&#x200B;會記錄對活動執行的動作，包括變更的內容、變更者及變更發生的時間。 它會提供清楚的活動歷史記錄，並填入&#x200B;**[!UICONTROL 變更記錄]**&#x200B;頁面以進行即時分析。

若要存取&#x200B;**[!UICONTROL 變更記錄檔]**&#x200B;頁面：

1. 按一下&#x200B;**[!UICONTROL 活動]**，然後按一下清單中的活動。
1. 按一下左側邊欄中的&#x200B;**[!UICONTROL 變更記錄檔]**。

   頁面會列出執行的動作、動作的日期，以及建立、更新、啟動或停用活動時執行動作的使用者。 活動中使用的自訂定位與選件之變更也會列出。

   ![變更記錄功能表](assets/change_logs.png)

1. 若要以遞增或遞減順序列出動作，請按一下&#x200B;**[!UICONTROL Date]**&#x200B;欄標題。

1. 重新整理頁面以查看狀態變更。

## 目標稽核記錄API

* [修訂版本：依照上一位作者的名稱和修改後的時間戳記取得稽核記錄](https://developer.adobe.com/target/administer/admin-api/#tag/Revisions){target=_blank}
* [列出活動變更記錄檔](https://developer.adobe.com/target/administer/admin-api/#tag/Activities/operation/getChangelog){target=_blank}

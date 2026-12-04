---
keywords: Target;報表;報表設定;極端訂單;極端值
description: 瞭解如何在Adobe [!DNL Target]中排除極端值，以免影響報表，讓少數不尋常的訂單不會影響您的活動結果。
title: 如何在報表中排除極端值？
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# 排除極端值 {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在[!DNL Adobe Target]個報表中標示極端訂單值，以及如何從您的報表資料中排除它們。

>[!ENDSHADEBOX]

排除極端值，可避免一些異常訂單影響[!DNL Adobe Target]報表中的活動結果。 不尋常訂單的範例是教練為整個團隊購買制服，而非個別購物者購買個別制服。

>[!NOTE]
>
>**[!UICONTROL 排除極端值]**&#x200B;旗標僅適用於具有&#x200B;**[!UICONTROL 收入]**&#x200B;和&#x200B;**[!UICONTROL 參與]**&#x200B;量度型別的活動。

## 極端值的標幟方式

[!DNL Target]會根據下列規則自動標示極端值。 您可以在顯示和排除報表中的標幟值之間切換。

* 活動執行一小時或收到15份訂單（以先出現者為準）後，會排除活動的極端值。
* 值高於或低於平均訂購值超過3個標準差時，即為極值。 計算方式是使用資料的最後一個月，直到資料建立的日期為止。
* 已標幟訂單的訂單值會被上個月體驗的平均訂單值取代，極端值則除外。 在&#x200B;**[!UICONTROL 訂單詳細資料]**&#x200B;報告和CSV下載每日結果中，訂單也標籤為極端。

## 使用篩選器的時機

此篩選器對於RPV特別有用。 RPV結合了轉換率和平均訂單值，這通常會暴露兩個量度的波動性。 如果您使用RPV且訂單似乎不是正常分配，則套用極端訂單篩選條件可以產生更正常的結果。

## 從報表中排除極端值

在活動的報告設定中開啟&#x200B;**[!UICONTROL 排除極端值]**&#x200B;切換按鈕。

1. 開啟具有&#x200B;**[!UICONTROL 收入]**&#x200B;或&#x200B;**[!UICONTROL 參與]**&#x200B;量度型別的活動，然後按一下&#x200B;**[!UICONTROL 報表]**&#x200B;索引標籤。
1. 按一下「**[!UICONTROL 報表設定]**」（「![報表設定」圖示](/help/main/assets/icons/Setting.svg)）圖示以開啟「**[!UICONTROL 設定]**」對話方塊。

   ![設定對話方塊的[排除極端值]切換](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. 視需要將&#x200B;**[!UICONTROL 排除極端值]**&#x200B;切換設定為開啟或關閉。
1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}

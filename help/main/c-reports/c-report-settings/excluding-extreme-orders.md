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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '336'
ht-degree: 53%
---
# 排除極端值

您可以排除極端值，以免影響[!DNL Adobe Target]中的報表，讓少數不尋常的訂單不會影響您的活動結果。 異常訂單的範例可能是為整個團隊購買制服的教練，而非購買個別制服的個別購買者。

>[!NOTE]
>
>[!UICONTROL 排除極端值]旗標僅適用於具有[!UICONTROL 收入]和[!UICONTROL 參與]量度型別的活動。

系統會根據下述規則自動標記極端值。 您可在報表中的查看極端訂單和排除極端值之間切換。 一旦活動執行超過一小時或 15 筆訂單 (以先到者為準)，活動便會排除其極端值。

如果值與使用上個月資料的平均訂購值 (直到進行計算的時間點) 相差超過 +/- 3 個標準差，就視為極端值。

例如，極端值篩選器在使用 RPV 時經常相當實用。 RPV 結合了轉換率和平均訂購值，通常會公開這些的揮發性。 如果您使用RPV並判定訂單似乎無法正常分配，則若套用極端訂單篩選條件，您可能會看到較正常的結果。

將值標記為極端時，其在促銷活動期間至該時間點的訂單值會以「體驗的平均訂購值」取代，並排除極端訂購內容。 在[!UICONTROL 訂單詳細資料]報告和CSV下載每日結果中，訂單也標籤為極端。

**若要從您的報表中排除極端值:**

1. 開啟包含[!UICONTROL 收入]或[!UICONTROL 參與]量度型別的活動，然後按一下&#x200B;**[!UICONTROL 報表]**&#x200B;索引標籤。
1. 按一下「報表設定」（![報表設定圖示](/help/main/assets/icons/Setting.svg)）圖示，以顯示&#x200B;**[!UICONTROL 設定]**&#x200B;對話方塊。

1. 視需要滑動&#x200B;**[!UICONTROL 排除極端值]**&#x200B;切換至「開啟」或「關閉」位置。
1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}

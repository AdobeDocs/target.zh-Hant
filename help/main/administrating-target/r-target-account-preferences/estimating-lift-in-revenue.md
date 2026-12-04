---
keywords: 收入提升度; 收入; 預估收入提升度; 計算提升度; 估計值
description: 如果趨勢在測試期間持續不變，預估如果每位訪客都看到成功體驗可能達到的提升度。
title: 預估收入成長
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# 預估收入成長 {#estimating-lift}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解在所有訪客看到成功體驗或未顯示預估時，[!DNL Target]如何預估收入增益。

>[!ENDSHADEBOX]

>[!NOTE]
>
>預估提升度目前不適用於&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動。

如果所有訪客都看到成功體驗且趨勢如測試期間般繼續，則[!DNL Adobe Target]可以估計將獲得的收入增益。 預估是根據成功體驗所實現的提升度以及活動生命週期內的訪客總數。

>[!IMPORTANT]
>
>預估提升度只是估計值。 準確性取決於很多因素，包括目前趨勢持續下去的預測數據。 這些值是根據過去績效，不應該用於財務指導。 未來的結果可能會有差異。

依預設會關閉預估提升度功能。 只有[!DNL Experience Cloud]個管理員使用者可以在帳戶偏好設定中啟用或停用它。 如需詳細資訊，請參閱[設定報表](/help/main/administrating-target/reporting.md)。 停用此功能時，對應的欄位不會出現在介面中。 停用它並不會導致資料遺失，包括用於預估的資料，因為無論功能是否啟用，都會收集這些資料。

## 如何計算預估值

預估收入成長率是根據&#x200B;**[!UICONTROL 主要目標]**&#x200B;量度的每次造訪收入(RPV)使用下列公式：

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

如果縮短格式在小數前只有一位數，則結果會縮短並四捨五入到最多一位小數。 例如：$1.6M、$60K、$900、$8.5K、$205K。

考量下列範例：

* 成功體驗顯示提升度為$0.59，控制體驗則顯示提升度為$0.15，差異為每位訪客$0.44。 有75,000位訪客時，如果所有訪客都看到勝出體驗且目前趨勢持續，則收入提升為$33,000。
* 成功體驗顯示比控制體驗提升$0.17，而測試已有192,000位訪客。 如果目前的趨勢持續下去，預計收入提升為$32,640。

若100%的訪客檢視成功體驗，則預估收入會出現在[!DNL Target]報表頂端。

## 目標的預計值

設定活動的目標時，**[!UICONTROL 預估值]**&#x200B;欄位會提供目標的貨幣值。 此值可讓[!DNL Target]計算收入中預估的提升度。 欄位是選用欄位，但若無此欄位，就無法計算任何非收入量度的遞增收入。 資料型別是貨幣，當使用者指出為滿足目標而採取的行動後，欄位會逐步顯示。

預估收入提升欄位會在下列情況下顯示「 — 」：

* 訪客人數不足，無法計算合理的預估值。
* 量度設定頁面上的量度尚未提供預估值。
* 控制是表現最佳的體驗。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}

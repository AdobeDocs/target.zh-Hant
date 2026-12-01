---
keywords: 收入提升度; 收入; 預估收入提升度; 計算提升度; 估計值
description: 如果趨勢在測試期間持續不變，預估如果每位訪客都看到成功體驗可能達到的提升度。
title: 我該如何估計收入成長？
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 84%
---
# 預估收入成長

使用[!DNL Adobe Target]來預估在所有使用者檢視成功體驗時將獲得的收入增益。

>[!NOTE]
>
>預估提升度目前不適用於[!UICONTROL 體驗鎖定目標] (XT)活動。

依預設會關閉預估提升度功能。 可在您的帳戶偏好設定中啟用。 只有 Experience Cloud 管理員使用者可以啟用或停用此功能。 如果已停用預估的提升度，則介面中不會出現對應的欄位。 停用功能不會造成資料遺失，包括用於預估的資料。 預估是根據收集的資料，而無論功能是否已啟用。

>[!IMPORTANT]
>
>預估提升度只是估計值。 準確性取決於很多因素，包括目前趨勢持續下去的預測數據。 這些是根據過去效益的估計值，不應拿來作為財務指導方針。 未來的結果可能會有差異。

此預估計算勝出體驗所達成的提升度和活動期間的訪客總數，並顯示如果趨勢如同測試期間一樣持續下去，您在每位訪客都看到勝出體驗時所可能達成的提升度。

預估收入提升度是根據從「主要目標」量度取得的「每次造訪帶來的收入 (RPV)」來計算。

預估提升度採用下列公式計算： （&lt;勝出體驗RPV> - &lt;控制體驗RPV&lt;）&#42;&lt;活動中的訪客總數>

如果縮短格式在小數前只有一位數，則產生的數字會四捨五入到最多一位小數。 例如: $1.6M、$60K、$900、$8.5K、$205K

例如，假設勝出體驗顯示提升度為 $0.59，而控制體驗顯示提升度為 $0.15，則預估計算每位訪客的提升度為 $0.44。 如果有 75,000 位訪客，只要所有訪客都看見勝出體驗，且目前趨勢持續下去，則產生的收入提升度為 %33,000。

同樣地，如果勝出體驗顯示超過控制體驗的提升度為 $0.17，且您在測試期間有 192,000 位訪客，只要目前趨勢持續下去，您可以預期收入提升度為 $32,640。

在下列情況，預估收入提升度會顯示為 &quot;---&quot;:

* 沒有足夠的訪客來計算合理的估計值
* 在量度設定頁面上未提供量度的預計值
* 表現最佳體驗是控制項

在設定活動的目標時，「預計值」欄位提供目標的值。 此值可讓 Target 計算預估收入提升度。 此欄位為可選; 不過，任何非收入量度的遞增收入若沒有它即無法計算。 資料類型為貨幣。 此欄位會在使用者指出滿足目標所採取的動作之後逐漸顯示。

如果 100% 的訪客看到勝出體驗，Target 報表頂端會顯示預估收入。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}

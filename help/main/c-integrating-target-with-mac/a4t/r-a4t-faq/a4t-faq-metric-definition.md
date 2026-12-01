---
keywords: faq;常見問題集;analytics for target;a4T;量度;量度定義
description: 尋找關於量度定義和使用Analytics for [!DNL Target] (A4T)問題的解答。 A4T可為[!DNL Target]個活動啟用Analytics報告。
title: 量度定義 - A4T 常見問答集
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 10%
---
# 量度定義 - A4T 常見問答集 {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解使用[!DNL Analytics]做為[!DNL Target] (A4T)的報告來源時，關於量度定義的常見問題解答。

>[!ENDSHADEBOX]

此頁面回答使用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源時，關於量度定義的常見問題。

+++ 活動成員資格到期

活動的預設有效期為訪客與活動上次互動後的90天。 在此之前，訪客的動作會計入活動中，即使訪客沒有再次看到活動。 如有需要，Client Care可調整此設定。 不過，此設定全域適用所有活動，因此不應針對一個案例進行調整。

+++

+++ 無法存取目標量度的進階設定

**[!UICONTROL 進階設定]**&#x200B;選項不適用於使用[!DNL Analytics]做為報告來源(A4T)的活動。

對於使用A4T的活動，目標量度在每次曝光&#x200B;**設定時一律使用**&#x200B;[!UICONTROL &#x200B;遞增計數並保持使用者在活動中&#x200B;]&#x200B;**和**。 這些設定是&#x200B;*不可設定的*。

對於非A4T活動，[進階設定選項](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B)會管理成功度量的方式。 選項包括新增相依性、選擇讓使用者留在活動還是移除使用者，以及是否對每個加入者或每次曝光都計算一次量度。 按一下垂直的點> **[!UICONTROL 進階設定]**，在非A4T活動中存取&#x200B;**[!UICONTROL 進階設定]**&#x200B;選項，如下所示：

![進階設定](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ 計算量度和SiteCatalyst:Event mbox

計算量度會建立衍生自區段或數學計算的自訂量度。 在過去，曾使用`SiteCatalyst:Event` mbox於`evar27=shoes`且事件為`purchase`。 現在，會建立一個區段，其中`evar27=shoes`，然後建立一個計算量度，其中事件為`purchase`，並套用區段。 這些量度可隨時建立，即便活動正在進行中也一樣。 然後可以在[!DNL Analytics]中的任何報告上使用它們。

+++

+++ 將轉換歸因於多個行銷活動

可以，當使用「完整分配」設定時，A4T會將轉換歸因於多個行銷活動。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}

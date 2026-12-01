---
keywords: faq;常見問題集;analytics for target;a4T;量度;量度定義
description: 尋找關於量度定義和使用Analytics for [!DNL Target] (A4T)問題的解答。 A4T可讓您將Analytics報告與Adobe [!DNL Target]活動搭配使用。
title: 我可以在哪裡找到有關A4T量度定義的資訊？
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '369'
ht-degree: 34%
---
# 量度定義 - A4T 常見問題集

此主題包含經常詢問關於量度定義和使用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)報表來源問題的回答。

## 活動成員資格多久到期? 訪客進入活動後，如果不再看此活動，則其動作經過多久會計入此活動中？ {#section_41B4958F33534E4B96DEE0C981227A79}

+++回答
活動的預設到期是在訪客最後一次與活動互動的 90 天之後。 如有需要，ClientCare可調整此設定。 不過，此設定全域適用所有活動，因此不應針對一個案例進行調整。

+++

## 在設定目標量度時，為何無法存取進階設定選項？ {#adv-settings}

+++回答
[!UICONTROL 進階設定]選項不適用於使用[!DNL Analytics]做為報告來源(A4T)的活動。

對於使用A4T的活動，目標量度一律使用「[!UICONTROL 遞增計數以及讓使用者留在活動中]」和「[!UICONTROL 在每次曝光時]」設定。 這些設定是&#x200B;*不可設定的*。

對於非A4T活動，您可以使用[進階設定選項](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B)來管理您測量成功的方式。 選項包括新增相依性、選擇讓使用者留在活動還是移除活動，以及是否對每個加入者或每次曝光都計算一次量度。 您可以按一下垂直的點> [!UICONTROL 進階設定]，存取非A4T活動中的[!UICONTROL 進階設定]選項，如下所示：

![進階設定](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

## 什麼是計算量度，它們如何取代我過去使用的SiteCatalyst:Event mbox？ {#section_D59F4719E6B94758A2187427C17F8EF3}

+++回答
計算量度可讓您建立衍生自區段或數學計算的自訂量度。 您過去可能已使用 `SiteCatlayst:Event` mbox (其中 `evar27=shoes` 且事件為 `purchase`)，而現在您要建立 `evar27=shoes` 的區段，然後建立事件為 `purchase` 並套用該區段的計算量度。 這些量度可隨時建立，即便活動正在進行中也一樣。 然後可用於 Analytics 中的任何報表。

+++

## A4T 會將轉換歸因於多個行銷活動嗎? {#section_7F15C727206440CD86B3A8CE77087DF9}

+++回答
是，使用「完整配置」設定。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}

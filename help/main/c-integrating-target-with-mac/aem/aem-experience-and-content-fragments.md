---
keywords: aem；experience manager；adobe experience manager；整合；整合；體驗片段；內容片段
description: 瞭解如何在[!DNL Adobe Target]活動中使用[!DNL Adobe Experience Manager]體驗和內容片段。
title: 開始使用AEM [!UICONTROL 體驗片段]和[!UICONTROL 內容片段]
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 12%
---
# 開始使用AEM [!UICONTROL 體驗片段]和[!UICONTROL 內容片段] {#aem-fragments}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在[!DNL Target]個活動中使用[!DNL Adobe Experience Manager] (AEM) **[!UICONTROL 體驗片段]**&#x200B;和&#x200B;**[!UICONTROL 內容片段]**，以及每個片段型別可用的位置。

>[!ENDSHADEBOX]

在[!DNL Adobe Experience Manager] (AEM)中建立的&#x200B;**[!UICONTROL 體驗片段]** (XF)和&#x200B;**[!UICONTROL 內容片段]** (CF)可用於[!DNL Target]個活動，以輔助最佳化和個人化。

## 概述 {#overview}

在[!DNL Target]活動中使用[!DNL AEM]中建立的&#x200B;**[!UICONTROL 體驗片段]**&#x200B;和&#x200B;**[!UICONTROL 內容片段]**，將[!DNL AEM]的易用性和威力，與[!DNL Target]的人工智慧(AI)和機器學習(ML)功能結合在一起，以大規模測試並個人化體驗。

[!DNL AEM]將所有內容和資產集中在一個位置，以強化個人化策略。 [!DNL AEM]可讓您在單一位置建立桌上型電腦、平板電腦和行動裝置的內容，而不需撰寫程式碼。 不需要為每個裝置建立頁面，因為[!DNL AEM]會自動使用內容為每個裝置調整每個體驗。

[!DNL Target]會根據結合行為、情境和離線變數的規則型和AI驅動機器學習方法的組合，大規模提供個人化體驗。

**[!UICONTROL 體驗片段]**&#x200B;和&#x200B;**[!UICONTROL 內容片段]**&#x200B;將內容和體驗建立者及管理員連結到最佳化和個人化專業人員，這些專業人員使用[!DNL Target]來推動業務成果。

## 可用性與需求 {#availability}

這些功能需要[!DNL Adobe Experience Manager] (AEM)客戶帳戶。 每個片段型別的需求和撰寫器不同。

| 片段類型 | 要求 | 可使用此片段的撰寫器 |
|---|---|---|
| **[!UICONTROL 體驗片段]** | [體驗片段需求](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | [視覺化體驗撰寫器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)和[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL 內容片段]** | [內容片段需求](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | 僅限[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md) |

**[!UICONTROL 體驗片段]**&#x200B;和&#x200B;**[!UICONTROL 內容片段]**&#x200B;的可用性取決於活動型別。

| 活動類型 | 可用 |
|---|---|
| [**[!UICONTROL A/B 測試]**](/help/main/c-activities/t-test-ab/test-ab.md) | 是 |
| [**[!UICONTROL 自動分配]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 是 |
| [**[!UICONTROL 自動鎖定目標]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 是 |
| [**[!UICONTROL Automated Personalization &#x200B;]**(AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 是 |
| [**[!UICONTROL 體驗鎖定目標&#x200B;]**(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | 是 |
| [**[!UICONTROL 多變數測試&#x200B;]**(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 無 |
| [**[!UICONTROL 推薦]**](/help/main/c-recommendations/recommendations.md) | 無 |

## 體驗片段與內容片段之間的差異 {#difference}

[!DNL Adobe Experience Manager] **[!UICONTROL 體驗片段]**&#x200B;和&#x200B;**[!UICONTROL 內容片段]**&#x200B;表面上看起來可能類似，但每個片段型別在不同使用案例中會扮演主要角色。

如需&#x200B;**[!UICONTROL 體驗片段]**&#x200B;與&#x200B;**[!UICONTROL 內容片段]**&#x200B;如何相似與不同，以及何時及如何使用每個體驗片段，請參閱[瞭解[!UICONTROL 內容片段]與[!UICONTROL 體驗片段]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=zh-Hant){target=_blank}。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}

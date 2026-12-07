---
keywords: 鎖定目標;客群;報表;成功量度
description: 瞭解如何在[!DNL Adobe Target]中選擇符合報表對象使用者資格的成功量度。
title: 我可以套用報表對象至成功量度嗎？
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 6%
---
# 套用報表客群至成功量度 {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將報表對象套用至成功量度，以便報表顯示從該活動選定時間點起該對象的資料。

>[!ENDSHADEBOX]

對於所有活動，**[!UICONTROL 套用的]**&#x200B;下拉式清單會將對象套用至成功量度，以便在達到量度之後以及後續動作中檢視報表數量。 例如，活動會鎖定從首頁進入並到達轉換頁面的所有訪客。 若要在轉換前對購物車新增超過$50的訪客進行深入研究，請將受眾套用至該點所達到的成功量度。

![success_metric映像](assets/success_metric.png)

## 選擇對象套用的位置 {#applied-at}

**[!UICONTROL 套用的At]**&#x200B;下拉式清單可能會提供三個類別。 每個類別都對應至訪客必須到達的mbox。

| 類別 | 訪客必須已到達 |
| --- | --- |
| 活動的任何訪客 | 活動登入頁面上的mbox |
| 僅限達到活動中特定步驟的訪客 | 定義活動中間點的mbox |
| 僅限達到轉換的訪客 | 活動末尾的轉換mbox |

>[!NOTE]
>
>[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)必須已針對活動設定，才能使用。 如果未定義成功量度，下拉式清單只會顯示兩個選項： **[!UICONTROL 促銷活動專案]**&#x200B;和&#x200B;**[!UICONTROL 轉換]**。

## 對象如何篩選資料 {#how-it-filters}

量度在活動定義中會依其順序考量，**[!UICONTROL 主要目標]**&#x200B;為最後一個。 只有從套用對象的量度開始的成功量度，才會顯示依對象分段的報表資料。 其前面的成功量度不會依對象分段，且會顯示所有訪客資料。

例如，假設某個活動具有成功量度1、成功量度2、成功量度3和主要目標。 報告Audience1是設定在「登入」上，報告Audience2是設定在成功量度2上。 受眾會依下列方式篩選報表資料：

|  | 訪客 | 成功量度1 | 成功量度2 | 成功量度3 | 主要目標 |
|---|---|---|---|---|---|
| Audience1 | 已應用 | 已應用 | 已應用 | 已應用 | 已應用 |
| Audience2 | 未套用 | 未套用 | 已應用 | 已應用 | 已應用 |

## 在報告中檢視分段 {#view-segmentation}

若要在報表中檢視細分，請從活動報表中的&#x200B;**[!UICONTROL 對象]**&#x200B;下拉式清單中選取所需的對象。

![reporting_audience_dropdown影像](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}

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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '407'
ht-degree: 43%
---
# 套用報表客群至成功量度

選擇符合使用者在[!DNL Adobe Target]中報表對象資格的成功量度。

對於所有活動，**[!UICONTROL 「套用於」]**&#x200B;下拉式清單可讓您將對象套用至成功量度，在達到量度之後和針對後續動作，您就可以檢視報表數字。

![success_metric映像](assets/success_metric.png)

例如，假設您已經為所有從首頁進入並抵達轉換頁面的訪客建立活動，但對於轉換之前已在購物車中增加 $50 以上的訪客，您還想要進一步向下鑽研。

**[!UICONTROL 套用的At]**&#x200B;下拉式清單可能會提供三個類別：

* 活動的任何訪客
* 僅限達到活動中特定步驟的訪客
* 僅限達到轉換的訪客

或者，換一種說法，您可以指定訪客必須到達活動進入頁面上的 Mbox、定義活動中途某一點的 Mbox，或活動最後的轉換 Mbox。

>[!NOTE]
>
>[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)必須先設定給活動才可使用。 如果您尚未定義成功量度，您只會從下拉式清單中看到兩個選項： **[!UICONTROL 促銷活動專案]**&#x200B;和&#x200B;**[!UICONTROL 轉換]**。


## 考量事項

將報表對象套用至成功量度時，請考量下列資訊:

* 只有從套用對象的量度開始的成功量度，才會顯示依對象分段的報表資料
* 對象套用之前的成功量度不會依對象分段，且會顯示所有訪客資料
* 系統會根據量度在活動定義中的順序來考慮量度，並將&#x200B;**[!UICONTROL 主要目標]**&#x200B;設定為最後一個。

## 在報告中檢視分段

若要在報告中檢視細分，請從活動報告的&#x200B;**[!UICONTROL 對象]**&#x200B;下拉式清單中選取所需的對象。

![reporting_audience_dropdown影像](assets/reporting_audience_dropdown.png)

## 範例

考慮具有成功量度1、成功量度2、成功量度3和主要目標的活動。

假設您在「登入」設定了報告Audience1，並在「成功量度2」設定了報告Audience2。 受眾會依下列方式篩選報表資料：

|  | 訪客 | 成功量度1 | 成功量度2 | 成功量度3 | 主要目標 |
| --- | --- | --- | --- | --- | --- |
| Audience1 | 已應用 | 已應用 | 已應用 | 已應用 | 已應用 |
| Audience2 | 未套用 | 未套用 | 已應用 | 已應用 | 已應用 |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}

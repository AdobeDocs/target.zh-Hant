---
keywords: 客群;客群規則;建立客群;建立客群;僅限活動;僅活動;臨機
description: 瞭解如何在Adobe [!DNL Target]中建立單次使用的僅限於此活動的對象。
title: 我可以建立只使用一次的受眾嗎？
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '479'
ht-degree: 30%
---
# 建立僅限活動的客群

在建立活動時，從[!DNL Adobe Target]三步驟引導式工作流程內建立僅限活動的對象。 這些隨選受眾可用在相同活動內的其他位置，但不會儲存在&#x200B;**[!UICONTROL 受眾資料庫]**&#x200B;中，以用於其他活動。

僅限於此活動的客群提供下列優點:

* 您可以使用僅限於此活動的受眾，建立您僅要使用一次且不想儲存在&#x200B;**[!UICONTROL 受眾資料庫]**&#x200B;的受眾。 僅限於此活動的對象有助於防止&#x200B;**[!UICONTROL 對象庫]**&#x200B;雜亂地棧滿您絕不再想要使用的對象。
* **[!UICONTROL 對象資料庫]**&#x200B;中看不到僅限於此活動的對象。 由於資料庫中不會顯示這些對象，因此可以避免組織中的其他人進行不必要的變更。

1. 建立[活動](/help/main/c-activities/activities.md)時，請在&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;頁面上按一下三個垂直的點，然後按一下&#x200B;**[!UICONTROL 取代對象]**。

   ![步驟結果](assets/edit_audience.png)

1. 按一下&#x200B;**[!UICONTROL 「建立對象」]**。

1. 按一下&#x200B;**[!UICONTROL 僅此活動]**。

   ![activity-only-aud映像](assets/activity-only-aud.png)

1. 輸入描述性的客群名稱。
1. 將所需的屬性拖放到對象產生器中。

   規則可讓您將對象限製為您的網站訪客的子集。 每個規則類型都有其專屬的參數。 請參閱[客群的類別](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#concept_E3A77E42F1644503A829B5107B20880D)，以取得關於設定每個類型的客群規則的詳細資訊。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

## 考量事項

處理僅限於此活動的對象時，請記得下列資訊:

* 您可以在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)或&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;中建立僅限於此活動的對象。 此功能取代舊版[!DNL Target]中的精簡規則。
* 您可以建立要在&#x200B;**[!UICONTROL 對象庫]**&#x200B;中儲存的活動，以在其他活動中重複使用，或您可以建立僅限於此活動的對象。 儲存對象之後，您無法變更對象類型。
* 現有活動的細分已移轉至僅限於此活動的對象。
* 僅限於此活動的對象具有&#x200B;**[!UICONTROL 已使用]**&#x200B;或&#x200B;**[!UICONTROL 未使用]**&#x200B;的狀態。 在儲存活動之前，會將僅限於此活動的對象顯示為「未使用」。 如果維持未使用而您嘗試儲存活動，會顯示警告訊息，通知您將刪除未使用的僅限於此活動的對象。
* 您可以在可透過對象選擇器存取的快顯卡上檢視對象定義詳細資料，而不需開啟對象。
* 您可以[合併多個對象](/help/main/c-target/combining-multiple-audiences.md#concept_A7386F1EA4394BD2AB72399C225981E5)以建立僅限於此活動的對象。
* 僅限於此活動的對象不支援排除規則。

  您可以使用下列替代方式來使用排除規則：

  * [建立及使用資料庫對象](/help/main/c-target/c-audiences/create-audience.md)，而非僅限於此活動的對象。
  * [將多個](/help/main/c-target/combining-multiple-audiences.md#concept_A7386F1EA4394BD2AB72399C225981E5) （最多20個）資料庫對象合併為僅限於此活動的對象。 結合受眾時，即使結合的受眾儲存為僅限於此活動的受眾，仍可在個別資料庫受眾中使用包含和排除規則。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}

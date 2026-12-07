---
keywords: 客群;客群規則;建立客群;建立客群;僅限活動;僅活動;臨機
description: 瞭解如何在Adobe Target中建立僅用於一個活動的受眾。
title: 建立僅限於此活動的對象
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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# 建立僅限於此活動的對象 {#activity-only-audience}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立僅用於一個活動的對象，以及使用僅用於活動的對象時應考量哪些事項。

>[!ENDSHADEBOX]

在建立活動時，僅限活動的對象會在[!DNL Adobe Target]三步驟引導式工作流程中建立。 這些隨選對象可在相同活動中重複使用，但它們不會儲存在&#x200B;**[!UICONTROL 對象資料庫]**&#x200B;中，因此其他活動無法使用這些對象。

僅限於此活動的客群提供下列優點:

* 當對象只需要一次時，這些變數就十分實用。 它們可防止&#x200B;**[!UICONTROL 受眾資料庫]**&#x200B;雜亂，充滿了永不再使用的受眾。
* 在&#x200B;**[!UICONTROL 對象庫]**&#x200B;中看不到這些對象，因此可以避免組織中的其他人進行不必要的變更。

## 建立僅限活動的客群 {#create}

當一個活動只需要對象時，建立僅限於此活動的對象，這樣就不會儲存在&#x200B;**[!UICONTROL 對象資料庫]**&#x200B;中，而且組織中的其他人無法變更。

1. 建立[活動](/help/main/c-activities/activities.md)時，請在&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;頁面上選取您的對象，然後從右窗格功能表按一下&#x200B;**[!UICONTROL 取代對象]**。

   ![取代客群選項](assets/edit_audience.png)

1. 按一下&#x200B;**[!UICONTROL 「建立對象」]**。

1. 按一下&#x200B;**[!UICONTROL 僅此活動]**。

   ![此活動僅選項](assets/activity-only-aud.png)

1. 輸入描述性的客群名稱。

1. 將所需的屬性拖放到對象產生器中。

   規則可讓您將對象限製為網站訪客的子集。 每個規則類型都有其專屬的參數。 如需詳細資訊，請參閱[對象的類別](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories)。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

## 考量事項 {#considerations}

使用僅限於此活動的對象時，請記住下列資訊。

### 建立僅限於此活動的受眾的位置 {#where-created}

* 僅活動對象可在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)或&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;中建立。 此功能取代舊版[!DNL Target]中的精簡規則。
* 現有活動的細分已移轉至僅限於此活動的對象。
* 對象型別在儲存後無法變更（資料庫或僅限活動）。

### 狀態與可見度 {#status}

* 僅限於此活動的對象具有&#x200B;**[!UICONTROL 已使用]**&#x200B;或&#x200B;**[!UICONTROL 未使用]**&#x200B;的狀態。 在儲存活動之前，會將僅限於此活動的對象顯示為「未使用」。 如果對象在儲存活動時仍未使用，則會出現警告訊息，指出將刪除未使用的僅限於此活動的對象。
* 您可從對象選擇器存取的快顯示卡片上，檢視對象定義詳細資料，而不需開啟對象。

### 結合對象和排除規則 {#combine-exclude}

* 多個對象可以[合併](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)，以建立僅限於此活動的對象。
* 僅限於此活動的對象不支援排除規則。 下列替代方案允許使用排除規則：

  * [建立及使用資料庫對象](/help/main/c-target/c-audiences/create-audience.md)，而非僅限於此活動的對象。
  * [將多個](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) （最多20個）資料庫對象合併為僅限於此活動的對象。 結合受眾時，即使結合的受眾儲存為僅限於此活動的受眾，仍可在個別資料庫受眾中使用包含和排除規則。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}

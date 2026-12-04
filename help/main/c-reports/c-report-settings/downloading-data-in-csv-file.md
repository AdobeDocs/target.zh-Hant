---
keywords: 報表;下載報表;csv;成功量度;訂單詳細資料
description: 瞭解如何以CVS格式從Adobe [!DNL Target]活動下載資料，以快速匯入至Excel、Access或其他資料分析程式。
title: 如何下載CSV檔案的報表資料？
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# 將資料下載為CSV檔案 {#download-csv}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何下載CSV格式的報表資料、每個匯出的報表包含哪些內容，以及適用哪些限制。

>[!ENDSHADEBOX]

以.csv格式下載報表資料可讓您快速將其匯入[!DNL Excel]、[!DNL Access]或其他資料分析程式。

## 最佳做法

* 傳遞`orderTotal`引數以記錄訂單。
* 透過`ProductPurchasedId` mbox引數傳遞的值列在&#x200B;**[!UICONTROL 訂單詳細資料]**&#x200B;報表中。
* 加入`orderID`和`orderTotal`，以便自動忽略重複的訂單。

## 注意事項 {#section_49B9590904A645B18E694B4EFFFC1DEF}

下列警告適用於&#x200B;**[!UICONTROL 下載]**&#x200B;選項：

| 警告 | 詳細資料 |
|--- |--- |
| 報告可供下載 | 您可以下載&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL Automated Personalization]**、**[!UICONTROL 體驗鎖定目標]**&#x200B;和&#x200B;**[!UICONTROL 多變數]**&#x200B;活動的兩個報表。 您無法下載&#x200B;**[!UICONTROL Recommendations]**&#x200B;活動的&#x200B;**[!UICONTROL 成功量度]**&#x200B;報告。 |
| 無資料的體驗 | 下載的報表中不會記錄沒有相關聯資料的體驗。 |
| 對象 | 在[!DNL Target]報表UI中套用的對象不會繼續存在於下載的報表中。 |
| 多個量度 | 如果活動使用多個量度，則為下載所產生的 .csv 報告會不一致。 可下載的報表只會根據報表設定產生，且會針對使用的任何其他量度考慮相同的值。 真相來源永遠是顯示在[!DNL Target] UI中的報告。 |

## 下載報表

有兩個報表可供下載。 Select是符合您要執行之分析的。

1. 按一下&#x200B;**[!UICONTROL 「活動」]**，然後從清單按一下需要的活動。 若要篩選一長串活動，請參閱[顯示報表](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。
1. 按一下&#x200B;**[!UICONTROL 「報表」]**&#x200B;標籤。
1. 按一下「**[!UICONTROL 下載]**」（「![下載」圖示](/help/main/assets/icons/Download.svg)）圖示，然後選取要下載到[!DNL Excel]和其他工具中分析的報表型別：

   * [**[!UICONTROL 匯出報表至 CSV]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL 匯出訂單詳細資料至 CSV]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![下載功能表](assets/download.png)

## [!UICONTROL 匯出報表至 CSV] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

**[!UICONTROL 成功量度]**&#x200B;報表提供有關您成功量度的資訊，以及[!DNL Target] UI中未提供的下列量度：

* 平均轉換時間（小時），顯示平均訪客達到轉換點所需的時間。
* 用於離線統計信賴度計算的收入總和（以平方表示）。

資料會儲存到活動結束為止。

>[!NOTE]
>
>CSV報表僅包含原始資料。 其中不包含計算量度，例如每位訪客帶來的收入、提升度或用於A/B測試的信賴度。 若要計算這些度量，請下載[!DNL Target] [完整可信度電腦](/help/main/assets/complete_confidence_calculator.xlsx) Excel檔案並輸入活動的值，或檢閱A/Bn測試中的[統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

## [!UICONTROL 匯出訂單詳細資料至 CSV] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

「**[!UICONTROL 訂單詳細資料]**」報表提供有關您訂單的資訊。 只有當您有訂單時，它才會運作。 下表說明其中包含的資訊：

| 資訊 | 詳細資料 |
|--- |--- |
| 訂單日期與時間 | 下訂單的日期和時間。 |
| 訂單金額 | 在插入「下訂單」mbox時可供使用。 |
| 訂單旗標 | 表示重複或極端訂單。 如需決定何時將訂單標籤為極端的規則，請參閱[排除極端值](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values)。 |
| 產品 ID | 以逗號串連的產品ID總長度不得超過255個字元。 否則，ID不會在報表中正確顯示。 例如，若您的訂單有ID為&quot;aa， bb&quot;的產品，則總長度為&quot;aa，bb&quot; = 5。 |
| 體驗 | 在&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL 體驗鎖定目標]** (XT)及&#x200B;**[!UICONTROL 多變數測試]** (MVT)活動的&#x200B;**[!UICONTROL 訂單詳細資料]**&#x200B;報表中，**[!UICONTROL 體驗]**&#x200B;欄包含體驗`localId`。 這是從產品建議 Token 中的 `$campaign.recipe.id` 輸出的值。<br>**[!UICONTROL Automated Personalization &#x200B;]**(AP)活動沒有&#x200B;**[!UICONTROL &#x200B;體驗&#x200B;]**&#x200B;欄。**[!UICONTROL &#x200B;演演算法名稱&#x200B;]**&#x200B;欄已取代為「控制」與「已鎖定目標」術語，如[!DNL Target].<br>**[!UICONTROL Recommendations]**&#x200B;活動的其他位置所示，未受影響。 |

>[!NOTE]
>
>* 對於預設環境 (主機群組)，訂單報表資料包含四週的資料，而對於所有非預設環境，則包含兩週的資料。
>* 設為&#x200B;**[!UICONTROL 增加計數並將使用者保留在活動中的收入量度]**&#x200B;只會記錄相同訪客下第一個訂單的訂單詳細資料。 所有後續訂單都會增加轉換計數，但不會將收入新增至RPV、AOV或銷售，而且不會包含在&#x200B;**[!UICONTROL 訂單詳細資料]**&#x200B;報表中。


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}

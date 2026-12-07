---
keywords: 時間範圍;開始日期;結束日期;開始/結束日期;目標排程;週劃分;日劃分;劃分
description: 瞭解如何使用開始和結束日期及時間，將目標鎖定在特定時間範圍內造訪您網站的使用者。
title: 我可以鎖定在特定時間造訪我網站的訪客嗎？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL 時間範圍] {#time-frame}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何鎖定在特定時間範圍記憶體取網站的訪客，以及如何設定周與日劃分的週期性模式。

>[!ENDSHADEBOX]

對象產生器的[!UICONTROL 時間範圍]類別會在[!DNL Adobe Target]中新增開始和結束日期及時間，以鎖定在特定時間範圍內造訪網站的使用者。 周與日劃分選項會建立對象定位的週期性模式。

## 建立時間範圍的對象 {#create}

建立對象以顯示僅限特定期間或一週中的特定日和一天中的特定時間的內容。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。

1. 為對象命名並新增選擇性說明。

1. 將&#x200B;**[!UICONTROL 時間範圍]**&#x200B;拖放至對象產生器窗格。

   ![target_timeframe_dialog影像](assets/target_timeframe_dialog.png)

1. 指定對象的&#x200B;**[!UICONTROL 開始]**&#x200B;和&#x200B;**[!UICONTROL 結束]**&#x200B;日期和時間。

   將開始日期保持空白，以根據活動排程開始鎖定目標。 將結束日期保持空白以繼續鎖定目標，直到活動的結束日期和時間為止。

   開始和結束日期也可以留空。 此功能使得在多個活動中使用相同的對象成為可能（而不需要複製對象），同時在活動層級控制開始和結束日期。

   >[!NOTE]
   >
   >考慮以下事項:
   >
   >* 開始和結束日期的時區會顯示為GMT +/- NN:NN，其中NN:NN是GMT時差，會反映帳戶層級時區，而非訪客的時區。 例如，加州時區會顯示為GMT -08:00。
   >
   >* [!DNL Target]時間對象未考慮日光節約時間(DST)變更。 必須手動重新儲存對象，以考慮DST變更。

1. （視條件而定）按一下&#x200B;**[!UICONTROL 設定頻率]**&#x200B;以設定週期性模式，包括一週的日期和時間。

   ![週與日劃分](assets/week_and_day_parting.png)

   **[!UICONTROL Frequency]**&#x200B;選項可以使用，例如，僅在客服中心有人值班的日和小時向訪客顯示「立即聊天」選項。

   選取一或多個星期幾，然後設定開始和結束時間。 按一下&#x200B;**[!UICONTROL 新增頻率]**&#x200B;以指定其他模式。

   >[!NOTE]
   >
   >**[!UICONTROL 周與日劃分]**&#x200B;的時區會顯示為GMT +/- NN:NN，其中NN:NN是GMT時差，會反映帳戶層級時區，而非訪客的時區。 例如，加州太平洋日光節約時間的時區會顯示為GMT -07:00。

1. （選用）為對象設定其他規則。

   每個規則可重複步驟5。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

## 範例 {#example}

使用[結合的臨機對象功能](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)，可以在黑色星期五之前的三天內將低消費者的目標鎖定在特定內容，並在黑色星期五之後將目標鎖定在其他內容。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}

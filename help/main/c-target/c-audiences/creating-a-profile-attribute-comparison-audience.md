---
keywords: 客群;傾向;輪廓屬性;比較;比較;建立客群;建立客群
description: 瞭解如何定義對象以比較兩個設定檔屬性。
title: 我可以比較兩個設定檔屬性以用於對象嗎？
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# 建立輪廓屬性比較客群 {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何定義動態比較兩個設定檔屬性值的對象。

>[!ENDSHADEBOX]

在[!DNL Adobe Target]中定義受眾，以比較[受眾資料庫](/help/main/c-target/c-audiences/audiences.md)或[僅限於此活動的受眾](/help/main/c-target/creating-activity-only-audience.md)的兩個設定檔屬性。 運運算元（例如，大於、小於或等於）會動態比較兩個不同設定檔屬性的值。

>[!NOTE]
>
>此功能僅適用於[**[!UICONTROL 訪客設定檔]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile)類別。

## 何時使用設定檔屬性比較 {#when-to-use}

如果對象的其中一個規則使用&#x200B;**[!UICONTROL 訪客設定檔]**&#x200B;類別，則該規則可以基於訪客設定檔屬性的特定值，也可以將該屬性的值與另一個訪客設定檔屬性進行比較。

例如，一家傢俱公司已將兩個客戶傾向分數上傳至[!DNL Target]：

* 在接下來 90 天內購買餐廳家具的可能性
* 在接下來 90 天內購買客廳家具的可能性

對象可定義為購買餐廳傢俱的傾向大於購買客廳傢俱的傾向。 [!DNL Target]然後動態比較特定訪客的餐廳和起居室的傾向分數，以判斷該訪客是否符合此對象的資格。

如需詳細資訊，請參閱[將資料傳入Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hant){target=_blank}的方法。

## 建立輪廓屬性比較客群 {#create}

建立受眾以動態比較訪客設定檔的兩個屬性，讓訪客根據其自己的值彼此關聯的方式符合資格。

1. 按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。
1. 為對象命名並新增選擇性說明。
1. 將&#x200B;**[!UICONTROL 訪客設定檔]**&#x200B;拖放至對象產生器窗格。
1. 從&#x200B;**[!UICONTROL 訪客設定檔]**&#x200B;下拉式清單中選擇屬性。

   ![傾向分數 1](assets/propensity_score_1.png)

1. 選擇計算器。

   ![傾向分數 2](assets/propensity_score_2.png)

1. 從&#x200B;**[!UICONTROL 「選取比較類型」]**&#x200B;下拉式清單中選擇&#x200B;**[!UICONTROL 「屬性」]**。

   「靜態值」比較型別會將訪客設定檔屬性與特定值比較。

   ![傾向分數 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >預設訪客設定檔類別（例如「新訪客」或「回頭客」）僅支援靜態值選項。 預設類別無法使用動態比較選項。 其他無法使用動態比較選項的範例包括「工作階段首頁」、「不在其他測試中」、「非工作階段首頁」和「類別相關性」。

1. 選擇要與初始屬性比較的其他屬性。

   ![propensity_score_4圖片](assets/propensity_score_4.png)

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

## 訓練影片 {#training-video}

+++ 比較設定檔屬性

請觀看以下影片，瞭解更多資訊和可以使用此功能的情境：

>[!VIDEO](https://video.tv.adobe.com/v/23218/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}

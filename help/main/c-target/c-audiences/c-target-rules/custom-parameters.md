---
keywords: 自訂參數;目標自訂參數;targetpageparams;目標 mbox 參數
description: 瞭解如何將自訂引數傳遞至[!DNL Adobe Target]以用於對象。
title: 我可以根據自訂引數鎖定訪客嗎？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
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
source-wordcount: '572'
ht-degree: 11%
---
# 自訂參數 {#custom-parameters}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何根據傳遞給[!DNL Adobe Target]的自訂引數建立對象，以及鎖定對象時應考量哪些事項。

>[!ENDSHADEBOX]

自訂引數是[!DNL Adobe Target]中的mbox引數。 任何傳遞至mbox或透過`targetPageParams`函式傳遞的mbox引數，都會顯示在&#x200B;**[!UICONTROL 自訂]**&#x200B;類別中，以用於對象。 如需詳細資訊，請參閱[傳遞引數至全域mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=zh-Hant){target=_blank}。

當根據mbox引數建立自訂對象時，`mboxParameter`不再提示`mboxName`。 mbox 名稱現在是可選項目。 此變更可讓您使用多個mbox的引數，或參照尚未記錄在邊緣的引數。

## 根據自訂引數建立對象 {#create}

建立受眾以根據mbox引數的值鎖定訪客，無論哪個mbox會傳遞引數。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。

1. 為對象命名並新增選擇性說明。

1. 將&#x200B;**[!UICONTROL 自訂]**&#x200B;拖放至對象產生器窗格，然後以下列其中一種方式選取所需的引數：

   * Select從清單中取得引數名稱、開始輸入引數名稱的第一個字元，或輸入完整的引數名稱。
   * 如果mbox名稱是已知的，但引數名稱不是已知的，請使用&#x200B;**[!UICONTROL 篩選依據]**&#x200B;下拉式清單，在傳遞所需引數的已知mbox上篩選。

   無論是哪一種選取方法，mbox和引數之間都沒有連結。 對象會根據引數在所有傳遞該引數的mbox間運作。 如果編輯了現有對象，則篩選條件將顯示建立期間提供的mbox名稱。

   >[!NOTE]
   >
   >從&#x200B;**[!UICONTROL 篩選依據]**&#x200B;下拉式清單中選取的mbox未在建立活動時儲存。 此選項僅根據選取的mbox篩選引數。

1. 選擇一個求值器:

   * 若要比較值：包含（不區分大小寫）、不包含（不區分大小寫）、等於、不等於、大於、大於或等於、小於、小於或等於、開頭為、結尾為。
   * 若要檢查引數或其值是否存在：引數存在、引數不存在、引數值存在、引數值不存在、引數或值不存在。

   ![自訂參數客群](assets/custom.png)

1. 在新行中輸入每個值。

1. （選用）為對象設定其他規則。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

## 對象定義卡片 {#definition-card}

對象的[定義詳細資料快顯示卡片](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780)會在&#x200B;**[!UICONTROL 規則]**&#x200B;區段中顯示引數名稱。 不會參照用來篩選的 mbox。

>[!NOTE]
>
>對於[!DNL Target] 18.5.1版本（2018年5月22日）之前建立的自訂對象，mbox名稱不會顯示在對象的定義快顯示卡片中。 再次儲存自訂對象，以便在卡片中顯示mbox名稱。

## 考量事項 {#considerations}

* 系統會針對特定 mbox 評估客群和活動。 例如，如果全域mbox傳送特定引數，但地區mbox並未這麼做，則以該引數為目標的活動或對象不符合地區mbox上的資格。
* 系統不會在內部mbox引數（例如mboxPC、mboxSession、mbox3rdPartyId、mboxMCSDID、mboxMCAVID、mboxMCGVID、mboxCount、mboxId和mboxVersion）上評估鎖定目標。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}

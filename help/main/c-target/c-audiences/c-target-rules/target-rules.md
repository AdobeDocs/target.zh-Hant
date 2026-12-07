---
keywords: 鎖定目標;目標類別;目標條件;audience manager;自訂輪廓參數;訪客輪廓;自訂使用者參數;目標規則
description: 瞭解如何使用類別（例如瀏覽器、地理、網路、作業系統、訪客設定檔）來鎖定內容。
title: 開始使用對象的類別
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 11%
---
# 開始使用對象的類別 {#get-started-categories}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用對象產生器的類別來鎖定訪客、如何組合規則，以及如何搜尋和排序對象清單。

>[!ENDSHADEBOX]

[!DNL Adobe Target]可以鎖定在數個類別屬性中的任何一個。 若要為每個屬性建立鎖定目標規則（或群組），請將所需屬性拖放至對象產生器窗格。

![對象的屬性](/help/main/c-target/c-audiences/assets/attributes.png)

選取特定類別時，可套用一或多個鎖定目標條件。 例如，在&#x200B;**[!UICONTROL 地理]**&#x200B;類別中，定義City=San Francisco之類的規則。 建立規則之後，按一下&#x200B;**[!UICONTROL 完成]**。 規則摘要會顯示在所定位層級的目標連結旁。

## 結合條件和規則 {#combine-rules}

您可以新增更多條件或是在其他類別中建立其他規則，以完善規則：

* **類別中有多個值：**&#x200B;新增多個值會建立OR條件。 訪客只需要符合其中一個值，就算滿足目標條件。 如果要在相同參數上使用 AND 條件，請建立自訂運算式目標。
* **跨類別的規則：**&#x200B;跨類別建立的規則會與AND運運算元結合。 例如，若只要將目標鎖定在從Google存取網站的Firefox使用者，請將&#x200B;**[!UICONTROL Geo]**&#x200B;類別設定為將目標鎖定在來自舊金山的使用者，**[!UICONTROL 瀏覽器]**&#x200B;類別為將目標鎖定在使用Firefox的使用者，並將&#x200B;**[!UICONTROL 流量來源]**&#x200B;類別設定為將目標鎖定來自&#x200B;**[!UICONTROL Google]**&#x200B;的使用者。 若要建立包含跨類別之OR運算的複雜目標規則，請建立運算式目標。

## Target設定檔引數 {#profile-parameters}

也可以鎖定自訂設定檔引數和`user.`引數。 新增對象時，請拖放&#x200B;**[!UICONTROL 訪客設定檔]**，然後選擇用來鎖定目標活動的引數。 如果未顯示所需的引數，表示引數並未由mbox引發。

## 搜尋和排序對象清單 {#search-sort}

使用搜尋方塊來搜尋&#x200B;**[!UICONTROL 對象]**&#x200B;清單。 搜尋可以使用對象名稱的任何部分，或使用括在引號中的特定字串。

**[!UICONTROL 對象]**&#x200B;清單可依對象名稱或上次修改日期排序。 若要依名稱或日期排序，請按一下欄標題，然後選取以遞增或遞減順序顯示對象。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}

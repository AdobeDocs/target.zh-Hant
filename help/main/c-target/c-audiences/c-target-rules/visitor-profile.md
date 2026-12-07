---
keywords: 訪客輪廓;目標訪客輪廓
description: 瞭解如何在[!DNL Adobe Target]中建立受眾，將目標鎖定於符合特定設定檔引數（例如新訪客或回訪訪客、類別相關性等）的訪客。
title: 訪客資料
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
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
source-wordcount: '285'
ht-degree: 16%
---
# 訪客資料 {#visitor-profile}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立對象，將目標鎖定於符合特定設定檔引數的訪客。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中對象產生器的[!UICONTROL 訪客設定檔]類別會鎖定符合特定設定檔引數（例如新訪客或回訪訪客、類別相關性等）的訪客。 訪客設定檔參數會透過 mbox (設定檔) 來傳遞。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。

1. 為對象命名並新增選擇性說明。

1. 將&#x200B;**[!UICONTROL 訪客設定檔]**&#x200B;拖放至對象產生器窗格。

   ![對象產生器中的訪客設定檔類別](assets/target_visitor_profile.png)

1. 按一下&#x200B;**[!UICONTROL Select]**，然後選取下列其中一個選項。 可以鎖定新訪客或回訪訪客，也可以包括所有使用者。

   * **[!UICONTROL 新訪客]**
   * **[!UICONTROL 回訪訪客]**
   * **[!UICONTROL 在其他測試中]**
   * **[!UICONTROL 不在其他測試中]**
   * **[!UICONTROL 工作階段的第一頁]**
   * **[!UICONTROL 不是工作階段首頁]**
   * **[!UICONTROL 類別相關性]**

   訪客輪廓會針對每個具有新 `mboxPC` 的 mbox 呼叫，建立於本機 Edge 記憶體。 30分鐘未使用後，設定檔會儲存至[!DNL Target]資料庫，並可從其他Edge存取。

   網站訪客在工作階段中途登入並取得`3rdpartyId`時，所有先前繫結至`3rdPartyId`的載入設定檔屬性都立即可用。

   也可以鎖定自訂設定檔引數和`user.`引數。 選擇用來鎖定活動的引數。 如果未顯示所需的引數，表示引數並未由mbox引發。

   ![對象產生器中的訪客設定檔類別](assets/target_visitor_profile_2.png)

1. （選用）為對象設定其他規則。
1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}

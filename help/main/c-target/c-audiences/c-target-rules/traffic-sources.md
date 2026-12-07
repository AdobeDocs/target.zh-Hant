---
keywords: 鎖定目標;流量來源;目標流量來源;目標搜尋引擎;搜尋引擎;登陸頁面;目標登陸頁面;引用登陸頁面
description: 瞭解如何在Adobe Target中建立受眾，根據參照至網站的搜尋引擎或著陸頁面鎖定訪客。
title: 流量來源
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 61902d29-36ea-4d9a-8650-f6f6690a545b
TQID: https://experienceleague.adobe.com/rRGb2gG1f43Y3lapuZlQMdVYx7cc-fe1IMCjLS2km5I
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
source-wordcount: '261'
ht-degree: 12%
---
# 流量來源 {#traffic-sources}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立對象，根據參照至網站的搜尋引擎或著陸頁面鎖定訪客。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中對象產生器的[!UICONTROL 流量來源]類別會根據將訪客導向至網站的搜尋引擎或反向連結登陸頁面，鎖定訪客。 反向連結登陸頁面是訪客為存取此作業目前頁面而點按的頁面。 例如，如果訪客在Google上按一下廣告，然後導向`adobe.com`首頁，則引用登陸頁面為`google.com`。

可結合多個流量來源以建立複雜的目標規則。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。
1. 為對象命名並新增選擇性說明。
1. 將&#x200B;**[!UICONTROL 流量來源]**&#x200B;拖放至對象產生器窗格。

   對象產生器中的![流量來源類別](assets/target_traffic_source.png)

1. 按一下&#x200B;**[!UICONTROL Select]**，然後選取下列其中一個選項：

   * 來自Baidu ]**的**[!UICONTROL 
   * 來自Bing ]**的**[!UICONTROL 
   * 來自Google ]**的**[!UICONTROL 
   * 來自Yahoo ]**的**[!UICONTROL 
   * **[!UICONTROL 反向連結登陸頁面： URL]**
   * **[!UICONTROL 反向連結登陸頁面：網域]**
   * **[!UICONTROL 反向連結登陸頁面：查詢]**

   視選取範圍而定，可能需要其他資訊（求值器和值）。

   對象產生器中的![流量來源類別](assets/target_traffic_source_2.png)

1. （選用）為對象設定其他規則。
1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}

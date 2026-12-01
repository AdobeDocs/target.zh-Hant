---
keywords: 概覽和參考
description: 瞭解如何使用Adobe [!DNL Target]搭配Adobe Campaign來最佳化電子郵件內容。
title: 將 Target 與 Adobe Campaign 整合
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '422'
ht-degree: 29%
---
# 將[!DNL Target]與Adobe Campaign整合 {#campaign-target-integration}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Target]和[!DNL Adobe Campaign]如何共同運作以最佳化電子郵件內容，包括限制和在電子郵件中加入[!DNL Target]優惠的步驟。

>[!ENDSHADEBOX]

具有[!DNL Adobe Campaign]的[!DNL Target]會最佳化電子郵件內容。 已在[!DNL Target]中建立重新導向選件，[!DNL Adobe Campaign]管理電子郵件選件。 例如，可為男性收件者和女性收件者顯示不同的選件。

## 整合項目的運作原理 {#how-it-works}

開啟電子郵件時即會進行整合。 當客戶開啟電子郵件時，會致電[!DNL Target]，並顯示內容的動態版本。 內容包含所有瀏覽器皆支援的靜態影像。 [!DNL Target]會追蹤對象或工作階段層級對優惠方案的反應，可在[!DNL Target]個報表中找到該資料。

[!DNL Target]可以追蹤下列資料：

* 使用者代理
* IP 位址
* 地理位置
* 在[!DNL Target]中與訪客ID相關聯的區段（須受法律核准）
* 來自[!DNL Campaign]資料市場的資料

這兩個解決方案都可用來設定整合的不同部分：

| 解決方案 | 整合的一部分 |
|---|---|
| [!DNL Target] | 原始方塊和體驗 |
| [!DNL Campaign] | 傳遞 |

>[!NOTE]
>
>使用 rawbox 和 [!DNL Target] 時，請參閱[建立允許清單下的重要安全性注意事項，此清單指定授權傳送 mbox 呼叫至 Target 的主機](/help/main/administrating-target/hosts.md#allowlist)。

## 限制 {#limitations}

整合有下列限制：

* 無法個人化內容，因為只能使用影像。
* 追蹤未在[!DNL Adobe Campaign]中合併。
* 沒有統一的使用者體驗。

## 開始之前 {#section_FF19BF1BCA064260930BF6C141313B0E}

在使用[!DNL Adobe Campaign]設定目標電子郵件優惠方案之前，請在[!DNL Target]中設定下列專案：

* 兩個或更多[!DNL Target]重新導向選件

  請參閱[建立重新導向選件](/help/main/c-experiences/c-manage-content/offer-redirect.md)。

* 具有每個選件的體驗以及所需[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md)的[!DNL Target]活動。

  請參閱[重新導向至 URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md)。

設定整合的[!DNL Campaign]部分之前，請先在[!DNL Target]中啟動活動。

## 在[!DNL Adobe Campaign]電子郵件中包含[!DNL Target]選件 {#section_B201BBE27A704E18AF0D553F35695837}

[!DNL Target]選件包含在[!DNL Adobe Campaign]的電子郵件中，作為[!DNL Adobe Target]提供的動態影像。

1. 在[!DNL Adobe Campaign]中建立電子郵件。

1. 在電子郵件屬性中，按一下&#x200B;**[!UICONTROL 「包含」]** > **[!UICONTROL 「Adobe Target 提供的動態影像」]**。

1. 從共用資產中選取預設影像。

1. 指定位置 (rawbox)。

1. 新增任何其他決策參數，例如收件者的性別。

1. 預覽電子郵件，並為每個產品建議至少選取一位收件者 (在此範例中是一男一女)。

1. 在[!DNL Campaign]中，定義用來控制租使用者活動與名稱的[!DNL Target] Edge伺服器。

1. 指定用於[!DNL Adobe Experience Cloud]的外部帳戶，以便可以存取[!DNL Experience Cloud]中的資源。

如需詳細資訊，請參閱[!DNL Adobe Campaign]檔案。

## 影片：將[!DNL Target]與[!DNL Campaign]整合 {#video}

>[!VIDEO](https://video.tv.adobe.com/v/3508015?captions=chi_hant)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}

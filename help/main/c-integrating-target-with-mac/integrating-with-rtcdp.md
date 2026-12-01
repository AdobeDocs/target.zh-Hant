---
keywords: Real-Time Customer Data Platform;RTCDP;個人化;aep 客群;adobe experience platform 客群;輪廓屬性
description: 瞭解如何使用[!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP)整合服務，以提供更豐富的客戶資料和更有影響力的個人化功能。
title: 如何將[!DNL Target]與[!DNL Real-Time Customer Data Platform]整合？
feature: Integrations
role: User, Admin, Developer
level: Intermediate
exl-id: 1c066b62-91a2-4b8c-807a-3cc56fca7778
TQID: https://experienceleague.adobe.com/0Zw98ulFxHFH-PdV8tmocpOXYCKR2ciKtqFKwD44iiM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1240'
ht-degree: 65%
---
# 整合 [!DNL Real-Time Customer Data Platform]

[!DNL Real-Time Customer Data Platform] (RTCDP)，建置在 [!DNL Adobe Experience Platform] 上，可幫助公司整合來自多個企業來源的已知和匿名資料。 RTCDP 可讓您建立客戶輪廓，並且可將這些輪廓用來即時提供跨所有管道和裝置的個人化客戶體驗。

如需RTCDP的詳細資訊，請參閱[Real-Time Customer Data Platform概觀](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=zh-Hant){target=_blank}。

>[!NOTE]
>
>本文主要介紹[!DNL Target]/RTCDP整合。 自2026年8月起，Experience Platform目的地目錄中的基礎&#x200B;**[!UICONTROL Adobe Target]**&#x200B;目的地也適用於沒有Real-Time CDP且擁有[!DNL Adobe Journey Optimizer]的組織。 如需每種軟體權利檔案型別可用的功能的詳細資訊，請參閱「*Adobe Target連線*」指南中的[軟體權利檔案](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=zh-Hant#entitlement){target=_blank}。

## 重要功能

重要功能包含：

* 在 Edge 上，直接 [!DNL Target] 整合 Real-Time CDP/[!DNL Adobe Experience Platform] (消除對 [!DNL Audience Core services] - AAM 的相依性)
* [!UICONTROL Target Edge目的地卡片]包含治理和原則執行
* Real-time CDP 區段和共用輪廓屬性

## 實作案例

以下章節顯示在使用不同實作方法時會提供哪類型的個人化使用案例 (下一個工作階段或同一頁面)：

### at.js 實作

| 解決方案 | 啟用的使用案例 |
| --- | --- |
| <ul><li>[!DNL Adobe Audience Manager] (AAM) 和 [!DNL Target]</li><li>[!DNL RTCDP] (Premium 或 Ultimate) 和 [!DNL Target]</li><li>[!DNL RTCDP] (任何 SKU)、[!DNL AAM] 和 [!DNL Target]</li></ul> | 下一個工作階段的個人化 |

### [!DNL Adobe Experience Platform Web SDK]或[!DNL Experience Platform Server-Side API]實作

| 解決方案 | 啟用的使用案例 |
| --- | --- |
| <ul><li>[!DNL RTCDP] (任何 SKU) 和 [!DNL Target]</li></ul> | <ul><li>下一個工作階段的個人化</li><li>透過 Edge 進行同一頁面的個人化</li><li>共用區段時強制執行控管</li></ul> |
| <ul><li>[!DNL RTCDP] (任何 SKU)、[!DNL AAM] 和 [!DNL Target]</li></ul> | <ul><li>下一個工作階段的個人化</li><ul><li>[!DNL AAM] 區段</li><li>透過 [!DNL AAM] 進行第三方區段</li></ul><li>透過 Edge 進行同一頁面的個人化</li><ul><li>[!DNL RTCDP] 區段</li><li>共用區段時強制執行控管</li></ul> |

### 混合使用[!UICONTROL at.js]和[!DNL Platform Web SDK]實作

| 解決方案 | 啟用的使用案例 |
| --- | --- |
| <ul><li>[!DNL RTCDP] (任何 SKU) 和 [!DNL Target]</li></ul> | <ul><li>下一個工作階段的個人化<ul><li>針對所有具有[!UICONTROL at.js]的頁面</li></ul></li><li>同一頁面的個人化<ul><li>針對所有頁面和 [!DNL Platform Web SDK]</li></ul></li></ul> |
| <ul><li>[!DNL RTCDP] (任何 SKU)、[!DNL AAM] 和 [!DNL Target]</li></ul> | <ul><li>下一個工作階段的個人化</li><ul><li>針對所有具有[!UICONTROL at.js]的頁面</li><li>[!DNL AAM] 區段</li><li>透過 [!DNL AAM] 進行第三方區段</li></ul> |

## 區段評估時間

下表顯示在不同實作案例發生事件的區段評估時間：

| 藍本 | Edge 區段 (毫秒評估) | 串流區段 (分鐘評估) | 批次區段評估 |
| --- | --- | --- | --- |
| 來自 [!DNL Adobe Experience Platform] SDK 的事件/資料 | 是 | 是 | 不適用 |
| 來自[!UICONTROL at.js]的事件 | 無 | 是 | 不適用 |
| 來自 [!DNL Target Mobile] SDK 的事件 | 無 | 是 | 不適用 |
| 來自批次的事件 | 無 | 無 | 是 |
| 來自離線資料的事件 (串流) | 無 | 是 | 是 |

## 使用來自 [!DNL Adobe Experience Platform] 的客群 {#aep}

使用在 [!DNL Adobe Experience Platform] 中建立的[客群](/help/main/c-target/c-audiences/audiences.md)可提供更豐富的客戶資料，進而帶來更具影響力的個人化。 以[!DNL Adobe Experience Platform]為基礎的[Real-Time Customer Data Platform](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=zh-Hant){target=_blank} (RTCDP)可協助公司整合來自多個企業來源的已知和匿名資料。 此流程允許您建立客戶輪廓，並且可將這些輪廓用來即時提供跨所有管道和裝置的個人化客戶體驗。

透過將 [!DNL Target] 連接到 [!DNL Real-Time Customer Data Platform]，客戶可以強化他們的網頁個人化。 此整合可讓您解鎖之前可能無法存取 [!DNL Target] 的新區段，進而在客戶瀏覽網頁的第一頁即可實現即時的毫秒個人化。 使用在 [!DNL Adobe Experience Platform] 中建立的客群和輪廓屬性，可讓您擴展更強個人化的可用資料點。

這種整合方式可解鎖 Real-Time CDP 的關鍵使用案例：

* 同一頁面 / 下次點擊的個人化
* 第一次/不明使用者的個人化

## 與 [!DNL Target] 共用 Real-Time CDP 輪廓屬性 {#rtcdp-profile-attributes}

Real-Time CDP 輪廓屬性可與 [!DNL Target] 共用，用於 HTML 產品建議和 [JSON 產品建議](/help/main/c-experiences/c-manage-content/create-json-offer.md)。

### Real-Time CDP 輪廓屬性功能限制和考量 {#limitations}

考慮以下事項：

* 指定選件內的屬性必須來自相同的[!UICONTROL Experience Platform]沙箱。 （換句話說，選件不可包含其他[!UICONTROL Experience Platform]沙箱的屬性。）
* 指定選件內的屬性可能來自不同的來源；亦即[!DNL Target]設定檔和[!UICONTROL Experience Platform]設定檔。 （換言之，您可以合併來自[!DNL Target]或[!UICONTROL Experience Platform]設定檔的屬性。）
* 定義優惠方案時，您可以指派[!UICONTROL Real-Time CDP設定檔屬性]的預設值，以防該屬性沒有明確值。 例如，如果同意書或控管政策封鎖個人化服務內使用的屬性，則可以改用預設值。
* [!DNL Target]僅支援要用於選件中的[!DNL Adobe Experience Platform]設定檔屬性的「字串」資料型別。 尚不支援「Map」和「Array」型別屬性。

### JSON 使用案例範例

身為線上行銷人員，您希望 AEP/整合輪廓與以下人員共用屬性值[!DNL Target]以提供即時個人化。 藉由使用[!UICONTROL Real-Time CDP設定檔屬性]，您可以使用權杖取代來顯示[!DNL Target]選件中[!UICONTROL Experience Platform]屬性的值。 例如，您可以根據客戶最喜歡使用的顏色 `${aep.profile.favoriteColor}`，或者他們使用權杖的忠誠度等級和忠誠度點值 `${aep.loyalty.tier}` 和 `${aep.loyalty.points}` 來進行個人化。

若要建立 JSON 產品建議以與 [!DNL Target] 共用 AEP/Unified 輪廓屬性。

1. 在[建立JSON選件](/help/main/c-experiences/c-manage-content/create-json-offer.md)時，從&#x200B;**[!UICONTROL Select來源]**&#x200B;清單中選取&#x200B;**[!UICONTROL Adobe Experience Platform]**。
1. 從&#x200B;**[!UICONTROL Select設定檔沙箱名稱]**&#x200B;清單中，選取所需的沙箱。
1. 從&#x200B;**[!UICONTROL Select設定檔屬性]**&#x200B;清單中，選取所需的屬性。
1. （選擇性）從&#x200B;**[!UICONTROL 插入預設值]**&#x200B;清單中，選取所要的值。
1. 按一下「**[!UICONTROL 新增]**」。

下圖顯示了兩個輪廓屬性：`loyalty.tier` 和 `loyalty.points` 已新增到 JSON 產品建議中。

![offer-json-aep-shared-attribute 圖像](/help/main/c-experiences/c-manage-content/assets/offer-json-aep-shared-attribute.png)

## 了解更多資訊的連結

如需詳細資訊，請參閱下列主題:

* *Adobe Experience Platform發行說明中的[目的地發行說明](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=zh-Hant#destinations){target=_blank}*
* [在&#x200B;*目的地概觀*&#x200B;指南中，設定相同頁面和下一頁個人化的個人化目的地](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=zh-Hant){target=_blank}。
* *目的地總覽*&#x200B;指南中的[Adobe Target連線](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=zh-Hant){target=_blank}
* 在&#x200B;*目的地概觀*&#x200B;指南中的[對應屬性](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=zh-Hant#map-attributes){target=_blank}。
* 在&#x200B;*目的地概觀*&#x200B;指南中[啟用對象以邊緣個人化目的地](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=zh-Hant){target=_blank}。
* 透過&#x200B;*目的地概觀*&#x200B;指南中「常見問題」下的 [!DNL Adobe Target] 和自訂Personalization目的地[&#128279;](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=zh-Hant#same-next-page-personalization){target=_blank} 相同頁面和下一頁個人化。

## 影片和部落格文章 {#videos-blogs}

以下影片和部落格文章提供有關使用 Target 和 RTCDP 加強個人化的更多資訊：

### 影片：使用 Real-Time CDP 和 [!DNL Adobe Target] 進行下一次點擊的個人化{#RTCDP}

了解如何使用 [!DNL Real-Time Customer Data Platform]和 [!DNL Adobe Target] 對下一次點擊進行個人化。 [!DNL Real-Time CDP] 中的 [!DNL Adobe Target] 目的地可讓您將 [!DNL Adobe Target] 中的 [!DNL Experience Platform] 區段用於具有控管和隱私權支援的同一頁個人化和下一頁個人化。

如需詳細資訊，請參閱&#x200B;*平台教學課程*&#x200B;指南中的[使用Real-Time CDP和Adobe Target進行下一次點選個人化](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=zh-Hant){target=_blank}。

>[!VIDEO](https://video.tv.adobe.com/v/340091?quality=12&learn=on)

### 影片：在 [!DNL Real-Time Customer Data Platform] 中設定 [!DNL Adobe Target] 目的地

了解如何在 [!DNL Real-Time Customer Data Platform] 中設定 [!DNL Adobe Target] 目的地，以開始從 [!DNL Real-Time CDP] 傳送區段和輪廓屬性到 [!DNL Target]。

>[!VIDEO](https://video.tv.adobe.com/v/3449804/?captions=chi_hant&learn=on)

### 影片：啟動區段和輪廓屬性

了解如何從 [!DNL Adobe Real-Time Customer Data Platform] 將區段和輪廓屬性啟動到 [!DNL Adobe Target] 以在您的網站、行動應用程式和其他數位資產中顯示即時個人化內容。

>[!VIDEO](https://video.tv.adobe.com/v/3447366/?captions=chi_hant&learn=on)

### 影片：在 [!DNL Target] 中使用 [!DNL Real-Time CDP] 區段

了解如何在 [!DNL Adobe Target] 中使用 [!DNL Real-Time Customer Data Platform] 區段，以在您的網站和行動應用程式上提供個人化體驗。

>[!VIDEO](https://video.tv.adobe.com/v/3446838/?captions=chi_hant&learn=on)

### 影片：在 [!DNL Adobe Target] 中使用 [!DNL Real-Time CDP] 輪廓屬性

了解如何在 [!DNL Adobe Target] 中使用 [!DNL Adobe Real-Time Customer Data Platform] 輪廓屬性，以在您的網站和行動應用程式上提供個人化體驗。

>[!VIDEO](https://video.tv.adobe.com/v/3451904/?captions=chi_hant&learn=on)

### [!DNL Adobe Target] 部落格和影片：同一頁面增強的個人化

[[!DNL Adobe]宣佈使用 [!DNL Adobe Target] 和 [!DNL Real-time Customer Data Platform]的同頁增強型Personalization](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}

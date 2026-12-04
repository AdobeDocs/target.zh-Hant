---
keywords: Real-Time Customer Data Platform;RTCDP;個人化;aep 客群;adobe experience platform 客群;輪廓屬性
description: 瞭解如何使用[!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP)整合服務，以提供更豐富的客戶資料和更有影響力的個人化功能。
title: 整合Real-Time Customer Data Platform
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1141'
ht-degree: 40%
---
# 整合 [!DNL Real-Time Customer Data Platform] {#rtcdp-integration}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP)整合如何提供更豐富的客戶資料和更具影響力的個人化，包括實作案例、區段評估時間、設定檔屬性和影片。

>[!ENDSHADEBOX]

## 概述 {#overview}

[!DNL Real-Time Customer Data Platform] (RTCDP)，建置在 [!DNL Adobe Experience Platform] 上，可幫助公司整合來自多個企業來源的已知和匿名資料。 RTCDP可讓您建立客戶設定檔，其可用於跨所有管道和裝置即時提供個人化客戶體驗。

如需RTCDP的詳細資訊，請參閱[Real-Time Customer Data Platform概觀](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=zh-Hant){target=_blank}。

>[!NOTE]
>
>此頁面著重於[!DNL Target]/RTCDP整合。 自2026年8月起，Experience Platform目的地目錄中的基礎&#x200B;**[!UICONTROL Adobe Target]**&#x200B;目的地也適用於沒有Real-Time CDP且擁有[!DNL Adobe Journey Optimizer]的組織。 如需每個軟體權利檔案型別可用的功能的詳細資訊，請參閱[軟體權利檔案](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=zh-Hant#entitlement){target=_blank}。

重要功能包含：

* 在 Edge 上，直接 [!DNL Target] 整合 Real-Time CDP/[!DNL Adobe Experience Platform] (消除對 [!DNL Audience Core services] - AAM 的相依性)
* **[!UICONTROL Target Edge目的地卡片]**&#x200B;包含治理和原則執行
* Real-time CDP 區段和共用輪廓屬性

## 實作案例 {#implementation-scenarios}

下表顯示哪些型別的個人化使用案例（下一工作階段或同一頁面）適用於解決方案和實施方法的每個組合。

| 實施 | 解決方案 | 使用案例已啟用 |
| --- | --- | --- |
| **[!UICONTROL at.js]** | [!DNL Adobe Audience Manager] (AAM) 和 [!DNL Target] | 下一個工作階段的個人化 |
| **[!UICONTROL at.js]** | [!DNL RTCDP] (Premium 或 Ultimate) 和 [!DNL Target] | 下一個工作階段的個人化 |
| **[!UICONTROL at.js]** | [!DNL RTCDP] (任何 SKU)、[!DNL AAM] 和 [!DNL Target] | 下一個工作階段的個人化 |
| [!DNL Adobe Experience Platform Web SDK]或 [!DNL Experience Platform Server-Side API] | [!DNL RTCDP] (任何 SKU) 和 [!DNL Target] | <ul><li>下一個工作階段的個人化</li><li>透過 Edge 進行同一頁面的個人化</li><li>共用區段時強制執行控管</li></ul> |
| [!DNL Adobe Experience Platform Web SDK]或 [!DNL Experience Platform Server-Side API] | [!DNL RTCDP] (任何 SKU)、[!DNL AAM] 和 [!DNL Target] | <ul><li>下一個工作階段的個人化<ul><li>[!DNL AAM] 區段</li><li>透過 [!DNL AAM] 進行第三方區段</li></ul></li><li>透過 Edge 進行同一頁面的個人化<ul><li>[!DNL RTCDP] 區段</li><li>共用區段時強制執行控管</li></ul></li></ul> |
| 混合使用&#x200B;**[!UICONTROL at.js]**&#x200B;和[!DNL Platform Web SDK] | [!DNL RTCDP] (任何 SKU) 和 [!DNL Target] | <ul><li>下一個工作階段的個人化<ul><li>針對所有具有&#x200B;**[!UICONTROL at.js]**&#x200B;的頁面</li></ul></li><li>同一頁面的個人化<ul><li>針對所有頁面和 [!DNL Platform Web SDK]</li></ul></li></ul> |
| 混合使用&#x200B;**[!UICONTROL at.js]**&#x200B;和[!DNL Platform Web SDK] | [!DNL RTCDP] (任何 SKU)、[!DNL AAM] 和 [!DNL Target] | <ul><li>下一個工作階段的個人化<ul><li>針對所有具有&#x200B;**[!UICONTROL at.js]**&#x200B;的頁面</li><li>[!DNL AAM] 區段</li><li>透過 [!DNL AAM] 進行第三方區段</li></ul></li></ul> |

## 區段評估時間 {#segment-evaluation-time}

下表顯示在不同實作案例發生事件的區段評估時間：

| 藍本 | Edge 區段 (毫秒評估) | 串流區段 (分鐘評估) | 批次區段評估 |
| --- | --- | --- | --- |
| 來自 [!DNL Adobe Experience Platform] SDK 的事件/資料 | 是 | 是 | 不適用 |
| 來自&#x200B;**[!UICONTROL at.js]**&#x200B;的事件 | 無 | 是 | 不適用 |
| 來自 [!DNL Target Mobile] SDK 的事件 | 無 | 是 | 不適用 |
| 來自批次的事件 | 無 | 無 | 是 |
| 來自離線資料的事件 (串流) | 無 | 是 | 是 |

## 使用來自 [!DNL Adobe Experience Platform] 的客群 {#aep}

使用在[!DNL Adobe Experience Platform]中建立的[對象](/help/main/c-target/c-audiences/audiences.md)可提供更豐富的客戶資料，從而帶來更具影響力的個人化。

透過將 [!DNL Target] 連接到 [!DNL Real-Time Customer Data Platform]，客戶可以強化他們的網頁個人化。 此整合可解鎖之前可能無法由[!DNL Target]存取的新區段，以便在客戶瀏覽網頁的第一頁啟用即時的毫秒個人化。 使用在[!DNL Adobe Experience Platform]中建立的對象和設定檔屬性，可擴充更強個人化的可用資料點。

這種整合方式可解鎖 Real-Time CDP 的關鍵使用案例：

* 同一頁面 / 下次點擊的個人化
* 第一次/不明使用者的個人化

## 與 [!DNL Target] 共用 Real-Time CDP 輪廓屬性 {#rtcdp-profile-attributes}

Real-Time CDP 輪廓屬性可與 [!DNL Target] 共用，用於 HTML 產品建議和 [JSON 產品建議](/help/main/c-experiences/c-manage-content/create-json-offer.md)。

### 功能限制和考量事項 {#limitations}

考慮以下事項:

* 指定選件內的屬性必須來自相同的&#x200B;**[!UICONTROL Experience Platform]**&#x200B;沙箱。 換言之，選件不可包含其他&#x200B;**[!UICONTROL Experience Platform]**&#x200B;沙箱的屬性。
* 指定選件內的屬性可能來自不同的來源；亦即[!DNL Target]設定檔和&#x200B;**[!UICONTROL Experience Platform]**&#x200B;設定檔。 換言之，屬性可以合併為來自[!DNL Target]或來自&#x200B;**[!UICONTROL Experience Platform]**&#x200B;設定檔。
* 定義選件時，可為&#x200B;**[!UICONTROL Real-Time CDP設定檔屬性]**&#x200B;指派預設值，以防該屬性沒有明確值。 例如，如果同意書或控管政策封鎖個人化服務內使用的屬性，則可以改用預設值。
* [!DNL Target]僅支援要用於選件中的[!DNL Adobe Experience Platform]設定檔屬性的「字串」資料型別。 尚不支援「Map」和「Array」型別屬性。

### JSON 使用案例範例 {#json-sample}

線上行銷人員希望AEP/Unified Profile能與[!DNL Target]共用屬性值，以提供即時個人化。 藉由使用&#x200B;**[!UICONTROL Real-Time CDP設定檔屬性]**，**[!UICONTROL Experience Platform]**&#x200B;屬性的值可以使用權杖取代顯示在[!DNL Target]選件中。 例如，根據客戶最喜愛的顏色進行個人化使用`${aep.profile.favoriteColor}`，而熟客層級和熟客點值則使用權杖`${aep.loyalty.tier}`和`${aep.loyalty.points}`。

與[!DNL Target]共用AEP/整合設定檔屬性的JSON選件已建立，如下所示：

1. 在[建立JSON選件](/help/main/c-experiences/c-manage-content/create-json-offer.md)時，從&#x200B;**[!UICONTROL Select設定檔沙箱名稱]**&#x200B;清單中選取所需的沙箱。

1. 從&#x200B;**[!UICONTROL Select設定檔屬性]**&#x200B;清單中，選取所需的屬性。

1. （選擇性）從&#x200B;**[!UICONTROL 插入預設值]**&#x200B;清單中，選取所要的值。

1. 按一下「**[!UICONTROL 新增]**」。

## 更多資訊 {#more-information}

如需詳細資訊，請參閱下列主題:

* [目的地發行說明](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=zh-Hant#destinations){target=_blank}
* [設定相同頁面和下一頁個人化的個人化目的地](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=zh-Hant){target=_blank}
* [Adobe Target 連線](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=zh-Hant){target=_blank}
* [對應屬性](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=zh-Hant#map-attributes){target=_blank}
* [啟用對象以邊緣個人化目的地](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=zh-Hant){target=_blank}
* [透過 [!DNL Adobe Target] 和自訂Personalization目的地實現相同頁面和下一頁個人化](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=zh-Hant#same-next-page-personalization){target=_blank}

## 影片和部落格文章 {#videos-blogs}

下列影片和部落格提供有關[!DNL Target]和RTCDP增強型個人化的詳細資訊。

+++ 影片：使用 Real-Time CDP 和 [!DNL Adobe Target] 進行下一次點擊的個人化

此影片說明如何使用[!DNL Real-Time Customer Data Platform]和[!DNL Adobe Target]進行下一次點選個人化。 [!DNL Real-Time CDP]中的[!DNL Adobe Target]目的地可以將[!DNL Adobe Target]中的[!DNL Experience Platform]區段用於相同頁面個人化和具有治理和隱私權支援的下一頁個人化。

如需詳細資訊，請參閱[使用Real-Time CDP和Adobe Target進行下一次點選個人化](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=zh-Hant){target=_blank}。

>[!VIDEO](https://video.tv.adobe.com/v/340091?quality=12&learn=on)

+++

+++ 影片：在 [!DNL Real-Time Customer Data Platform] 中設定 [!DNL Adobe Target] 目的地

此影片說明如何在[!DNL Real-Time Customer Data Platform]中設定[!DNL Adobe Target]目的地，以開始從[!DNL Real-Time CDP]傳送區段和設定檔屬性到[!DNL Target]。

>[!VIDEO](https://video.tv.adobe.com/v/3449804/?captions=chi_hant&learn=on)

+++

+++ 影片：啟動區段和輪廓屬性

此影片說明如何啟用從[!DNL Adobe Real-Time Customer Data Platform]到[!DNL Adobe Target]的區段和設定檔屬性，以在網站、行動應用程式和其他數位內容中顯示即時個人化內容。

>[!VIDEO](https://video.tv.adobe.com/v/3447366/?captions=chi_hant&learn=on)

+++

+++ 影片：在 [!DNL Target] 中使用 [!DNL Real-Time CDP] 區段

此影片說明如何在[!DNL Adobe Target]中使用[!DNL Real-Time Customer Data Platform]區段，在網站和行動應用程式上提供個人化體驗。

>[!VIDEO](https://video.tv.adobe.com/v/3446838/?captions=chi_hant&learn=on)

+++

+++ 影片：在 [!DNL Adobe Target] 中使用 [!DNL Real-Time CDP] 輪廓屬性

此影片說明如何在[!DNL Adobe Target]中使用[!DNL Adobe Real-Time Customer Data Platform]設定檔屬性，在網站和行動應用程式上提供個人化體驗。

>[!VIDEO](https://video.tv.adobe.com/v/3451904/?captions=chi_hant&learn=on)

+++

+++ [!DNL Adobe Target] 部落格和影片：同一頁面增強的個人化

[[!DNL Adobe]宣佈使用 [!DNL Adobe Target] 和 [!DNL Real-time Customer Data Platform]的同頁增強型Personalization](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}

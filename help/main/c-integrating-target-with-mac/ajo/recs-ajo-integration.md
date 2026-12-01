---
keywords: ajo；adobe journey optimizer；adobe journey optimizer target整合；建議；target建議；整合
description: 將[!DNL Adobe Target Recommendations]與[!DNL Adobe Journey Optimizer]整合。
title: 整合Target Recommendations和Adobe Journey Optimizer
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
badgeBeta: label="Beta 版" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#beta newtab=true" tooltip="[!DNL Adobe Target]中有哪些Beta功能。"
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 3%
---
# 整合[!DNL Adobe Target Recommendations]和[!DNL Adobe Journey Optimizer] {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Adobe Target Recommendations]如何與[!DNL Adobe Journey Optimizer]整合，包括需求和範例使用案例。

>[!ENDSHADEBOX]

此頁面提供將[!DNL Adobe Target Recommendations]與[!DNL Adobe Journey Optimizer]整合的使用案例和指南，以提供連線、情境式和個人化的客戶體驗。

整合有助於提高轉換率，並顯示包含個人化建議的電子郵件訊息的影響。

## 要求 {#requirements}

下列要求適用於[!DNL Target Recommendations]與[!DNL Adobe Journey Optimizer]整合。

| 需求 | 詳細資料 |
|---|---|
| [!DNL Adobe Target] | 使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}實作的[[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium)。 [!DNL Target Standard]授權或[!DNL Target]已使用at.js或其他[!DNL Target] SDK實作時，無法使用此功能。 |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target=_blank}。 |

## 範例使用案例 {#sample-use-cases}

下列使用案例是將[!DNL Target Recommendations]與[!DNL Adobe Journey Optimizer]整合的幾個可能使用案例。

### 放棄購物車後個人化電子郵件

[!DNL Adobe Journey Optimizer]會在放棄購物車後傳送個人化電子郵件。 此使用案例是根據客戶造訪網站，將專案放入購物車，然後離開網站而未完成購買程式。

在指定的期間（可能是幾個小時或一天）之後，[!DNL Journey Optimizer]中的自訂動作會呼叫[!DNL Target Recommendations]，以使用[購物車型建議](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)演演算法來決定捨棄的購物車的內容。 [!DNL Journey Optimizer]接著傳送個人化電子郵件給此訪客，以提醒購買程式尚未完成，同時附上影像和放棄專案的連結。

例如，訪客造訪一家服裝公司的網站，將兩件冬季外套和一件運動衫放入購物車中。 訪客接著會分心並離開網站，或不確定購買內容並關閉瀏覽器或應用程式。

### 網站造訪後大量傳送電子郵件以提醒訪客已檢視哪些專案

[!DNL Adobe Journey Optimizer]會在網站造訪後傳送大量電子郵件，提醒訪客已檢視哪些專案。 此使用案例是根據訪客造訪網站、檢視各種專案，然後離開網站或應用程式而不將專案放入購物車中的情形。

在指定的時段後，[!DNL Journey Optimizer]中的自訂動作會呼叫[!DNL Target Recommendations]，使用每位訪客的[!DNL Adobe Experience Cloud Identifier] (ECID)、訪客的[!DNL Target]設定檔及[以使用者為基礎的](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)演演算法，來決定每位訪客檢視哪些專案。 [!DNL Adobe Journey Optimizer]接著傳送個人化電子郵件給合格對象中的每個成員，其中包含訪客已檢視專案的影像和連結，以讓訪客回訪並購買。

在此案例中，**[!UICONTROL Experience Cloud訪客ID]** (ECID)和每個訪客的[!DNL Target]設定檔內容是用來根據最近檢視的演演算法產生建議。

例如，某位訪客造訪零售網站並檢視數個手錶。 此訪客的[!DNL Target]設定檔已更新為檢視的監看清單。 [!DNL Target]會使用訪客的ECID和[!DNL Target]設定檔，將建議傳送至[!DNL Journey Optimizer]。 [!DNL Journey Optimizer]接著會傳送電子郵件，內含該訪客使用最近檢視的演演算法所檢視之監視專案的影像和連結。 另一位訪客收到個人化電子郵件，其中包含該訪客已檢視專案的影像和連結。 每個訪客的每則電子郵件訊息都會個人化。

### 在網站造訪後大量傳送電子郵件給合格訪客，以建議熱門專案

在網站造訪後，[!DNL Adobe Journey Optimizer]會傳送大量電子郵件給合格訪客，以建議熱門專案。 此使用案例是根據訪客造訪網站，但未檢視任何特定專案。 電子郵件會大量傳送給符合特定對象資格的所有訪客。

例如，訪客不會檢視任何特定手錶。 或許訪客只是按一下網站各處，然後檢視了類別頁面或部落格專案。 因此，[!DNL Target]設定檔沒有最近檢視專案的相關特定資訊。 在此情況下，[!DNL Target Recommendations]會使用[備份建議](/help/main/c-recommendations/c-algorithms/backup-recs.md)，讓[!DNL Journey Optimizer]可以傳送電子郵件，內含網站熱門專案的影像和連結，以讓訪客回訪，並可能進行購買。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}

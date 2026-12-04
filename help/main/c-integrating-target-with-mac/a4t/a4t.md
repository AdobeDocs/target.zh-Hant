---
keywords: a4t;analytics;analytics for target;analytics 報告來源;adobe analytics 當作 target 的報告來源;atjs;at.js;adobe experience platform web sdk;platform web sdk;platform sdk
description: 使用[!DNL Analytics] for [!DNL Target] (A4T)以根據[!DNL Analytics]轉換量度和受眾區段建立活動，並使用[!DNL Analytics]報表來檢查結果。
title: 開始使用A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# 開始使用A4T {#get-started-a4t}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解什麼是[!DNL Analytics for Target] (A4T)、它帶給活動報告的內容、哪些活動型別支援它，以及A4T報告如何在[!DNL Target]中顯示。

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target] (A4T)是跨解決方案的整合，可讓[!DNL Target]個活動依賴[!DNL Analytics]個轉換量度和受眾區段，並可在[!DNL Analytics]個報表中檢查結果。 當[!DNL Analytics]是活動的報表來源時，該活動的報表和區段完全取決於[!DNL Analytics]資料集合。

## 概述 {#section_92B66069210C40DBA937790E8CC596CF}

[!DNL Analytics]與[!DNL Target]之間的[!DNL Analytics for Target]整合為最佳化程式提供分析和省時的工具。

在[!DNL Target]中使用[!DNL Analytics]資料可提供三個主要優點：

* 行銷人員可隨時將[!DNL Analytics]成功量度或報表區段套用至[!DNL Target]活動報表，因此並非所有專案都需要在活動執行前指定。
* 單一資料來源會移除在兩個獨立系統中收集資料時發生的差異。
* 現有的[!DNL Analytics]實作會收集所有必要的資料，因此mbox不需要僅為了收集報表的資料而在頁面上實作。

所有[!DNL Analytics]量度（包括自訂和計算量度）都可在[!DNL Target]和[!DNL Analytics]的&#x200B;**[!UICONTROL 目標活動]**&#x200B;報告中使用。 唯一例外是不支援的&#x200B;**[!UICONTROL 提升度和信賴度]**&#x200B;的計算量度。 [!DNL Analytics]中可用的任何區段也可套用在這兩個解決方案中。 量度或對象可在活動開始後、甚至完成後套用至[!DNL Target]中的報表。

分類期間過後，從網站收集資料大約一小時後，資料就會出現在這些報表中。 報表中的所有量度、區段和值都來自設定活動時選取的報表套裝。

使用at.js和[!DNL Adobe Experience Platform Web SDK]的A4T實作在[Analytics for [!DNL Target] 實作](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)中有說明。

## 考量事項 {#a4t-considerations}

使用A4T做為活動的報表來源之前，請先檢閱下列幾點：

* 使用[!DNL Analytics]做為[!DNL Target]的報告來源需要使用者和公司都有[!DNL Analytics]和[!DNL Target]的存取權。 若要取得任一解決方案，[請連絡客戶代表](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB)。
* 每個活動皆會設定報告來源。 [!DNL Target]會繼續收集資料以供報告，因此，當活動以[!DNL Target]所收集的資料為基礎時，仍有[!DNL Target]個資料可供使用。
* 每個活動使用單一報表來源。 無法從兩個來源收集相同活動的資料。
* 若使用A4T，活動可用的所有成功量度皆為[!DNL Analytics]量度。 但使用at.js時，目標量度可以根據mbox呼叫。 例如，[!DNL Target]現成的點選追蹤功能可搭配A4T使用，因此不需要實作[!DNL Analytics]點選追蹤程式碼。
* 在[!DNL Target] UI中，A4T活動的報表會顯示[!DNL Analytics]資料。 例如，**[!UICONTROL 訪客]**&#x200B;量度是[!DNL Analytics] **[!UICONTROL 訪客]**&#x200B;量度，而非[!DNL Target] **[!UICONTROL 訪客]**&#x200B;量度（現在稱為&#x200B;**[!UICONTROL 加入者]**）。 對於基本流量量度（**[!UICONTROL 訪客]**、**[!UICONTROL 造訪]**、**[!UICONTROL 頁面檢視]**）和轉換量度，此差異最為顯著。
* 現有的[!DNL Target]活動會繼續使用[!DNL Target]資料集合，啟用A4T不會影響它們。
* 活動只能將一個mbox型量度與A4T搭配使用。
* 從[!DNL Target]到[!DNL Analytics]的伺服器對伺服器呼叫會將活動和體驗資訊傳送給[!DNL Analytics]。 整合不會為[!DNL Target]或[!DNL Analytics]新增伺服器呼叫。

  在某些情況下，從[!DNL Target]到[!DNL Analytics]的分類會失敗，因此活動不會在[!DNL Analytics]中顯示資料。 如需疑難排解，請參閱[疑難排解Analytics和Target整合(A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)。 如需進一步協助，[請連絡客戶服務](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB)。

## 支援的活動類型 {#section_F487896214BF4803AF78C552EF1669AA}

下表列出支援具有[!DNL Adobe Experience Platform Web SDK]或at.js的A4T的活動型別：

| 活動類型 | A4T相容 | 附註 |
|--- |--- |--- |
| [使用手動流量分割的 A/B 活動](/help/main/c-activities/t-test-ab/test-ab.md) | 是 |  |
| [使用自動分配的 A/B 活動](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 是 | 請參閱[自動分配和自動鎖定目標活動的 A4T 支援](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)。 |
| [使用自動鎖定目標的 A/B 活動](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 是 | 自動鎖定目標活動的A4T支援同時適用於[!DNL Platform Web SDK]和at.js。 |
| [體驗鎖定 (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | 是 |  |
| [多變數測試 (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 是 | **[!UICONTROL 元素貢獻]**&#x200B;報表需要mbox型目標量度。 **[!UICONTROL 元素貢獻]**&#x200B;報表目前不支援[!DNL Analytics]量度。 |
| [Automated Personalization (AP) 活動](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 否 |  |
| [推薦活動](/help/main/c-recommendations/recommendations.md) | 是 |  |
| [任何使用重新導向產品建議的活動](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | 是 |  |

並非所有活動型別都支援A4T，因此請保留或實作重要的轉換mbox，例如`orderConfirmPage` mbox。

## A4T 報表的範例 {#section_F0A43A1CB2F04E8282B909E4D7034361}

A4T報告可在[!DNL Target]中使用，也可以在[!DNL Analytics]中開啟。

若要在[!DNL Target]中檢視A4T報表，請按一下&#x200B;**[!UICONTROL 活動]**，按一下使用[!DNL Analytics]作為其報表來源的活動，然後按一下&#x200B;**[!UICONTROL 報表]**&#x200B;索引標籤。

>[!NOTE]
>
>位於&#x200B;**[!UICONTROL 活動]**&#x200B;頁面頂端的&#x200B;**[!UICONTROL 報告Source]**&#x200B;下拉式清單只會顯示使用A4T的活動。

若要在報表的&#x200B;**[!UICONTROL 表格檢視]**&#x200B;和&#x200B;**[!UICONTROL 圖表檢視]**&#x200B;之間切換，請按一下報表右上角的對應圖示。

下圖顯示A4T報表的&#x200B;**[!UICONTROL 圖表檢視]**，其中&#x200B;**[!UICONTROL 報表量度]**&#x200B;下拉式清單顯示可用的[!DNL Analytics]目標量度：

![A4T報表的圖形檢視，其報表量度下拉式清單會在Analytics目標量度清單中開啟](assets/a4t_report_graph2.png)

下圖顯示 A4T 報表的&#x200B;**[!UICONTROL 「表格檢視」]**:

![A4T報表的表格檢視，其中包含每個體驗的不重複訪客、轉換率、提升度和信賴度欄](assets/a4t_report_graph1.png)

若要在[!DNL Analytics] （而非[!DNL Target]）中檢視報表，請按一下報表頂端的[在Analytics中檢視] **&#x200B;**。

## 分析教學課程的最佳作法 {#section_3438E6E77A464424B717A4FD333B84B2}

[!DNL Adobe Experience League]提供的[Analytics與Target： Analysis最佳實務](https://express.adobe.com/page/Lo3Spm4oBOvwF/)教學課程涵蓋A4T資料分析。

## 培訓影片

以下影片包含有關本頁概念的詳細資訊。

### Analytics for Adobe Target (A4T) (4:32) ![總覽徽章](/help/main/assets/overview.png)

此影片說明如何使用[!DNL Analytics]作為[!DNL Target]中的報告來源，以推動最佳化程式的分析。 內容涵蓋：

* 什麼是A4T及為何使用
* A4T的運作方式
* A4T的必要條件

>[!VIDEO](https://video.tv.adobe.com/v/17384)

### Analytics / Adobe Target整合(A4T) (40:33) ![教學課程徽章](/help/main/assets/tutorial.png)

這支影片記錄了「[辦公時間](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)」，這是一項Adobe客戶服務團隊主導的計畫。 內容涵蓋：

* 如何設定整合併驗證其運作方式
* 整合項目的運作原理
* 在Analytics中使用的理想報表
* 回答有關 A4T 的常見問題

[Analytics/Target整合(A4T)辦公時間](https://helpx.adobe.com/tw/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Analytics for [!DNL Target] 實作](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)：包含 at.js 和 Platform Web SDK 的實作資訊。
>* [重新導向產品建議 - A4T 常見問題集](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [什麼是 Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=zh-Hant)：包含有關 Platform Web SDK 的概觀資訊。
>* [Target 概觀](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=zh-Hant)：包含 [!DNL Target] 和 [!DNL Platform Web SDK] 特有的資訊。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}

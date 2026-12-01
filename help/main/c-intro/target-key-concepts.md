---
keywords: 概觀和參考資料;活動類型;簡介
description: 了解 Adobe Target 的基本概念。 此文章向您介紹 Target、其活動類型和其他功能。
title: 如何使用 Target？
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1540'
ht-degree: 83%
---
# Target 重要概念

可能幫助您了解 [!DNL Adobe Target] 特色與功能之重要概念的相關資訊。

## 活動和測試 {#section_BEA0A0C51A8847579B566060206DE7E8}

活動會決定網站訪客可能遇到的體驗。

例如，您可以設計一個活動來測試兩個不同的登陸頁面，其中一個強調夏季女鞋的相關資訊，另一個以一般夏季服飾為主。 此活動會決定條件來控制各個登陸頁面何時出現，也會決定量度來判斷哪個頁面較成功。 此活動設定為在符合特定條件時開始和結束。 這些條件可包含在特定日期之間開始和結束活動，或是在活動核准時開始以及在活動停用時結束。

在設計活動時，請仔細規劃。 決定活動何時開始及持續時間多長。 然後，列出您的產品建議並將目標客群指派給每個產品建議。

Target 包含數種活動類型。 下表提供每種活動類型的概觀，以及可協助您深入瞭解的連結。 為協助您更好地選擇適用於您的用途的最佳活動類型，Target 團隊也建立了 [Adobe Target 活動指南](/help/main/c-activities/target-activities-guide.md)。

| 活動類型 | 說明 |
|--- |--- |
| [A/B 測試](/help/main/c-activities/t-test-ab/test-ab.md) | A/B測試會比較兩個或更多版本的網站內容，以檢視在預先指定的測試期間，哪個版本最能改善您的轉換。<br>**注意：**&#x200B;您現在可以在A/B測試活動中包含[建議](/help/main/c-recommendations/recommendations-as-an-offer.md)。 若要使用此功能，您必須具備 [Target Premium 授權](/help/main/c-intro/intro.md#premium)。 |
| [自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 自動分配會從兩個或多個體驗中識別獲勝者，並自動重新分配更多流量給獲勝者以增加轉換，同時測試會繼續執行和學習。<br>**注意：**&#x200B;您現在可以在自動分配活動中包含[建議](/help/main/c-recommendations/recommendations-as-an-offer.md)。 若要使用此功能，您必須具備 [Target Premium 授權](/help/main/c-intro/intro.md#premium)。 |
| [自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | 「自動鎖定目標」會使用進階機器學習，以識別多個高效能的行銷人員定義的體驗。 自動鎖定目標活動會根據訪客的個別客戶設定檔與具有類似設定檔之先前訪客的行為，提供每位訪客量身打造的最佳體驗，以便個人化內容並促進轉換。<br>**注意：**&#x200B;您現在可以在自動鎖定目標活動中包含[建議](/help/main/c-recommendations/recommendations-as-an-offer.md)。 若要使用此功能，您必須具備 [Target Premium 授權](/help/main/c-intro/intro.md#premium)。 |
| [使用 Analytics 資料](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | 您可以將活動設為使用 [!DNL Adobe Analytics] 作為報表來源。 此活動類型需要您將 [!DNL Adobe Experience Cloud] 帳戶與 [!DNL Analytics] 和 [!DNL Target] 連結在一起。 |
| [多變數測試](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 多變數測試 (MVT) 會比較頁面上元素中產品建議的組合，以判斷哪個組合對特定客群執行時效果最佳，並識別哪個元素最能影響活動的成功。 |
| [體驗鎖定目標](/help/main/c-activities/t-experience-target/experience-target.md) | 體驗鎖定目標(XT)會根據一組市場行銷人員定義的規則和條件將內容提供給特定對象。<br>**注意：**&#x200B;您現在可以在體驗鎖定目標活動中包含[建議](/help/main/c-recommendations/recommendations-as-an-offer.md)。 若要使用此功能，您必須具備 [Target Premium 授權](/help/main/c-intro/intro.md#premium)。 |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization (AP) 結合產品建議或訊息，並使用進階機器學習來根據訪客的個別客戶輪廓比對每位訪客的不同變數，以便個人化內容並促進轉換。 |
| [推薦](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | 建議會根據網站使用者在網站上的活動，決定如何向使用者建議產品。<br>例如，您可能鼓勵買背包的人考慮買登山鞋和登山杖。 您可以利用「購買了此項目、也購買了其他項目的使用者」演算法建立建議，以顯示通常一起購買的商品。 或者，您可能會想要鼓勵訪客將類似的影片推薦給正在觀看的影片（使用「檢視過此影片的人員」檢視該影片），以便在您的媒體網站上花費更多時間。<br>**注意：**&#x200B;您現在可以在A/B測試（包括自動分配和自動鎖定目標）與體驗鎖定目標(XT)活動中包含建議。 請參閱[以產品建議方式使用推薦](/help/main/c-recommendations/recommendations-as-an-offer.md)。 |

## 位置 {#section_F18FBF1ED23340ED9F39C51971A4E874}

首先，位置為網站上的頁面。 它也可能是指行動應用程式中的位置、一封電子郵件或是您執行最佳化的任何其他位置。

位置對活動和體驗很重要。 您決定任何位置是否可執行下列其中一項或兩項動作，或都不可執行:

* 為訪客顯示並切換內容。
* 記錄訪客行為。

在 [!DNL Target Standard] 中，位置可以是頁面上的任何元素，前提是您要追蹤的每一個頁面的 [!DNL Target] 區段中，都必須包含一行用於啟用 `<head>` 的程式碼。 這行程式碼會呼叫必要的 JavaScript 程式庫，以收集資訊並將已鎖定的目標體驗傳送給訪客。

位置結合對象，可提供幾乎無窮盡的選項，以鎖定客戶提供資訊。 例如，假設訪客以前從來沒到過網站，則您可以向新客戶顯示優惠券。 同樣地，可變更頁面來顯示更適合回訪客戶的產品建議。

您也可以使用位置來透過您的網站追蹤訪客的進度。 您也可以使用位置來追蹤訪客是否已完成特定成功量度，例如新增商品到購物車或完成購買。

## 體驗和頁面設計 {#section_B806FB752EC1470784755C1EB3D4AC70}

體驗 (有時又叫做配方) 可定義在您頁面上顯示的內容以及其他頁面元素，例如連結。

體驗會決定符合特定鎖定條件時，特定位置會顯示哪個產品建議。 例如，當再度訪問旳訪客造訪您的網站時，體驗會決定在頁面頂端顯示兩天運送期的產品建議。 當首次造訪的訪客檢視頁面時，體驗也會決定在相同位置顯示 10% 折扣。

體驗由產品建議、影像資產或其他 HTML 元素 (例如連結) 組成，這些元素出現在頁面上，有助於將訪客推向您希望的結果。 [!DNL Target] 會結合位置、產品建議及體驗，以決定在特定測試期間顯示在您網站上的內容。

體驗也可能是不同的頁面設計。 例如，一個體驗可能有一組連結橫跨在頁面頂端，而另一個體驗有不同的連結，或相同的連結但以不同順序排列。 您可以測試一個影像是否比另一個影像提供更大的提升度，或一個廣告靠近頁面頂端或放在不同位置是否更可能被點閱。

[!DNL Target]會遍及您所有數位接觸點的每一位訪客來最佳化體驗，以及測試不同體驗來判斷何者最成功。 只要仔細規劃體驗的目標鎖定，即可確保網站訪客在頁面上的正確位置看見最有關的產品建議，提高造訪成功的機會。

## 產品建議 {#section_973D4CC4CEB44711BBB9A21BF74B89E9}

產品建議是促銷活動或活動期間在您的網頁上顯示的內容。

當您測試網頁時，可利用您位置中的不同產品建議來測量每一個體驗是否成功。

產品建議可以包含不同類型的內容，包括:

* 影像
* 文字
* HTML
* 連結
* 按鈕

例如，網頁可能顯示兩個產品建議其中一個，視訪客以前是否來過您的網站而定。

*體驗*&#x200B;決定當符合特定條件時顯示哪些內容。

## 客群 {#section_3F32DA46BDF947878DD79DBB97040D01}

將您鎖定的內容最佳化至符合特定條件的活動加入者。

對象定義活動的目標，在任何可鎖定目標之處皆可使用。

[!DNL Target] 客群是一組已定義的訪客條件。 產品建議可以鎖定特定對象 (或區段) 作為目標。 只有屬於該對象的訪客，才能看到以他們為目標的體驗。

例如，您可以將活動的目標，鎖定在由使用特定瀏覽器或作業系統的訪客所組成的對象。

或者，您可以將活動鎖定在來自相同地區的訪客，或從特定搜尋引擎存取您網頁的人。

客群可儲存供多個活動重複使用，也可以針對特定活動而建立。

| 對象類型 | 說明 |
|--- |--- |
| 可重複使用的對象 | 可重複使用的客群可供任何活動選取。 如果變更其中一個對象，則所有用到此對象的活動中皆會變更此對象。 |
| 自訂群體 | 自訂區段 (也稱為行銷活動專用區段) 專供 Target Classic 中的行銷活動使用。 它們是某個促銷活動的一部分，不可在其他促銷活動中重複使用。 |
| 共用對象 | [!DNL Adobe Experience Cloud] 解決方案之間可以共用客群。 參閲[客群](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=zh-Hant&?lang=zh-Hant)以取得範例。 |

如需瞭解訪客輪廓如何追蹤網站訪客的相關資訊，請參閱[訪客輪廓](/help/main/c-target/c-visitor-profile/visitor-profile.md#concept_5E53D1A6DF224D7BAE76F4AE390B9DA1)。

## 訓練影片:

以下影片含有本文章探討之概念的詳細資訊。

### 活動型別(9:03) ![Overview badge](/help/main/assets/overview.png)

此影片說明 [!DNL Target Standard/Premium] 中的可用活動類型。

* 說明 [!DNL Adobe Target] 中包括的活動類型
* 選取達成目標的適當活動類型
* 說明適用所有活動類型的三個步驟引導工作流程

>[!VIDEO](https://video.tv.adobe.com/v/17386)

### 在Adobe Target中使用對象(6:21) ![Overview badge](/help/main/assets/overview.png)

此影片說明如何在 [!DNL Target Standard/Premium] 中使用客群。

* 說明詞語「對象」
* 說明將對象用於最佳化的兩個方式
* 在對象清單中尋找對象
* 將活動鎖定至對象
* 對活動中的被動報表使用對象

>[!VIDEO](https://video.tv.adobe.com/v/17398)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}

---
keywords: 概觀和參考資料;活動類型;簡介
description: 了解 Adobe Target 的基本概念。 此文章向您介紹 Target、其活動類型和其他功能。
title: Target 重要概念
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
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 20%
---

# Target 重要概念 {#target-key-concepts}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Adobe Target]的主要概念：活動、位置、體驗、選件和對象。

>[!ENDSHADEBOX]

這些概念是[!DNL Adobe Target]中每個測試和個人化的建置組塊。 瞭解每個人的描述可讓您更輕鬆地規劃活動並瞭解他們如何共同運作。

## 活動和測試 {#activities-and-tests}

活動會決定網站訪客可能遇到的體驗。

例如，活動可測試兩個登陸頁面：一個強調夏季女鞋，另一個強調一般夏季服裝。 活動會決定控制每個頁面出現時間的條件，以及決定哪個頁面更成功的測量結果。 當符合特定條件（例如特定日期）或核准活動且稍後停用時，活動會開始和結束。

在設計活動時，請仔細規劃。 決定活動何時開始及持續時間多長，然後列出選件並將目標對象指派給每個選件。

### 活動類型 {#activity-types}

[!DNL Target]包含數個活動型別。 下表提供每種型別的概覽，以及可深入瞭解的連結。 為協助選擇最佳活動型別，[!DNL Target]團隊也建立了[Adobe Target活動指南](/help/main/c-activities/target-activities-guide.md)。

| 活動類型 | 說明 |
|---|---|
| [A/B 測試](/help/main/c-activities/t-test-ab/test-ab.md) | 比較兩個或更多版本的網站內容，以檢視哪個版本在預先指定的測試期間最能改善轉換。 |
| [自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 從兩個或多個體驗中識別獲勝者，並自動重新分配更多流量給獲勝者以增加轉換，同時測試會繼續執行和學習。 |
| [自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | 使用進階機器學習來識別多個高效能、行銷人員定義的體驗。 自動鎖定目標活動會根據個別客戶設定檔與具有類似設定檔之先前訪客的行為，提供每位訪客量身打造的最佳體驗，以便個人化內容並促進轉換。 |
| [使用 Analytics 資料](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | 設定活動以使用[!DNL Adobe Analytics]作為報表來源。 此活動型別需要[!DNL Adobe Experience Cloud]帳戶同時與[!DNL Analytics]和[!DNL Target]連結。 |
| [多變數測試](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing (MVT)會比較頁面上元素中選件的組合，以判斷哪個組合對特定對象執行時效果最佳，並識別哪個元素最能影響活動的成功。 |
| [體驗鎖定目標](/help/main/c-activities/t-experience-target/experience-target.md) | Experience Targeting (XT)會根據一組行銷人員定義的規則和條件將內容提供給特定對象。 |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization (AP)結合選件或訊息，並使用進階機器學習來根據個別客戶設定檔比對每位訪客的不同變數，以便個人化內容並促進轉換。 |
| [推薦](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | 根據網站訪客在網站上的活動，決定如何向該訪客建議產品。<br>例如，為了鼓勵買揹包的人考慮買登山鞋和登山杖，建議可顯示經常一起購買的專案，使用「買這件東西的人也買那個」演演算法。 為了鼓勵訪客在媒體網站上停留更多時間，建議可使用「瀏覽過此專案、也瀏覽了其他專案的使用者」演演算法，來建議與正在觀看的影片類似的影片。 |

>[!NOTE]
>
>Recommendations現在可包含在A/B測試（包括自動分配和自動鎖定目標）與體驗鎖定目標活動中。 請參閱[以產品建議方式使用推薦](/help/main/c-recommendations/recommendations-as-an-offer.md)。 此功能需要[Target Premium授權](/help/main/c-intro/intro.md#premium)。

## 位置 {#locations}

首先，位置是網站上的頁面。 位置也可以是行動應用程式、電子郵件或執行最佳化之任何其他位置中的位置。

位置對活動和體驗很重要。 每個位置都可以執行一項或兩項操作，或者都不執行任何一項操作：

* 為訪客顯示並切換內容。
* 記錄訪客行為。

在[!DNL Target Standard]中，位置可以是頁面上的任何元素，前提是每個要追蹤的頁面在`<head>`區段中包含一行程式碼以啟用[!DNL Target]。 這行程式碼會呼叫必要的JavaScript程式庫，以收集資訊並將已鎖定的目標體驗傳送給訪客。

將位置與對象相結合，可提供幾乎無限數量的目標定位資訊選項。 例如，以前從未造訪過網站的訪客可看到新客戶的折扣券，而頁面可針對將客戶送回以前造訪過網站的訪客，顯示更最佳化的優惠方案。

位置也可以追蹤訪客在網站上的進度，以及訪客是否完成特定成功量度，例如將專案新增至購物車或完成購買。

## 體驗和頁面設計 {#experiences}

體驗（有時又叫做方式）可定義頁面上顯示的內容和其他頁面元素，例如連結。

體驗會決定符合特定鎖定條件時，特定位置會顯示哪個產品建議。 例如，體驗可在頁面頂端顯示優惠方案，對回訪訪客提供兩天送貨服務，對首次訪客在相同位置提供10%折扣。

體驗包含出現在頁面上的選件、影像資產或其他HTML元素（例如連結），可驅使訪客達到所需的結果。 [!DNL Target]會結合位置、選件和體驗，以決定在特定測試期間顯示在網站上的內容。

體驗也可能是不同的頁面設計。 例如，一個體驗可以有一組連結橫跨頁面頂端，而另一個體驗則有不同的連結，或相同連結的順序不同。 測試也可以判斷一個影像是否比另一個影像提供更大的提升度，或者廣告是否更有可能在靠近頁面頂端或不同位置點選。

[!DNL Target]會跨數位接觸點最佳化每位訪客的體驗，並測試不同體驗以判斷何者最成功。 仔細鎖定體驗目標，可確保網站訪客在頁面上的正確位置看見最相關的選件，進而提高造訪成功的機會。

## 產品建議 {#offers}

優惠方案是行銷活動或活動期間在網頁上顯示的內容。 測試網頁時，每個體驗的成功都是透過位置的不同選件來測量。

產品建議可以包含不同類型的內容，包括:

* 影像
* 文字
* HTML
* 連結
* 按鈕

例如，根據訪客以前是否造訪過網站，網頁可以顯示兩個選件中的一個。

## 對象 {#audiences}

受眾會定義活動的目標，並用於任何可使用目標定位的地方。 它們會針對符合特定條件的活動加入者最佳化目標內容。

[!DNL Target] 客群是一組已定義的訪客條件。 選件可鎖定在特定對象（或區段），只有屬於該對象的訪客可以看到鎖定在他們身上的體驗。 例如，活動可鎖定由使用特定瀏覽器或作業系統的訪客、來自某個地理區域的訪客或從特定搜尋引擎存取頁面的人所組成的對象。

客群可儲存供多個活動重複使用，也可以針對特定活動而建立。

| 客群類型 | 說明 |
|---|---|
| 可重複使用的對象 | 可以為任何活動選取。 如果變更其中一個對象，則所有用到此對象的活動中皆會變更此對象。 |
| 自訂群體 | 也稱為行銷活動特定區段。 Target Classic中促銷活動的特定專案。 建立為行銷活動的一部分，且無法在其他行銷活動中重複使用。 |
| 共用對象 | 可以在[!DNL Adobe Experience Cloud]個解決方案之間共用。 參閲[客群](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=zh-Hant&?lang=zh-Hant)以取得範例。 |

若要瞭解訪客設定檔如何追蹤網站訪客的相關資訊，請參閱[訪客設定檔](/help/main/c-target/c-visitor-profile/visitor-profile.md)。

## 培訓影片 {#training-videos}

以下影片包含有關本頁探討之概念的詳細資訊。

+++ 活動型別(9:03)

此影片說明 [!DNL Target Standard/Premium] 中的可用活動類型。

* 說明 [!DNL Adobe Target] 中包括的活動類型
* 選取達成目標的適當活動類型
* 說明適用所有活動類型的三個步驟引導工作流程

>[!VIDEO](https://video.tv.adobe.com/v/17386)

+++

+++ 在Adobe Target中使用對象(6:21)

此影片說明如何在 [!DNL Target Standard/Premium] 中使用客群。

* 說明詞語「對象」
* 說明將對象用於最佳化的兩個方式
* 在對象清單中尋找對象
* 將活動鎖定至對象
* 對活動中的被動報表使用對象

>[!VIDEO](https://video.tv.adobe.com/v/17398)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}

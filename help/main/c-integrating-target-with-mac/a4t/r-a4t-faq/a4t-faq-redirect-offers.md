---
keywords: faq;常見問題集;analytics for target;a4T;重新導向;重新導向產品建議;adobe-mc-sdid;adobe_mc_ref
description: 尋找在使用Analytics for [!DNL Target] (A4T)時使用重新導向選件相關問題的解答。 A4T可為[!DNL Target]個活動啟用Analytics報告。
title: 重新導向選件 - A4T 常見問答集
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 14%
---
# 重新導向選件 - A4T 常見問答集 {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解在使用[!DNL Analytics]作為報表來源(A4T)的活動中使用重新導向選件的常見問題解答，包括需求、重新導向URL引數和資料差異。

>[!ENDSHADEBOX]

此頁面回答了使用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源時，關於使用重新導向選件的常見問題。

## 支援與需求

+++ 支援A4T中的重新導向選件

[!DNL Analytics for Adobe Target] (A4T)透過下列實作支援[重新導向選件](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94)。

| 實施 | 支援 |
|---|---|
| [!DNL at.js] | 是. 實作必須符合「具有A4T的重新導向選件之最低需求」中列出的最低需求，才能在使用[!DNL Analytics]作為報表來源的活動中使用重新導向選件。 |
| [!DNL Adobe Experience Platform Web SDK] | 是. 透過[!DNL Platform Web SDK]的A4T支援重新導向選件。 |

+++

+++ 具有A4T的重新導向選件最低需求

實作必須符合下列最低需求：

* [!DNL Experience Cloud Visitor ID Service]： [!DNL visitorAPI.js]版本2.3.0或更新版本。
* [!DNL Adobe Analytics]： [!DNL appMeasurement.js] 2.1版。
* [!DNL Adobe Target]： [!DNL at.js]版本1.6.2或更新版本。

含有重新導向產品建議的頁面和訪客重新導向的頁面上，皆必須包含這三個程式庫。

+++

+++ 支援視覺化體驗撰寫器和表單式體驗撰寫器

可以，只要使用內建的重新導向選件，[!DNL at.js]和[!DNL Platform Web SDK]皆支援[[!UICONTROL 視覺化體驗撰寫器]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)和[[!UICONTROL 表單式體驗撰寫器]](/help/main/c-experiences/form-experience-composer.md)。

當自訂程式碼用於重新導向時，必須填入與重新導向URL關聯的兩個新引數（`adobe_mc_sdid`和`adobe_mc_ref`，如[重新導向URL引數](#redirect-url-parameters)所述）。

+++

+++ 自訂或HTML重新導向選件

否，內建的重新導向選件必須用於使用[!DNL Analytics]做為報表來源(A4T)的活動。 這適用於[!DNL at.js]和[!DNL Platform Web SDK]。 從[!DNL Target]的觀點來看，HTML選件不透明： [!DNL Target]無法知道一段特定的HTML包含可將重新導向具現化的JavaScript。

+++

## 重新導向URL引數 {#redirect-url-parameters}

+++ 新的查詢字串引數已新增到重新導向URL

下列查詢字串參數與重新導向產品建議相關聯:

| 參數 | 說明 |
|--- |--- |
| `adobe_mc_sdid` | `adobe_mc_sdid`引數會將補充資料ID (SDID)和Experience Cloud組織ID從預設頁面傳給新頁面。 這些ID允許A4T將預設頁面上的[!DNL Target]請求與新頁面上的[!DNL Analytics]請求「拼接」在一起。<br>預期在URL中傳遞sdid的格式為`ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322` （針對混合式應用程式，或是從某個應用程式傳遞至網站或從一個網站傳遞至另一個網站） |
| `adobe_mc_ref` | `adobe_mc_ref` 參數會將預設頁面的轉介 URL 傳給新頁面。 與AppMeasurement.js 2.1版（或更新版）一起使用時，[!DNL Analytics]會在新頁面上將此引數值當作轉介URL。 |

使用VEC和表單式體驗撰寫器中的內建重新導向選件，並在頁面上實作訪客ID服務時，這些引數會自動新增至重新導向URL。 在VEC或表單式撰寫器中使用自訂重新導向程式碼時，這些引數必須搭配自訂程式碼傳遞。

+++

+++ 為何必須將轉介URL傳給新頁面

假設訪客按一下[!DNL `www.google.com`]上的連結來前往重新導向活動上線的網站(`www.mysite.com/index.html`)首頁，接著被重新導向至新頁面(`www.mysite.com/index2.html`)。

先前，新頁面上的[!DNL Analytics]要求回報的轉介URL是[!DNL `www.mysite.com/index.html`]，而非[!DNL `www.google.com`]。 這會導致 [!DNL Analytics] 中與轉介 URL 有關的報表不正確 (例如，「行銷通路」報表)。 報表已喪失該次造訪是來自[!DNL `www.google.com`]的事實。

若使用[!DNL at.js]版本0.9.6 （或更新版本）和[!DNL AppMeasurement.js] 2.1 （或更新版本），新頁面上的[!DNL Analytics]要求會報告轉介URL為[!DNL `www.google.com`]。

+++

+++ Web伺服器從URL中移除引數

與IT團隊合作，將`adobe_mc_sdid`和`adobe_mc_ref`引數加入允許清單。

+++

+++ 不含A4T且沒有額外引數的重新導向活動

如果符合下列所有條件，請使用自訂編碼重新導向：

* 重新導向活動不使用A4T。
* 訪客ID服務已實作。
* 引數不可自動新增至URL。

不過，根據最佳實務，`adobe_mc_ref`引數可以保留在URL中，以正確地向[!DNL Analytics]報告反向連結資訊。

+++

+++ adobe_mc_ref和adobe_mc_sdid引數的雙重URL編碼

使用A4T和重新導向選件時，[!DNL Target]會將`adobe_mc_ref`和`adobe_mc_sdid`引數附加至URL。 這些值皆已完成 URL 編碼。 大部分時間，一切都如預期般運作。 不過，有些客戶可能有負載平衡器或Web伺服器，會嘗試再次將查詢字串引數編碼。

使用此雙重編碼時，訪客API在嘗試解碼`adobe_mc_sdid`值時無法擷取SDID值，且會產生新的SDID。 此程式會導致傳送到[!DNL Target]和[!DNL Analytics]的SDID值不正確，並且在[!DNL Analytics]報表中的重新導向分割不平均。

[!DNL Adobe]建議您與IT團隊洽詢，確定`adobe_mc_ref`和`adobe_mc_sdid`已加入允許清單，因此這些值絕不會轉換。

+++

## 資料差異和計數

+++ A4T與Analytics之間的資料差異

可能會出現一些資料差異，這在預期之中。 如需詳細資訊，請參閱[使用和不使用 A4T 時，Target 與 Analytics 之間的預期資料差異](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md)。

+++

+++ 使用A4T活動中重新導向選件來將流量分佈的差異減到最少

在設定&#x200B;**[!UICONTROL Analytics for Target]** (A4T)的活動中使用重新導向選件時，有限數量的客戶回報流量分佈的差異程度較高。

考慮以下事項:

* [!DNL Target]和[!DNL Analytics]呼叫順序不正確可能會導致較高的變異程度。

  [!DNL Target]呼叫必須在來源頁面（發生重新導向的位置）和目的地頁面（重新導向結束的位置）上的[!DNL Analytics]呼叫之前。

* 請確定在A4T重新導向活動中使用重新導向選件。
* 如果來源頁面上有多個[!DNL Target]位置要求（發生重新導向），[!DNL Adobe]建議對第一個[!DNL Target]位置要求執行重新導向活動。

  在前[!DNL Target]個位置要求上執行重新導向活動，可減少其他[!DNL Target]個位置要求上發生任何活動資格並被計入報表中的機會。 被重新導向的訪客不需要計入其他活動的報表中，因為他們沒有看到體驗。

+++

+++ 頁面檢視計入原始頁面和重新導向頁面上

當使用at.js 1.6.3版或更新版本時，計算兩個頁面上的頁面檢視次數並不是問題。 此競爭條件只會影響使用舊版本的客戶。 [!DNL Target]團隊會維護兩個版本的at.js：最新版本和次新版本。 請視需要升級at.js，以確保[支援的版本](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}正在執行。

若使用不支援的較舊at.js版本，可能會發生競爭條件，導致[!DNL Analytics]呼叫在重新導向於第一個頁面上執行之前引發。 此情況可能會導致計算原始頁面和重新導向頁面上的頁面檢視次數。 當訪客從未真正「看到」第一個頁面時，它會在第一個頁面上產生額外的頁面檢視。

建議採取下列作法：

* 使用表單式體驗撰寫器來建立重新導向活動，以因頁面上執行程式碼的位置而提高頁面重新導向的速度。
* 為每個體驗建立重新導向選件，甚至是預設體驗，其中重新導向會傳回原始頁面。 為每個體驗建立重新導向選件，以確保在發生錯誤計數時，它會發生在所有體驗中。 報告和分析對測試仍然有效。

對活動中的所有體驗(包括預設（控制）體驗)使用重新導向選件的原因，是為所有體驗設定相同的條件。 例如，如果預設體驗沒有重新導向產品建議，但其他體驗有重新導向產品建議，沒有重新導向產品建議之體驗的速度會有沿用的優勢。

建議僅將重新導向產品建議用於臨時案例，例如測試。 不建議將重新導向產品建議用於永久案例，例如個人化。 決定「獲勝者」後，請移除重新導向以改善頁面載入效能。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}

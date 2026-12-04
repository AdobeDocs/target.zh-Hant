---
keywords: 活動清單；活動；活動型別；編輯活動；活動動作；活動屬性；活動清單篩選器；活動限制；個人化；個人化
description: 使用[!DNL Adobe Target]活動針對特定對象個人化內容及測試頁面設計。
title: 如何使用[!DNL Target]個人化內容及測試頁面設計？
feature: Activities
role: User
level: Beginner
exl-id: 7e61525d-b2db-44f6-a7c2-df5a8d28eca2
TQID: 'https://experienceleague.adobe.com/q3-Z8r2eEWTISBkZBBJTJ8XarLi-lTa2qsqj961hhEQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2762'
ht-degree: 21%
---
# 開始使用活動 {#activities-overview}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解什麼是活動、如何讀取和篩選&#x200B;**[!UICONTROL 活動]**&#x200B;清單、如何執行快速動作，以及哪些限制適用於活動。

>[!ENDSHADEBOX]

使用[!DNL Adobe Target]活動針對特定對象個人化內容及測試頁面設計。

例如，您可以設計一個活動來測試兩個不同的登陸頁面，其中一個強調夏季女鞋的相關資訊，另一個登陸頁面以一般夏季服飾為主。 活動會決定控制每個登入頁面顯示時間的條件，以及決定哪個頁面更成功的量度。 活動會設定為在符合特定條件時開始和結束，例如介於特定日期之間。 或者，您可以選擇在活動核準時開始，並在活動停用時結束。

設計活動時，您應該謹慎規劃。 決定活動何時開始及持續時間多長。 然後，列出您的產品建議並將目標客群指派給每個產品建議。

## 活動清單 {#section_DE8E2DB30D534962A931EF8BB48240F5}

**[!UICONTROL 活動]**&#x200B;清單是您開啟[!DNL Target]時的預設檢視。 您可以從此頁面建立活動，並管理現有活動。

您也可以按一下[!DNL Target] UI頂端的&#x200B;**[!UICONTROL 活動]**&#x200B;索引標籤，以顯示&#x200B;**[!UICONTROL 活動]**&#x200B;清單。

**[!UICONTROL 活動]**&#x200B;清單提供[!DNL Target]實作中所有活動的概觀，可讓您執行各種動作。

![](assets/activities-1.png)

下表可協助您瞭解[!DNL Target] UI中&#x200B;**[!UICONTROL 活動]**&#x200B;清單上的各種元素：

| 元素 | 說明 |
|--- |--- |
| **[!UICONTROL 顯示篩選器]**&#x200B;圖示<P>![顯示篩選器圖示](/help/main/assets/icons/Filter.svg) | 若要存取篩選器，請按一下靠近清單頂端的&#x200B;**[!UICONTROL 顯示篩選器]**&#x200B;圖示，依&#x200B;**[!UICONTROL 型別]**、**[!UICONTROL 狀態]**、**[!UICONTROL 報告Source]**、**[!UICONTROL 體驗撰寫器]**、**[!UICONTROL 量度型別]**、**[!UICONTROL 決策Source]**、**[!UICONTROL 活動Source]**&#x200B;和&#x200B;**[!UICONTROL 屬性]**&#x200B;來篩選活動。<P>您設定的篩選器會在目前的工作階段中持續存在。<P>如需詳細資訊，請參閱下面的[套用篩選器至[!UICONTROL 活動]清單](#filters)。 |
| 搜尋欄位 | 快速尋找活動，或減少&#x200B;**[!UICONTROL 活動]**&#x200B;清單中顯示的活動數目。 您可以使用下拉式清單依&#x200B;**[!UICONTROL 活動名稱]**、**[!UICONTROL URL]**&#x200B;或&#x200B;**[!UICONTROL ID]**&#x200B;搜尋。<P>您設定的搜尋選項會持續存在於目前的作業階段中。 |
| **[!UICONTROL 建立活動]** | 建立活動。<P>如需建立各種活動型別的詳細資訊，請參閱： <ul><li>[建立[!UICONTROL A/B測試]活動](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)</li><li>[建立[!UICONTROL 自動分配]活動](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)</li><li>[建立[!UICONTROL 自動鎖定目標]活動](/help/main/c-activities/auto-target/create-auto-target.md)</li><li>[建立[!UICONTROL Automated Personalization]活動](/help/main/c-activities/t-automated-personalization/create-ap-activity.md)</li><li>[建立[!UICONTROL 體驗鎖定目標]活動](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md)</li><li>[建立活動](/help/main/c-activities/c-multivariate-testing/t-create-multivariate-test/create-multivariate-test.md)</li><li>[建立[!UICONTROL Recommendations]活動](/help/main/c-recommendations/recommendations.md)</li></ul>如需每個型別的詳細資訊，請參閱下面的[活動型別](#types)。 |
| **[!UICONTROL 檢閱我的即時測試]** | （視條件而定）使用[!DNL Coworker]檢閱您所有已上線的活動。 只有貴組織已授與您使用[!DNL Coworker]的許可權，此按鈕才會顯示在&#x200B;**[!UICONTROL 建立活動]**&#x200B;的左側。<P>如需詳細資訊，請參閱[使用活動清單中的同事](#coworker)。 |
| **[!UICONTROL 建立行動裝置預覽連結]**<P>![其他動作功能表](/help/main/assets/icons/MoreVertical.svg) | 使用[行動裝置預覽連結](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/mobile-apps/target-mobile-preview)為行動應用程式活動執行簡單的端對端QA。<P>按一下&#x200B;**更多選項**&#x200B;圖示，選取&#x200B;**建立行動裝置預覽連結**，然後選擇要在行動裝置上測試的活動。 |
| 自訂表格<P>![自訂表格圖示](/help/main/assets/icons/ColumnSetting.svg) | 按一下頁面右上角的&#x200B;**[!UICONTROL 自訂表格]**&#x200B;圖示，然後選取或取消選取想要的欄，以變更哪些欄會顯示在&#x200B;**[!UICONTROL 活動]**&#x200B;清單中。<P>變更會套用至您的帳戶，並在您登出[!DNL Target]後仍會保持作用中。 |
| 大量作業核取方塊<P>![大量作業圖示](/help/main/assets/icons/Rectangle.svg) | 針對所有活動或選取的活動執行大量作業。<P>如需可用動作的清單（視您的許可權和活動狀態而定），請參閱下列[執行快速動作](#quick-actions)。 |
| **[!UICONTROL 類型]** | 活動型別。 **[!UICONTROL 型別]**&#x200B;欄可讓您依型別快速識別每個活動。 <ul><li>**AB-M**：手動&#x200B;**[!UICONTROL A/B測試]**</li><li>**AB-AA**： **[!UICONTROL 自動分配]**</li><li>**AB-AT**： **[!UICONTROL 自動鎖定目標]**</li><li>**AP**： **[!UICONTROL Automated Personalization]**</li><li>**XT**： **[!UICONTROL 體驗鎖定目標]**</li><li>**MVT**： **[!UICONTROL 多變數測試]**</li><li>**REC**： **[!UICONTROL 建議]**</li></ul>如需每個型別的詳細資訊，請參閱下面的[活動型別](#types)。 |
| **[!UICONTROL 名稱]** | 活動名稱。 按一下每個活動名稱旁的&#x200B;**[!UICONTROL 快速資訊]**&#x200B;圖示（![快速資訊圖示](/help/main/assets/icons/InfoOutline.svg)）可在快顯示卡片中檢視有關該活動的詳細資訊，包括&#x200B;**[!UICONTROL 活動識別碼]**、**[!UICONTROL 活動目標]**、**[!UICONTROL 活動位置]**、**[!UICONTROL 目標]**&#x200B;和&#x200B;**[!UICONTROL 狀態]**。<P>按一下每個活動名稱旁的&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg)）以開啟功能表，讓您對活動執行快速動作。 下列動作可供使用（視您的許可權和活動狀態而定）： **[!UICONTROL 編輯]**、**[!UICONTROL 啟用]**、**[!UICONTROL 停用]**、**[!UICONTROL 複製]**、**[!UICONTROL 刪除]**&#x200B;以及&#x200B;**[!UICONTROL 封存]**。<P>如需每個動作的詳細資訊，請參閱下面的[執行快速動作](#quick-actions)。<P>按一下表格標題，依名稱的字母遞增或遞減順序排序清單。 |
| **[!UICONTROL 狀態]** | 活動可能有下列其中一種狀態:<ul><li>**[!UICONTROL 已上線]**：活動目前正在執行。</li><li>**[!UICONTROL 已排程]**：活動已準備好在指定的開始日期和時間啟動。</li><li>**[!UICONTROL 非使用中]**：活動已暫停或停用。</li><li>**[!UICONTROL 已結束]**：已達活動的指定結束日期和時間，且已停止提供該活動。</li><li>**[!UICONTROL 已封存]**：活動已封存。 您可以啟動已封存的活動以再次使用。</li></ul>**注意**：當您執行特定動作時，例如在[!DNL Target] UI外部使用API方法來啟動活動，更新最多可能需要10分鐘才會傳播至[!DNL Target] UI。 如果從[!DNL Target]外部更新在[!DNL Target]中建立的活動（例如，透過API），則會將下列活動屬性匯入回[!DNL Target]： `thirdpartyId`、`startDate`、`endDate`、`status`、`priority`以及`marketingCloudMetadata(remoteModifiedBy)`。 此匯入工作會在&#x200B;**[!UICONTROL 活動]**&#x200B;清單開啟時執行，最多延遲10分鐘。 |
| **[!UICONTROL 上次更新時間]** | 活動上次更新的日期與時間，以及由誰更新。<P>按一下表格標題，依日期以遞增或遞減順序排序清單。 |
| **[!UICONTROL 優先順序]** | 活動的優先順序。<P>如果將多個活動指派至具有相同客群的相同位置，則會使用優先順序。 如果將兩個以上活動指派至位置，則會顯示具有最高優先順序的活動。<P>根據您的[設定](/help/main/administrating-target/reporting.md)，**[!UICONTROL 優先順序]**&#x200B;的[!DNL Target] UI和選項會有所不同。 您可以使用&#x200B;**[!UICONTROL 低]**、**[!UICONTROL Medium]**&#x200B;或&#x200B;**[!UICONTROL 高]**&#x200B;的舊設定，或者您可以啟用從0到999的微調優先順序。<P>如需優先順序設定的詳細資訊，請參閱&#x200B;*目標與設定*&#x200B;中&#x200B;*活動設定*&#x200B;下的[優先順序](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC)。 |
| **[!UICONTROL 屬性]** | 顯示活動的[屬性](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。<P>企業使用者許可權是[Target Premium](/help/main/c-intro/intro.md#premium)功能。 |
| **[!UICONTROL 預估收入成長]** | 如果 100% 的對象皆看到勝出體驗，則顯示預測收入增加。<P>使用下列公式計算:<P>`(<winning experience> - <control experience>)*<total number of visitors>`<P>如果縮短格式在小數前只有一位數，此數字會四捨五入到最多一位小數。 例如: $1.6M、$60K、$900、$8.5K、$205K<P>此欄會針對沒有足夠資料可致電獲勝者或沒有成本估計的活動顯示「 — 」。<P>請參閱[預估收入中的提升度](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)以取得詳細資訊。 |
| **[!UICONTROL Source]** | 顯示建立活動的位置： [!DNL Adobe Target]、[Adobe Target API](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/overview)、[[!DNL Adobe Target] MCP伺服器](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md)、[Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform.html?lang=zh-Hant)、[Adobe Experience Manager](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=zh-Hant)或[Adobe Mobile Services](https://developer.adobe.com/client-sdks/documentation/)。 |
| **[!UICONTROL 作者]** | 建立活動的使用者名稱。 |
| **[!UICONTROL 決策方法]** | 每個活動中使用的決策方法： [伺服器端](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/on-device-decisioning/overview.html?lang=zh-Hant)或[使用者端](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/on-device-decisioning/on-device-decisioning.html)。 |

<!--|[!UICONTROL Location]|The URL for the activity identifies where the activity is displayed. This column helps you quickly identify an activity and determine whether a particular page already has an activity running on it.<P>If an activity runs on multiple URLs, a link shows how many more URLs are used. Click the link to view the complete list of URLs for that activity.<P>You can search based on the URL. Use the drop-down list next to the search box and select [!UICONTROL URL].|-->

## 使用活動清單中的同事 {#coworker}

如果您的組織可以存取[!DNL Coworker]，則&#x200B;**[!UICONTROL 活動]**&#x200B;清單會提供兩個進入點：

* **[!UICONTROL 檢閱我的即時測試]**：請[!DNL Coworker]檢閱您的即時活動，並建議要出貨、修正或停止的活動。 如果您沒有已上線的活動，按鈕會變更為&#x200B;**[!UICONTROL 規劃我的下一個測試]**。

  ![](assets/coworker-review.png)

* **[!UICONTROL 詢問同事]**：使用活動旁的功能表來詢問[!DNL Coworker]有關該活動的問題，例如詢問摘要、檢查組態問題或取得改善測試的建議。

  ![](assets/coworker-ask.png)

如需可用技能的詳細資訊，請參閱[Adobe Target的同事技能](/help/main/c-intro/coworker-skills.md)。

## 活動類型 {#types}

[!DNL Target]包含數個活動型別。 下表提供每種活動類型的概觀，以及可協助您深入瞭解的連結。 若要協助您更好地選擇適用於您的用途的最佳活動型別，請使用[Adobe Target活動指南](/help/main/c-activities/target-activities-guide.md)。

| 活動類型 | 說明 |
|--- |--- |
| [**[!UICONTROL A/B 測試]**](/help/main/c-activities/t-test-ab/test-ab.md) | A/B測試會比較兩個或更多版本的網站內容，以檢視哪個版本在預先指定的測試期間最能改善您的轉換。 |
| [**[!UICONTROL 自動分配]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | **[!UICONTROL 自動分配]** （A/B測試型別）會從兩個或多個體驗中識別獲勝者，並自動重新分配更多流量給獲勝者以增加轉換，同時測試會繼續執行和學習。 |
| [**[!UICONTROL 自動鎖定目標]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<P>![Target Premium](/help/main/assets/premium.png) | 自動鎖定目標是一種A/B測試，可運用進階機器學習來識別多個市場行銷人員定義的高成效體驗，並根據個別客戶設定檔與具有類似設定檔之先前訪客的行為，提供針對每位訪客量身打造的最佳體驗，以便個人化內容並促進轉換。 |
| [**[!UICONTROL 多變數測試]**](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | **[!UICONTROL Multivariate Testing]** (MVT)會比較頁面上元素中選件的組合，以判斷哪個組合對特定對象執行時效果最佳，並識別哪個元素最能影響活動的成功。 |
| [**[!UICONTROL 體驗鎖定目標]**](/help/main/c-activities/t-experience-target/experience-target.md) | **[!UICONTROL 體驗鎖定目標]** (XT)會根據一組行銷人員定義的規則和條件將內容提供給特定對象。 |
| [**[!UICONTROL 自動個人化]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<P>![Target Premium](/help/main/assets/premium.png) | **[!UICONTROL Automated Personalization]** (AP)結合選件或訊息，並使用進階機器學習來根據訪客的個別客戶設定檔比對每位訪客的不同變數，以便個人化內容並促進轉換。 |
| [**[!UICONTROL 推薦]**](/help/main/c-recommendations/recommendations.md)<P>![Target Premium](/help/main/assets/premium.png) | 建議會根據網站訪客在網站上的活動，決定如何向訪客建議產品。<P>例如，您可能鼓勵買背包的人考慮買登山鞋和登山杖。 您可以利用「購買了此項目、也購買了其他項目的使用者」演算法建立建議，以顯示通常一起購買的商品。 或者，您可能想要使用「瀏覽過此專案、也瀏覽了其他專案的使用者」演演算法，將類似的影片推薦給正在觀看的影片，以鼓勵訪客將更多時間花在您的媒體網站上。<P>**注意**：您也可以在&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL 自動分配]**、**[!UICONTROL 自動鎖定目標]**&#x200B;和&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動中包含建議。 如需詳細資訊，請參閱 [推薦作為產品建議](/help/main/c-recommendations/recommendations-as-an-offer.md)。 若要使用此功能，您必須具備 [Target Premium 授權](/help/main/c-intro/intro.md#premium)。 |

## 將篩選器套用至活動清單 {#filters}

按一下清單頂端附近的&#x200B;**[!UICONTROL 顯示篩選器]**&#x200B;圖示（![顯示篩選器圖示](/help/main/assets/icons/Filter.svg)）以存取篩選器。

![](assets/activities-2.png)

功能表可讓您依下列屬性篩選活動：

| 屬性 | 詳細資料 |
| --- | --- |
| **[!UICONTROL 類型]** | 依[活動型別](#types)篩選。 |
| **[!UICONTROL 狀態]** | 依活動狀態篩選。 值為&#x200B;**[!UICONTROL Live]**、**[!UICONTROL Scheduled]**、**[!UICONTROL Inactive]**、**[!UICONTROL Ended]**&#x200B;和&#x200B;**[!UICONTROL Archived]**。 如需其定義，請參閱&#x200B;**[!UICONTROL 活動]**&#x200B;清單表格中的[狀態](#section_DE8E2DB30D534962A931EF8BB48240F5)。<P>請參閱此表格的附註，以取得已棄用的&#x200B;**[!UICONTROL 另存為草稿]**&#x200B;和&#x200B;**[!UICONTROL 正在同步]**&#x200B;狀態的詳細資訊。 |
| **[!UICONTROL 報告Source]** | 依報表來源篩選。<ul><li>[[!DNL Analytics]](/help/main/c-integrating-target-with-mac/a4t/a4t.md)：顯示使用&#x200B;**[!UICONTROL Analytics for Target]** (A4T)作為報表來源的活動。</li><li>[[!DNL Target]](/help/main/c-reports/reports.md)：顯示使用[!DNL Target]作為報表來源的活動。</li><li>[[!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)：顯示使用[!DNL Adobe Customer Analytics]作為報表來源的活動。</li></ul> |
| **[!UICONTROL 體驗撰寫器]** | 活動建立期間使用體驗撰寫器的篩選：<ul><li>[Visual](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)：顯示使用&#x200B;**[!UICONTROL Visual Experience Composer]** (VEC)建立的活動。</li><li>[表單式](/help/main/c-experiences/form-experience-composer.md)：顯示使用&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;建立的活動。</li></ul> |
| **[!UICONTROL 量度型別]** | 活動建立期間選擇[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md)的篩選器。<ul><li>**[!UICONTROL 轉換]**</li><li>**[!UICONTROL 收入]**</li><li>**[!UICONTROL 參與]**</li><li>**[!UICONTROL 使用Analytics度量]**</li></ul> |
| **[!UICONTROL 決策方法]** | 依每個活動中使用的決策方法篩選。<ul><li>[伺服器端](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/on-device-decisioning/overview.html?lang=zh-Hant)：顯示使用伺服器端決策的活動。</li><li>[使用者端](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/on-device-decisioning/on-device-decisioning.html)：顯示使用使用者端決策的活動。</li></ul> |
| **[!UICONTROL 活動Source]** | 依用來建立每個活動的活動來源篩選。<ul><li>[!DNL Adobe Target]</li><li>[[!DNL Adobe Target] API](https://experienceleague.adobe.com/docs/target-dev/developer/overview.html?lang=zh-Hant)</li><li>[[!DNL Adobe Target] MCP伺服器](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md)</li><li>[[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/docs/experience-platform.html?lang=zh-Hant)</li><li>[[!DNL Adobe Experience Manager]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=zh-Hant)</li><li>[[!DNL Adobe Mobile Services]](https://developer.adobe.com/client-sdks/home/)</li></ul> |
| **[!UICONTROL 屬性]** | 依建立活動所在的[屬性](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)篩選。 |


>[!NOTE]
>
>**更新UI中的活動狀態**：隨著使用者介面的最新更新，**[!UICONTROL 另存為草稿]**&#x200B;和&#x200B;**[!UICONTROL 同步]**&#x200B;狀態將不再可用。 這是因為所有活動建立和編輯現在都使用GraphQL層直接在後端[!DNL Target]傳遞系統中進行，以確保流程更簡化且更有效率。
>
>先前，活動會先儲存在[!DNL Target]前端中，然後同步至後端[!DNL Target]傳遞系統（需要這些中間狀態）。 由於情況已完全不同，這些狀態已遭移除。
>
>[!DNL Adobe]瞭解有些客戶對&#x200B;**[!UICONTROL 另存為草稿]**&#x200B;功能表示有興趣。 雖然我們很感謝您的意見反應，但目前不支援此功能。

## 執行快速動作 {#quick-actions}

按一下每個活動名稱旁的&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作功能表](/help/main/assets/icons/MoreVertical.svg)）以開啟功能表，讓您對活動執行快速動作。

![](assets/activities-3.png)

下列動作可供使用（視您的許可權和活動狀態而定）：

| 動作 | 說明 |
| --- | --- |
| **[!UICONTROL 編輯]** | 變更活動。 任何活動都可以編輯，包括透過[!DNL Adobe Target] API或[!DNL Adobe Target] MCP伺服器建立的活動。 在UI中編輯API建立的活動後，會將其視為UI已修改。 先前限制的動作（包括&#x200B;**[!UICONTROL 複製]**&#x200B;和&#x200B;**[!UICONTROL 刪除]**）變為可用，但取決於您的許可權和活動狀態。<P>如需各種活動編輯方式的詳細資訊，請參閱[編輯活動或另存為草稿](/help/main/c-activities/edit-activity.md)。 |
| **[!UICONTROL 停用]** | 停止已上線或排定的活動。 已停用的活動可以重新啟動或封存。<P>如果您停用或封存活動，之後又重新啟動活動，若訪客在停用或封存活動前便位於活動中，則重新啟動後會繼續隸屬該活動。 兩個事件之間所記錄的任何轉換量度都不會歸因於該活動。 |
| **[!UICONTROL 啟動]** | 啟動非使用中活動或準備好要啟動的活動。 |
| **[!UICONTROL 封存]** | 將活動傳送至封存。 依預設，已封存的活動不再出現在&#x200B;**[!UICONTROL 活動]**&#x200B;清單中。 變更&#x200B;**[!UICONTROL 活動]**&#x200B;清單的篩選器以包含已封存的活動以檢視它們。 您可以啟動已封存的活動以再次使用。<P>有關當您重新啟用封存的活動時，訪客和轉換量度會發生什麼情況，請參閱上方的&#x200B;**[!UICONTROL 停用]**。 |
| **[!UICONTROL 副本]** | 複製活動。 任何活動皆可複製。 複製活動會以相同名稱建立新活動，後面加上「的複本」。 例如，名稱為「瀏覽器產品建議」的測試會複製為「瀏覽器產品建議複本」。<P>可視化產品建議會隨活動一起複製。 您可以在複本中放心編輯產品建議，不會影響原始活動。 唯一的例外是「內容/資產」資料夾中儲存的產品建議和影像。 |
| **[!UICONTROL 刪除]** | 刪除草稿或活動。<P>**注意**：已刪除的活動無法復原。 除非您確定您不會再需要此活動，否則請使用&#x200B;**[!UICONTROL 封存]**&#x200B;動作。 之後，您可以視需要重新啟用活動。 |

## 考量事項 {#considerations}

請注意&#x200B;**[!UICONTROL 活動]**&#x200B;清單的下列詳細資料：

* **[!UICONTROL 已封存的]**&#x200B;和&#x200B;**[!UICONTROL 已結束的]**&#x200B;活動未出現在&#x200B;**[!UICONTROL 活動]**&#x200B;清單中。 若要檢視這些活動，請使用清單頂端的[篩選圖示](#filters) （ ![顯示篩選圖示](/help/main/assets/icons/Filter.svg) ）來篩選活動。
* 當原本於[!DNL Target Classic]中建立的活動停用或遭刪除時，該活動會從[!DNL Target Standard/Premium]中刪除。 原本於[!DNL Target Classic]中建立的已刪除活動未傳送至[!DNL Target Standard/Premium]中的&#x200B;**[!UICONTROL 封存]**&#x200B;資料夾。 封存資料夾功能僅適用於 [!DNL Target Standard/Premium]·￼·中建立的活動。
* **[!UICONTROL Automated Personalization]** (AP)、**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;以外的所有活動型別皆可讓您選擇使用[!DNL Target]或[!DNL Adobe Analytics]做為資料來源。 **[!UICONTROL Automated Personalization]**、**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]** *一律*&#x200B;使用[!DNL Target]資料。
* 活動可供許多通路使用:

  * Web 和行動版網站
  * 連上網際網路的螢幕和裝置，包括資訊站和 ATM。
  * 電子郵件和其他取得通路或夥伴網站
  * 行動應用程式
  * 任何其他可傳送標記內容的地方

## 限制 {#section_049D4684403A4E07B998067EB8E9BE56}

每個[!DNL Target]活動都有下列內容限制：

| 項目 | 限制 |
|--- |--- |
| 唯一的選取器 | &#x200B;300. 如果一個選取器在不同體驗中重複，則計算一次。 但如果在相同體驗中重複，則再算一次。 |
| 每個體驗中的產品建議 | 350 |
| 量度中的點擊追蹤選取器 | 50 |
| 量度中的 Mbox | 50 |
| 對象和位置 | 對象和位置(mbox)的組合數量不得超過50。 |

如果您超過任何這些上限，則無法儲存活動。

增加活動中的這些專案數，也會增加跨[!DNL Target]同步活動所需的時間長度。

如需&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)的其他限制，請參閱[視覺化體驗撰寫器限制](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md#section_F33C2EA27F2E417AA036BC199DD6C721)。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-activities.md}}

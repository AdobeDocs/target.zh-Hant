---
keywords: 歡迎套件;target 歡迎套件;介紹;簡介;開始
description: 以高層級方式檢視 Adobe Target。 了解可用的活動、頻道、實施、整合等。
title: 第 2 章：Target 總覽
feature: Overview
role: User
level: Beginner
exl-id: 19238d4c-b7e1-418d-96e5-c46a3769f7bf
TQID: 'https://experienceleague.adobe.com/nPXW07lMjkfeUeuElqoTVYd7-JG7N7uVVZ-m9cOKE8w'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f599e456-545c-47e5-8e50-b7dfe3579517
    internal-label: Governance and control
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: a94ced60-8199-4549-b453-ede2acb4101e
    internal-label: Hybrid implementation
  - id: b06652e6-189f-46a9-90c5-677f6d9cc699
    internal-label: Adobe Admin Console for Enterprise
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2464'
ht-degree: 17%
---

# 第 2 章：Target 總覽 {#welcome-kit-2}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;取得[!DNL Adobe Target]的高階概觀：其功能、管道、實作選項、活動元素、活動建立工具、治理功能和整合。

>[!ENDSHADEBOX]

本章提供[!DNL Adobe Target]的高層級概觀：其主要功能、可使用它的品牌接觸點、實作選項、重要的使用者介面功能和工作流程、治理功能，及其在整體[!DNL Adobe Experience Cloud]中的角色。

>[!NOTE]
>
>除非註明為 [!DNL Adobe Target Premium] 功能，否則本章中說明的項目可同時用於 [!DNL Adobe Target Premium] 和 [!DNL Adobe Target Standard]。 如需更多資訊，請參閱 [Target 簡介](/help/main/c-intro/intro.md)。

## 功能與活動

測試和個人化是[!DNL Target]在建立「活動」時提供的兩種廣泛功能型別。 術語「測試」有時可與「最佳化」互換使用，也可與「目標定位」互換使用「個人化」。

在測試活動中，數位體驗的一個變化會與一個或多個其他變化進行比較，以找出導致大多數訪客採取所需動作的變化。 [!DNL Target] 提供下列測試功能：A/B測試、多變數測試 (MVT) 和自動分配。

個人化活動提供為特定訪客群組或每位訪客量身打造的數位體驗。 [!DNL Target]提供下列個人化功能：體驗鎖定、自動鎖定目標、Automated Personalization 和推薦。

| 活動類型 | 詳細資料 |
|---|---|
| A/B 測試 | 比較網站或其他數位客戶接觸點上的兩種或更多種體驗或選件的變化，以檢視哪些變化在預先指定的測試期間最能改善關鍵業務措施。 A/B測試非常適合進行大型變更，例如新的網頁版面配置、不同的網站導覽方法，或對複製、影像和call-to-action按鈕等數位體驗的個別元素進行截然不同的處理方式。 [了解詳情](/help/main/c-activities/t-test-ab/test-ab.md)。 |
| 自動分配 | 從兩個或多個體驗中識別效能最佳的體驗，並自動重新分配更多流量給成功者以增加轉換，同時測試會繼續執行和學習。 使用由[!DNL Adobe AI]提供支援的人工智慧。 [了解詳情](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)。 |
| 自動鎖定目標 <br>(Premium) | 在[!DNL Target]中使用[!DNL Adobe AI]，根據個別客戶設定檔與具有類似設定檔之先前訪客的行為，決定並提供每位訪客最佳體驗。 自動鎖定目標可讓您大規模個人化。 [了解詳情](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。 |
| Automated Personalization <br>(Premium) | 使用由[!DNL Adobe AI]支援的進階機器學習演演算法和自動化功能，檢閱選件中影像、複製和其他元素的不同組合，並根據能最好地達成商業目標者（例如每位訪客的轉換或收入增加），為每位訪客提供最佳組合。 [了解詳情](/help/main/c-activities/t-automated-personalization/automated-personalization.md)。 |
| 體驗鎖定 (XT) | 根據一組使用者定義的規則和條件為特定對象傳送內容。 **[!UICONTROL 體驗鎖定目標]**&#x200B;對於鎖定特定體驗或內容給特定對象非常有用，因為已知對象是有價值的，而且清楚知道哪些體驗會與之產生共鳴。 [了解詳情](/help/main/c-activities/t-experience-target/experience-target.md)。 |
| 多變數測試 (MVT) | 比較頁面或數位體驗上元素變數的所有可能組合，例如3個不同的背景影像、2個副本變數和2個不同的按鈕顏色。 MVT會決定哪些組合對特定對象具有最佳效能，以及哪些元素對結果的影響最大。 [了解詳情](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)。 |
| 推薦<br>(Premium) | 使用[!DNL Adobe AI]根據客戶先前的活動和其他客戶的活動，自動建議可能吸引客戶的產品或內容。 [了解詳情](/help/main/c-recommendations/recommendations.md)。 |

如需更深入地瞭解使用每個功能的時機和方式，請參閱 [Target 活動類型](/help/main/c-activities/target-activities-guide.md)。

## 頻道

[!DNL Target]可以在傳統數位接觸點（例如網站、行動網站和行動應用程式）以及接觸點（例如資訊站、電子郵件、IoT裝置、遊戲主機和Alexa和Cortana等語音助理）上測試並個人化數位體驗。 許多公司都是從他們的網站開始。 然而，最近的研究顯示，有更多人從行動裝置瀏覽品牌，因此最佳化行動裝置頻道現在至關重要。 理想情況下，訪客的體驗會連結至所有接觸點，以提供順暢、一致的體驗。

| 頻道 | 詳細資料 |
|---|---|
| 網站 | [!DNL Target]可以在多頁面、單次頁面應用程式(SPA)和行動網站的頁面上執行A/B測試、Multivariate Testing、體驗鎖定目標、自動分配、自動鎖定目標、Automated Personalization和Recommendations活動，以改善訪客和客戶參與度、提高轉化率，並增加收入。 |
| 行動網頁 | [!DNL Target]可以在行動網站頁面上執行與在網站上相同的所有活動型別，以類似方式改善訪客和客戶參與度、提高轉換率，並增加收入。 |
| 行動應用程式 | [!DNL Target]可以根據使用者行為和行動內容來測試及個人化行動應用程式體驗。 它透過反複測試、體驗鎖定和AI支援的個人化，提供能提高參與度及轉化率的互動。 在行動應用程式上使用[!DNL Target]需要Adobe Mobile Services SDK。 |
| 物聯網/隨處 | [!DNL Target]提供伺服器端實作，因此傳統網站、行動網站和行動應用程式上使用的相同測試和個人化功能可用於電子郵件中，以及缺乏瀏覽器或不使用JavaScript程式碼的接觸點上，例如測試和個人化資訊站、機上盒、遊戲主機、語音助理和其他非傳統接觸點。 |

## 實施

[!DNL Target]可以在許多不同的數位接觸點上進行測試和個人化，包括傳統的網頁和行動接觸點，以及缺乏瀏覽器或不使用JavaScript程式碼的接觸點。 在某些情況下，內部或外部原則需要額外的控制與安全性層級，並且某些程式基於效能原因需要在後端伺服器上執行。 為了滿足這些不同的用途，[!DNL Target]可以不同的方式實作：使用者端、伺服器端或兩者的組合。

### 用戶端

在使用者端實作中，[!DNL Target]會將與活動相關聯的體驗直接提供給使用者端瀏覽器。 瀏覽器會決定要顯示哪個體驗，然後顯示其內容。 體驗可以使用WYSIWYG編輯器、**[!UICONTROL 視覺化體驗撰寫器]** (VEC)或非視覺化介面&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;來建立。 [了解詳情](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=zh-Hant){target=_blank}。

### 伺服器端

在伺服器端實作中，使用者端裝置會透過伺服器請求體驗，伺服器會將該請求傳送給[!DNL Target]，[!DNL Target]會將回應傳送回伺服器，而伺服器會決定要將哪個體驗傳送給使用者端裝置，以供其呈現。 體驗不需要顯示在瀏覽器中。 它可以透過語音助理或某些其他非視覺體驗或非瀏覽器型裝置，顯示在電子郵件或資訊站中。 因為伺服器位於使用者端與[!DNL Target]之間，所以當需要更多控制和安全性或需要在伺服器上執行複雜的後端程式時，這種型別的實作也是非常理想的選擇。 [了解詳情](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=zh-Hant){target=_blank}。

### 混合實施

在混合實作中，會選擇最適合特定使用案例的方法。 例如，使用者端實作可以A/B測試首頁上英雄橫幅中的選件，而伺服器端實作會決定要在使用者端瀏覽器上顯示的內部搜尋結果、要在智慧型儀表板上顯示的體驗，或要透過語音助理傳送的語音回應。

## 活動元素

在[!DNL Target]中，可以建立個人化活動、最佳化活動或最佳化個人化方法的活動。 每個活動都有關鍵元素：正在測試或個人化的體驗或選件、接受體驗的對象或個人、測量活動影響的量度，以及以視覺顯示該影響的報告。

| 元素類型 | 詳細資料 |
|---|---|
| 體驗 | 選件、影像、文字、按鈕、影片或將這些元素加以組合，放在頁面、整個網頁或一組頁面上，可能會形成購買funnel或一些其他的頁面邏輯順序。 也可以是語音助理的回應、客戶服務指令碼，或甚至是飲料機的個人化口味。 體驗已在[!DNL Target]個活動中測試或個人化。 [了解詳情](/help/main/c-experiences/experiences.md)。 |
| 產品建議 | 可能包含影像、文字、HTML、連結、視訊、行動號召按鈕、語音助理回應或任何其他類型內容的內容區塊。 一項優惠可能是折扣、免運費等。 選件可顯示在網頁上，但也可以在任何客戶接觸點（例如語音助理或遊戲主機）上體驗。 測試選件時，會將其成功與其他選件或無選件進行比較來衡量。 [了解詳情](/help/main/c-experiences/c-manage-content/manage-content.md)。 |
| 客群 | 具有相同特性的一組人員，例如新訪客、回頭客或來自中西部的回頭客。 對象功能可將不同的內容和體驗鎖定在特定對象，利用在正確時間向正確的人員顯示正確的訊息來最佳化數位行銷。 如果驗明訪客屬於目標客群，[!DNL Target] 會根據活動建立期間所定義的條件，決定要顯示的體驗。 [了解詳情](/help/main/c-target/target.md)。 |
| 成功量度 | 決定[!DNL Target]活動中指定體驗或選件成功程度的關鍵業務測量。 例如，成功量度可顯示新選件是否會增加每位訪客帶來的收入，或提示訪客將專案新增至購物車。 成功量度可用於探索關於註冊、訂購或購買漏斗的問題，以及用於探索關於訪客或客戶參與度的問題。 [了解詳情](/help/main/c-activities/r-success-metrics/success-metrics.md)。 |
| 報告 | 有關活動進度和結果的資訊，可支援根據資料進行的決策。 報表資料可協助您決定要在何時終止測試、顯示哪個體驗或選件是獲勝者，以及提供判斷後續動作所需的前瞻分析或經驗談。 [了解詳情](/help/main/c-reports/reports.md)。 |

## 活動建立工具

[!DNL Target]提供三種主要方式來設定測試和個人化活動： **[!UICONTROL 視覺化體驗撰寫器]** (VEC)、**[!UICONTROL 表單式體驗撰寫器]**&#x200B;以及&#x200B;**[!UICONTROL 單頁應用程式(SPA)視覺化體驗撰寫器]**。 所有這些都透過三個步驟引導您完成活動設定程式：定義體驗、選取或定義對象，以及選取測量活動結果的主要和次要成功量度。

| 工具 | 詳細資料 |
|---|---|
| **[!UICONTROL 視覺化體驗撰寫器]** (VEC) | WYSIWYG使用者介面，用於建立和測試網站內容中的個人化體驗和選件。 [!DNL Target]活動的體驗和選件是透過拖放、交換及修改網頁（或選件）或行動網頁的版面與內容所建立。 [了解詳情](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)。 |
| **[!UICONTROL 表單式體驗撰寫器]** | 非視覺化體驗和選件建立介面，適合在視覺化體驗撰寫器無法使用或不實用的情況下，用於建立A/B測試、體驗鎖定目標、Automated Personalization和Recommendations活動的體驗。 例如，表單式撰寫器可建立體驗和選件，以用於電子郵件、資訊站和語音助理中的傳送。 [了解詳情](/help/main/c-experiences/form-experience-composer.md)。 |
| **[!UICONTROL 單頁應用程式(SPA)視覺化體驗撰寫器]** | 適用於SPA的VEC能讓行銷人員在SPA上，自己動手建立測試並個人化內容，無需持續開發的相依性。 它可用來在熱門架構（React和Angular）上建立A/B測試和體驗鎖定目標(XT)活動。 [了解詳情](/help/main/c-experiences/spa-visual-experience-composer.md)。 |

## 治理與控制

[!DNL Target]有一個管理主控台，可向適當的人員提供適當的角色和相關級別的存取和許可權。 針對&#x200B;**[!UICONTROL Target Premium]**&#x200B;使用者，**[!UICONTROL 企業許可權]**&#x200B;提供更詳細的控管和控制功能。

| 工具 | 詳細資料 |
|---|---|
| **[!UICONTROL Adobe Admin Console for Enterprise]** | 新增使用者至Adobe Target並從Adobe Admin Console指派許可權。 [了解詳情](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)。 |
| **[!UICONTROL 企業許可權]**<br>(Premium) | 正式管理[!DNL Target]之企業範圍使用者存取許可權的方法。 使用者新增至[!DNL Target]，許可權會根據角色指派，而工作區會根據不同的部門、全域位置、管道和其他邏輯群組為團隊建立。 可以為使用者指派觀察者、編輯者、發佈者或核准者的角色。 [了解詳情](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。 |

## 整合

[!DNL Target] 可與許多第一方、第二方和第三方系統整合。 這些整合可讓您存取這些系統中的訪客和客戶資料，以便用於建立對象以進行測試和個人化。 作為 [!DNL Adobe Experience Cloud] 的一部分，[!DNL Target] 與 [!DNL Experience Cloud] 解決方案及其核心服務緊密整合。

| 整合 | 詳細資料 |
|---|---|
| Adobe Experience Cloud | [!DNL Target] 與其他 [!DNL Adobe Experience Cloud] 解決方案一起提供嵌入式功能，可大規模個人化體驗。 [!DNL Target]可搭配[Adobe Analytics](/help/main/c-integrating-target-with-mac/a4t/a4t.md)、[Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md)、[Adobe Campaign](/help/main/c-integrating-target-with-mac/campaign-and-target.md)、[Adobe Audience Manager](/help/main/c-integrating-target-with-mac/audience-manager-target-integration.md) (AAM)和[Adobe Experience Manager](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) (AEM)使用。 |
| Target APIs (Premium) | [!DNL Target]提供超過40個API，可將[!DNL Adobe Target]與第一方、第二方和第三方系統整合。 [了解詳情](/help/main/api/api-overview.md)。 |

## 請記住

在移至[第3章：開發您的測試和個人化概念](/help/main/c-intro/target-welcome-kit-3.md)之前，以下想法值得考慮。

### 最佳化的最佳作法

* **好策略：**&#x200B;已定義目標與假設並對齊。 例如，為了增加貸款申請書的提交量，假設減少申請表中的欄位數量可以做到這一點。
* **嚴謹的方法：**&#x200B;測試從正確的地方開始。 例如，位置需要足夠的流量，且必須影響對業務重要的量度。
* **適當的設定：**&#x200B;活動設定為達成目標。 例如，若要提高貸款申請提交量，鎖定對貸款感興趣的人，並測量「提交」按鈕的點選量。
* **深入分析：**&#x200B;測試活動已執行到完成，且結果已瞭解。 執行活動，直到達到95%到99%之間的統計信賴度。 記錄成功體驗獲得成功的原因，並將此學習套用至其他地方。
* **反複測試：**&#x200B;每個活動都是以先前活動的學習為基礎。 如果找到成功策略，請嘗試改進或進行可搭配使用的變更，以進一步改善成功量度。

### 意見可能會對結果產生負面影響

* 最高薪人士的意見(HIPPO)、態度和偏見等意見，可能會對效能產生負面影響。 例如，CEO 想要縮小搜尋方塊的大小，以便讓每個頁面有更多空間。 測試會顯示它是否減少搜尋次數。
* 根據意見採取行動聽起來像這樣：「我不喜歡測試的外觀。」 「客戶根本不喜歡這種體驗。」 雖然直覺很有用，但A/B測試已經一再證明，直覺並不總是正確的。
* 最佳化的心態聽起來像這樣：「我很高興看到哪種體驗會成功。」 「我們有足夠的選項可供測試嗎？」

### 假設也可能對結果產生負面影響

* 羊群心理（「我們的競爭對手就是這麼做的」）等假設可能會對有效性產生負面影響。 例如，所有競爭者都使用帶有旋轉影像的主圖橫幅，因此我們也應該使用。
* 假設某些專案正常或不正常運作，或假設某些專案不需要測試，則效果相同。 例如，依預設，飯店房間總是從最高價到最低價列出。
* 根據假設採取行動聽起來像這樣：「我們不需要測試，我們已經檢查分析。」 故事可能比分析揭示的更多。
* 最佳化思維方式聽起來像這樣：「我們測試所有內容。」

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-2.md}}

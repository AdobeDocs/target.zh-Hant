---
keywords: Target Standard;推薦;Target Premium;Automated Personalization;自動鎖定目標;自動鎖定目標;權限;什麼是adobe target;
description: 了解 Adobe [!DNL Target] Standard 和 Adobe [!DNL Target] Premium 的基本概念。[!DNL Target] Premium 包含標準產品中不提供的進階功能。
landing-page-description: 實現個人化的客戶體驗，協助您在網站和行動網站、應用程式、社交媒體和其他數位頻道上獲得最大收入。
short-description: 實現個人化的客戶體驗，協助您在網站和行動網站、應用程式、社交媒體和其他數位頻道上獲得最大收入。
title: 什麼是 Target？
feature: Overview
role: User, Leader
level: Beginner
exl-id: 0e729c71-618b-4ab8-93a3-d37e73ec2740
TQID: 'https://experienceleague.adobe.com/Mr8fwY1FNfJShSezC50YX1QeBagmuovUySsQUO8jPqo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1635'
ht-degree: 47%
---
# [!DNL Target]簡介 {#intro-target}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Adobe Target]是什麼，[!DNL Target Standard]和[!DNL Target Premium]有何差異，以及何處可以找到歡迎套件和訓練資源。

>[!ENDSHADEBOX]


>[!CONTEXTUALHELP]
>id="target_sample_size_ab_daily_traffic"
>title="每日流量"
>abstract="每天有多少使用者進入您的實驗。 如果您不知道自己的每日流量，請選擇上方的「流量大小」，計算器將根據您的其他輸入進行計算。"

>[!CONTEXTUALHELP]
>id="target_sample_size_setup"
>title="設定測試"
>abstract="這些欄位會定義您的 A/B 測試、您預期看到的內容，以及您對結果所需的信賴度。 與您上方所選內容繫結的欄位將會自動計算。 其餘欄位請填入您預期的值。"

>[!CONTEXTUALHELP]
>id="target_sample_size_number_experiences"
>title="體驗數量"
>abstract="實驗中變體的數量，包括控制組。 A/B 測試包含 2 個組。 五個變體加上一個控制組，共 6 組。 組數越多，維持統計檢定力所需的流量就越大。"

>[!CONTEXTUALHELP]
>id="target_sample_size_duration"
>title="A/B 測試持續時間"
>abstract="您的實驗將執行多少天。 較長的持續時間可使實驗有更多的時間來收集資料，讓您能可靠地檢測較小的效應。 較短的持續時間需要較大的效應或較多的每日流量，才能獲得可靠的結果。"

>[!CONTEXTUALHELP]
>id="target_sample_size_minimum_detectable_effect"
>title="最小可檢測效應"
>abstract="值得檢測的最小改進，即您會採取行動的量度的最小變化量。 這是提升度的大小 (以百分點為單位)，而非相對於基準線的百分比變化。 例如，如果您的基準線是 5%，而提升 1 個百分點很重要，請輸入 1。"

>[!CONTEXTUALHELP]
>id="target_sample_size_expected_improvement"
>title="預期的改進"
>abstract="您預期實驗將產生的改進。"

>[!CONTEXTUALHELP]
>id="target_sample_size_variance"
>title="變異數"
>abstract="您的量度值的分佈方式 (而非其平均值)。 點按率之類的量度 (大多為 0 和 1) 具有低變異數，而每位使用者的收入之類的量度 (少數高支出者，眾多低支出者) 則可能具有較高的變異數。 如果您不確定，請保留預設值 1。"

>[!CONTEXTUALHELP]
>id="target_sample_size_confidence_level"
>title="信賴水準"
>abstract="在將某個結果判定為真實結果之前，您需要多大的自信才能確定其非隨機巧合，這就是統計顯著性的臨界值。 95% 信賴水準表示最多有 5% 的機率是誤判。 較高的值可降低誤判率，但需要較多的資料。"

>[!CONTEXTUALHELP]
>id="target_sample_size_statistical_power"
>title="統計檢定力"
>abstract="檢測到效應的機率 (如果效應確實存在)，即實驗的靈敏度。 80% 的檢定力意味著有 80% 的機率可以檢測到真實效應。 較高的檢定力可降低誤判率，但需要較多的流量或較長的執行時間。"

>[!CONTEXTUALHELP]
>id="target_sample_size_traffic_mode"
>title="流量模式"
>abstract="使用者如何進入您的實驗。 持續：使用者在實驗期間每天進入。 流量會在結果產生時自動轉向績效較佳的變體。"

>[!CONTEXTUALHELP]
>id="target_sample_size_metric_type"
>title="量度類型"
>abstract="您在衡量的量度類型。 百分比：請將此用於點按或轉換等二進位結果，其中每位使用者要麼有執行動作，要麼沒有執行動作。 數字：請將此用於收入或頁面檢視數等量度，其中的值可能會因使用者而有很大的變化。"

>[!CONTEXTUALHELP]
>id="target_sample_size_auto_daily_traffic"
>title="每日流量"
>abstract="每天有多少使用者進入您的實驗。 用於執行多天的持續實驗，流量會在結果產生時自動轉向績效較佳的變體。"

>[!CONTEXTUALHELP]
>id="target_sample_size_baseline_metric_rate"
>title="基準線量度比率"
>abstract="您在實驗開始前的目前績效，即控制組平均值。 始終為必要項。 對於百分比量度，請輸入百分比：如果 5% 的訪客點按「今日購買」，請輸入 5。 對於計數量度，請輸入原始十進位值。"


[!DNL Adobe Target] （屬於[!DNL Adobe Experience Cloud]的一部分）提供跨網站、行動網站、應用程式、社群媒體和其他數位頻道個人化客戶體驗的工具。 [!DNL Target]有助於最大化收入，並且可以授權為[!DNL Target Standard]或[!DNL Target Premium]。

下圖摘要說明兩個授權的功能：

![Adobe Target概觀： Target Standard和Target Premium的功能](/help/main/c-intro/assets/target-overview.png)

## [!UICONTROL Target Standard] {#section_ACD5EFF17AAB4E979CBEFA0145CCD905}

[!DNL Target Standard]是[!DNL Adobe Target]的前端。 它可讓您以視覺化方式建立和管理A/B測試及規則型鎖定目標活動。 [!DNL Target]支援在[**[!UICONTROL 視覺化體驗撰寫器]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC)工作流程內外插入自訂程式碼。 [!DNL Target Standard]為您的數位財產提供簡化的實作策略，在管理您網站與[!DNL Target]之間所有通訊的每個頁面上加上一行程式碼。

業界最佳實務已整合至[!DNL Target Standard]，因此適合新手和有經驗的使用者。 您可以使用[!DNL Adobe Experience Cloud]來共用資料與結果，以及與團隊成員共同作業。

## [!DNL Target Premium] {#premium}

[!BADGE 進階版]{type=Positive}

[!DNL Target Premium]是進階產品，需要授權才能將進階功能加入[!DNL Target Standard]。 [!DNL Target]指南中的所有[!DNL Target Premium]篇文章都會在每個頁面頂端或受影響文字附近的內嵌包含&#x200B;**[!UICONTROL Premium]**&#x200B;徽章。 **[!UICONTROL Premium]**&#x200B;徽章可點按並連結至此區段。

[!DNL Target Premium]包含下列功能：

| 功能 | 詳細資料 |
|--- |--- |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) (AP) | 使用進階的機器學習演演算法來提供個人化體驗，並改善數位互動的轉換率。 AP會記錄訪客活動並建置設定檔，以將內容鎖定在類似的訪客上。 它會追蹤個人和母體對內容的回應，並使用模型來根據訪客的所有已知資訊自動鎖定每個訪客。 AP是完全自動化的，並以最少的人工分析持續學習。 它會建立模型，判斷訪客可能對哪些產品感興趣，並收集資訊並儲存在訪客設定檔中。 多種演演算法可確保為您的系統提供最佳模型。 |
| [**[!UICONTROL 自動鎖定目標]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 使用進階機器學習來識別高效能、行銷人員定義的體驗。 接著，它會根據個別客戶設定檔與具有類似設定檔之先前訪客的行為，提供每位訪客量身打造的最佳體驗。 **[!UICONTROL 自動鎖定目標]**&#x200B;有助於個人化內容並推動轉換。 |
| [**[!UICONTROL 推薦]**](/help/main/c-recommendations/recommendations.md) | 根據先前的使用者行為，自動顯示可能使客戶感興趣之產品或內容的活動。 **[!UICONTROL Recommendations]**&#x200B;可協助引導客戶至他們可能不知道的相關專案。 請參閱[建議範例](#recommendations-examples)。 |
| [**[!UICONTROL Recommendations作為選件]**](/help/main/c-recommendations/recommendations-as-an-offer.md) | 可讓您在&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL 自動分配]**、**[!UICONTROL 自動鎖定目標]**&#x200B;和&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動中包含建議。 請參閱[以產品建議方式使用推薦](#recommendations-as-an-offer)。 |
| [**[!UICONTROL 企業使用者權限]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) | 可讓您建立不同的專案，並為每個專案指派不同的許可權給單一使用者。 請參閱[企業使用者許可權](#enterprise-user-permissions)。 |

### Recommendations範例 {#recommendations-examples}

建議會根據客戶在網站上的活動，決定如何向客戶建議產品。 下表顯示範例：

| 目標 | 建議 |
|--- |--- |
| 鼓勵購買背包的使用者考慮購買登山鞋和登山杖。 | 使用「購買了此項目、也購買了其他項目的使用者」條件，建立顯示經常一起購買項目的建議。 |
| 透過建議類似於訪客目前觀看內容的視訊內容，增加訪客在您媒體網站上逗留的時間。 | 使用「瀏覽過此項目、也瀏覽了其他項目的使用者」條件，建立建議其他影片的建議。 |
| 建議檢視了關於在您的銀行存款計劃的客戶也閱讀關於 IRA 帳戶的資訊。 | 使用「檢視過此專案的人也購買」條件，建立可顯示訪客在檢視一項產品後購買的其他產品的建議，而不顯示建議中的第一個產品。 |

### 推薦作為產品建議 {#recommendations-as-an-offer}

[**[!UICONTROL Recommendations作為選件]**](/help/main/c-recommendations/recommendations-as-an-offer.md)可讓您在&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL 自動分配]**、**[!UICONTROL 自動鎖定目標]**&#x200B;和&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)活動中包含建議。 它提供下列功能：

* 在同一個活動內測試及鎖定建議與非建議內容。
* 嘗試在頁面上放置建議，包括多個建議的順序。
* 使用&#x200B;**[!UICONTROL 自動分配]**，自動將流量推送到績效最佳的建議體驗。
* 使用&#x200B;**[!UICONTROL 自動鎖定目標]**，根據個別設定檔，以動態方式為訪客指派自訂建議體驗。

### 企業使用者權限 {#enterprise-user-permissions}

[**[!UICONTROL 企業使用者許可權]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions)可讓您建立不同的專案（在[!DNL Adobe Admin Console for Enterprise]中稱為「產品設定檔」）。 您可以將不同的許可權指派給單一使用者，以定義該使用者對每個專案的存取許可權。

這些專案可與報告套裝在[!DNL Adobe Analytics]中的運作方式比較。 每個專案可以有特定的使用者具有適用一組屬性的特定角色。 因此，您可以限制使用者的檢視、編輯、核准和發佈存取權。 您可以根據地區、環境（開發／舞台/prod）、頻道或其他自訂准則來限制使用者。

## Beta功能 {#beta}

[!BADGE Beta]{type=Informative}

[!DNL Adobe Target]團隊經常為特定客戶啟用新功能，以進行測試和提供意見回饋。 在測試期間完成後，這些功能會在未來[!DNL Target Standard/Premium]版本中針對所有客戶啟用，並在發行說明中宣佈。

說明Beta功能的[!DNL Target]指南中的文章會在每個頁面的頂端或受影響文字附近的內嵌包含Beta標誌。 Beta徽章可點按，並包含本區段的連結。

## 推薦經典版 {#section_9554068100054D2DBDB298CBE5A0E413}

>[!IMPORTANT]
>
>[!DNL Recommendations Classic] 是舊版產品，不再授權給新客戶。 為獲得最佳的[!DNL Recommendations]體驗，請升級至[!DNL Adobe Target Premium]中可用的[!DNL Recommendations]活動，如[Target Premium](#premium)區段所述。

[!DNL Recommendations Classic]會根據網站上先前的使用者行為，自動顯示可能使客戶感興趣的產品或內容。 Recommendations有助於將客戶導向他們原本可能不知道的專案，提升網站產生的銷售額。

如需詳細資訊，請參閱[推薦經典版說明文件](/help/main/assets/adobe-recommendations-classic.pdf)。

## Experience League： Adobe [!DNL Target]歡迎套件 {#kit}

使用歡迎套件在[!DNL Adobe Target]上建立最佳化和個人化方案。 此歡迎套件包含重要資訊、工具和資源，可協助您準備並啟動您的第一個[!DNL Target]活動，以及短期快速贏取和長期最佳化策略的想法。

[Adobe Target歡迎套件](/help/main/c-intro/target-welcome-kit.md)

## 訓練影片：活動型別(9:03) ![Overview badge](/help/main/assets/overview.png)

下列影片說明 [!DNL Target Standard/Premium] 中可用的活動類型，以及 [!DNL Target] 的三步驟引導式工作流程如何協助您達成網站目標。 觀看影片後，您可以：

* 說明[!DNL Adobe Target]中包含的活動型別。
* Select是實現目標的適當活動型別。
* 說明適用於所有活動型別的三步驟引導式工作流程。

>[!VIDEO](https://video.tv.adobe.com/v/17386)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-intro.md}}

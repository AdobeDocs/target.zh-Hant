---
keywords: 鎖定目標;AP 報告;自動個人化報告;自動鎖定目標;自動鎖定目標報告;個人化;洞察;自動化區段;faq;常見問題集;重要屬性
description: 瞭解如何針對Automated Personalization (AP)和自動鎖定目標(AT)活動使用專用報表 — 自動化區段和重要屬性。
title: 如何使用Personalization前瞻分析報表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 19%
---

# 開始使用[!UICONTROL Personalization Insights]報告 {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報表顯示什麼、何時可用、如何存取這些報表，以及如何解譯它們顯示的屬性。

>[!ENDSHADEBOX]

**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]** (AT)活動的使用者可以使用兩個專用報表： [**[!UICONTROL 自動化區段&#x200B;]**&#x200B;報表](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)和[**[!UICONTROL 重要屬性]**&#x200B;報表](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。 它們一起提供有關您的AP和AT活動背後的[!DNL Target]個人化模型如何個人化訪客流量的更多資訊。 [隨機森林演演算法](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)是這些模型的基礎。

提供兩種&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報告：

| 報表 | 詳細資料 |
|--- |--- |
| **[!UICONTROL 自動化區段]** | 不同的訪客對您的AP或AT活動中的選件和體驗有不同的反應。 此報表顯示[!DNL Target]個人化模型定義的不同自動化區段如何回應活動中的選件和體驗。 |
| **[!UICONTROL 重要屬性]** | 在不同的活動中，不同屬性對於模型決定個人化的方式或多或少都有不同的重要性。 此報表顯示影響模型及其相對重要性的常見屬性。 |

報表說明[!DNL Target]個人化模型如何決定傳送哪個訪客到哪個內容片段。 因此，它們僅反映AP或AT活動提供之所有流量的子區段：使用個人化模型的流量。 這些報表不會將整體成功案例模型提供的控制流量或流量納入考量。

## 考量事項

使用&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報表時，請考量下列事項：

* AP和AT活動是[[!DNL Target Premium] 解決方案](/help/main/c-intro/intro.md#premium)的一部分。 若沒有 [!DNL Target Standard] 授權，[!DNL Target Premium] 便未隨附這些解決方案。

* **[!UICONTROL Personalization Insights]**&#x200B;報表僅適用於AP和AT活動，其設定如下：

  * [!DNL Target]報告> **[!UICONTROL 轉換]**

    例如：

    ![目標報告>轉換](/help/main/c-reports/assets/conversion.png)

  * [!DNL Analytics]報告> [!DNL Conversion]

    例如：

    ![Analytic Reporting >轉換](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * [!DNL Analytics]報告> **[!UICONTROL 使用Analytics量度]** > **[!UICONTROL 最大化造訪轉換率]**

    例如：

    ![使用Analytics量度>最大化造訪轉換率](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* 也不支援最佳化目標在活動上線後已從收入變更為轉換的活動。

* **[!UICONTROL Personalization Insights]**&#x200B;報告只有在從&#x200B;**[!UICONTROL 報告量度]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL 主要目標]**&#x200B;時才可用。

* **只有[預設環境](/help/main/administrating-target/hosts.md)才支援Personalization Insights**&#x200B;報告。

* **[!UICONTROL Personalization Insights]**&#x200B;報告只會針對處於&#x200B;**[!UICONTROL 即時]**&#x200B;狀態且已啟用且接收流量至少15天的活動產生。

## 存取報告 {#access-the-reports}

在活動啟動15天後，可以從活動的&#x200B;**[!UICONTROL 報告]**&#x200B;索引標籤取得這兩個報告。

1. 按一下&#x200B;**[!UICONTROL 活動]**，然後從清單中按一下所需的[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)或[自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)活動。

   若要篩選一長串活動，請參閱[顯示報表](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。

1. 按一下&#x200B;**[!UICONTROL 「報表」]**。

   ![目標報告>轉換](/help/main/c-reports/assets/personalize_report.png)

1. 顯示[Automated Personalization摘要](/help/main/c-reports/personalization-reports/reports-ap.md)或[自動鎖定目標摘要](/help/main/c-reports/personalization-reports/auto-target-summary-report.md)報告，其中會提供關於活動效能的資訊，並以第一個畫面圖示表示。 另外兩個圖示代表兩個&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報告： **[!UICONTROL 自動化區段]** （ ![自動化區段報告](/help/main/assets/icons/AutomatedSegment.svg) ）和&#x200B;**[!UICONTROL 重要屬性]** （ ![重要屬性圖示](/help/main/assets/icons/ViewList.svg) ）。 **[!UICONTROL 自動鎖定目標]**&#x200B;有一個額外的圖形圖示，用於&#x200B;**[!UICONTROL 摘要]**&#x200B;報告的圖形檢視。

   >[!IMPORTANT]
   >
   >**[!UICONTROL Personalization Insights]**&#x200B;報表要等到您啟動活動至少15天後才能使用。 在此初始期間，您無法存取報表或按一下其圖示。 15天過後，假設您的活動中有足夠的個人化流量，即可使用這些報表。

   ![目標報告>轉換](/help/main/c-reports/assets/personalize_report_2.png)

1. 啟動活動15天後，按一下您要檢視之報表的圖示。

1. 選取所需的日期範圍。

   不同於&#x200B;**[!UICONTROL 摘要]**&#x200B;報表（績效報表），**[!UICONTROL Personalization Insights]**&#x200B;僅適用於固定日期範圍，您可以從&#x200B;**[!UICONTROL 預設日期範圍]**&#x200B;下拉式清單中存取該範圍。 這些固定日期範圍允許&#x200B;**[!UICONTROL 「個人化前瞻分析」]**&#x200B;使用足夠大的資料範圍來降低您從短期模式的活動中掌握情況的可能性。

   您可以為日期範圍選擇兩個設定： **結束日期**&#x200B;和&#x200B;**期間**。 **開始**&#x200B;日期會變成灰色，因為它會根據您對結束日期和持續時間的選擇自動變更。

1. 檢閱報表資料。

1. （選擇性）按一下「**[!UICONTROL 下載]**」（「![下載」圖示](/help/main/assets/icons/Download.svg)）圖示以[下載CSV格式的報告](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar)，以便在Excel和其他工具中進行分析。

   UI中的報表包含選定資訊，而CSV下載包含其他詳細資訊。 各報告的詳細資訊將於其各自頁面上說明。

## 解譯[!UICONTROL Personalization Insights]中的屬性 {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

您的AP或AT模型會使用&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報表中顯示的兩種屬性型別：

* Target自動收集的&#x200B;**屬性：** [!DNL Target]使用基底資料集，在&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;中反映的AP和AT活動中建置其個人化演演算法。 請參閱[Target Personalization演演算法的資料收集](/help/main/c-activities/t-automated-personalization/ap-data.md)，以瞭解資料型別、範例屬性及其&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;命名慣例。 雖然考量到這些屬性，但個別活動的模型可能不會在最終模型中使用所有屬性。
* **傳遞至Target的屬性：**&#x200B;請參閱[上傳Target Personalization演演算法的資料](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)。

[!DNL Target]提供許多方法來傳遞其他資料，以擴充在AP和AT活動中建置其個人化演演算法時所用的基本資料集：

| 資料類型 | 說明 | 資料類型命名慣例 |
|--- |--- |--- |
| 設定檔屬性，包括設定檔指令碼、設定檔更新 API，以及頁面設定檔屬性 | 您決定包括在[!DNL Target]使用者設定檔中的任何資訊。<br>此資訊可能來自設定檔指令碼、使用設定檔更新 API 上傳的資訊，或字首為 &quot;profile&quot; 的 mbox 內部設定檔參數。 | `Custom - Profile - [parameter name]` |
| 頁面引數（又稱為「mbox引數」） | 直接透過頁面代碼傳遞的名稱/值對，這些頁面代碼未儲存在訪客的設定檔中，以供未來使用。 | `Custom - Mbox Parameter - [parameter name]` |
| 客戶屬性 | 客戶屬性可讓您透過 FTP 將訪客設定檔資料上傳至 Experience Cloud。 上傳後，您可以在[!DNL Adobe Analytics]和[!DNL Adobe Target]中使用資料。 | `Custom - Customer Attributes - [parameter name]` |
| 共用對象（[!DNL Adobe Audience Manager]或[!DNL Adobe Analytics]） | 透過[!DNL Adobe Audience Manager]或[!DNL Adobe Analytics]建立並與[!DNL Target]共用的對象。 | `Custom - Experience Cloud Segment - [segment name]` |
| 共用對象([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | 透過[!DNL Adobe Experience Platform]/[!DNL Real-time CDP]建立並透過目的地與[!DNL Target]共用的對象。 | `Custom - Adobe Experience Platform Segment - [segment name]` |
| 共用屬性([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | 透過[!DNL Adobe Experience Platform]/[!DNL Real-time CDP]建立並透過目的地與[!DNL Target]共用的屬性。 此功能目前在Beta中。 | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| 活動內報表受眾/區段 | 在「目標與量度」中設定期間，在您的AP或AT活動中定義的對象。 | `Custom - Reporting Segment - [segment name]` |

## 常見問題集

下列問題適用於這兩個&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報表。

+++ 為什麼我的活動還無法使用Personalization前瞻分析報表？

**[!UICONTROL Personalization Insights]**&#x200B;報表可能尚未開放給您的活動使用有幾個原因：

* 自您啟動活動以來已過去不到15天。
* 您的活動在指定的時間範圍內沒有足夠的流量。 15天過後，如果您的活動中有[足夠的個人化流量](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB)可建立個人化模型，便可使用報表。
* 您的活動有收入最佳化目標。 目前，**[!UICONTROL 「個人化前瞻分析」]**&#x200B;僅適用於轉換最佳化目標活動。 Adobe將在未來版本中新增對收入最佳化目標活動的支援。

+++

+++ 屬性是什麼？

屬性是有關訪客或其特定造訪的資訊，個人化演演算法可使用此資訊來瞭解如何個人化流量。 例如，屬性可能是瀏覽器型別、位置或當天造訪的時間。

如需 [!DNL Target] 在其個人化模型中使用之屬性的詳細資訊，請參閱 [Target 個人化演算法的資料收集](/help/main/c-activities/t-automated-personalization/ap-data.md)。 如需如何將新屬性上傳到[!DNL Target]以在其個人化模型中使用的詳細資訊，請參閱[將資料傳入Target的方法](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hant){target=_blank}。

+++

+++ 報表中的資訊是否與CSV下載中的資訊相同？

否，UI 報表包含選取資訊。 CSV 下載包含其他詳細資料。 **[!UICONTROL 自動化區段]**&#x200B;報表下載專案包含UI中包含之排名最前的區段以外的其他自動化區段，以及這些區段對您的選件或體驗的執行情況。 **[!UICONTROL 重要屬性]**&#x200B;報表下載包含前100個訪客屬性及其相對重要性，而UI僅包含前10個訪客屬性。

+++

+++ 我可以看到自訂日期範圍的Personalization Insights嗎？

無. **[!UICONTROL Personalization Insights]**&#x200B;報告（**[!UICONTROL 自動化區段]**&#x200B;和&#x200B;**[!UICONTROL 重要屬性]**）僅適用於固定日期範圍。 這些固定日期範圍允許&#x200B;**[!UICONTROL 「個人化前瞻分析」]**&#x200B;使用足夠大的資料範圍來降低您從短期模式的活動中掌握情況的可能性。 您可以為任何結束日期選取這些持續時間，其中的活動資料足以滿足持續時間。

+++

+++ Personalization Insights是如何建立的？

**[!UICONTROL 「個人化前瞻分析」是使用 Adobe 正在申請專利的技術建立而成，該技術稱為 MAGIX (Model Agnostic Globally Interpretable Explanations) 。]** 您可以在Adobe研究團隊於[arXiv.org網站](https://arxiv.org/abs/1706.07160)上發表的檔案中，瞭解有關MAGIX的更多資訊。

+++

+++ 為什麼轉換率較低的選件或體驗會在某些自動化區段中接收更多流量？

有幾個可能原因會讓您在自動化區段中看到更多造訪較低轉換選件或體驗：

* 針對某些自動化區段之部分或全部選件或體驗的少量檢視。
* 某些產品建議或體驗尚未建立模型的較少量活動。
* 某些選件或體驗比其他選件或體驗更早建立模型的較少量活動。 例如，假設已在第22天建立額外的模型，而您要檢視從第10天到第24天的資料。
* 鎖定特定選件的規則目標，限制哪些訪客可以檢視哪些選件或體驗。
* 洞察報告中沒有任何信賴區間。 不過，如果轉換率夠接近，模型可能會提供流量，這樣在點的量中看起來會比較高，但並非有統計上的差異。

系統會根據每個人的總計設定檔為其提供內容。 不過，**[!UICONTROL Personalization Insights]**&#x200B;報表會歸納此行為，讓人類更容易解讀。 因此，區段並非互斥，這可能會導致個別區段顯示這種行為，因為同一個人可以出現在多個區段中。

+++

+++ 如何在Personalization Insights中使用資訊？

* 探索要鎖定的新受眾：如果您發現特定自動化區段成效良好，則可考慮建立受眾，以便在其他報表中重複使用該區段。
* 測試您對於哪類訪客會回應哪類體驗的假設。
* 將insight衍生至哪些內容適用於哪些型別的訪客：哪些選件負責提升哪些訪客的體驗。
* 識別表現不佳的內容。
* 瞭解哪些屬性對模型的學習方式最重要。
* 看看個人化模型中使用的屬性及其重要性。
* 找出機會將其他資料點傳入[!DNL Target]，以進一步通知您的個人化。

+++

+++ Automated Personalization (AP)和自動鎖定目標模型的資料會保留多長時間？

**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;模型已針對活動過去45天的使用者行為（使用者設定檔、曝光事件和轉換事件）進行訓練。

AP和AT模型會保留使用者行為、訓練記錄和模型決定資料90天，以產生&#x200B;**[!UICONTROL 深入分析]**&#x200B;報表。 90天後，會捨棄訓練記錄和模型決策。 AP和AT模型也會保留兩年彙總的體驗，以及選件層級的曝光次數和轉換資料，以用於報表用途。 此資料僅是彙總層級的資料，不包含任何個別層級的設定檔資料。

+++

## 訓練影片：使用Personalization Insights報表![教學課程徽章](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/25601/)

如需詳細資訊，請參閱[在Adobe Target中使用Personalization前瞻分析報表](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html)。

## Adobe部落格

* 第1部分：[揭開AI驅動Personalization的神秘面紗](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* 第2部分：[在Adobe Target中Personalization的AI幕後窺視](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* 第3部分： [MAGIX — AI導向Personalization的黑匣子問題的解決方案](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}

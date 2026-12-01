---
keywords: 鎖定目標;AP 報告;自動個人化報告;自動鎖定目標;自動鎖定目標報告;個人化;洞察;faq;常見問題集; 重要屬性
description: 瞭解如何使用[!UICONTROL 重要屬性]報告，該報告會顯示對個人化模型及其相對重要性造成影響的主要屬性。
title: 什麼是「重要屬性」報表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '1949'
ht-degree: 55%
---
# 重要屬性報表

有關[!UICONTROL 重要屬性]報告的資訊，這是[!UICONTROL Automated Personalization] (AP)和[!UICONTROL 自動鎖定目標] (AT)活動使用者可用的兩種專用報告之一。

>[!NOTE]
>
>使用[!UICONTROL Personalization Insights]報表時，請考量下列事項：
>
>* AP 和 AT 活動是 [!DNL Target Premium] 解決方案內建的功能。 若沒有 [!DNL Target Standard] 授權，[!DNL Target Premium] 便未隨附這些解決方案。
>
>* [!UICONTROL Personalization Insights]報表僅適用於使用轉換最佳化目標的AP和AT活動。 也不支援最佳化目標在活動上線後已從收入變更為轉換的活動。
>
>* [!UICONTROL Personalization Insights]報告只有在從[!UICONTROL 報告量度]下拉式清單中選取[!UICONTROL 主要目標]時才可用。
>
>* 只有[預設環境](/help/main/administrating-target/hosts.md)才支援Personalization Insights報告。
>
>* [!UICONTROL Personalization Insights]報告只會針對處於[!UICONTROL 即時]狀態且已啟用且接收流量至少15天的活動產生。

在不同的活動中，不同屬性對於模型決定個人化的方式或多或少都有不同的重要性。 此報表顯示影響模型及其相對重要性的常見屬性。

## 存取[!UICONTROL 重要屬性]報告 {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

1. 按一下&#x200B;**[!UICONTROL 活動]**，然後從清單中按一下所需的[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)或[自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)活動。

   如果您有許多活動，請按一下篩選器（![篩選器圖示](/help/main/assets/icons/Filter.svg)）圖示，以篩選清單，方法是從[!UICONTROL 型別]、[!UICONTROL 狀態]、[!UICONTROL 報告Source]、[!UICONTROL 體驗撰寫器]、[!UICONTROL 量度型別]和[!UICONTROL 活動Source]下拉式清單中選取選項。

1. 按一下&#x200B;**[!UICONTROL 「報表」]**。

   顯示[Automated Personalization摘要](/help/main/c-reports/personalization-reports/reports-ap.md)或[自動鎖定目標摘要](/help/main/c-reports/personalization-reports/auto-target-summary-report.md)報告，其中會提供關於活動效能的資訊，並以第一個畫面圖示表示。 另外兩個圖示代表兩個[!UICONTROL Personalization Insights]報告： **[!UICONTROL 自動化區段]** （ ![自動化區段報告](/help/main/assets/icons/AutomatedSegment.svg) ）和&#x200B;**[!UICONTROL 重要屬性]** （ ![重要屬性圖示](/help/main/assets/icons/ViewList.svg) ）。


   請注意，[!UICONTROL 自動鎖定目標]有一個額外的圖形圖示，用於[!UICONTROL 摘要]報告的圖形檢視。

   >[!IMPORTANT]
   >
   >您啟動活動後的至少15天內，將無法使用[!UICONTROL 重要屬性]報告。 在此初始期間，您將無法存取此報表或按一下[!UICONTROL 重要屬性]圖示。 15天過後，假設您的活動中有足夠的個人化流量，即可使用[!UICONTROL 重要屬性]報表。

1. 啟動活動15天後，按一下&#x200B;**[!UICONTROL 重要屬性]** （![重要屬性圖示](/help/main/assets/icons/ViewList.svg) ）圖示。

1. 選取所需的日期範圍。

   不同於[!UICONTROL 摘要]報表（效能報表），[!UICONTROL Personalization深入分析] （包括[!UICONTROL 重要屬性]）僅適用於固定日期範圍： 15天、30天和60天。

   這些固定日期範圍允許[!UICONTROL 「個人化前瞻分析」]使用足夠大的資料範圍來降低您從短期模式的活動中掌握情況的可能性。 您可以為日期範圍做出兩個決定，「結束日期」和「持續時間」。 您會注意到「開始」顯示為灰色。 開始日期會根據您對結束日期和持續時間的選擇自動變更。

   您可以從[!UICONTROL 預設日期範圍]下拉式清單中存取可用的固定日期範圍。

1. 檢閱[!UICONTROL 「重要屬性」]報表資料。

1. （選擇性）按一下「下載」 （![「下載」圖示](/help/main/assets/icons/Download.svg)）圖示，以[下載CSV格式的報表](/help/main/c-reports/c-report-settings/report-settings.md#section_77E65C50BAAF4AB79242DB3A8778ADEF)，以便在Excel和其他工具中進行分析。

   >[!NOTE]
   >
   >「個人化洞察 UI」報告包含指定資訊。 「重要屬性」報表的 CSV 下載包含其他詳細資訊。 「重要屬性」報表下載包括 100 個常見屬性的完整清單，而 UI 報表僅包括 10 個常見屬性。 如果您在報表中尋找特定屬性，但該屬性不存在，這並不表示該屬性未影響活動，只是未產生前100個屬性的清單。

## 解譯「重要屬性」報表

下表說明如何解譯報表並描述其元素:

| 元素 | 詳細資料 |
|--- |--- |
| 橫條圖 | 畫面頂端的多色彩橫條圖允許您視覺化這些相對重要性分數，並對應到表格中各個屬性旁邊的點的顏色。 您也可以將游標移至長條圖中的特定顏色上，以查看其代表的屬性。  100 個常見屬性的重要性分數增加到 100%。 如需如何新增更多可供Target個人化模型使用的屬性的詳細資訊，請參閱[上傳Target Personalization演演算法的資料](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)。 |
| 模型屬性排名圖表 | 「模型屬性排名」包括 10 個常見的屬性，這些對於 Target 的個人化模型如何決定向每個訪客顯示內容而言是最重要的屬性。 重要性分數顯示關於這 100 個常見屬性中，特定屬性對此活動中 Target 個人化模型的重要程度。 |

## 「重要屬性」常見問答集 {#section_740910A52FA646B4AC9452F98C2F5719}

請參閱下列常見問題集，以取得關於使用[!UICONTROL 重要屬性]報表的常見問題解答。

### 我的活動還無法使用Personalization前瞻分析報表。 為什麼？

[!UICONTROL Personalization Insights]報表可能尚未開放給您的活動使用有幾個原因：

* 自您啟動活動以來，還不到 15 天。 您開始活動後的至少15天內，將無法使用「自動化區段」和「重要屬性」報表。 在此初始期間，您將無法存取這些報表，或按一下「自動化區段」和「重要屬性」圖示。
* 您的活動在指定的時間範圍內沒有足夠的流量。 15 天過後，假設您的活動中有[足夠的個人化流量](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB)以建立個人化模型，即可使用自動化區段和重要屬性報表。
* 您的活動有收入最佳化目標。 目前，[!UICONTROL 「個人化前瞻分析」]僅適用於轉換最佳化目標活動。 我們將在未來的版本中新增對收入最佳化目標活動的支援。

### 屬性是什麼？

屬性是關於訪客或他/她的個人化演算法所使用的特定造訪資訊，以學習如何個人化流量。 例如，屬性可能是瀏覽器類型、位置、造訪時間等。

如需 [!DNL Target] 在其個人化模型中使用之屬性的詳細資訊，請參閱 [Target 個人化演算法的資料收集](/help/main/c-activities/t-automated-personalization/ap-data.md)。 如需如何將新屬性上傳到 Target，以在 Target 個人化模型中使用的更多資訊，請參閱[將資料傳入 Target 的方法](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hant){target=_blank}。

### 我看到一個或多個不希望模型用於訓練的屬性。 我可以從訓練模型中刪除這些屬性嗎？ {#models-api}

[!UICONTROL 模型API] （也稱為Blocklist API）可讓使用者檢視和管理機器學習模型中用於[!UICONTROL Automated Personalization] (AP)和[!UICONTROL 自動鎖定目標] (AT)活動的屬性清單（也稱為功能）。 如果您想要排除一個或多個屬性，以免模型用於AP或AT活動，您可以使用模型API將這些屬性新增到「封鎖清單」。

如需詳細資訊，請參閱&#x200B;*Adobe Target開發人員指南*&#x200B;中的[模型API概觀](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=zh-Hant){target=_blank}。 若要使用API來封鎖屬性，請參閱[模型API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=zh-Hant){target=_blank}。

### [!UICONTROL 自動化區段]和[!UICONTROL 重要屬性]報表中的資訊是否與CSV下載中的資訊相同？

否，UI 報表包含選取資訊。 CSV 下載包含其他詳細資料。 「自動化區段前瞻分析報表」下載包括 UI 中包含之常用區段以外的其他「自動化區段」，以及這些區段對產品建議或體驗的執行方式。 「重要屬性」報表包括 100 個常見的訪客屬性及其相對重要性，而 UI 僅包括 10 個常見的訪客屬性。

### 我可以看到自訂日期範圍的Personalization Insights嗎？

「個人化前瞻分析」報表 ([!UICONTROL 「自動化區段」]和[!UICONTROL 「重要屬性」]) 僅適用於固定日期範圍: 15 天、30 天、45 天、60 天和 90 天。 這些固定日期範圍允許[!UICONTROL 「個人化前瞻分析」]使用足夠大的資料範圍來降低您從短期模式的活動中掌握情況的可能性。 您可以為任何結束日期選取這些持續時間 (其中這些活動中的資料足以滿足持續時間)。

### [!UICONTROL Personalization Insights]是如何建立的？

[!UICONTROL 「個人化前瞻分析」是使用 Adobe 正在申請專利的技術建立而成，該技術稱為 MAGIX (Model Agnostic Globally Interpretable Explanations) 。] 您可以在Adobe研究團隊於[arXiv.org網站](https://arxiv.org/abs/1706.07160)上發表的檔案中，瞭解有關MAGIX的更多資訊。

### [!UICONTROL Personalization Insights]是否可用於收入型模組化目標/主要目標？

目前，[!UICONTROL 「個人化前瞻分析」]僅適用於轉換最佳化目標活動。 我們將在未來的版本中新增對收入最佳化目標活動的支援。

### 「重要屬性」報表中的屬性重要性分數是多少？

當演算法判斷如何將所有訪客分成它識別的區段時，報表的「屬性重要性排名」部分中的重要性分數可提供演算法用於學習之最重要的變數輸入。 它為模型使用的 100 個屬性指派百分比分數。

### 與某些自動化區段的其他選件/體驗相比，為什麼某些具有較低轉換率的選件/體驗接收到較大量的流量？

有多種可能原因會讓您在自動化區段中看到更多造訪較低轉換產品建議/體驗，包括：

* 針對某些自動化區段之部分或全部產品建議/體驗的少量檢視。
* 某些產品建議或體驗尚未建立模型的較少量活動。
* 某些產品建議/體驗比其他產品建議/體驗更早建立模型的較少量活動。 例如，假設已在第 22 天建立額外的模型，而且您要查看從第 10 至 24 天的資料。
* 鎖定特定產品建議的規則目標，限制哪些訪客可以查看哪些產品建議/體驗。
* 洞察報告中沒有任何信賴區間。 不過，如果轉換率夠接近，模型可能會提供流量，如此在點的量中看起來會比較高，但並非有「統計差異」的數字。

瞭解提供流量的模型運作方式會有所助益。 每個個人都是根據其總計輪廓提供。 不過，洞察報告會歸納此行為，讓人類更容易解讀。 因此，區段並非互斥。 這可能會導致個別區段顯示這種行為，因為同一個人可以出現在多個區段中。

### 在Personalization Insights中，我可以以哪些不同方式運用資訊？

* 發現要鎖定目標的新對象: 如果您發現某個特定自動化區段執行效能特別好，則可以考慮建立對象，以便您可以在其他報表中重複使用該區段。
* 測試您的假設，瞭解哪種類型的訪客會對您的哪些體驗做出回應。
* 深入瞭解哪些內容適用於何種類型的訪客: 哪些產品建議負責提升訪客造訪次數。
* 識別表現不佳的內容。
* 瞭解哪些屬性對模型的學習方式最重要。
* 看看個人化模型中使用的屬性及其重要性。
* 找出您可以傳遞給 Target 之其他資料點的商機，以進一步告知您的個人化。

## 已知問題

[!DNL Target]工程團隊目前正在調查下列問題。

* [!DNL Adobe Experience Platform]區段名稱未顯示在[!UICONTROL Automated Personalization] (AP)和[!UICONTROL 自動鎖定目標] (AT)活動的[!UICONTROL 重要屬性]報告中。 (TOP-3813)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}

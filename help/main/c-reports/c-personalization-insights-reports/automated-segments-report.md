---
keywords: 鎖定目標;AP 報告;自動個人化報告;自動鎖定目標;自動鎖定目標報告;個人化;洞察;自動化區段;faq;常見問題集
description: 瞭解Adobe [!DNL Target]個人化模型所定義的不同區段，會如何檢視「自動化區段」報表，以回應活動中的選件/體驗。
title: 什麼是自動化區段報表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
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
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '1223'
ht-degree: 30%
---

# [!UICONTROL 自動化區段]報告 {#automated-segments-report}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何存取及解譯&#x200B;**[!UICONTROL 自動化區段]**&#x200B;報表，該報表會顯示不同訪客如何回應AP或AT活動的選件和體驗。

>[!ENDSHADEBOX]

**[!UICONTROL 自動化區段]**&#x200B;報告是兩個&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報告之一，可供&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]** (AT)活動的使用者使用。 不同的訪客對您的AP或AT活動中的選件和體驗有不同的回應，此報表顯示[!DNL Target]個人化模型定義的不同自動化區段如何回應這些專案。

有關活動必須符合以顯示報表的需求，請參閱[考量事項](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations)。

## 存取報告 {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

若要存取報告，請依照[存取報告](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports)中的步驟操作，然後按一下&#x200B;**[!UICONTROL 自動化區段]** （ ![自動化區段報告](/help/main/assets/icons/AutomatedSegment.svg) ）圖示。 您啟動活動後的至少15天內，報表才可供使用。

可用的日期範圍是15天、30天和60天。 當您以CSV格式下載報表時，除了包含在UI中的熱門區段外，還會包含其他自動化區段，以及這些區段對您的選件或體驗的執行情況。

## 解譯報表

下表說明如何解譯報表並描述其元素:

| 元素 | 詳細資料 |
|--- |--- |
| 左側面板 | 左側面板會列出此活動的[!DNL Target]個人化模型所識別的最多100個最大自動化區段。 自動化區段就像對象，但由[!DNL Target]個人化模型（而非行銷人員）定義。 每個自動化區段是由特定屬性的特定值 (或值範圍) 所組成。<br>自動化區段可以重疊。 自動化區段可以由一、二、三或四個屬性定義。 如需詳細資訊，請參閱下列範例。<br>若要深入瞭解[!DNL Target]個人化模型，請參閱[隨機森林演演算法](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)。 若要深入瞭解模型用來建立自動化區段的屬性，請參閱[Target Personalization演演算法的資料收集](/help/main/c-activities/t-automated-personalization/ap-data.md)。 |
| 中心圖 | 中心圖表顯示活動內容在反白顯示自動化區段中的執行方式。 當您按一下左側面板上的不同區段時，中心圖將隨之更新。 |
| 圓形圖 | 中央面板頂端的圓形圖顯示自動化區段的大小，以及活動中的個人化造訪總數。 個人化造訪僅包含[!DNL Target]個人化模型選取選件或體驗的流量。 這類量度會排除控制流量、整體成功案例模型提供的流量，以及用於繼續訓練模型的隨機流量。 區段的大小僅根據個人化造訪而定。<br>![圓形圖](/help/main/c-reports/assets/pie.png) |
| 雙軸長條圖 | 雙軸長條圖包括根據該特定自動化區段之產品建議或體驗的造訪和轉換資訊。 |
| 粉紅色長條 | 粉紅色長條代表轉換率，並使用圖表的底部軸。 您可以將游標移至長條上以獲取更多資訊。 |
| 藍色長條 | 藍色長條代表造訪次數，並使用圖表的頂部軸。 您可以將游標移至長條上以獲取更多資訊。 |
| 灰色虛線 | 灰色虛線代表活動中所有選件或體驗以及自動化區段中所有個人化造訪的轉換率。 |

### 自動化區段範例1

此自動化區段僅根據一個屬性定義。 此自動化區段中包含的訪客看到此 AP 活動在正常工作時間或週末以外的平日。

![自動化區段報告範例1](/help/main/c-reports/assets/automated_segment_example_1.png)

### 自動化區段範例2

此自動化區段僅根據兩個屬性定義。 此自動化區段中包括的訪客看到此 AP 活動在目前造訪中的頁面瀏覽次數少於三次，而且地理位置位於緯度 42.57 和 47.29 之間 (大約在新罕布夏州/奧勒崗州和華盛頓州/緬因州之間，是一家美國公司)。

![自動化區段報告範例2](/help/main/c-reports/assets/automated_segment_example_2.png)

## 常見問題集

下列問題適用於&#x200B;**[!UICONTROL 自動化區段]**&#x200B;報表。 若為同時適用於&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報表的問題，請參閱[常見問題](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions)。

+++ 什麼是自動化區段？

自動化區段就像對象，但由[!DNL Target]個人化模型（而非行銷人員）定義。

自動化區段是由特定屬性的特定值 (或值範圍) 所組成。 檢視[解譯報表](#interpret-the-report)中的範例。 自動化區段並非互斥：它們之間存在重疊。

若要深入瞭解作為[!DNL Target]個人化模型基礎的隨機森林個人化演演算法，請參閱[隨機森林演演算法](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)。

+++

+++ 決定自動化區段順序的因素為何？

根據每個區段的大小，及其對您活動內容執行方法的差異，計算每個區段的分數。 這些輸入的組合會決定自動化區段的順序，因此對不同內容回應方式差異較大的較大區段，會更靠近區段清單頂端。

區段卡片內的屬性順序並非根據任何邏輯。 卡片的順序僅根據上述排名。

+++

+++ 使用「已點選任何卡片」時，為何多卡片AP體驗中的所有卡片都顯示相同的轉換率？

在&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;中，最佳化和報告是在體驗層級，而不是在個別卡片或元件層級進行評估。 當訪客點按體驗中的至少一個卡片時，**[!UICONTROL 任何卡片點按]**&#x200B;成功量度會記錄一次轉換。

由於點按會歸屬於整個體驗，該體驗中的所有卡片都可以在報表中顯示相同的轉換計數和轉換率，包括&#x200B;**[!UICONTROL 自動化區段]**。 此行為是預期行為，並反映&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;如何最佳化內容組合，而非個別卡片。

+++

+++ 為什麼自動化區段報表中只顯示我的部分選件或體驗？

AP 和 AT 活動為每個選件建置一個模型 (在 AP 的情況下)，並且為每個體驗建置一個模型 (在 AT 的情況下)。 這些活動開始提供個人化流量，而且只需要建置兩個模型，即可建立您的&#x200B;**[!UICONTROL 「個人化前瞻分析」]**。 如果您在&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;中未看到您的所有選件或體驗，表示可能未針對這些特定選件或體驗建立模型。 若要檢視，請檢視您活動的&#x200B;**[!UICONTROL 摘要]**&#x200B;報告。 選件或體驗旁的時鐘圖示表示尚未建立其模型。

+++

+++ 為什麼「自動化區段」報表中的訪客流量總計與我的AP或AT摘要報表不符？

**[!UICONTROL Personalization深入分析]**&#x200B;報表僅包含看見[!DNL Target]個人化模型所選取內容片段的訪客。 他們不會考慮控制流量或整體成功案例模型提供的流量。 此流量型別稱為個人化流量。

AP和AT中的摘要效能報表包含控制與目標流量。 鎖定目標流量包括個人化流量、使用整體成功案例模型提供的流量，以及用於持續學習的一些隨機提供流量。

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}

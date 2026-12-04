---
keywords: 報表；自動鎖定目標；AT；報表
description: 瞭解如何解譯Adobe Target中的自動鎖定目標摘要報表。 您可以從此報表切換至「自動化區段」和「重要屬性」報表。
title: 如何使用自動鎖定目標摘要報表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 5%
---
# [!UICONTROL 自動鎖定目標摘要報表] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何顯示和解釋&#x200B;**[!UICONTROL 自動鎖定目標摘要]**&#x200B;報告，其中會比較個人化和隨機提供體驗的效能。

>[!ENDSHADEBOX]

**[!UICONTROL 自動鎖定目標摘要]**&#x200B;報告會顯示&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動的個人化演演算法與隨機提供的體驗相較之下的表現。 它可協助您評估[!DNL Adobe Target]中的活動結果。

>[!NOTE]
>
>**[!UICONTROL 自動鎖定目標]**&#x200B;屬於[!DNL Target Premium]方案的一部分。 沒有[Target Premium授權](/help/main/c-intro/intro.md#premium)的[!DNL Target Standard]不包含此專案。

## 顯示報表

可從活動的&#x200B;**[!UICONTROL 報表]**&#x200B;索引標籤取得報表。

1. 從&#x200B;**[!UICONTROL 活動]**&#x200B;頁面，按一下所需的&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動。 若要篩選一長串活動，請參閱[顯示報表](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)。
1. 按一下&#x200B;**[!UICONTROL 報表]**&#x200B;標籤，然後按一下您要顯示之檢視的圖示：

   | 圖示 | 報表 |
   |--- |--- |
   | **[!UICONTROL 表格檢視]** （![表格檢檢視示](/help/main/assets/icons/Table.svg) ） | 以表格顯示的報表。 檢視[資料表檢視](#table-view)。 |
   | **[!UICONTROL 圖表檢視]** （ ![圖表檢檢視示](/help/main/assets/icons/GraphTrend.svg) ） | 以圖表呈現的報表。 檢視[圖表檢視](#graph-view)。 |
   | **[!UICONTROL 自動化區段]** （ ![自動化區段報表](/help/main/assets/icons/AutomatedSegment.svg) ） | [**[!UICONTROL 自動化區段&#x200B;]**&#x200B;報告](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)。 |
   | **[!UICONTROL 重要屬性]** （![重要屬性圖示](/help/main/assets/icons/ViewList.svg) ） | [**[!UICONTROL 重要屬性&#x200B;]**&#x200B;報告](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。 |

## 表格檢視 {#table-view}

下列章節提供解譯&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;報表&#x200B;**[!UICONTROL 資料表檢視]**&#x200B;的提示和考量事項。

### 表格的列和欄

表格的各列可協助您瞭解活動的效能：

* 前兩列顯示指派給控制的訪客（亦即隨機提供的體驗）與指派給個人化演演算法的訪客之間的A/B測試結果。 此資訊會衡量個人化演演算法與隨機提供控制相較之下的執行情形。
* 剩餘的列會顯示體驗等級的結果。 對於每個體驗，他們會比較顯示體驗為隨機提供控制的訪客的平均回應，與個人化演演算法顯示體驗的訪客的平均回應。

表格的欄會顯示造訪次數、轉換率、平均提升度和可信度等級，以及可信度。 如需詳細資訊，請參閱[A/B測試中的統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

### 模型圖示

體驗旁的綠色勾號圖示表示已為該體驗產生個人化的機器學習模型。 時鐘圖示表示提供的流量不足以建立模型。

此模型是根據體驗建立的，因此有些體驗可以顯示綠色勾號，有些則顯示時鐘圖示。 在這種情況下，會將其他流量傳送至具有未建立模型的體驗，以加速為所有體驗建立模型。 至少有兩個體驗必須已建立模型（綠色檢查），個人化才能開始。

### 解讀提升度

* 比較體驗A和體驗B的轉換率在&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;中不是正確的比較。 問題是體驗A以智慧方式提供時的效能是否優於隨機提供時的效能（換句話說，與控制體驗相比）。 在解譯個別體驗的提升度時，請務必謹慎，因為個人化演演算法會嘗試在整個活動（而非每個個別體驗）上最佳化成功量度。
* 提升度最高的體驗可視為在母體內有最大的差異性。 也就是說，演演算法已找到最偏好該特定體驗的區段。

## 圖表檢視 {#graph-view}

使用圖表的兩個下拉式清單，選擇所需的量度、計數方法等。 如需詳細資訊，請參閱[開始使用報告設定](/help/main/c-reports/c-report-settings/report-settings.md)。

## 個人化洞察報告

**[!UICONTROL 自動化區段]**&#x200B;和&#x200B;**[!UICONTROL 重要屬性]**&#x200B;圖示會開啟兩個&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報表。 **[!UICONTROL 自動化區段]**&#x200B;報表顯示[!DNL Target]個人化模型定義的自動化區段如何回應活動中的選件和體驗。 **[!UICONTROL 重要屬性]**&#x200B;報告會顯示影響模型的前幾個屬性及其相對重要性。 如需詳細資訊，請參閱[Personalization前瞻分析報表](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md)。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}

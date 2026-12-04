---
keywords: 報表；報表；報表；Experience Cloud解決方案；時區；貨幣；排除IP；預估收入成長；收入；收入成長；微調優先順序；微調
description: 使用[!DNL Target]、[!DNL Adobe Analytics]或[!DNL Adobe Customer Journey Analytics]作為報表來源，指定預設時區和貨幣格式，新增要從報表中排除的IP位址等等。
title: 在[!DNL Target]中設定報告
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# 在[!DNL Target]中設定報告 {#reporting}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定帳戶範圍的報表設定：報表解決方案、時區和貨幣、要排除的IP位址、預估收入提升度，以及微調優先順序。

>[!ENDSHADEBOX]

設定[!DNL Adobe Target]報表中使用的一般設定。 這些設定套用至整個[!DNL Target]帳戶。

{{permissions-update}}

若要存取&#x200B;**[!UICONTROL 報告]**&#x200B;設定頁面，請按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 報告]。**

>[!NOTE]
>
>要排除設定的時區、貨幣和IP位址套用至使用[!DNL Target]報表的活動。 這些設定不適用於使用[Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)或[!DNL Customer Journey Analytics]作為報表來源的活動。

![報告頁面](/help/main/administrating-target/assets/reporting.png)

除了[報告解決方案](#solution)之外，此頁面上還提供下列設定：

* **報告的時區：**&#x200B;指定用於報告的時區。
* **報表的貨幣：**&#x200B;指定用於報表的貨幣。
* **要從[!DNL Target]報告資料排除的IP：**&#x200B;指定要從報告資料排除的任何IP位址，在新行中輸入每個IP位址。 例如，排除內部公司地址有助於確保報表資料可反映客戶在網站上的互動。
* **顯示預估收入成長：**&#x200B;輸入目標的貨幣值時，會顯示預估收入成長。 如果所有使用者要檢視成功體驗，[!DNL Target]可以估計將獲得的收入增益。 預估提升度功能依預設會停用。

  只有[!DNL Experience Cloud]個管理員使用者可以啟用或停用此功能。 預估提升度停用時，對應的欄位不會出現在介面中。 停用功能不會造成資料遺失，包括用於預估的資料，因為預估是根據不論功能是否啟用而收集的資料。 如需詳細資訊，請參閱[預估收入成長](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)。

* **啟用微調優先順序：**&#x200B;允許從0到999的數字優先順序專案。 根據設定，**[!UICONTROL 優先順序]**&#x200B;的UI和選項會有所不同：可以使用低、Medium或高的舊版設定，也可以啟用0到999的精細優先順序。

  如果將多個活動指派至具有相同客群的相同位置，則會使用優先順序。 如果將兩個以上活動指派至位置，則會顯示具有最高優先順序的活動。

## 報表解決方案 {#solution}

設定選項以決定要將哪些資料用於結果和報表。

Select活動的報告來源： [!DNL Target]、[!DNL Adobe Analytics]或[!DNL Adobe Customer Journey Analytics]。 您也可以在建立活動時，以三步驟引導式工作流程針對每個活動選取報表來源。

帳戶層級設定決定可以建立和啟動哪些活動：

| 帳戶層級設定 | 可以建立和啟動的活動 |
|---|---|
| **[!DNL Adobe Target]** | 使用[!DNL Target]報告的活動 |
| **[!DNL Adobe Analytics]** | 使用[!DNL Analytics] (A4T)報告的活動 |
| **[!DNL Adobe Customer Journey Analytics]** | 使用[!DNL Customer Journey Analytics]報告的活動 |
| 每個活動&#x200B;**[!UICONTROL Select]** | 為其選取的報表來源支援的任何活動 |

若要使用與帳戶層級設定不同之報表來源的活動，請為每個活動將設定變更為&#x200B;**[!UICONTROL Select]**。

有些活動型別有例外：

* **[!UICONTROL Automated Personalization]** (AP)：無論選取的報表來源為何，都允許建立和啟用。 為活動選擇[!DNL Analytics] ([Adobe Analytics作為Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)的報告來源)或[!DNL Customer Journey Analytics] （[Adobe Customer Journey Analytics作為報告來源](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)）時，不支援AP活動。 即使其中任何一個被指定為報表來源，[!DNL Target]也會被用作AP活動的報表來源。
* **[!UICONTROL 自動鎖定目標]**：無論在帳戶層級選取的報表來源為何，都允許建立和啟用。 選擇[!DNL Customer Journey Analytics]作為活動的報告來源時，不支援自動鎖定目標活動。 當[!DNL Customer Journey Analytics]指定為自動鎖定目標活動的報表來源時，[!DNL Target]或[!DNL Analytics]可以做為報表來源。
* **[!UICONTROL 自動分配]**：這些活動可以使用[!DNL Customer Journey Analytics]作為報表來源。 請參閱[建立使用 [!DNL Customer Journey Analytics] 作為報告來源的活動](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source)。

如需支援活動的矩陣，請參閱[!DNL Analytics] (A4T)的[支援的活動型別](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA)和[!DNL Customer Journey Analytics]的[支援的活動型別](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities)。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}

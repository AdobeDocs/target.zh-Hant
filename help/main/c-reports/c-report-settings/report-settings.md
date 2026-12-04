---
keywords: Target;報表;報表設定;預設集;target 預設集;量度;客群;日期範圍;設定;下載;表格檢視;圖表檢視;平均提升度;提升度;提升度界限;信賴區間;信賴;位置貢獻;執行中的平均值;計數方法
description: 瞭解如何在Adobe Target中設定報表設定，包括量度、對象、日期範圍等。
title: 如何設定報表設定？
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 14%
---
# 開始使用報告設定 {#report-settings}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何儲存報表預設集、選擇報表的量度、對象和日期範圍，以及使用設定、表格檢視和圖表檢視選項。

>[!ENDSHADEBOX]

報表設定會決定出現在[!DNL Adobe Target]中報表中的元素，例如量度、對象、日期範圍、計數方法和檢視。 報表設定可以儲存為預設集以供稍後使用。

若要顯示報表：

1. 按一下&#x200B;**[!UICONTROL 「活動」]**，然後從清單按一下需要的活動。

1. 按一下&#x200B;**[!UICONTROL 「報表」]**&#x200B;標籤。

   ![報表 UI](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Target 預設集 {#section_51F67341465045BEB4F1A2FB638A8EB1}

在您視需要設定個別活動的報表後（量度、日期範圍、對象、進階設定等），最多可以儲存10個不同的預設集。 所有[!DNL Target]使用者都可以顯示、編輯和刪除預設集，無論預設集的建立者為何。

您也可以將設定儲存為預設（我的最愛）預設集。 這是您檢視該活動報表時顯示的檢視畫面。

### 建立和管理預設集

1. 視需要設定活動的報表。

   以下各節將說明可用的設定。

1. 在&#x200B;**[!UICONTROL Target預設集]**&#x200B;旁邊，按一下&#x200B;**[!UICONTROL 更多選項]** （![更多選項圖示](/help/main/assets/icons/MoreSmallListVert.svg) ）圖示> **[!UICONTROL 另存新檔]**。

   **[!UICONTROL 建立預設集]**&#x200B;對話方塊隨即顯示。

   ![新預設集對話方塊](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. 新增&#x200B;**[!UICONTROL 預設集名稱]**&#x200B;並檢閱&#x200B;**[!UICONTROL 篩選器]**&#x200B;區段中的資訊，以確保根據需要設定報表。

1. （視條件而定）若要將此預設集設為預設報表檢視，請滑動「**[!UICONTROL 設定為預設的預設集]**」切換至「開啟」位置。

1. 按一下&#x200B;**[!UICONTROL 建立]**。

1. 若要使用現有的預設集，請執行下列任一項作業：

   * **Select預設集：**&#x200B;從&#x200B;**[!UICONTROL Target預設集]**&#x200B;下拉式清單中Select所需的預設集。
   * **編輯預設集：** Select預設集，然後視需要編輯報表的設定。 編輯設定並按一下&#x200B;**[!UICONTROL 儲存]**&#x200B;後，預設集名稱后面會顯示一個星號( &#42; )，表示預設集已變更。 若要根據變更建立新的預設集，請按一下&#x200B;**[!UICONTROL 更多選項]** （![更多選項圖示](/help/main/assets/icons/MoreSmallListVert.svg) ）圖示> **[!UICONTROL 更新]**。

     ![新預設集對話方塊](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **刪除預設集：** Select預設集，按一下&#x200B;**[!UICONTROL 更多選項]** （![更多選項圖示](/help/main/assets/icons/MoreSmallListVert.svg) ）圖示> **[!UICONTROL 刪除]**，然後再次按一下&#x200B;**[!UICONTROL 刪除]**&#x200B;以確認。 已刪除的預設集無法復原。

### 預設集錯誤處理

報表內的警示和訊息會指出預設集何時失效。 警示或訊息指示您選擇其他對象、量度、主機群組或體驗，以製作有效的預設集。

預設集在下列情況下可能失效：

* 報表對象已從活動中移除，但在預設集定義中參照。
* 一或多個量度已刪除，但在預設集定義中參照。 例如，您可以從活動中刪除一或多個量度，然後新增量度。
* 一或多個主機群組（環境）不存在，但會在預設集定義中參照。
* 建立預設集後，已刪除一或多個體驗，但會在預設集定義中參照。
* 參照的實體仍然存在，但已更新為變更預設集定義的含義。 例如，假設您建立名為「Chrome上的收入」的預設集，並稍後更新活動以測量&#x200B;**[!UICONTROL 轉換]**&#x200B;量度而非&#x200B;**[!UICONTROL 收入]**。 此更新會以語義方式讓預設集定義失效。

## 報表工具列 {#report-toolbar}

報表的工具列可讓您選擇報表的顯示方式以及儲存、重新整理或下載的方式。

![報告工具列](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| # | 欄位 | 詳細資料 |
|--- |--- |--- |
| 1 | **[!UICONTROL 預設集]** | Select是下拉式清單中儲存的預設集。 請參閱[建立和管理預設集](#create-and-manage-presets)。 |
| 2 | **[!UICONTROL 更多選項]** （![更多選項圖示](/help/main/assets/icons/MoreSmallListVert.svg) ） | 存取&#x200B;**[!UICONTROL 另存新檔]**&#x200B;和&#x200B;**[!UICONTROL 刪除]**&#x200B;選項。 |
| 3 | **[!UICONTROL 報表量度]** | Select要顯示在圖表中的其他[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)或多個量度。 依預設，主要量度是您在建立活動時，在成功量度設定中決定的量度。 如果您變更設定並再次儲存活動，則會更新報告的主要量度。 如需關於選取多個量度的詳細資訊，請參閱[在報表中檢視多個量度](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics)。 |
| 4 | **[!UICONTROL 客群]** | 變更報表中顯示的對象。 如需詳細資訊，請參閱[客群](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)。 |
| 5 | **[!UICONTROL 預設日期範圍]** | 選擇預設的日期範圍。 檢視[日期範圍](#date-range)。 |
| 6 | **[!UICONTROL 開始日期]** | 顯示報表目前日期範圍的開始日期。 |
| 7 | **[!UICONTROL 結束日期]** | 顯示報表目前日期範圍的結束日期。 按一下&#x200B;**[!UICONTROL 行事曆]** （ ![行事曆圖示](/help/main/assets/icons/Calendar.svg) ）圖示，以選取新的&#x200B;**[!UICONTROL 開始]**&#x200B;和&#x200B;**[!UICONTROL 結束]**&#x200B;日期。 |
| 8 | **[!UICONTROL 報表設定]** （![報表設定圖示](/help/main/assets/icons/Setting.svg) ） | 設定計數方法、控制、環境等。 檢視[報表設定](#section_D99CE462107D45CABE0960F820E1E972)。 |
| 9 | **[!UICONTROL 下載]** （![下載圖示](/help/main/assets/icons/Download.svg) ） | 下載[!DNL .csv]格式的報表資料，以快速匯入至Excel、Access或其他資料分析程式。 如需詳細資訊，請參閱[將資料下載為 CSV 檔案](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)。 |
| 10 | **[!UICONTROL 重新整理]** （![重新整理圖示](/help/main/assets/icons/Refresh.svg) ） | 重新整理報告的表格和圖形檢視，而不重新整理整個頁面、其設定或日期範圍。 |

### 日期範圍 {#section_A410A768403C4E01891F95CB357E63ED}

您可以選取&#x200B;**[!UICONTROL 最近7天]**、**[!UICONTROL 最近15天]**&#x200B;或&#x200B;**[!UICONTROL 最近30天]**&#x200B;範圍，或&#x200B;**[!UICONTROL 活動開始]**&#x200B;和&#x200B;**[!UICONTROL 活動開始 — 活動結束]**&#x200B;範圍。 這些範圍是滾動範圍：如果活動的開始日期小於所選的天數，則行事曆會顯示開始日期的範圍。 接著，當開始日期晚於活動期間增加時所選擇的天數時，範圍會向前滾動。

報表具有下列日期限制:

| 報表 | 限制 |
|--- |--- |
| 所有報告 | 開始日期必須在過去兩年內。 |
| 選件群組報表 | 限制在今天起的99天內。 |
| 每小時報告 | 限制在15天。 |

### 報表設定 {#section_D99CE462107D45CABE0960F820E1E972}

可用的選項會因選取的活動型別而異。 若要設定報表設定：

1. 按一下&#x200B;**[!UICONTROL 報表設定]** （![報表設定圖示](/help/main/assets/icons/Setting.svg) ）圖示（圖示為&#x200B;**8**）。

1. 進行所需的變更，如下列選項所述：

   +++ 計算方法

   Select所需的方法： **[!UICONTROL 訪客]**、**[!UICONTROL 造訪]**&#x200B;或&#x200B;**[!UICONTROL 活動曝光數]**。

   當您以圖表模式檢視報表時，也可以為報表的圖表選擇計數方法。 若要這麼做，請按一下&#x200B;**[!UICONTROL 我的主要目標]**&#x200B;下拉式清單，然後選取計數方法。 方法與&#x200B;**[!UICONTROL 報告設定]**&#x200B;對話方塊中選取的方法相同。 **[!UICONTROL Automated Personalization]** (AP)活動不支援圖表的計數方法。

   請考量下列警告：

   * 針對[**[!UICONTROL 自動鎖定目標&#x200B;]**&#x200B;活動](/help/main/c-activities/auto-target/auto-target-to-optimize.md)，沒有選項可選取&#x200B;**[!UICONTROL &#x200B;訪客&#x200B;]**&#x200B;作為計數方法。**[!UICONTROL &#x200B;自動鎖定目標&#x200B;]**&#x200B;是唯一您無法由訪客繪製的活動型別。
   * 對於使用[Analytics做為報告來源(A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)的活動，您無法累積繪製訪客、造訪次數或曝光數。

   +++

   +++ 控制

   Select是計算及比較提升度時使用的控制體驗。

   +++

   +++ 環境

   Select用於報表的環境（主機群組）。 如需詳細資訊，請參閱[主機](/help/main/administrating-target/hosts.md#hosts)。

   如果您的組織使用[Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=zh-Hant){target=_blank} (AEP)將度量資料傳送至[!DNL Target]，則AEP資料流中的環境必須符合您[!DNL Target]報表設定中的環境。

   +++

   +++ 排除極端值

   **[!UICONTROL 排除極端值]**&#x200B;切換僅適用於具有&#x200B;**[!UICONTROL 收入]**&#x200B;和&#x200B;**[!UICONTROL 參與]**&#x200B;量度型別的活動。 如需詳細資訊，請參閱[排除極端訂單](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values)。

   +++

   +++ 重設報告資料

   按一下&#x200B;**[!UICONTROL 重設報表資料]**&#x200B;以移除舊報表資料。 目前的訪客會保留在活動中。 此選項僅供具有&#x200B;**[!UICONTROL 核准者]**&#x200B;許可權的使用者使用。

   >[!IMPORTANT]
   >
   >此為永久性動作，無法還原。

   +++

   +++ 維度

   Select維度：「每位訪客帶來的收入(RPV)」、「訂單率」、「平均訂單值(AOV)」或「銷售總額」。

   +++

1. 完成時，按一下&#x200B;**[!UICONTROL 「儲存」]**。

## 檢視選項

根據活動型別，您可以檢視各種格式的報告。 Select所需的圖示：

| 檢視 | 詳細資料 |
|--- |--- |
| **[!UICONTROL 表格檢視]** （![表格檢檢視示](/help/main/assets/icons/Table.svg) ） | 以表格顯示報表。 |
| **[!UICONTROL 圖表檢視]** （ ![圖表檢檢視示](/help/main/assets/icons/GraphTrend.svg) ） | 以圖表顯示報表。 |
| **[!UICONTROL 自動化區段]** （![自動化區段圖示](/help/main/assets/icons/AutomatedSegment.svg) ） | 顯示[自動化區段報表](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)。 僅適用於&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]** (AT)活動。 |
| **[!UICONTROL 重要屬性]** （![重要屬性圖示](/help/main/assets/icons/ViewList.svg) ） | 顯示[重要屬性報表](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。 僅適用於&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]** (AT)活動。 |

## 表格檢視選項

### 平均提升度、提升度界限和信賴區間 {#section_0D87615B1D3344B3858BA494EEBC16FB}

報表包含數個資料點和視覺效果，可顯示與活動相關聯的提升度界限和信賴水準。 這些元素可協助您更準確地決定獲勝者。 如需詳細資訊，請參閱[A/Bn測試中的統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

考慮以下事項：

* 只有當您在&#x200B;**[!UICONTROL 資料表檢視]**&#x200B;中檢視報告時，才能使用此功能。
* 此功能無法供以[&#x200B; Analytics 作為報表來源 (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) 的活動使用。

### 位置貢獻 {#section_5832F126AC114AE1ABFFF4D9B904393B}

按一下[**[!UICONTROL 位置貢獻]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) （ ![位置貢獻圖示](/help/main/assets/icons/LocationContribution.svg) ）圖示，將報表切換為依位置顯示多變數測試(MVT)活動的貢獻。

## 圖表檢視選項

下列選項只有在您以&#x200B;**[!UICONTROL 圖形檢視]**&#x200B;檢視報表時才可用。

### 體驗 {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Select或取消選取圖表左側的體驗，以在圖表中顯示或隱藏對應的體驗。

### 執行中的平均值 {#section_59066693158C4433B87D07402C2BC6CD}

執行中的平均值反映了累積轉換（從報表回溯期開始到圖形上顯示的日期）除以累積訪客。

從下拉式清單中Select所需的圖表檢視。 此下拉式清單的名稱會依所選檢視而有所不同，其名稱為下列其中一項：

* **[!UICONTROL 執行中的平均值]**
* **[!UICONTROL 執行中的平均提升度]**
* **[!UICONTROL 每日]**
* **[!UICONTROL 每日提升度]**

依預設會以&#x200B;**[!UICONTROL 「每日」]**&#x200B;模式繪製圖表。 若要變更模式，請按一下&#x200B;**[!UICONTROL 每日]**&#x200B;下拉式清單，然後選取累積選項。 此下拉式清單的名稱會依選取的模式而不同。

**[!UICONTROL 自動鎖定目標]**&#x200B;活動有四種模式： **[!UICONTROL 每日控制]**、**[!UICONTROL 每日目標]**、**[!UICONTROL 累積控制]**&#x200B;以及&#x200B;**[!UICONTROL 累積目標]**。

### 繪製順序

圖表繪製的預設順序取決於活動型別：

| 活動類型 | 訂購 |
|--- |--- |
| **[!UICONTROL A/B測試]** （包括&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**） | 體驗建立的順序（以降序排列）。 |
| **[!UICONTROL 體驗鎖定]** (XT) | 活動中的體驗順序。 |
| **[!UICONTROL 多變數測試]** (MVT) | 依體驗名稱的字母順序。 |
| **[!UICONTROL 推薦]** | 體驗建立的順序（以降序排列）。 |

### 具有超過16個體驗的圖表

如果活動的體驗少於 16 個，圖表中會以不同顏色繪製每一個體驗。

如果活動有超過16個體驗，前16個體驗的彩色線條會顯示在圖表中（有些線條重疊，因此似乎少於16行）。 任何時候都只能顯示 16 個體驗的線條。 左側&#x200B;**[!UICONTROL 體驗]**&#x200B;窗格中每個體驗名稱旁的彩色點，代表體驗的繪圖線會以對應的顏色顯示。

其餘體驗在&#x200B;**[!UICONTROL 體驗]**&#x200B;窗格中呈現灰色，且沒有對應的繪圖線顯示在圖形中。 如果您在&#x200B;**[!UICONTROL 體驗]**&#x200B;窗格中向下捲動，第17個到第26個體驗的名稱會呈現灰色，如下圖所示：

如果您將滑鼠懸停在灰色的體驗上，對應至該體驗的新灰色繪圖線會暫時顯示在圖形中。

若要以彩色顯示灰色體驗的繪圖線，請按一下其名稱，取消選取以彩色顯示的體驗，然後按一下其名稱，選取想要的灰色體驗。 例如，假設您要顯示體驗R的繪圖線，但不想看到體驗P的繪圖線。按一下體驗P的名稱以取消選取它，然後按一下體驗R的名稱以選取它，如下所示：

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}

---
keywords: analytics for target；a4t；Analytics作為報表來源；Analytics
description: 瞭解如何將Analytics用於[!DNL Target] (A4T)。 對於使用Analytics量度和受眾區段的[!DNL Target]活動，A4T提供對Analytics報表的存取權。
title: A4T 報表
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 14%
---
# A4T 報表 {#a4t-reporting}

>[!BEGINSHADEBOX]

**在此頁面：**&#x200B;瞭解[!DNL Analytics for Target] (A4T)報表如何在[!DNL Analytics]和[!DNL Target]中運作，以及如何離線計算A4T活動的信賴度。

>[!ENDSHADEBOX]

使用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源，可以存取[!DNL Target]活動的[!DNL Analytics]報告。 可在[!DNL Analytics]和[!DNL Target]中檢視活動的報表。 如需[!DNL Target]有關[!DNL Analytics]的報告最佳做法，請參閱[此Adobe Express頁面](https://express.adobe.com/page/Lo3Spm4oBOvwF/)。

## 概觀 {#section_035A62D65608423285D8A5A54731E2C5}

[!DNL Analytics]和[!DNL Target]都會報告測量加入者（進入測試的人），而不是網站的訪客。

每次訪客在頁面上看到活動內容時，[!DNL Target]都會對[!DNL Analytics]發出直接的伺服器對伺服器呼叫，包括訪客看到的活動和體驗。 每次進行轉換時，[!DNL Target]也會呼叫[!DNL Analytics]。 [!DNL Analytics]將轉換新增為名為「活動轉換」的特定新[!DNL Analytics]事件，此事件會與[!DNL Analytics]收集的其他資料一起受到追蹤。

當使用&#x200B;**[!UICONTROL Select]**&#x200B;作業且報表是針對&#x200B;*加入者*&#x200B;進行排序時，報表中只會顯示所選時段內收到加入者的體驗。

>[!NOTE]
>
>由[!DNL Target]提供支援的報表會延遲四分鐘。 對於由A4T支援的活動，在[!DNL Target]和[!DNL Analytics]報表中，可能需要24小時的時間，才能在活動最初儲存後，依體驗劃分報表資料。 在前24小時內收集的資料仍然準確，並會指派給正確的體驗。

## Analytics 中的報表 {#analytics}

A4T整合啟用後，[!DNL Analytics]會為A4T報表提供數個維度和量度。

### 維度

| 維度 | 說明 |
|---|---|
| **[!UICONTROL 目標分析]** | 透過整合傳入的父項ID。 此維度的格式為`Activity ID:Experience ID:3rd ID`。 其他維度則是此維度的分類。 |
| **[!UICONTROL 目標活動]** | **[!UICONTROL Analytics for Target]**&#x200B;維度的分類。 |
| **[!UICONTROL 目標體驗]** | **[!UICONTROL Analytics for Target]**&#x200B;維度的分類。 |
| **[!UICONTROL 目標活動]** > **[!UICONTROL 體驗]** | **[!UICONTROL Analytics for Target]**&#x200B;維度的分類。 |
| **[!UICONTROL 第3個ID]** | 可以忽略。 |

### 量度

| 量度 | 說明 |
|---|---|
| **[!UICONTROL 活動曝光次數]** | 符合[!DNL Target]報告中的&#x200B;**[!UICONTROL 加入者]**&#x200B;數字。 |
| **[!UICONTROL 活動轉換]** | 符合[!DNL Target]報告中的&#x200B;**[!UICONTROL 自訂轉換]**&#x200B;數字。 |

在[!DNL Analysis Workspace]中，使用&#x200B;**[!UICONTROL Analytics for Target]**&#x200B;面板，以提升度和信賴度分析[!DNL Target]個活動和體驗。 如需詳細資訊，請參閱[Analytics for Target (A4T)面板](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=zh-Hant&?lang=zh-Hant)。

>[!IMPORTANT]
>
>如果[!DNL Analytics]中的&#x200B;**[!UICONTROL 目標活動]**&#x200B;報告列出「未指定」而非列出活動，則需要更新已布建的帳戶。 請聯絡客戶服務以解決此問題。

如需詳細資訊和範例，請開啟Adobe Experience League提供的[Analytics &amp; Target： Analysis最佳實務](https://express.adobe.com/page/Lo3Spm4oBOvwF/)教學課程。

## [!DNL Target]中的報告 {#section_C0D1F17F88374B6690BF904D7B83B42E}

當使用[!DNL Analytics]做為報告來源時，[!DNL Target]中的報告會顯示從[!DNL Analytics]收集到的資料。 此報告與其他[!DNL Target]報告有些不同：

* **[!UICONTROL 對象]**&#x200B;清單顯示[!DNL Analytics]報表套裝可用的對象。
* **[!UICONTROL 量度]**&#x200B;清單會顯示所有可透過[!DNL Analytics]使用的量度，包括任何在[!DNL Analytics]中建置的自訂或計算量度。
* 任何增加的數字在報表中都會顯示為正數，即使不需要增加時亦然。 例如，即使目標是使用較低的跳出率，但會顯示較高的跳出率為具有最高提升度的獲勝者。 根據報告進行決策時，請注意這些和類似的量度，以及是偏好增加還是減少。

量度或對象可以在活動開始後，或甚至在測試完成後，套用至[!DNL Target]中的報表。 您不必預先知道要測量的確切專案。 可直接從活動報告頁面檢視完整[!DNL Analytics]報告。

## 活動建立 {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

在活動建立期間，必須在&#x200B;**[!UICONTROL 設定]**&#x200B;頁面上指定活動的目標。 此目標會成為報表的預設量度，且一律列為量度選取器的第一個選項。 無法在一般[!DNL Target]活動中選取報表的區段，因為具有[!DNL Analytics]的測試使用[!DNL Adobe Analytics]區段，而非[!DNL Target]個對象。 如需完整的程式，請參閱[建立使用Analytics作為報表來源的活動](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md)。

## 離線信賴度計算 {#section_B34BD016C8274C97AC9564F426B9607E}

可以使用[!DNL Target] [完整信賴度計算器](/help/main/assets/complete_confidence_calculator.xlsx) Excel檔案離線計算A4T的信賴度和信賴區間。 計算需要從[!DNL Analytics]匯出資料。

### 信賴度的計算方式 {#offline-concept}

若為A4T，[Welch的t檢定](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank}計算用於連續變數（而非二進位量度）。 在[!DNL Analytics]中，訪客一律受到追蹤，且所有採取的動作都會計算在內。 因此，如果訪客購買多次或達到成功量度多次，則會計入其他點選。 這會使量度變成連續變數。

若要執行Welch的t檢定計算，必須使用「平方和」來計算變異數（用於t統計的分母）。 [A/Bn測試中的統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)說明使用的數學公式的詳細資料。 可從[!DNL Analytics]擷取平方和。 若要取得平方和資料，需要針對範例時段最佳化的量度匯出訪客層級。

例如，當最佳化為每位訪客的頁面檢視次數時，匯出指定時間範圍內（可能幾天）每位訪客的頁面檢視總數範例（只需要數千個資料點）。 然後取每個值的平方並加總（此處作業順序至關重要）。 然後，在「完整信賴度計算機」中會使用此「平方和」值。 針對這些值，使用該試算表的「收入」區段。

### 匯出訪客層級資料 {#export-visitor-data}

下列步驟使用[!DNL Analytics]資料匯出功能來要求訪客層級的資料。

1. 登入 [!DNL Adobe Analytics]。

1. 按一下「**[!UICONTROL 工具]** > **[!UICONTROL 資料倉儲]**」。

1. 在&#x200B;**[!UICONTROL 「資料倉儲要求」]**&#x200B;標籤上，填寫欄位。 如需每一個欄位的相關資訊，請參閱[資料倉儲](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=zh-Hant)中的「資料倉儲說明」。

   +++ Data Warehouse請求欄位

   | 欄位 | 指示 |
   |---|---|
   | **[!UICONTROL 請求名稱]** | 指定要求的名稱。 |
   | **[!UICONTROL 報告日期]** | 指定時段和精度。 |
   | **[!UICONTROL 可用區段]** | 視需要套用區段。 |
   | **[!UICONTROL 劃分]** | Select所需的維度。 標準是內建(OOTB)，而「自訂」包含eVar和prop。 |
   | **[!UICONTROL 量度]** | Select所需的量度。 標準是 OOTB，而「自訂」包含自訂事件。 |
   | **[!UICONTROL 報告預覽]** | 排程報表前請先檢閱設定。 |
   | **[!UICONTROL 排程傳送]** | 輸入要將檔案傳送到哪個電子郵件地址、命名檔案，然後選取&#x200B;**[!UICONTROL 「立即傳送」]**。 |

   **[!UICONTROL 報告日期]**：最佳做法是不要為第一個要求選擇超過一小時或一天的資料。 Data Warehouse檔案花較長的時間處理請求的時間段，因此最佳實務就是先請求一小段資料時間，以確保檔案傳回預期結果。 接著，前往「請求管理員」，複製請求，並再次要求更多資料。 此外，如果詳細程度切換為「無」以外的任何值，檔案大小會大幅增加。

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL 劃分]**：如果需要訪客ID層級資訊，建議使用「訪客ID」，而非「Experience Cloud訪客ID」。

   * 訪客ID是[!DNL Analytics]使用的最後一個ID。 它是AID （如果客戶是舊版）或MID （如果客戶是新客戶或自MC訪客ID服務啟動以來已清除Cookie）。
   * Experience Cloud訪客ID僅針對新訪客或自MC訪客ID服務啟動後清除Cookie的客戶設定。

   **[!UICONTROL 報告預覽]**：

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL 排程傳遞]**：可在&#x200B;**[!UICONTROL 進階傳遞選項]**&#x200B;下透過FTP傳遞檔案。

   ![排程傳送](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. 按一下&#x200B;**[!UICONTROL 「請求此報表」]**。

   檔案傳送最多可能需要 72 小時，視所要求的資料量而定。 您可以隨時按一下&#x200B;**[!UICONTROL 工具]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL 請求管理員]**，以檢查請求的進度。 若要重新要求過去曾經要求的資料，請從&#x200B;**[!UICONTROL 要求管理員]**&#x200B;複製舊的要求。

如需 [!DNL Data Warehouse] 的相關資訊，請參閱 [!DNL Analytics] 說明文件中的下列連結:

* [建立 Data Warehouse 請求](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=zh-Hant)
* [Data Warehouse最佳作法](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=zh-Hant)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}

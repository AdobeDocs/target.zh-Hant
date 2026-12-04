---
keywords: a4t；A4T；Analytics作為Target的報表來源；Analytics for Target
description: 瞭解如何在[!DNL Target]中建立使用[!DNL Analytics]作為報告來源(A4T)的[!UICONTROL 自動分配]和[!UICONTROL 自動鎖定目標]活動。
title: '[!UICONTROL 自動分配]和[!UICONTROL 自動鎖定目標]活動的A4T支援'
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# [!UICONTROL 自動分配]和[!UICONTROL 自動鎖定目標]活動的A4T支援 {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**在此頁面：**&#x200B;瞭解如何設定使用[!DNL Analytics]作為報告來源(A4T)的&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動、支援哪些目標量度，以及套用哪些限制。

>[!ENDSHADEBOX]

[!DNL Adobe Target]至[!DNL Adobe Analytics]整合(稱為[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T))支援&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動。 A4T整合可讓您進行下列工作：

* [自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) multi-armed Bandit功能可將流量導向成功體驗。
* [自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)整體機器學習演演算法會為每個訪客選擇最佳體驗。 **[!UICONTROL 自動鎖定目標]**&#x200B;會根據每位使用者的設定檔、行為和內容選擇最佳體驗，同時使用[!DNL Adobe Analytics]目標量度和[!DNL Adobe Analytics]的報告與分析功能。

## 開始之前 {#before-you-begin}

A4T必須是[實作，才能與A/B測試和體驗鎖定目標活動](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)搭配使用。 使用`analyticsLogging = client_side`時，`sessionId`值也必須傳遞至[!DNL Analytics]。 如需詳細資訊，請參閱[Analytics for Target (A4T)報告](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=zh-Hant){target=_blank}。

## 設定活動 {#set-up-activity}

下列步驟會建立使用[!DNL Analytics]作為報表來源的&#x200B;**[!UICONTROL 自動分配]**&#x200B;或&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動。

1. 在[建立&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)時，請按一下&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;頁面上的&#x200B;**[!UICONTROL 流量分配]**&#x200B;控制項，然後在右窗格中選擇&#x200B;**[!UICONTROL 自動分配至最佳體驗]**&#x200B;或個人化體驗的&#x200B;**[!UICONTROL 自動鎖定目標]**。

   ![流量分配方法設定](/help/main/c-activities/assets/auto-target.png)

   如需這些方法的詳細資訊，請參閱[[!UICONTROL 自動分配]總覽](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)和[自動鎖定目標總覽](/help/main/c-activities/auto-target/auto-target-to-optimize.md)。 如需逐步指示，請參閱[建立自動分配活動](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)和[建立自動鎖定目標活動](/help/main/c-activities/auto-target/create-auto-target.md)。

1. 在「**[!UICONTROL 目標與設定]**」頁面上，選取「**[!UICONTROL Adobe Analytics]**」作為&#x200B;**[!UICONTROL 報表Source]**，然後選取與最佳化目標對應的公司和報表套裝。

   目標與設定頁面上的![報告Source區段](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. 指定追蹤伺服器和沙箱。

1. 選擇&#x200B;**[!UICONTROL 主要目標]**&#x200B;量度。 如需度量型別，請參閱[支援的目標度量](#supported)。

   * 若要使用[!DNL Adobe Target]來指定最佳化目標，請選擇&#x200B;**[!UICONTROL 轉換]**。
   * 若要使用[!DNL Analytics]量度作為最佳化目標，請選擇&#x200B;**[!UICONTROL 使用Analytics量度]**，然後從[!DNL Analytics]中選取量度。 可以使用現成的[!DNL Analytics]轉換量度或[!DNL Analytics]自訂事件。

1. 儲存並啟動活動。

   **[!UICONTROL 自動分配]**&#x200B;會使用選取的量度來最佳化活動，將訪客引導至最大化目標量度的體驗。 **[!UICONTROL 自動鎖定目標]**&#x200B;會使用選取的量度來最佳化活動，促使訪客獲得個人化的最佳體驗。

1. 使用「**[!UICONTROL 報表]**」標籤，檢視所選[!DNL Adobe Analytics]量度的活動報表。 按一下「在Analytics中檢視&#x200B;**[!UICONTROL 」]**，進一步分析資料並劃分報告資料。

## 支援的目標量度 {#supported}

**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;的&#x200B;**[!UICONTROL A4T]**&#x200B;允許下列任何量度型別作為最佳化的主要目標量度：

* [!DNL Adobe Target]個轉換量度
* [!DNL Adobe Analytics]個轉換量度
* [!DNL Adobe Analytics]個自訂事件

>[!NOTE]
>
>選取&#x200B;**[!UICONTROL 使用Analytics量度]**&#x200B;後，選取&#x200B;**[!UICONTROL 最大化不重複訪客轉換率]**&#x200B;以檢視可用的[!DNL Adobe Analytics]轉換量度，並選取&#x200B;**[!UICONTROL 最大化每位訪客的量度值]**&#x200B;以探索[!DNL Adobe Analytics]個自訂事件。

當&#x200B;**[!UICONTROL A4T]**&#x200B;用於&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動時，[!DNL Target]允許以二項式事件或連續事件為基礎的量度。

| 量度類型 | 說明 | 範例 |
|---|---|---|
| 根據二項式事件的量度 | 二項式事件不會發生，也可能不會發生。 這些事件也稱為Bernoulli、二進位或離散事件。 | 點按、轉換、訂單 |
| 以連續事件為基礎的量度 | 這些量度也稱為非二項式或非伯努利量度。 | 收入、訂購的產品數、工作階段持續時間、工作階段中的頁面檢視數 |

### 不支援的量度 {#unsupported-metrics}

>[!IMPORTANT]
>
>自[!DNL Adobe Target Standard/Premium] 22.15.1版（2023年3月8日和9日）起，[!DNL Target]持續支援現有活動，但量度目前不支援（如下表所列）。 2023年9月9日之後，現有活動不再支援這些量度，且使用不支援量度的所有活動都會停止支援，以強制將現有活動移轉至新行為。

+++ 對[!UICONTROL 自動分配]活動的影響

| 量度名稱 | 不再支援： |
| --- | --- |
| **[!UICONTROL averagepagedepth]** | 轉換率，量度值最大化 |
| **[!UICONTROL averagetimespentonsite]** | 轉換率，量度值最大化 |
| **[!UICONTROL 退信]** | 轉換率，量度值最大化 |
| **[!UICONTROL 退回]** | 轉換率，量度值最大化 |
| **[!UICONTROL 個專案]** | 轉換率，量度值最大化 |
| **[!UICONTROL 個退出點]** | 轉換率，量度值最大化 |
| **[!UICONTROL 個頁面檢視]** | 最大化量度值 |
| **[!UICONTROL 重新載入]** | 最大化量度值 |
| **[!UICONTROL 位訪客]** | 轉換率，量度值最大化 |
| **[!UICONTROL 次造訪]** | 最大化量度值 |

+++

+++ 對[!UICONTROL 自動鎖定目標]活動的影響

| 量度名稱 | 不再支援： |
| --- | --- |
| **[!UICONTROL cartremovals]** | 最大化量度值 |
| **[!UICONTROL 個頁面檢視]** | 最大化量度值 |
| **[!UICONTROL 位訪客]** | 轉換率，量度值最大化 |
| **[!UICONTROL 次造訪]** | 最大化量度值 |

+++

## 限制和備註 {#limitations}

某些限制和附註同時適用於&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動。 其他限制和附註適用於一種活動型別或另一種活動型別。

### 自動分配和自動鎖定目標 {#both}

* 當[!DNL Adobe Analytics]是&#x200B;**[!UICONTROL 自動分配]**&#x200B;或&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;的報告來源時，應該一律在[!DNL Analytics]中檢視報告。
* 啟動活動後，無法將報表來源從[!DNL Analytics]變更為[!DNL Target]，或反之。
* 計算量度不支援作為主要目標量度，但您通常可以透過選取自訂事件作為主要目標量度來達成預期結果。 例如，若要針對「每位訪客的表單完成數」等量度進行最佳化，請選取與「表單完成數」對應的自訂事件作為主要目標量度。 [!DNL Target]會根據每次造訪自動標準化轉換量度，以考慮不平均的流量分佈，因此不需要計算量度來執行標準化。

### 自動分配 {#aa}

+++ 訓練頻率

**[!UICONTROL 自動分配]**&#x200B;模型仍照常每小時訓練一次。

+++

+++ 歸因模型

[!DNL Target]對使用A4T的&#x200B;**[!UICONTROL 自動分配]**&#x200B;活動使用[!DNL Adobe Analytics]預設歸因模型。

+++

+++ 信賴度

**[!UICONTROL 自動分配]**&#x200B;活動使用的信賴度公式，與[!DNL Adobe Analytics] **[!UICONTROL A4T]**&#x200B;面板中預設顯示的公式不同。 [如這裡所述](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)，**[!UICONTROL 自動分配]**&#x200B;使用比一般&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動更保守的信賴區間。 這些保守的信賴度等級可補償資料的反複評估（窺視）。 因此，[!DNL Adobe Analytics]中的預設報表顯示的信賴區間比&#x200B;**[!UICONTROL 自動分配]**&#x200B;演演算法使用的區間窄。 演演算法偏好的體驗，仍可從接收更多不重複訪客的體驗中判斷。

+++

+++ 獲勝者狀態

目前，[!DNL Analysis Workspace]的&#x200B;**[!UICONTROL A4T]**&#x200B;面板中無法使用[「尚未有贏家」和「贏家」徽章](/help/main/c-activities/automated-traffic-allocation/determine-winner.md)。 在[!DNL Target]中檢視相同報告時，也無法使用這些徽章。 使用A4T的&#x200B;**[!UICONTROL 自動分配]**&#x200B;活動的[!DNL Target]報表中顯示的獲勝者「星星」徽章應予以忽略。 此徽章反映的是常規可信度計算，而不是&#x200B;**[!UICONTROL 自動分配]**&#x200B;使用的計算。

+++

### 自動鎖定目標 {#at}

+++ 訓練頻率和資料延遲

**[!UICONTROL 自動鎖定目標]**&#x200B;模型仍照常每24小時訓練一次。 不過，來自[!DNL Analytics]的轉換事件資料會額外延遲6至24小時。 因此，[!DNL Target]的流量分佈會追蹤[!DNL Analytics]中記錄的最新事件。 此延遲在活動初次啟動後的前48小時內影響最大。 經過五天後，活動的效能會更密切地反映[!DNL Analytics]轉換行為。

考慮針對大多數流量發生在活動前五天的短期活動，使用&#x200B;**[!UICONTROL 自動分配]**，而非&#x200B;**[!UICONTROL 自動鎖定目標]**。

+++

+++ 工作階段長度

當[!DNL Analytics]是&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動的資料來源時，工作階段會在六小時後結束。 六小時後發生的轉換則不會計算在內。

如需詳細資訊，請參閱[歸因模型與回顧期間](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=zh-Hant)。

+++

## 教學課程 {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]**&#x200B;提供廣泛的分析功能，但必須修改預設&#x200B;**[!UICONTROL Analytics for Target]**&#x200B;面板，才能正確解譯&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動。 因為實驗活動（手動A/B和&#x200B;**[!UICONTROL 自動分配]**）和個人化活動（**[!UICONTROL 自動鎖定目標]**）之間的差異，所以需要修改。 以下每個教學課程都會逐步解說分析[!DNL Analysis Workspace]中活動的建議修改。

| 活動類型 | 教學課程 |
|---|---|
| **[!UICONTROL 自動分配]** | [如何在Analysis Workspace中為自動分配活動設定A4T報告](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=zh-Hant){target=_blank} |
| **[!UICONTROL 自動鎖定目標]** | [如何在Analysis Workspace中設定自動鎖定目標活動的A4T報告](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=zh-Hant){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}

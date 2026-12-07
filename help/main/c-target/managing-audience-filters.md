---
keywords: 鎖定目標；對象篩選；對象；篩選
description: 瞭解如何在[!DNL Adobe Target]中使用對象篩選器來檢視共用特性之訪客的資料。
title: 報表的對象篩選條件
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 15%
---
# 報表的對象篩選條件 {#audience-filters}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用對象篩選器來比較特定訪客群組的體驗效能，以及設定時應該遵循的准則。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的對象篩選器（或稱對象）是指共用特定特性或一組特性的訪客群組。 它們指定用於報表的受眾，以便可以將受眾的效能與整體流量比較。 例如，這類量度會顯示和一般流量相比，不同流量來源的獲勝者是否不同。 對象篩選器有助於發現可能以不同內容定位的對象，因為在許多情況下，一個獲勝者並不適合所有流量。

例如，從特定搜尋引擎進入頁面的訪客可能為一個對象。 其他受眾可能會根據性別、年齡、位置、註冊狀態、購買記錄，或幾乎可收集關於訪客的任何其他細節。 對象篩選器會劃分訪客流量，並比較每個流量區段的體驗效能。

## 準則 {#guidelines}

在規劃對活動使用對象篩選條件時，請考量下列準則：

* **訪客可以位於多個對象中。** 如果設定了兩個對象（例如，「新訪客」和「來自Google的訪客」），且人員符合這兩個條件，即會在兩個對象中計算並追蹤此訪客。 因此，對象中的訪客總數和活動中的訪客數並不相符。
* **啟動活動之前先設定對象。** 無法回溯擷取對象資料。 當在活動開始之前未設定對象篩選器，然後在活動執行一段時間後使用對象篩選器時，則不會收集已通過的資料。
* **從兩個到四個對象開始。** 著重於基本資訊，例如流量來源。
* **視需要重新命名對象。** 您可以在不影響資料的情況下重新命名對象，讓對象名稱在正在收集的結果中更有意義，即使活動在使用中也一樣。
* **輸入精確值。** 對象篩選值區分大小寫。 例如，針對篩選城市的對象，使用&quot;OR&quot;條件來包含可能的拼字與大小寫變化，例如&quot;Vienna&quot;、&quot;vienna&quot;、&quot;wien&quot;和&quot;Wien&quot;。
* **從[!UICONTROL 對象]清單建立的對象可重複使用。** 在活動中建立的對象無法重複使用。

## 設定對象及製作報表 {#set-up-audiences}

下表列出設定及報告對象的工作，以及說明這些工作的頁面：

| 任務 | 主題 |
|--- |--- |
| 建立適當的活動或測試。 | [活動和測試](/help/main/c-intro/target-key-concepts.md) |
| 必要的話，建立客群。 | [建立客群](/help/main/c-target/c-audiences/create-audience.md) |
| 必要的話，合併多個客群。 | [合併多個客群](/help/main/c-target/combining-multiple-audiences.md) |
| 在活動的「目標與設定」頁面上套用對象。 | A/B測試、體驗鎖定目標和多變數測試： [目標與設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization： [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>建議： [建議活動設定](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>活動設定： [活動設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| 檢視含有對象篩選條件相關資訊的報表。 | [報表設定](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}

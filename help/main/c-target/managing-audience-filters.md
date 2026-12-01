---
keywords: 鎖定目標；對象篩選；對象；篩選
description: 瞭解如何在[!DNL Adobe Target]中使用對象篩選器來檢視共用特性之訪客的資料。
title: 報表中可以使用對象篩選器嗎？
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
source-git-commit: b432211b33d700e8a06c8433734f465fd80481e2
workflow-type: tm+mt
source-wordcount: '479'
ht-degree: 59%
---
# 報表的客群篩選條件

[!DNL Adobe Target]中的對象篩選器（或稱對象）是指共用特定特性或一組特性的訪客群組。

使用對象篩選條件來指定用於報表的對象。 您可以選取對象，並比較其效能與整體流量。 您可能想要與一般流量進行比較，以瞭解獲勝者在各種流量來源下是否不同。 對象篩選器可協助您探索可能以不同內容為目標的對象。 在許多情況下，單一成功者並不適用於所有流量。

例如，從特定搜尋引擎到達頁面的訪客可歸為一個對象。 其他對象可依據性別、年齡、地點、註冊狀態、購買歷史記錄，或您幾乎可以為訪客收集的任何其他詳細資料。 使用對象篩選條件來分隔訪客流量，並比較每個流量區段的體驗效能。

在規劃對活動使用對象篩選條件時，請考量下列準則：

* **訪客可以位於多個對象中。** 如果設定了兩個對象（例如，「新訪客」和「來自Google的訪客」），且人員符合這兩個條件，即會在兩個對象中計算並追蹤此訪客。 因此，對象中的訪客總數和活動中的訪客數並不相符。
* **啟動活動之前先設定對象。** 無法回溯擷取對象資料。 如果您在啟動活動之前未設定客群篩選條件，然後在活動執行一段時間後，又決定使用客群篩選條件，則無法收集已成過去的資料。
* **從兩個到四個對象開始。** 著重於基本資訊，例如流量來源。
* **視需要重新命名對象。** 您可以在不影響資料的情況下重新命名對象，讓對象名稱在正在收集的結果中更有意義，即使活動在使用中也一樣。
* **輸入精確值。** 對象篩選值區分大小寫。 例如，若您使用客群來篩選城市，則應使用 &quot;OR&quot; 條件來包含可能的拼字與大小寫變化，例如 &quot;Vienna&quot;、&quot;vienna&quot;、&quot;wien&quot; 和 &quot;Wien&quot;。
* **從[!UICONTROL 對象]清單建立的對象可重複使用。** 在活動中建立的對象無法重複使用。

下列幾節提供有關設定和報告對象的詳細資訊:

| 任務 | 主題 |
|--- |--- |
| 建立適當的活動或測試。 | [活動和測試](/help/main/c-intro/target-key-concepts.md) |
| 必要的話，建立客群。 | [建立客群](/help/main/c-target/c-audiences/create-audience.md) |
| 必要的話，合併多個客群。 | [合併多個客群](/help/main/c-target/combining-multiple-audiences.md) |
| 在活動的「目標與設定」頁面上套用客群。 | A/B測試： [目標與設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)<br>Automated Personalization： [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>體驗鎖定目標： [目標與設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)<br>多變數測試： [目標與設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>建議： [建議活動設定](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>活動設定： [活動設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| 檢視含有客群篩選條件之相關資訊的報表。 | [報表設定](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}

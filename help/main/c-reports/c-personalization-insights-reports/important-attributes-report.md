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
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 7%
---
# [!UICONTROL 重要屬性]報告 {#important-attributes-report}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何存取和解釋&#x200B;**[!UICONTROL 重要屬性]**&#x200B;報告，其中顯示對AP或AT活動的個人化模型影響最大的屬性。

>[!ENDSHADEBOX]

**[!UICONTROL 重要屬性]**&#x200B;報告是兩個&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報告之一，可供&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]** (AT)活動的使用者使用。 在不同的活動中，不同屬性對於模型決定個人化的方式或多或少都有不同的重要性，此報表會顯示影響模型的排名最前的屬性及其相對重要性。

有關活動必須符合以顯示報表的需求，請參閱[考量事項](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations)。

## 存取報告 {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

若要存取報告，請依照[存取報告](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports)中的步驟操作，然後按一下&#x200B;**[!UICONTROL 重要屬性]** （![重要屬性圖示](/help/main/assets/icons/ViewList.svg) ）圖示。 您啟動活動後的至少15天內，報表才可供使用。

![重要屬性圖示](../assets/attributes_report.png)

可用的日期範圍是15天、30天和60天。 當您以CSV格式下載報表時，下載內容會包含前100個屬性的完整清單，而UI中的報表僅包含前10個屬性。 如果您要尋找的屬性不在報表中，這並不意味著屬性不會影響活動。 這僅表示該屬性未成為前100個屬性的清單。

## 解譯報表

下表說明如何解譯報表並描述其元素:

| 元素 | 詳細資料 |
|--- |--- |
| 橫條圖 | 熒幕頂端的多色橫條圖可讓您視覺化相對重要性分數。 每個顏色都會對應至表格中個別屬性旁的點。 您也可以將滑鼠游標停留在長條圖中的特定顏色上，以檢視它所代表的屬性。 前100個屬性的重要性分數加起來達100%。 如需如何新增[!DNL Target]個人化模型可使用的屬性的詳細資訊，請參閱[上傳Target Personalization演演算法的資料](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)。 |
| 模型屬性排名圖表 | **模型屬性排名**&#x200B;圖表包含對[!DNL Target]個人化模型如何決定要向每位訪客顯示哪些內容最重要的前10個屬性。 重要性分數會顯示相對於前100個屬性，特定屬性在此活動中對個人化模型的重要性。 |

## 常見問題集 {#section_740910A52FA646B4AC9452F98C2F5719}

下列問題適用於&#x200B;**[!UICONTROL 重要屬性]**&#x200B;報表。 若為同時適用於&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報表的問題，請參閱[常見問題](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions)。

+++ 「重要屬性」報表中的屬性重要性分數是多少？

報表&#x200B;**屬性重要性排名**&#x200B;部分中的重要性分數會顯示演演算法決定如何將所有訪客分割為其所識別的區段時，認為最重要的變數。 系統會針對模型使用的前100個屬性，分別指定百分比分數。

+++

+++ 我可以移除不希望模型用於訓練的屬性嗎？

是. **[!UICONTROL 模型API]** （也稱為Blocklist API）可讓使用者檢視和管理機器學習模型中用於&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]** (AT)活動的屬性清單（也稱為功能）。 若要排除模型使用的一個或多個屬性，請使用模型API將這些屬性新增到封鎖清單中。

如需詳細資訊，請參閱[模型API概觀](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=zh-Hant){target=_blank}。 若要使用API來封鎖屬性，請參閱[模型API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=zh-Hant){target=_blank}。

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}

---
keywords: 鎖定目標；AP報表；自動個人化報表；活動層級報表；選件層級報表；選件詳細資料報表；faq
description: 瞭解如何解譯Adobe Target中的Automated Personalization摘要報表。 您可以從此報表切換至「自動化區段」和「重要屬性」報表。
title: 如何使用Automated Personalization摘要報表？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '702'
ht-degree: 20%
---
# Automated Personalization 摘要報表

在[!DNL Adobe Target]中進行[!UICONTROL Automated Personalization]活動的使用者可以使用專門的摘要報告。

>[!NOTE]
>
>[!UICONTROL Automated Personalization]屬於[!DNL Target Premium]解決方案的一部分。 沒有[Target Premium授權](/help/main/c-intro/intro.md#premium)的[!DNL Target Standard]不包含此專案。

1. 按一下&#x200B;**[!UICONTROL 「活動」]**，從清單中按一下所需的[!UICONTROL 「自動個人化」]活動，然後按一下&#x200B;**[!UICONTROL 「報表」]**&#x200B;標籤。

   如果您有許多活動，請按一下篩選器（![篩選器圖示](/help/main/assets/icons/Filter.svg)）圖示，以篩選清單，方法是從[!UICONTROL 型別]、[!UICONTROL 狀態]、[!UICONTROL 報告Source]、[!UICONTROL 體驗撰寫器]、[!UICONTROL 量度型別]和[!UICONTROL 活動Source]下拉式清單中選取選項。

1. （選擇性）按一下「**[!UICONTROL 下載]**」（「![下載」圖示](/help/main/assets/icons/Download.svg)）圖示，下載依所有可用成功量度劃分的摘要檢視（例如比較控制與鎖定流量）。

[!UICONTROL 自動個人化]提供下列報表:

* 活動層級
* 選件層級
* 自動化區段
* 重要屬性

## 活動層級報表 {#section_6F72FC5C790B4492B3DCECBFFA971337}

[!UICONTROL 活動層級]報表會比較使用[!UICONTROL 自動個人化]演算法與隨機提供內容 (控制) 兩者的彙總效能。

A/B 測試結果解釋的標準規則 (包括提升度、信賴度、趨勢、期間等等) 仍然適用。 如需解譯結果的詳細資訊，請參閱[A/Bn測試中的統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

## 選件層級報表 {#section_CAA6409879E349C6906E2BE8156D87A1}

隨機森林 (Random Forest) 體驗的[!UICONTROL 選件層級]報表中，會比較每個套用演算法的選件與同樣的隨機提供選件 (控制) 兩者的效能。 因此，在此檢視中，選件不應該相互比較。

按一下體驗演演算法（隨機森林或控制）以檢視[!UICONTROL 選件層級]報表。

>[!NOTE]
>
>時鐘圖示表示演演算法模型仍在建立中。 勾號圖示表示已建立基礎演演算法。

選件會顯示在[報表群組](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md)中，而且這些報表群組可以收合和展開。 按一下表格中的&#x200B;**[!UICONTROL 控制項]**&#x200B;或&#x200B;**[!UICONTROL 目標鎖定]**，以依據報表群組而非選件來檢視彙總資訊。

## 自動化區段

按一下「[!UICONTROL 自動化區段]」圖示。 此報表會顯示不同訪客對您的AP/AT活動中的選件/體驗有何不同回應。 此報表顯示 Target 的個人化模型定義之不同自動化區段如何回應活動中的產品建議/體驗。

如需詳細資訊，請參閱[自動化區段報表](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)。

## 重要屬性

按一下[!UICONTROL 重要屬性]圖示。 此報表說明在不同的活動中，不同屬性對於模型決定個人化的方式有多大（或多少）重要性。 此報表顯示影響模型及其相對重要性的常見屬性。

如需詳細資訊，請參閱[重要屬性報表](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。

## 常見問題集

### 活動層級和選件層級報表之間的資料為何不同？

**[!UICONTROL 活動層級]報告**：在[!UICONTROL 活動層級]報告上記錄的造訪會擷取控制體驗與「已鎖定目標」流量的造訪次數。 目標流量包括探索流量和個人化流量的混合。

**選件層級報表**： [!UICONTROL 選件層級]報表上記錄的曝光數，會擷取每個選件的曝光數。 因此，在具有多個位置的活動中，所有報表群組在[!UICONTROL 選件層級]報表中記錄的造訪總數等於[!UICONTROL 活動層級]報表中針對「控制」或「目標」流量記錄的造訪次數乘以活動中位置總數。 在預設內容為可用選項的位置中發生的預設內容閱聽，會記錄在「預設內容」選件群組中。 取消指派給報表群組的優惠方案曝光次數，會記錄在「未分組」優惠方案群組中。

>[!NOTE]
>
>[!UICONTROL 選件層級]報表中記錄的曝光次數可能不是[!UICONTROL 活動層級]報表中記錄的造訪次數的整數倍。 這是因為在網際網路上擷取報表資料流量時發生輕微差異（一般差異率低於5%）。 因此，當活動中的可用位置數量在活動啟動後有所變更時，曝光次數不會是確切的倍數。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}

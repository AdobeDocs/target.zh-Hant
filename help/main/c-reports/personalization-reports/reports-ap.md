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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '758'
ht-degree: 5%
---
# Automated Personalization 摘要報表 {#ap-summary-reports}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何顯示和解讀&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活動的&#x200B;**[!UICONTROL 活動層級]**&#x200B;和&#x200B;**[!UICONTROL 選件層級]**&#x200B;摘要報告。

>[!ENDSHADEBOX]

在[!DNL Adobe Target]中進行&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活動的使用者可以使用專門的摘要報告。 他們會在活動層級和每個選件層級，將個人化演演算法的效能與隨機提供的內容進行比較。

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]**&#x200B;屬於[!DNL Target Premium]解決方案的一部分。 沒有[Target Premium授權](/help/main/c-intro/intro.md#premium)的[!DNL Target Standard]不包含此專案。

## 顯示報表

可從活動的&#x200B;**[!UICONTROL 報告]**&#x200B;索引標籤取得報告。

1. 存取&#x200B;**[!UICONTROL 活動]**&#x200B;功能表，並從清單中選取所需的&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活動。

1. 存取&#x200B;**[!UICONTROL 報表]**&#x200B;功能表。

1. （選擇性）按一下「**[!UICONTROL 下載]**」（「![下載」圖示](/help/main/assets/icons/Download.svg)）圖示以下載依所有可用成功量度劃分的摘要檢視（例如控制與鎖定的流量比較）。

**[!UICONTROL 自動個人化]**&#x200B;提供下列報表:

| 報表 | 詳細資料 |
|--- |--- |
| **[!UICONTROL 活動層級]** | 請參閱[活動層級報表](#section_6F72FC5C790B4492B3DCECBFFA971337)。 |
| **[!UICONTROL 選件層級]** | 請參閱[選件層級報表](#section_CAA6409879E349C6906E2BE8156D87A1)。 |
| **[!UICONTROL 自動化區段]** | 請參閱[Personalization前瞻分析報表](#personalization-insights-reports)。 |
| **[!UICONTROL 重要屬性]** | 請參閱[Personalization前瞻分析報表](#personalization-insights-reports)。 |

下圖會反白顯示開啟報表的圖示：

![反白顯示檢檢視示的Automated Personalization活動的報表工具列](/help/main/c-reports/assets/summary-report-ap.png)

## 活動層級報表 {#section_6F72FC5C790B4492B3DCECBFFA971337}

**[!UICONTROL 活動層級]**&#x200B;報告會比較&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;演演算法的彙總效能與隨機提供內容（控制）的彙總效能。

A/B 測試結果解釋的標準規則 (包括提升度、信賴度、趨勢、期間等等) 仍然適用。 如需解譯結果的詳細資訊，請參閱[A/Bn測試中的統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

## 選件層級報表 {#section_CAA6409879E349C6906E2BE8156D87A1}

隨機森林體驗的&#x200B;**[!UICONTROL 選件層級]**&#x200B;報告會比較每個演演算法套用選件與相同隨機提供選件（控制）的效能。 因此，請勿在此檢視中比較彼此的優惠方案。

按一下體驗演演算法（隨機森林或控制）以檢視&#x200B;**[!UICONTROL 選件層級]**&#x200B;報表。 下列圖示表示演演算法模型的狀態：

| 圖示 | 含義 |
|--- |--- |
| 時鐘 | 演演算法模型仍在建立中。 |
| 勾號 | 已建立基礎演演算法。 |

選件會顯示在[報表群組](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md)中，而且這些報表群組可以收合和展開。 按一下表格中的&#x200B;**[!UICONTROL 控制項]**&#x200B;或&#x200B;**[!UICONTROL 鎖定目標]**，以檢視依報表群組而非選件彙總的資訊。

## 個人化洞察報告 {#personalization-insights-reports}

**[!UICONTROL 自動化區段]**&#x200B;和&#x200B;**[!UICONTROL 重要屬性]**&#x200B;圖示會開啟兩個&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;報表。 **[!UICONTROL 自動化區段]**&#x200B;報表顯示[!DNL Target]個人化模型定義的自動化區段如何回應活動中的選件和體驗。 **[!UICONTROL 重要屬性]**&#x200B;報告會顯示影響模型的前幾個屬性及其相對重要性。 如需詳細資訊，請參閱[自動化區段報表](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)和[重要屬性報表](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。

## 活動層級與選件層級資料之間的差異

這兩個報表的資料不同，因為每個報表計數的元素不同。

### 活動層級報表

**[!UICONTROL 活動層級]**&#x200B;報表中記錄的造訪次數是控制體驗（或體驗）與「已鎖定目標」流量的造訪次數。 目標流量包括探索流量和個人化流量的混合。

### 選件層級報表

**[!UICONTROL 選件層級]**&#x200B;報表中記錄的曝光次數是每個選件的曝光次數。 因此，在具有多個位置的活動中，所有報表群組在&#x200B;**[!UICONTROL 選件層級]**&#x200B;報表中記錄的造訪總數，等於&#x200B;**[!UICONTROL 活動層級]**&#x200B;報表中針對「控制」或「目標」流量記錄的造訪數，再乘以活動中的位置總數。

在預設內容為可用選項的位置中發生的預設內容閱聽，會記錄在「預設內容」選件群組中。 未指派給報表群組的優惠方案曝光次數會記錄在「未分組」優惠方案群組中。

>[!NOTE]
>
>**[!UICONTROL 選件層級]**&#x200B;報表中記錄的曝光次數可能不是&#x200B;**[!UICONTROL 活動層級]**&#x200B;報表中記錄的造訪次數的整數倍。 這是因為在網際網路上擷取報表資料流量時發生輕微差異（一般差異率低於5%）。 當活動可用位置數量在活動啟動後有所變更時，曝光次數也不是精確倍數。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}

---
keywords: 疑難排解；量度差異；FAQ；報表；新訪客；新訪客；舊訪客；舊訪客；回訪；新造訪
description: 探索有關Adobe [!DNL Target]報告的常見問答清單。
title: 哪裡可以找到有關[!DNL Target]報表問題的解答？
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1382'
ht-degree: 9%
---
# 報表常見問題集 {#reporting-faq}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;尋找有關[!DNL Adobe Target]如何計算訪客和造訪次數，以及有關報表所顯示資料的常見問題解答。

>[!ENDSHADEBOX]

此頁面回答有關[!DNL Adobe Target]中報表的常見問題。 第一節　說明新訪客和回訪訪客量度如何計算，以及隨之而來的問題涵蓋遺失、減少或不均衡的報表資料。

## 新訪客和回訪訪客的計數方式 {#methodology}

只要新訪客在網站上處於作用中狀態，該訪客的第一次造訪就會持續。 如果訪客閒置30分鐘或更長時間，工作階段會重設。 重設後，該訪客會在下次造訪時成為回訪訪客，或是在訪客閒置30分鐘後再次成為作用中訪客時。

如果訪客在網站中一整天每29分鐘瀏覽一次，則會計為當天的新訪客。 工作階段絕不會重設，因為訪客不會超過30分鐘的臨界值。

以下區段將更詳細地說明新訪客和回訪訪客的計數方式，並舉例說明為何這兩個區段的總和並不一定等於訪客總數。

### 新訪客

如果符合下列條件之一，則訪客會包含在「新訪客」區段：

* 這是訪客第一次造訪網站。
* 這是訪客自Cookie清除後第一次造訪網站。
* 這是訪客自[訪客設定檔存留期](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md)以來第一次造訪網站。

### 再度訪問的訪客

如果訪客先前造訪網站，離開至少30分鐘，並使用相同的Cookie返回網站，則該訪客會納入「回訪訪客」區段。 只要訪客在設定檔存留期內回訪，就表示該訪客為回訪訪客。

例如，假設您的設定檔存留期設為14天（預設值）。 如果符合下列條件，則訪客會納入「回訪訪客」區段：

* 該訪客首次造訪網站，即被記錄為「新訪客」。
* 訪客離開網站，但六天後回訪。

設定檔存留期設為14天，因此此訪客會包含在「回訪訪客」區段中。 如果訪客在該六天時段內刪除了Cookie，則該訪客會包含在「新訪客」區段中。

### 量度計數之間的差異範例

**範例1**：如果將這兩個區段套用至活動，則「新訪客」區段和「再度訪問的訪客」區段並非總和訪客總數。 請根據上述新訪客和回訪訪客的條件，考量下列範例：

* 訪客首次造訪網站，即計為新訪客。
* 當回訪訪客符合條件時，訪客即會返回網站，並計為回訪訪客。

即使訪客同時計入新訪客和回訪訪客區段，此訪客仍會在活動的整體訪客計數中計為單一訪客。

**範例2**：新訪客和回訪訪客計數之間的差異也取決於您如何設定活動的[成功量度](/help/main/c-activities/r-success-metrics/success-metrics.md)。 例如：

數個新訪客造訪您的網站，並符合活動的資格。 這些新訪客會計入「新訪客」區段，而且所有新訪客都會在該活動中記錄一次造訪。

有些訪客達到轉換量度，該量度已設定為&#x200B;**[!UICONTROL 增加計數以及讓使用者留在活動中]**。 如果部分訪客多次達到轉換量度，轉換量度不會增加。 然而，透過此設定，某些訪客可能會到達轉換量度，然後導覽回首頁，這讓他們再次符合活動資格並記錄新的造訪。

## 更多問題

+++ 體驗鎖定目標(XT)報表包含控制體驗的量度

XT 活動應一律都有控制體驗。 如果您以類似&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動（這是相當常見的案例）的方式使用XT活動，控制體驗資料會很實用。 如果控制體驗資料在報表中並不實用，您可以加以忽略。

+++

+++ Target中的造訪次數低於其他Adobe Experience Cloud解決方案

由於下列原因，[!DNL Target]報告的量度數字（例如造訪）一律低於其他[!DNL Experience Cloud]解決方案中報告的數字：

* [!DNL Target] 只會計算活動合格訪客的造訪次數。 其他解決方案會針對顯示頁面的訪客來計算造訪次數，而不在乎將他們帶到頁面的活動。
* 不同的活動可能會爭奪相同的位置（互斥）。 因此，訪客在網頁上會看到不同內容，因而影響 [!DNL Target] 所報告的量度數字。

+++

+++ 沒有可用於活動報表的資料

如果活動的內容成功傳送給訪客，但其報表不含任何資料，您可能會看到下列錯誤訊息：「沒有可用於所選報表設定的資料。」

活動報表中可能遺失資料，原因如下：

| 原因 | 檢查內容 |
|--- |--- |
| 未在報表設定中選取正確的環境 | 請確定在報表設定中選取了正確的環境（[主機群組](/help/main/administrating-target/hosts.md)）。 如果選取開發環境，則可能無法使用報表資料。 如需環境的詳細資訊，請參閱[主機](/help/main/administrating-target/hosts.md#hosts)。 |
| 沒有流量分配給控制體驗 | 確保使用具有流量的體驗作為控制體驗。 如需有關如何更新&#x200B;**[!UICONTROL Automated Personalization]** (AP)活動以及將控制體驗變更為接收流量的體驗的詳細資訊，請參閱[Select控制體驗](/help/main/c-activities/t-automated-personalization/experience-as-control.md)。 |

若要更正報表設定中的任一原因：

1. 按一下&#x200B;**[!UICONTROL 「活動」]**，從清單中按一下所需的活動，然後按一下&#x200B;**[!UICONTROL 「報表」]**&#x200B;標籤。
1. 按一下齒輪圖示進行報表設定。

   ![A/B 設定對話方塊](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. 更新適用的設定：

   * 從&#x200B;**[!UICONTROL 控制]**&#x200B;下拉式清單中，選取接收流量的體驗。
   * 從&#x200B;**[!UICONTROL 「環境」]**&#x200B;下拉式清單中，選取&#x200B;**[!UICONTROL 「生產」]**。

1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

+++

+++ A/B或MVT活動中的體驗之間流量分割不平均

例如，流量分割設定為50/50或25/25/25/25，但報表中的體驗之間的分佈差異極大。 [!DNL Target]報表中有幾個不平均訪客計數可解釋的原因：

* 首次啟動[!DNL Target]活動時，流量分佈可能會不平均，因為[!DNL Target]用來最佳化體驗傳遞的邊緣節點架構。 最佳實務是給予活動一些時間以收集更多資料，而分佈會正常化。 如需[!DNL Adobe Target]架構和邊緣節點的詳細資訊，請參閱[Adobe Target運作方式](/help/main/c-intro/how-target-works.md)。
* [!DNL Target]是以訪客為基礎的系統，且A/B或MVT測試的流量分佈會指派給訪客層級。 如果您在[!DNL Target]或[!DNL Analytics]中，而且使用&#x200B;**[!UICONTROL 造訪]**&#x200B;量度，流量分佈可能會因此呈現不平均的狀態，因為某些訪客可能會有多個造訪。 訪客是評估活動效能時的標準標準化量度。
* A/B和MVT測試的最佳實務是保持流量分割均勻。 在測試期間變更體驗之間的流量分佈（例如，從90/10到50/50）可能會導致體驗之間的訪客不平均。 低流量的體驗可能永遠無法「趕上」。

如果您遵循這些最佳實務，而且流量分割不會隨著時間正常化，請檢查下列專案：

* 您使用最新的at.js資料庫嗎？ 如需目前版本和相關發行說明的詳細資訊，請參閱[at.js版本詳細資料](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}。
* 這是重新導向測試嗎？ 在頁面上引發的標籤計時錯誤可能會導致不平均的流量分割，尤其是當[!DNL Analytics]是[!DNL Target]活動的資料來源時。 如需使用Analytics for Target (A4T)修正重新導向活動上不平均流量分佈的詳細資訊，請參閱[重新導向選件 — A4T常見問題集](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)。

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}

---
keywords: a4t;A4T;使用 Analytics 作為 Target 的報告來源
description: 瞭解如何在Adobe [!DNL Target]中設定使用Adobe Analytics作為報表來源(A4T)的活動。
title: 建立使用 Analytics 作為報告來源的活動
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 11%
---
# 建立使用 Analytics 作為報告來源的活動 {#create-a4t-activity}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在[!DNL Adobe Target]中建立使用[!DNL Adobe Analytics]作為報告來源(A4T)的活動。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的活動可以使用[!DNL Adobe Analytics]作為報表來源(A4T)。 建立此類活動與設定一般[!DNL Target]活動類似，但有一些重要差異。 例如，在建立活動時無法選取報表的區段，因為檢視報表時可套用[!DNL Analytics]中所有可用的區段。

## 開始之前 {#before-you-begin}

設定使用[!DNL Analytics]作為報表來源的活動之前，請先建立活動的目標，例如提高每位訪客帶來的收入(RPV)或增加購物車的點按次數。 選擇活動的最終成功量度。 在[!DNL Analytics]中隨時可以選取更多量度，但仍須指定測試預期會影響的特定量度。

## 考量事項 {#a4t-activity-considerations}

以下幾點說明A4T活動與一般活動的不同之處。

### 活動名稱

* 如果使用[!DNL Analytics]作為報表來源，活動名稱不能包含「%」字元。
* 使用A4T報告的兩個不同[工作區](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)的活動不可使用相同的活動名稱。

### 活動目標 {#activity-goal}

每個活動都需要成功量度作為目標。 目標是代表活動成功的轉換活動。 最佳實務是，請勿在沒有目標的情況下執行測試，以特定方式改善。 在評估測試結果時，設定目標不會防止使用其他量度。 然而，目標是提醒您活動要改善的一件事。

自訂[!DNL Target]型量度可以傳送至[!DNL Analytics]，而非僅依賴[!DNL Analytics]資料。 例如，按一下[!DNL Analytics]通常不會追蹤的頁面即可受到監視。 此自訂量度會自動從[!DNL Target]伺服器傳送至[!DNL Analytics]，並在[!DNL Analytics]的量度選擇器中顯示為「[!DNL Target]轉換」量度。 使用[!DNL Analytics]個量度時，[!DNL Target]轉換量度是空的。

### 目標之後的訪客

訪客達到目標後仍留在活動中。 訪客會繼續看見活動內容，但不會計為新的活動專案。

### 報表對象

當[!DNL Analytics]設為報表來源後設定活動時，沒有選項可用來設定報表對象。 [!DNL Target]活動報表中有[!DNL Analytics]個可用區段。

## 建立活動 {#create-activity}

下列步驟會建立其報表以[!DNL Analytics]資料為基礎的活動。 如需A4T命名規則，請參閱[考量事項](#a4t-activity-considerations)。

1. 按一下&#x200B;**[!UICONTROL 「建立活動」]**。

1. 選取活動類型並開始設定活動。

   若要建立&#x200B;**[!UICONTROL 自動分配]**&#x200B;或&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動，請參閱自動分配和自動鎖定目標活動的[A4T支援](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)。

1. 在活動建立流程的&#x200B;**[!UICONTROL 設定]**&#x200B;步驟中，選擇&#x200B;**[!UICONTROL Adobe Analytics]**&#x200B;並指定公司。
   ![](assets/campaign_creation_1.png)

1. 選擇一個報表套裝。

   任何可在[!DNL Analytics]中使用的報表套裝都可以選擇。 報表套裝會定義可在何處使用收集到的資料。 報表套裝清單中未包括虛擬報表套裝。

   +++ 報表套裝選取的疑難排解

   **沒有可用的報表套裝，儘管帳戶已正確設定。** 檢查[!DNL Analytics]公司。 如果[!DNL Adobe Experience Cloud]帳戶繫結至超過一個[!DNL Analytics]公司，請登出[!DNL Target]，然後在正確的公司底下登入[!DNL Analytics]。 然後返回[!DNL Target]，報表套裝便會載入。

   **未列出預期的報表套裝。** 只有布建為連線至[!DNL Target]的報表套裝才可供選取。 請先登出並重新登入[!DNL Adobe Experience Cloud]，然後再試一次。 如果清單中仍遺漏一或多個報表套裝，[請聯絡客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

   +++

1. 指定追蹤伺服器。 請參閱[使用Analytics追蹤伺服器](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server)。

1. 定義體驗。

1. 指定活動目標。 可以選擇[!DNL Analytics]量度選擇器中可用的任何[!DNL Analytics]量度。 如需詳細資訊，請參閱[活動目標](#activity-goal)。

1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}

---
keywords: faq;常見問題集;analytics for target;a4T;活動設定
description: 為[!DNL Target] (A4T)使用Analytics時尋找有關活動設定的問題解答。 A4T可為[!DNL Target]個活動啟用Analytics報告。
title: 活動設定 - A4T 常見問答集
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 9%
---
# 活動設定 - A4T 常見問答集 {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解使用[!DNL Analytics]做為[!DNL Target] (A4T)的報告來源時，有關活動設定、報告來源和目標量度的常見問題解答。

>[!ENDSHADEBOX]

此頁面回答有關活動設定以及使用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源的常見問題。

## 活動型別、名稱和目標

+++ 支援Analytics作為報表來源(A4T)的活動型別

如需完整清單，請參閱 [Adobe Analytics 作為 Adobe Target (A4T) 的報表來源](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t)中的「支援的活動類型」。

+++

+++ 來自不同工作區的兩個活動使用相同活動名稱

請勿對使用A4T報表之不同[工作區](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)中的兩個活動使用相同的活動名稱。

雖然[!DNL Target]為報表來源時支援此功能，但當&#x200B;**[!UICONTROL Analytics for Target]**&#x200B;為報表來源時，不支援對兩個活動使用相同的活動名稱。

+++

+++ 無法存取目標量度的進階設定

對於使用[!DNL Analytics]作為報告來源(A4T)的活動，目標量度會在每次曝光&#x200B;**設定上使用**&#x200B;[!UICONTROL &#x200B;遞增計數並保留活動中的使用者&#x200B;]&#x200B;**和**。 這些設定是&#x200B;*不可設定的*。

如需詳細資訊，請參閱[量度定義 — A4T常見問題集](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)中的「目標量度無法存取進階設定」。

+++

## 報表來源和資料

+++ 建立活動時，無法選取Analytics作為報表來源

**[!UICONTROL 報告設定]**&#x200B;選項可以在&#x200B;**[!UICONTROL 管理]**&#x200B;中變更。

1. 在[!DNL Target]中，按一下&#x200B;**[!UICONTROL 管理]**。

1. 在&#x200B;**[!UICONTROL 「用於報表的 Experience Cloud 解決方案」]**&#x200B;下拉式清單中，按一下&#x200B;**[!UICONTROL 「為每個活動選取」]**。

   ![為每個活動選取影像](assets/select-per-activity.png)

接著會在&#x200B;**[!UICONTROL 目標與設定]**&#x200B;畫面中啟用&#x200B;**[!UICONTROL 報告Source]**&#x200B;下拉式清單，以用於建立和編輯活動。

若要一律使用[!DNL Analytics]作為報表來源，請從&#x200B;**[!UICONTROL 管理]**&#x200B;的下拉式清單中選取&#x200B;**[!UICONTROL Adobe Analytics]**。

+++

+++ 剛建立的活動沒有資料進入

建立活動時，[!DNL Target]會將分類檔案傳送至[!DNL Analytics]。 雖然[!DNL Analytics]正在擷取及處理資料，但只有在更新分類檔案後，才會顯示在報表中。 此程式可能需要24到72小時的時間才能完成。 如果資料在72小時後仍未顯示，[請連絡客戶服務](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

當已知活動的啟動日期時，可以提前幾天建立活動，並在儲存活動時傳送分類。 於是，啟動後資料即會立即出現在報表中。 請注意，在[!DNL Analytics]中處理資料需要45到90分鐘。

+++

## 自動鎖定目標和自動分配

+++ 在使用A4T的自動鎖定目標活動中，在鎖定和控制體驗之間切換的訪客

假設訪客的visitorId在兩次造訪之間不會變更，即屬以下情況。

如果流量分配百分比在活動期間調整，訪客可能會在目標鎖定和控制體驗之間移動。

如果百分比未在活動期間調整，一開始看到控制項的訪客一律會傳送至控制項。 傳送至目標體驗的訪客一律會傳送至目標體驗。

* 如果機器學習模型判斷不同的體驗與新造訪相關，則訪客在進入鎖定目標的流量「貯體」後，可以經由造訪傳送至不同的體驗。
* 在指派給流量的控制「貯體」後，訪客一律會看到相同的體驗，因為體驗指派是根據訪客的visitorId的確定性偽隨機雜湊。

+++

+++ 以區段作為自動分配活動中最佳化目標的二項式Analytics量度

已套用區段的[!DNL Analytics]量度無法用作&#x200B;**[!UICONTROL 自動分配]**&#x200B;活動中的最佳化目標。 做為因應措施，請定義達成相同目標的自訂事件，並將其作為最佳化目標量度。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}

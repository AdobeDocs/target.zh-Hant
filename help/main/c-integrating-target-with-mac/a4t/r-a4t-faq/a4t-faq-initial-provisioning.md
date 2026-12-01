---
keywords: faq;常見問題集;analytics for target;a4t;佈建;adobe Experience Cloud
description: 尋找經常詢問關於為[!DNL Target] (A4T)布建Analytics （可為[!DNL Target]活動啟用Analytics報告）問題的回答。
title: 初始佈建 - A4T 常見問答集
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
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
source-wordcount: '410'
ht-degree: 9%
---
# 初始佈建 - A4T 常見問答集 {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定多頁A4T活動、如何檢查A4T是否已啟用，以及如何解決布建問題。

>[!ENDSHADEBOX]

此頁面回答有關布建[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源的常見問題。

+++ 設定多頁A4T活動

基本的多頁面A4T使用案例實作如下：

* 在活動登陸URL或頁面上實作[!DNL Target]和[!DNL Analytics]的JavaScript資料庫。 實作這兩個解決方案會將[!DNL Target]資料與每個訪客的[!DNL Analytics]資料彙整。 此資料會保留在[!DNL Analytics]中，直到到期為止，預設到期日設為90天。

* 針對只追蹤[!DNL Analytics]量度的網站其餘頁面，實作[!DNL Analytics]。 不需要在這些頁面上實作[!DNL Target]。 系統會自動根據從登陸頁面附加至訪客的[!DNL Target]資訊，將在這些頁面上擷取的[!DNL Analytics]量度，拼接至該訪客最初符合資格的[!DNL Target]活動。

+++

+++ 檢查目標帳戶{#section_4437D284448F4313BF953D4B6EDBACA6}上是否已啟用A4T

定義[!DNL Analytics]活動時，在可以選取報表套裝之前，需要[!DNL Analytics]使用者帳戶和[!DNL Target]使用者帳戶。 必須依照A4T[&#128279;](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions)的許可權中所述來設定使用者帳戶。

當使用者是一個或多個[!DNL Experience Cloud]群組的成員，且這些群組具有[!DNL Analytics]和[!DNL Target]的存取權，並且擁有所有報表套裝的存取權後，使用[!DNL Analytics]建立A/B測試的選項應會顯示在&#x200B;**[!UICONTROL 建立活動]**&#x200B;下。

如果發生佈建問題，請檢查 A4T 是否佈建正確。

+++

+++ 報表套裝未載入、Analytics選項或A4T報表遺失，或Target報表空白

下列問題的根本原因相同：

* 報表套裝未載入。
* [!DNL Analytics]選項未出現在[!DNL Target]中。
* A4T報告未出現在[!DNL Analytics]中。
* [!DNL Target]中的報告是空的。

發生這些問題時，請檢查下列專案：

* 確定[!DNL Analytics]與[!DNL Target]帳戶在[!DNL Experience Cloud]中連結。
* 某些客戶在同一[!DNL Experience Cloud]公司中使用多個[!DNL Analytics]公司登入。 使用多個登入，確定最後登入的[!DNL Analytics]公司是繫結至整合之[!DNL Target]帳戶的公司。
* 在登入[!DNL Experience Cloud]數小時後，[!DNL Analytics]工作階段有時可能會過期。 請登出再登入來再試一次。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}

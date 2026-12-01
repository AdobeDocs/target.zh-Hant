---
keywords: faq;常見問題集;analytics for target;a4t;佈建;adobe Experience Cloud
description: 尋找經常詢問關於為[!DNL Target] (A4T)布建Analytics （可讓您為[!DNL Target]活動使用Analytics報表）問題的回答。
title: 我可以在哪裡找到A4T初始布建的資訊？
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '479'
ht-degree: 57%
---
# 初始佈建 - A4T 常見問題集

此主題包含經常詢問關於布建[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)報表來源問題的回答。

## 如何設定多頁 A4T 活動?

+++回答
若要實作基本多頁 A4T 使用案例:

* 在活動登陸URL/頁面上，實作同時適用於Target和Analytics的JavaScript資料庫。 實作兩種解決方案可拼接 Target 資料與每個訪客的 Analytics 資料。 這些資料會保留在 Analytics 中，直到設為 90 天的預設到期期限過後為止。

* 針對網站上只有追蹤 Analytics 量度的其他頁面，請在這些頁面上實作 Analytics。 不需要在這些頁面上實作 Target。 系統會自動根據上個項目附加至訪客的 Target 資訊，將在這些頁面上擷取的 Analytics 量度，拼接至該使用者最初符合資格的 Target 活動。

+++

## 如何判斷我的[!DNL Target]帳戶是否已啟用A4T？ {#section_4437D284448F4313BF953D4B6EDBACA6}

+++回答
定義 Analytics 活動時，在可以選取報表套裝之前，您同時需要 Analytics 使用者帳戶和 Target 使用者帳戶。 必須依說明文件所述來設定您的使用者帳戶。 請參閱[使用者許可權需求](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#concept_4BC06CAB00BF46FF9362AFE98656B083)。

當您成為具有Analytics和Target存取權的一或多個Experience Cloud群組的成員，並且擁有所有報表套裝的存取權後，您應該會在「**[!UICONTROL 建立活動]**」下看到使用Analytics建立A/B測試的選項。

如果發生佈建問題，請檢查 A4T 是否佈建正確。

+++

## 報表套裝為何沒有載入? {#section_6CC8B2B3568A46C499895EB9811FDC2E}

+++回答
如發生任何這些問題，請檢查下列事項:

* 請確認您的Analytics和Target帳戶已在Experience Cloud中連結。
* 有些客戶在同一Experience Cloud公司中使用多個Analytics公司登入。 如果您使用多個登入，請確定您上次登入的Analytics公司是繫結至Target帳戶以進行整合的公司。
* 如果已登入 Experience Cloud 數小時，Analytics 工作階段有時會到期。 請登出再登入來再試一次。

+++

## 在Target中為何看不到Analytics選項？ {#section_EDD996AFB08B4DB196DD934BE55BF48D}

+++回答
請參閱「為什麼我的報表套裝未載入」? 以上。 此問題的根本原因是相同的。

+++

## 在Analytics中為何看不到A4T報表？ {#section_FEB41E7B7E4F4F78897E4D9F021DEA59}

+++回答
請參閱「為什麼我的報表套裝未載入」? above. 此問題的根本原因是相同的。

+++

## [!DNL Target]中的報告為何空白？ {#section_3837104757464CB488C5A83014A669A1}

+++回答
請參閱「為什麼我的報表套裝未載入」? above. 此問題的根本原因是相同的。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}

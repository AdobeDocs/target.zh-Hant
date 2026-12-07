---
keywords: mbox;mbox3rdPartyId;輪廓同步中;輪廓同步;PCID
description: 瞭解如何使用mbox3rdPartyId，這是您組織的訪客ID，例如會籍ID或您組織的忠誠度計畫。
title: 如何對mbox3rdPartyId使用即時設定檔同步？
feature: Audiences
role: Developer
level: Intermediate, Experienced
exl-id: ed409225-fa35-49da-87d1-1770221f2ae0
TQID: https://experienceleague.adobe.com/72tenrUdLD52p36hO1O70-zhr1Cg0jTVLfKXUR7iNhU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 14%
---
# mbox3rdPartyId 的即時輪廓同步 {#real-time-profile-syncing}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Adobe Target]如何合併使用`mbox3rdPartyId`登入的訪客的設定檔，以及如何將客戶ID傳送至[!DNL Target]。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的`mbox3rdPartyId`是公司的訪客ID，例如公司忠誠計畫的會員識別碼。

當訪客登入公司網站時，公司通常會建立ID，此ID會繫結至訪客的帳戶、熟客卡、會員編號或其他適用識別碼。

當訪客存取已啟用 [!DNL Target] 的頁面時，該訪客會獲派 [!DNL Target] PCID。 如果訪客隨後登入，且實作將`mbox3rdPartyId`傳給[!DNL Target]，[!DNL Target]會將該訪客的`mbox3rdPartyId`與[!DNL Target] PCID連線。

## 設定檔的合併方式 {#how-merged}

下列規則適用於已連線訪客的PCID和`mbox3rdPartyId`的情況：

* 每5-10分鐘會和設定檔存放區同步更新。
* 當訪客的工作階段結束時，合併的資料會取代與`mbox3rdPartyId`相關聯的先前資料，並為該訪客的動作建立完整記錄。
* 如果兩個ID中存在相同的屬性，則儲存在`mbox3rdPartyId`中的屬性會覆寫來自PCID的屬性。 例如，PCID具有category=hats，而`mbox3rdPartyId`具有category=skis，或是訪客在登入前看到體驗A，但體驗B儲存在`mbox3rdPartyId`中。
* 如果訪客在登入前位於某個活動或體驗中，但另一個活動和體驗儲存在`mbox3rdPartyId`中，則登入後，該訪客會放入`mbox3rdPartyId`活動和體驗中。

| PCID (未登入) | mbox3rdPartyId (已登入) | 已合併且儲存至 mbox3rdPartyId |
|---|---|---|
| category=hats | category=skis | category=skis |
|   | store=94103 | store=94103 |
| 活動 1、體驗 A | 活動 1、體驗 B | 活動 1、體驗 B |
| 活動 1 |  | 活動 1 |

訪客登出時，仍維持合併的描述檔。

## 其他識別碼的限制 {#limitations}

若要區分已驗證（登入）使用者與未驗證使用者，請使用[!DNL Adobe Experience Cloud Identity Service] (ECID)而非mbox3rdPartyID。 使用者與mbox3rdPartyID建立關聯後，即使登出後，仍會維持與使用者建立關聯。

在[!DNL Adobe Experience Cloud] ID (ECID)變更（例如訪客變更裝置）的情況下，系統不會追蹤[!DNL Adobe Analytics]目標，即使可能已根據mbox3rdPartyId合併[!DNL Target]設定檔且仍有活動資訊，也是如此。 若為已識別具有相同ECID的訪客（使用相同裝置存取頁面的訪客），[!DNL Analytics for Target] (A4T)應該會如運期般運作。

## 考量事項 {#considerations}

### 具有多個mbox的頁面 {#several-mboxes}

如果頁面包含多個mbox且只有一些使用`3rdPartyID`，則[!DNL Target]不會針對每個訪客請求而具有個別的訪客設定檔/內容。 `3rdPartyID`內容優先於PCID內容。 一個mbox只要傳遞`3rdPartyId`，其內容就會優先於PCID。

例如，訪客在登入前存取頁面且看到某個體驗。 全域mbox未使用`3rdPartyID`。 登入後，訪客看到三個具有子項mbox的體驗之一，其中某些使用`3rdPartyID`。 訪客造訪網站上的各個頁面，然後使用返回按鈕回到登入前所存取的主要頁面，且看到某個不同的體驗。 在此案例中，全域mbox未傳遞`3rdPartyID`，但有一或多個子mbox傳遞。 `3rdPartyID`優先順序高於PCID。

### 將客戶ID傳送至[!DNL Target] {#send-customer-ids}

訪客的客戶ID可使用兩種方法傳送至[!DNL Target]：

| | `mbox3rdPartyId`/`thirdPartyId` | `setCustomerId`/`customerIds` |
| --- | --- | --- |
| **引數名稱** | 使用`targetPageParams`或`targetPageParamsAll`時，`mbox3rdPartyId`是引數名稱。 `thirdPartyId`是直接在傳送API裝載中設定的引數名稱。 | `setCustomerId`是可用於使用者端（瀏覽器）實作的函式，當頁面上有VisitorAPI.js可用時。 `customerIds`是直接在傳送API裝載中設定時(通常是在伺服器端或IOT （物聯網）實作中)所使用的引數名稱。 |
| **識別碼數目** | 此引數中只能傳送一個值。 | 多個ID可以清單形式傳送。 [!DNL Target]僅支援每個TnT ID一個客戶ID，因此使用清單中第一個具有已知別名（在客戶屬性UI中設定的別名）的ID。 |
| **何時使用** | 如果[!DNL Target]是唯一的[!DNL Adobe Experience Cloud]解決方案，且未使用客戶屬性。 | 對於所有其他情況，請使用`setCustomerId`/`customerIds`傳送客戶ID。 |

>[!IMPORTANT]
>
>對單一訪客可交換地使用這兩種方法，可能會導致未驗證和已驗證的[!DNL Target]設定檔合併出現錯誤的設定檔合併。
>
>Adobe不建議同時使用`mbox3rdPartyId`/`thirdPartyId`和`setCustomerID`/`customerIds`。
>
>如果這兩種方法必須互換使用，請確定`setCustomerID`/`customerIds`使用的清單中的第一個ID是`thirdPartyId`/`mbox3rdPartyId`使用的專案，反之亦然。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-3rd-party-id.md}}

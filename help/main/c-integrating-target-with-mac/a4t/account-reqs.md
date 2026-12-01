---
keywords: Analytics作為報表來源；a4t；A4T；需求
description: 瞭解如何使用Analytics for [!DNL Target] (A4T)設定在Adobe [!DNL Target]中建立Adobe Analytics型活動所需的使用者帳戶需求。
title: 使用者權限需求
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 6%
---
# 使用者權限需求 {#a4t-permissions}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解在[!DNL Adobe Target] (A4T)中建立[!DNL Adobe Analytics]型活動的使用者帳戶需求。

>[!ENDSHADEBOX]

在[!DNL Target]中建立[!DNL Analytics]型活動需要[!DNL Analytics]使用者帳戶和[!DNL Target]使用者帳戶。 定義[!DNL Analytics]活動時，必須先設定兩個帳戶，才能選取報表套裝。 下表摘要列出需求，以及之後的各節說明如何滿足這些需求。

| 產品 | 需求 |
|---|---|
| [!DNL Adobe Experience Cloud] | [!DNL Analytics]和[!DNL Target]使用者帳戶已連結至Adobe ID，且使用者是一個或多個[!DNL Experience Cloud]群組的成員，這些群組具有[!DNL Analytics]和[!DNL Target]的存取權。 |
| [!DNL Adobe Analytics] | 使用者擁有報表套裝的存取權，且存取權已授與[!DNL Web Services Access]群組。 |
| [!DNL Adobe Target] | 不需要其他權限。 |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

下列工作會連結使用者帳戶並設定其群組成員資格。 在[!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com)中完成這些作業。

### 將解決方案帳戶連結至Adobe ID

[!DNL Analytics]和[!DNL Target]使用者帳戶必須連結至Adobe ID。

如需詳細資訊，請參閱[組織和帳戶連結](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=zh-Hant)。

### 設定 Experience Cloud 群組成員資格

使用者必須是一個或多個[!DNL Experience Cloud]群組的成員，這些群組具有[!DNL Analytics]和[!DNL Target]的存取權。

如需詳細資訊，請參閱[管理Experience Cloud使用者和產品](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=zh-Hant)。

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

若要在指定的報表套裝上使用A4T，使用者必須擁有該報表套裝的存取權，且必須授與[!DNL Web Services Access]群組的存取權。 下列步驟會檢查報表套裝存取權並設定群組存取權。

1. 在&#x200B;**[!UICONTROL Admin Console]**&#x200B;中，按一下&#x200B;**[!DNL Analytics]**&#x200B;產品設定檔，然後按一下&#x200B;**[!UICONTROL 許可權]**&#x200B;索引標籤。 索引標籤會列出設定檔有權存取的報表套裝。

1. 請確定在[!DNL Target]中使用的報表套裝是使用者產品設定檔中列出的報表套裝之一。

   下圖顯示具有所有報表套裝存取權的產品設定檔：

   ![Admin Console許可權索引標籤](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. 設定&#x200B;**[!UICONTROL Web服務存取]**&#x200B;群組的存取權。 必須具備此存取權才能使用[!DNL Analytics]做為[!DNL Target]的報告來源。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}

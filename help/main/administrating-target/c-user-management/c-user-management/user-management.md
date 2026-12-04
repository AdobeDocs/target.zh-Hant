---
keywords: 新增使用者; 管理使用者; 使用者權限
description: 瞭解如何使用[!DNL Adobe Admin Console]管理[!DNL Adobe Target Standard]中的使用者及其許可權和權利。
title: 管理使用者
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 19%
---
# 管理使用者 {#manage-users}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何分辨哪些使用者管理指示適用於組織，以及如何在[!DNL Adobe Admin Console]中為[!DNL Target Standard]新增使用者、建立使用者群組以及指派角色和許可權。

>[!ENDSHADEBOX]

已在[!DNL Adobe Admin Console]中新增使用者並管理其許可權。 指示取決於組織的授權： [!DNL Target Standard]管理使用者，而[!DNL Target Premium]管理企業&#x200B;**[!UICONTROL 屬性]**&#x200B;和&#x200B;**[!UICONTROL 許可權]**。

{{permissions-update}}

>[!NOTE]
>
>**[!UICONTROL 屬性]**&#x200B;和&#x200B;**[!UICONTROL 許可權]**&#x200B;功能屬於[!DNL Target Premium]解決方案的一部分。 在沒有 [!DNL Target Standard] 授權的 [!DNL Target Premium] 中無法使用。 如需有關進階[!DNL Target] Premium功能的詳細資訊，請參閱[Target Premium](/help/main/c-intro/intro.md#premium)。

## 適用哪些指示 {#license}

若要判斷組織是否擁有Standard或Premium授權，請按一下[!DNL Target] UI頂端的&#x200B;**[!UICONTROL 管理]**&#x200B;連結：

| 授權 | [!DNL Target] UI中的索引標籤 | 指示 |
|---|---|---|
| [!DNL Target Standard] | **[!UICONTROL 使用者]**&#x200B;索引標籤出現（**[!UICONTROL 管理]** > **[!UICONTROL 使用者]**）。 **[!UICONTROL 屬性]**&#x200B;索引標籤未出現（**[!UICONTROL 管理]** > **[!UICONTROL 屬性]**）。 | 依照本頁下列章節的指示，在[!DNL Adobe Admin Console]中新增使用者並指派許可權。 |
| [!DNL Target Premium] | **[!UICONTROL 屬性]**&#x200B;標籤出現（**[!UICONTROL 管理]** > **[!UICONTROL 屬性]**）。 **[!UICONTROL 使用者]**&#x200B;索引標籤未出現（**[!UICONTROL 管理]** > **[!UICONTROL 使用者]**）。 | 遵循[企業使用者許可權](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)和[設定企業許可權](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)中的指示，在[!DNL Adobe Admin Console]中新增使用者並指派許可權。 |

下圖顯示[!DNL Target Premium]帳戶的&#x200B;**[!UICONTROL 管理]**&#x200B;頁面：

![「管理」索引標籤](/help/main/administrating-target/assets/premium.png)

## [!DNL Target Standard]中的使用者 {#standard-users}

[!DNL Target Standard]帳戶的使用者和許可權是在[!DNL Adobe Admin Console]中進行管理。 [!DNL Target] UI列出目前的使用者，但使用者是在Admin Console中新增和管理的。

如需有關管理使用者和許可權的詳細資訊，請參閱[管理產品和設定檔](https://helpx.adobe.com/tw/enterprise/using/manage-products-and-profiles.html)。

開始使用[!DNL Adobe Target]時，[!DNL Adobe Experience Cloud]帳戶中會預先填入ID （結尾是Adobe.com）。 這些ID是供[!DNL Adobe]團隊的成員使用，讓他們可以協助處理新帳戶及使用[!DNL Adobe Target]。 若要取得協助，請像平常一樣聯絡Adobe團隊。

依預設，所有[!DNL Target]使用者一開始皆具有&#x200B;**[!UICONTROL 觀察者]**&#x200B;許可權。

已在&#x200B;**[!UICONTROL 使用者]**&#x200B;清單中識別管理員使用者。 若要變更存取層級，請聯絡其中一位系統管理員使用者。

## 在[!DNL Target]中檢視使用者資訊 {#view-users}

[!DNL Target] UI列出目前的使用者，包括他們在每個工作區的角色和電子郵件地址。 若要檢視&#x200B;**[!UICONTROL 使用者]**&#x200B;頁面，請按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 使用者]**。

>[!NOTE]
>
>如下列章節所說明，若要管理現有使用者或新增使用者，請使用&#x200B;**[!UICONTROL Adobe Admin Console]**。

## 存取 [!DNL Adobe Admin Console] {#access}

在[!DNL Adobe Admin Console]中執行管理使用者的工作。 若要存取主控台：

1. 使用下列其中一個方法:
   * 在[!DNL Target]內，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 使用者]** > **[!UICONTROL 使用者管理]**。
   * 移至[https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/)，然後使用Adobe ID登入（如果尚未登入）。
1. 如果存在多個組織的[!DNL Admin Console for Enterprise]存取權，請按一下上方導覽列右角的使用者頭像，然後選取所要的組織。

## 新增使用者 {#add-users}

所有使用者管理都必須在 [!DNL Adobe Admin Console for Enterprise] 中執行。 [!DNL Target]中的所有現有使用者將會從[!DNL Target]移轉至[!DNL Admin Console for Enterprise]。

1. [在Admin Console](#access)中，按一下&#x200B;**[!UICONTROL 使用者]** > **[!UICONTROL 使用者]**&#x200B;以建立新使用者或編輯現有的使用者。
1. 請依照[在Experience Cloud中管理使用者和群組](https://helpx.adobe.com/tw/enterprise/help/users.html)中的指示操作。

## 建立使用者群組 {#user-groups}

可以建立使用者群組（例如開發人員、分析人員、行銷人員、高階主管等），接著可以在多個[!DNL Adobe]產品和工作區之間指派許可權。 指派新團隊成員跨不同[!DNL Adobe]產品的所有適當許可權，就像將團隊成員新增至特定使用者群組一樣簡單。

1. [在Admin Console](#access)中，按一下&#x200B;**[!UICONTROL 使用者]** > **[!UICONTROL 使用者群組]**&#x200B;以建立新使用者群組或編輯現有的群組。
1. 請依照[在Experience Cloud中管理使用者和群組](https://helpx.adobe.com/tw/enterprise/help/users.html)中的指示操作。

## 指定角色和權限 {#roles-permissions}

只有系統管理員可以在 [!DNL Target] 中設定使用者角色。 例如，**[!UICONTROL Standard]**&#x200B;核准者使用者若沒有[!DNL Experience Cloud]管理許可權，無法將觀察者變更為核准者。

系統管理員使用者必須將使用者新增至系統。 系統不會自動新增使用者。 使用者要收到來自 [!DNL Experience Cloud] 的電子郵件邀請，而且在註冊其帳戶之前必須先確認電子郵件位址。

>[!NOTE]
>
>若要在[!DNL Target]中檢視活動，必須將使用者直接指派給至少具有&#x200B;**[!UICONTROL 觀察者]**&#x200B;角色的工作區。 僅透過使用者群組進行指派是不夠的。 通常建議授予使用者對預設工作區的存取權。

1. [在Admin Console](#access)中，按一下&#x200B;**[!UICONTROL 產品]**，然後選取所要產品的名稱。
1. 按一下所需的工作區 (例如預設工作區)。

   **[!UICONTROL 使用者]**&#x200B;索引標籤會顯示該工作區中的所有使用者。

1. 使用&#x200B;**[!UICONTROL 產品角色]**&#x200B;資料欄中每個使用者的下拉式清單，Select所需的許可權角色（**[!UICONTROL 核准者]**、**[!UICONTROL 編輯者]**、**[!UICONTROL 觀察者]**&#x200B;或&#x200B;**[!UICONTROL 發佈者]**）。

   | 角色 | 說明 |
   |---|---|
   | **[!UICONTROL 核准者]** | 可以建立、編輯和啟動或停止活動。 |
   | **[!UICONTROL 編輯器]** | 可以在活動上線之前建立和編輯活動，但無法核准活動的啟動。 |
   | **[!UICONTROL 觀察者]** | 可以檢視活動，但無法建立或編輯活動。 |
   | **[!UICONTROL 發行者]** | 類似&#x200B;**[!UICONTROL 觀察者]**&#x200B;角色（可以檢視活動，但不能建立或編輯活動）。 但是，**[!UICONTROL 發佈者]**&#x200B;角色具有啟用活動的額外許可權。 |

如需詳細資訊，請參閱[在Admin Console中管理產品許可權和角色](https://helpx.adobe.com/tw/enterprise/help/manage-permissions-and-roles.html)。

## 疑難排解使用者管理 {#troubleshoot-user-management}

本節說明在[!DNL Target]中管理使用者時可能發生的問題，以及發生的原因。

* **受邀使用者未顯示在使用者清單中。**

  被邀請加入[!DNL Target]的使用者不會顯示在&#x200B;**[!UICONTROL 使用者]**&#x200B;清單（**[!UICONTROL 管理]** > **[!UICONTROL 使用者]**）中，直到使用者使用其[!DNL Adobe Experience Cloud]帳戶登入，然後登入[!DNL Target Standard]或[!DNL Target Premium]為止。

## 訓練影片 {#training-video}

+++ 如何設定Adobe Target工作區

以下主題將涵蓋介紹：

* 從 Adobe Target 介面存取 Adobe Admin Console (三個方式)
* 在Adobe Admin Console中設定工作區：
  * 新增使用者至工作區
  * 新增屬性至工作區
* 瞭解預設工作區

[!DNL Target] **[!UICONTROL 管理]**&#x200B;功能表UI （先前稱為&#x200B;**[!UICONTROL 安裝程式]**）已經過重新設計，可提供改良的效能、縮短發布新功能所需的維護時間，並改善整個產品的使用者體驗。 以下影片中的資訊通常是正確的，但選項的位置可能略有不同。 我們很快就會發佈更新的影片。

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}

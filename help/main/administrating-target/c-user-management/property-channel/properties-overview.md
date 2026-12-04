---
keywords: 新增使用者; 專案; 使用者群組; 屬性; 工作區; 管理屬性; 屬性; at_property; 角色; 權限
description: 瞭解如何新增使用者至Adobe Target；建立工作區、使用者群組和屬性；更新實作；以及指定角色和許可權。
title: 設定企業權限
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 21%
---
# 設定企業權限 {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何新增使用者、建立工作區、使用者群組和屬性、使用`at_property`引數更新實作，以及指定[!DNL Target Premium]的角色和許可權。

>[!ENDSHADEBOX]

建立屬性和指派使用者角色和許可權涉及[!DNL Adobe Admin Console for Enterprise]和[!DNL Target] UI中的工作。 下表列出這些工作的執行順序。 接下來的章節將說明每項工作。

>[!NOTE]
>
>屬性和權限功能屬於 [Target Premium](/help/main/c-intro/intro.md#premium) 解決方案的一部分。 在沒有 [!DNL Target Standard] 授權的 [!DNL Target Premium] 中無法使用。

| 任務 | 執行位置 |
|---|---|
| [步驟1：新增使用者（選擇性）](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [步驟2：建立工作區（產品設定檔）](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [步驟3：建立使用者群組（選擇性）](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [步驟4：建立屬性](#create-properties) | [!DNL Target] UI |
| [步驟5：更新實作以包含`at_property`引數](#update-implementation) | [!DNL Adobe Experience Platform]中的[!DNL Target] UI、at.js函式或標籤 |
| [步驟6：指定角色和許可權](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## 存取 Admin Console {#access-console}

在[!DNL Adobe Admin Console for Enterprise]中執行的工作需要存取主控台：

1. 使用下列其中一個方法:
   * 在[!DNL Adobe Target]中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 屬性]** > **[!UICONTROL 指派屬性給工作區]**。
   * 移至[https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/)，然後使用Adobe ID登入（如果尚未登入）。
1. 如果存在多個組織的[!DNL Admin Console for Enterprise]存取權，請按一下上方導覽列右角的使用者頭像，然後選取所要的組織。

## 步驟1：新增使用者（可選） {#add-users}

使用新的&#x200B;**[!UICONTROL 屬性]**&#x200B;功能時，必須在[!DNL Adobe Admin Console for Enterprise]中執行所有使用者管理。 [!DNL Target]中的所有現有使用者將會從[!DNL Target]移轉至[!DNL Admin Console for Enterprise]。

1. [在Admin Console](#access-console)中，按一下頁面頂端的&#x200B;**[!UICONTROL 使用者]**&#x200B;索引標籤> **[!UICONTROL 新增使用者]**&#x200B;以建立新使用者或編輯現有的使用者。
1. 請依照[在Experience Cloud中管理使用者和群組](https://helpx.adobe.com/tw/enterprise/help/users.html)中的指示操作。

## 步驟2：建立工作區（產品設定檔） {#create-workspace}

工作區（產品設定檔）可讓組織將特定一組使用者指派至特定一組屬性。 工作區有許多地方皆與 [!DNL Analytics] 中的報表套裝相似。

組織可以透過在[!DNL Admin Console]內建立新工作區、將[!DNL Target]屬性指派給這些工作區，並將使用者從「預設Workspace」組態移動到這些較新、限制存取的工作區，藉此開始利用企業許可權功能。 客戶可以使用這些工作區，依地區、業務單位、網站區段或他們選擇的任何其他方法，將不同團隊的存取權分開。 使用者可以屬於多個工作區並且甚至可具有每個工作區內不同的角色。

1. 在[!DNL Admin Console]中，按一下&#x200B;**[!UICONTROL 產品]**，然後選取所要產品的名稱。

   ![工作區](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 建立需要的工作區 (產品設定檔):

   * **預設存取:** 所有現有活動將合併到稱為「預設存取」的單一專案。 這對客戶沒有影響。 所有使用者角色和功能將保持與此變更之前完全相同。

     所有透過 [!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services] 和 [!DNL Target Classic] 建立的活動也會是「預設存取」工作區的一部分。 目前無法將專案從「預設存取」移動到另一個專案。

   * **新工作區（產品設定檔）：**&#x200B;若要開始利用新許可權功能，請在[!DNL Admin Console for Enterprise]內建立新工作區，並將[!DNL Target]屬性指派給工作區。

1. 遵循[建立和管理產品組態](https://helpx.adobe.com/tw/enterprise/help/manage-products-and-configurations.html)中的指示。

>[!NOTE]
>
>請參閱本文結尾的訓練影片，瞭解設定工作區的詳細資訊。

### 取得工作區ID {#workspace-id}

必須傳遞工作區識別碼，才能在[Target API](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=zh-Hant){target=_blank}中運用企業許可權。

1. 在[Adobe Admin Console](https://adminconsole.adobe.com)中，按一下&#x200B;**[!UICONTROL 產品]**&#x200B;標籤，然後按一下左側功能表中的產品以顯示PLC （工作區）清單。
1. 按一下所需的PLC （工作區），然後在URL中找到「設定檔」ID，如下所示。

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## 步驟3：建立使用者群組（可選） {#create-user-groups}

您可以建立使用者群組（例如開發人員、分析人員、行銷人員、高階主管等），接著可以在多個Adobe產品和工作區之間指派許可權。 指派新團隊成員跨不同Adobe產品的所有適當許可權，就像將團隊成員新增至特定使用者群組一樣簡單。

1. 在Admin Console中，按一下頁面頂端的&#x200B;**[!UICONTROL 使用者]**&#x200B;索引標籤> **[!UICONTROL 使用者群組]**&#x200B;以建立新使用者群組或編輯現有的群組。
1. 遵循[管理產品組態的使用者和群組](https://helpx.adobe.com/tw/enterprise/help/manage-products-and-configurations.html)中的指示。

## 步驟4：建立屬性 {#create-properties}

將特定名稱/值組新增為引數，再搭配任何呼叫（[!DNL Target]呼叫、API呼叫等）至[!DNL Target]，即可啟用屬性。 屬性屬於特定管道 (Web、行動電話、電子郵件和 API/其他)。

1. 在[!DNL Target]中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 屬性]**&#x200B;以顯示&#x200B;**[!UICONTROL 屬性]**&#x200B;清單。
1. 按一下&#x200B;**建立屬性**，然後填寫欄位：

   * **屬性名稱（必要）：**&#x200B;指定屬性的描述性名稱。
   * **說明:** 指定此屬性的可選說明。
   * **管道:** 選取屬性需要的管道: Web、行動應用程式、電子郵件或其他/API (例如電視盒或 PlayStation 主控台)。

1. 按一下&#x200B;**[!UICONTROL 複製]**，將代碼複製到剪貼簿。 此程式碼用於[步驟5：更新實作以包含at_property引數](#update-implementation)。
1. 完成時，按一下&#x200B;**[!UICONTROL 「儲存」]**。

>[!NOTE]
>
>請參閱本文結尾的訓練影片，瞭解關於建立屬性的詳細資訊。

## 步驟5：更新實作以包括at_property引數 {#update-implementation}

若要使用[!DNL Target]使用者許可權功能，必須將`at_property`引數新增至點選[!DNL Target]的任何呼叫（[!DNL Target]呼叫、API呼叫等等）。

若要取得`at_property`引數程式碼：

1. 使用在[步驟4：建立屬性](#create-properties)中複製到剪貼簿的實作程式碼。 如果該程式碼無法使用，請再次取得：

   1. 在[!DNL Target]中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 屬性]**&#x200B;以顯示&#x200B;**[!UICONTROL 屬性]**&#x200B;清單。
   1. 將滑鼠指標停留在要顯示的所需屬性的&#x200B;**[!UICONTROL 上次更新時間]**&#x200B;資料行上，然後按一下&#x200B;**[!UICONTROL 代碼]**&#x200B;圖示（![代碼圖示](/help/main/assets/icons/Code.svg)）。

      ![屬性暫留程式碼](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. 以滑鼠右鍵按一下醒目提示的實作程式碼，以將它複製到剪貼簿。

1. 以在上一步中取得的實作程式碼更新[!DNL Target]實作。 有數種方式可更新[!DNL Target]實作。 例如，下列方法可以用於網頁:

   * **透過[!DNL Adobe Experience Platform]：**&#x200B;內標籤中的「自訂引數」取得詳細資訊，請參閱[新增Mbox引數](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=zh-Hant#add-mbox-params)。
   * **透過targetPageParamsAll()函式：**&#x200B;將下列程式碼放入`<head>`標籤中的at.js參考上方。

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     如需如何對at.js執行此動作的詳細資訊，請參閱[targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=en){target=_blank}。

## 步驟6：指定角色和許可權 {#specify-roles}

1. 在Admin Console中，按一下&#x200B;**[!UICONTROL 產品]**，然後選取所需產品的名稱。

   ![工作區](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 按一下所需設定檔的名稱（例如，預設Workspace）。

   ![預設工作區](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. 按一下「**[!UICONTROL 使用者]**」。 **[!UICONTROL 使用者]**&#x200B;索引標籤會顯示該工作區中的所有使用者。

   ![設定使用者](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. 使用&#x200B;**[!UICONTROL 產品角色]**&#x200B;欄中每個使用者的下拉式清單，Select所需的許可權角色（核准者、編輯者、觀察者或發佈者）。 如需每個角色的描述，請參閱[辭彙與定義](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)。

如需詳細資訊，請參閱[在Admin Console中管理產品許可權和角色](https://helpx.adobe.com/tw/enterprise/help/manage-permissions-and-roles.html)。

## 培訓影片 {#training-videos}

以下影片含有本文章探討之概念的詳細資訊。

>[!NOTE]
>
>[!DNL Target] **[!UICONTROL 管理]**&#x200B;功能表UI （先前稱為&#x200B;**[!UICONTROL 安裝程式]**）已經過重新設計，可提供改良的效能、縮短發布新功能所需的維護時間，並改善整個產品的使用者體驗。 以下影片中的資訊通常是正確的，但選項的位置可能略有不同。 我們很快就會發佈更新的影片。

+++ 如何設定Adobe Target工作區(6:55)

此影片說明如何建立工作區:

* 從 Adobe Target 介面存取 Adobe Admin Console (3 個方式)
* 在Adobe Admin Console中設定工作區：
  * 新增使用者至工作區
  * 新增屬性至工作區
* 瞭解預設工作區

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

+++

+++ 如何在Adobe Target中建立屬性(3:05)

本影片涵蓋下列主題：

* 如何在 [!DNL Adobe Target] 介面中建立屬性
* 如何產生要包含在屬性實作中的屬性代號
* 三種實作方法：
  * Web
  * 行動應用程式
  * 電子郵件、機上盒或API呼叫

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}

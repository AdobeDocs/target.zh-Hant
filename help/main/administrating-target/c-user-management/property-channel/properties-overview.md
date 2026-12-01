---
keywords: 新增使用者; 專案; 使用者群組; 屬性; 工作區; 管理屬性; 屬性; at_property; 角色; 權限
description: 瞭解如何新增使用者至Adobe Target；建立工作區、使用者群組和屬性；更新您的實作；以及指定角色和許可權。
title: 如何設定企業許可權？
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '1513'
ht-degree: 52%
---
# 設定企業權限

關於新增使用者至您的[!DNL Target]實作；建立工作區、使用者群組和屬性；更新您的[!DNL Target]實作以包括`at_property`引數；以及指定角色和許可權所需工作的資訊。

>[!NOTE]
>
>屬性和權限功能屬於 [Target Premium](/help/main/c-intro/intro.md#premium) 解決方案的一部分。 在沒有 [!DNL Target Standard] 授權的 [!DNL Target Premium] 中無法使用。

下表列出要建立屬性和指派使用者角色和權限，您應該執行的工作。 請參閱以下各節，瞭解各工作的詳細資訊。

| 任務 | 執行於 |
|--- |--- |
| &#x200B;1. 新增使用者（選擇性） | [!DNL Adobe Admin Console for Enterprise] |
| &#x200B;2. 建立工作區（產品設定檔） | [!DNL Adobe Admin Console for Enterprise] |
| &#x200B;3. 建立使用者群組（可選） | [!DNL Adobe Admin Console for Enterprise] |
| &#x200B;4. 建立屬性 | [!DNL Target] UI |
| 5：更新您的實作以包含`at_property`引數 | [!DNL Adobe Experience Platform]中的[!DNL Target] UI、at.js函式或標籤 |
| 6: 指定角色和權限 | [!DNL Adobe Admin Console for Enterprise] |

對於在[!DNL Adobe Admin Console for Enterprise]中執行的那些工作，請遵循下列步驟來存取主控台：

1. 在Adobe Target中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 屬性]** > **[!UICONTROL 指派屬性給工作區]**。

   或

   前往[https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/) >使用Adobe ID登入（如果尚未登入）。


1. (條件式) 如果您可以存取一個以上組織的 [!DNL Admin Console for Enterprise]，請按一下右上角或上方導覽列中的使用者頭像，然後選取需要的組織。

## 步驟 1. 新增使用者（可選） {#section_A92AF0F921B743FEB9E9033433BD816A}

當您開始使用新的[!UICONTROL 屬性]功能時，必須在[!DNL Adobe Admin Console for Enterprise]中執行所有使用者管理。 不過，[!DNL Target] 中的所有現有使用者將會從 [!DNL Target] 移轉至 [!DNL Admin Console for Enterprise]。

1. [在Admin Console](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#section_79796E0227D048F59BAE0AB02E544EBE)中，按一下頁面頂端的&#x200B;**[!UICONTROL 使用者]**&#x200B;索引標籤> **[!UICONTROL 新增使用者]**&#x200B;以建立新使用者或編輯現有的使用者。
1. 依照&#x200B;*企業版使用手冊*&#x200B;中的[在 Experience Cloud 中管理使用者和群組](https://helpx.adobe.com/tw/enterprise/help/users.html)中的指示進行。

## 步驟 2. 建立工作區（產品設定檔） {#section_B82EB409B67C4D9D9D20CE30E48DB1DC}

工作區（產品設定檔）可讓組織將特定一組使用者指派至特定一組屬性。 工作區有許多地方皆與 [!DNL Analytics] 中的報表套裝相似。

組織可以透過在[!DNL Admin Console]內建立新工作區，指派[!DNL Target]屬性給這些工作區，並將使用者從「預設Workspace」組態移動至這些較新、限制存取的工作區，藉此開始利用企業許可權功能。

客戶可以使用這些工作區來依地區、事業單位、網站區段或透過其選擇的任何其他方法來對不同團隊區分存取權。

使用者可以屬於多個工作區並且甚至可具有每個工作區內不同的角色。

1. 在[!DNL Admin Console]中，按一下&#x200B;**[!UICONTROL 產品]**，然後選取所要產品的名稱。

   ![工作區](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 建立需要的工作區 (產品設定檔):

   * **預設存取:** 所有現有活動將合併到稱為「預設存取」的單一專案。 這對客戶沒有影響。 所有使用者角色和功能將保持與此變更之前完全相同。

     所有透過 [!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services] 和 [!DNL Target Classic] 建立的活動也會是「預設存取」工作區的一部分。 您目前無法將專案從「預設存取」移動至另一個專案。

   * **新工作區 (產品設定檔):** 您可以透過下列方式，開始利用新權限功能:

     * 在 [!DNL Admin Console for Enterprise] 內建立新工作區。
     * 對工作區指派 Target 屬性。

   您可以使用這些工作區來依地區、事業單位、網站區段或透過您選擇的任何其他方法來對不同團隊劃分存取權。 使用者可以屬於多個工作區並且可具有每個工作區內不同的角色。

1. 遵循&#x200B;*《企業使用者指南》*&#x200B;的[建立和管理產品組態](https://helpx.adobe.com/tw/enterprise/help/manage-products-and-configurations.html)中的指示。

>[!NOTE]
>請觀看下方的訓練影片，以瞭解關於設定工作區的詳細資訊。

### 取得工作區ID {#workspace-id}

您必須傳遞工作區ID，才能在[Target API](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=zh-Hant){target=_blank}中運用企業許可權。

1. 在[Adobe Admin Console](https://adminconsole.adobe.com)中，按一下[!UICONTROL 產品]標籤，然後按一下左側功能表中的產品以顯示PLC（工作區）清單。
1. 按一下想要的 PLC(workspace)，然後在 URL 中找出「輪廓」ID，如下所示。

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## 步驟 3. 建立使用者群組（可選） {#section_5F5CB9AA7A9F4D26953E22016DA59605}

您可以建立使用者群組，例如開發人員、分析人員、行銷人員、行政人員等，然後跨多個 Adobe 產品和工作區指派權限。 跨不同的 Adobe 產品為新團隊成員指派所有適當的權限，就如同將它們新增至特定使用者群組一樣簡單。

1. 在Admin Console中，按一下頁面頂端的&#x200B;**[!UICONTROL 使用者]**&#x200B;索引標籤> **[!UICONTROL 使用者群組]**&#x200B;以建立新使用者群組或編輯現有的群組。
1. 遵循[《企業使用者指南》](https://helpx.adobe.com/tw/enterprise/help/manage-products-and-configurations.html)的&#x200B;*管理產品設定的使用者和群組*&#x200B;中的指示。

## 步驟 4. 建立屬性 {#section_E8F2C92BE0F4466AB87604059C9CF3FD}

透過將特定名稱/值組新增為具有任何呼叫（[!DNL Target]呼叫、API呼叫等）的引數，來啟用屬性 至[!DNL Target]。

屬性屬於特定管道 (Web、行動電話、電子郵件和 API/其他)。

**提示**: 請觀看下方的訓練影片，瞭解關於如何建立屬性的詳細資訊。

1. 在[!DNL Target]中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 屬性]**&#x200B;以顯示[!UICONTROL 屬性]清單。
1. 按一下&#x200B;**「建立屬性」**。

   填寫欄位:

   * **屬性名稱（必要）：**&#x200B;指定屬性的描述性名稱。
   * **說明:** 指定此屬性的可選說明。
   * **管道:** 選取屬性需要的管道: Web、行動應用程式、電子郵件或其他/API (例如電視盒或 PlayStation 主控台)。

1. 按一下「**[!UICONTROL 複製]**」將代碼複製到剪貼簿，在[5：更新您的實作以包括at_property引數](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#section_9B17A59807A94712BE642942442EBBC8)中執行步驟時將使用該代碼。
1. 完成時，按一下&#x200B;**[!UICONTROL 「儲存」]**。

>[!NOTE]
>請觀看下方的訓練影片，以瞭解關於建立屬性的詳細資訊。

## 步驟5：更新您的實作以包括at_property引數 {#section_9B17A59807A94712BE642942442EBBC8}

若要使用[!DNL Target]使用者許可權功能，您必須將`at_property`引數新增至點選[!DNL Target]的任何呼叫（Target呼叫、API呼叫等）。

**若要取得 `at_property` 參數程式碼:**

1. （視條件而定）在[4中執行步驟時，請使用您產生並儲存至剪貼簿的實作程式碼。 建立屬性](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#section_E8F2C92BE0F4466AB87604059C9CF3FD)並繼續進行步驟2。

   或

   在[!DNL Target]中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 屬性]**&#x200B;以顯示[!UICONTROL 屬性]清單。

   1. 將滑鼠指標停留在要顯示的所需屬性的[!UICONTROL 上次更新時間]欄上，然後按一下[!UICONTROL 代碼]圖示（![代碼圖示](/help/main/assets/icons/Code.svg)）。

      ![屬性暫留程式碼](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. 以滑鼠右鍵按一下醒目提示的實作程式碼，以將它複製到您的剪貼簿。

1. 使用在上一步中取得的實作程式碼更新您的[!DNL Target]實作。

   更新您的 [!DNL Target] 實作有數個方式。 例如，下列方法可以用於網頁:

   * 透過[!DNL Adobe Experience Platform]內標籤中的「自訂引數」**：**

     如需詳細資訊，請參閱&#x200B;*標籤總覽*&#x200B;檔案中的[新增Mbox引數](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=zh-Hant#add-mbox-params)。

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

## 步驟6：指定角色和許可權 {#section_8C425E43E5DD4111BBFC734A2B7ABC80}

1. 在 Admin Console 中，按一下&#x200B;**[!UICONTROL 「產品」]**，然後選取所需產品的名稱。

   ![工作區](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-publisher.png)

1. 按一下所需設定檔的名稱（例如，預設Workspace）。

   ![預設工作區](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. 按一下「**[!UICONTROL 使用者]**」。

   [!UICONTROL 使用者]索引標籤會顯示該工作區中的所有使用者。

   ![設定使用者](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. 使用[!UICONTROL 產品角色]欄中每個使用者的下拉式清單，Select所需的許可權角色（核准者、編輯者、觀察者或發佈者）。

   ![「產品角色」下拉式清單](/help/main/administrating-target/c-user-management/c-user-management/assets/product-role-new.png)

   | 角色 | 說明 |
   |--- |--- |
   | 核准者 | 可以建立、編輯和啟動或停止活動。 |
   | 編輯者 | 可以在活動上線之前建立和編輯活動，但無法核准活動的啟動。 |
   | 觀察者 | 可以檢視活動，但無法建立或編輯活動。 |
   | 發佈者 | 類似於觀察者角色 (可以查看活動，但不能建立或編輯活動)。 不過，發佈者角色具有啟用活動的額外權限。 |

   如需詳細資訊，請參閱&#x200B;*企業版使用手冊*&#x200B;中的[在 Admin Console 中管理產品權限和角色](https://helpx.adobe.com/tw/enterprise/help/manage-permissions-and-roles.html)。

## 培訓影片

以下影片含有本文章探討之概念的詳細資訊。

>[!NOTE]
>
>[!DNL Target] [!UICONTROL 管理]功能表UI （先前稱為[!UICONTROL 安裝程式]）已經過重新設計，可提供改良的效能、縮短發布新功能所需的維護時間，並改善整個產品的使用者體驗。 以下影片中的資訊通常是正確的；但是，選項的位置可能略有不同。 我們很快就會發佈更新的影片。

### 如何設定Adobe Target工作區(6:55) ![教學課程徽章](/help/main/assets/tutorial.png)

此影片說明如何建立工作區。

* 從 Adobe Target 介面存取 Adobe Admin Console (3 個方式)
* 在 Adobe Admin Console 中設定工作區

  * 新增使用者至工作區
  * 新增屬性至工作區

* 瞭解預設工作區

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

### 如何在Adobe Target中建立屬性(3:05) ![教學課程徽章](/help/main/assets/tutorial.png)

* 如何在 [!DNL Adobe Target] 介面中建立屬性
* 如何產生要包括在您的屬性實作中的屬性 Token
* 讓您自己熟悉這三個實作方法:

  * Web
  * 行動應用程式
  * 電子郵件、機上盒或API呼叫

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}

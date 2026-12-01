---
keywords: 新增使用者; 管理使用者; 使用者權限
description: 瞭解如何使用[!DNL Adobe Admin Console]管理[!DNL Adobe Target Standard]中的使用者及其許可權和權利。
title: 如何新增使用者並管理[!DNL Target Standard]帳戶的許可權？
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '930'
ht-degree: 57%
---
# 開始使用使用者

在 [!DNL Adobe Admin Console] 中為 [!DNL Target Standard] 帳戶新增使用者並管理其權限。

>[!NOTE]
>
>[!UICONTROL 屬性]和[!UICONTROL 許可權]功能屬於[!DNL Target Premium]解決方案的一部分。 如果沒有 [!DNL Target] Premium 授權，就無法在 [!DNL Target] Standard 中使用它們。
>
>您可以分辨貴組織是否擁有[!UICONTROL Standard]或[!UICONTROL Premium]授權，方法是按一下[!DNL Target] UI上方的[!UICONTROL 管理]連結。
>
>* **[!DNL Target]&#x200B;[!UICONTROL Standard]客戶**：如果您看見[!UICONTROL 使用者]標籤（[!UICONTROL 管理>使用者]） （而非&#x200B;**[!UICONTROL 屬性]**&#x200B;標籤），則您的組織有[!DNL Target] [!UICONTROL Standard]授權。[!DNL Target] [!UICONTROL Standard]客戶應該依照本文的指示，在[!DNL Adobe Admin Console]中新增使用者並指派許可權。
>
>* **[!DNL Target]Premium客戶**：如果您看到[!UICONTROL 使用者]標籤和[!UICONTROL 屬性]標籤（[!UICONTROL 管理>屬性]），表示貴組織擁有[!DNL Target] Premium授權。[!DNL Target] Premium客戶應該遵循[企業使用者許可權](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)和[設定企業許可權](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)中的指示，在[!DNL Adobe Admin Console]中新增使用者並指派許可權。
>
>如需有關如何管理使用者和權限的詳細資訊，請參閱&#x200B;*企業和團隊使用手冊*&#x200B;中的[管理產品和輪廓](https://helpx.adobe.com/tw/enterprise/using/manage-products-and-profiles.html)。

當您開始使用 [!DNL Adobe Target] 時，您可以找到 [!DNL Adobe Experience Cloud] 帳戶中預先填入的 ID (結尾是 Adobe.com)。 若您需要協助，這些 ID 可供 [!DNL Adobe] 團隊成員使用，好讓他們可以協助處理您的新帳戶及協助您使用 [!DNL Adobe Target]。 若要取得協助，請像平常一樣聯絡 Adobe 團隊。

在新使用者使用其[!DNL Adobe Experience Cloud]帳戶登入，然後登入[!DNL Target]之前，您不會看到他們列在[!UICONTROL 使用者]頁面上。

依預設，所有[!DNL Target]使用者一開始皆具有[!UICONTROL 觀察者]許可權。

已在[!UICONTROL 使用者]清單中識別管理員使用者。 如果您需要變更存取等級，請聯絡其中一位系統管理員使用者。

## 從 [!DNL Target] 檢視使用者資訊

您可以在 [!DNL Target] UI 中查看目前使用者的清單，包括他們在每個工作區和電子郵件地址中的角色。

若要檢視[!UICONTROL 使用者]頁面，請按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 使用者]**。

>[!NOTE]
>
>若要管理現有使用者或新增使用者，您必須使用[!UICONTROL Adobe Admin Console]，如下所述。

## 存取 [!DNL Adobe Admin Console] {#access}

對於 [!DNL Adobe Admin Console] 中執行的任務，請依照下列步驟存取主控台：

1. 在[!DNL Target]內，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 使用者]** > **[!UICONTROL 使用者管理]**。

   或

   移至 [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/)，然後使用 Adobe ID 登入 (如果尚未登入)。

1. (有條件性) 如果您可以存取一個以上組織的 [!DNL Admin Console for Enterprise]，請按一下右上角或上方導覽列中的使用者頭像，然後選取所要的組織。

## 新增使用者 {#add-users}

所有使用者管理都必須在 [!DNL Adobe Admin Console for Enterprise] 中執行。 不過，[!DNL Target] 中的所有現有使用者將會從 [!DNL Target] 移轉至 [!DNL Admin Console for Enterprise]。

1. [在Admin Console](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#section_79796E0227D048F59BAE0AB02E544EBE)中，按一下&#x200B;**[!UICONTROL 使用者]** > **[!UICONTROL 使用者]**&#x200B;以建立新使用者或編輯現有的使用者。
1. 依照&#x200B;*企業版使用手冊*&#x200B;中的[在 Experience Cloud 中管理使用者和群組](https://helpx.adobe.com/tw/enterprise/help/users.html)中的指示進行。

## 建立使用者群組 {#user-groups}

您可以建立使用者群組，例如開發人員、分析人員、行銷人員、行政人員等，然後跨多個 [!DNL Adobe] 產品和工作區指派權限。 跨不同的 [!DNL Adobe] 產品為新團隊成員指派所有適當的權限，就如同將它們新增至特定使用者群組一樣簡單。

1. [在Admin Console](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#section_79796E0227D048F59BAE0AB02E544EBE)中，按一下&#x200B;**[!UICONTROL 使用者]** > **[!UICONTROL 使用者群組]**&#x200B;以建立新使用者群組或編輯現有的群組。
1. 依照&#x200B;*企業版使用手冊*&#x200B;中的[在 Experience Cloud 中管理使用者和群組](https://helpx.adobe.com/tw/enterprise/help/users.html)中的指示進行。

## 指定角色和權限 {#roles-permissions}

只有系統管理員可以在 [!DNL Target] 中設定使用者角色。 例如，[!UICONTROL Standard]核准者使用者也必須擁有[!DNL Experience Cloud]管理員許可權，才能將觀察者變更為核准者。

系統管理員使用者必須將使用者新增至系統。 系統不會自動新增使用者。 使用者要收到來自 [!DNL Experience Cloud] 的電子郵件邀請，而且在註冊其帳戶之前必須先確認電子郵件位址。

>[!NOTE]
>
>若要在[!DNL Target]中檢視活動，必須將使用者直接指派給至少具有[!UICONTROL 觀察者]角色的工作區。 僅透過使用者群組進行指派是不夠的。 通常建議授予使用者對預設工作區的存取權。

1. [在 Admin Console 中](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#section_79796E0227D048F59BAE0AB02E544EBE)，按一下&#x200B;**[!UICONTROL 「產品」]**，然後選取所需產品的名稱。

1. 按一下所需的工作區 (例如預設工作區)。

   [!UICONTROL 使用者]索引標籤會顯示該工作區中的所有使用者。

1. 使用[!UICONTROL 產品角色]資料欄中每個使用者的下拉式清單，Select所需的許可權角色（[!UICONTROL 核准者]、[!UICONTROL 編輯者]、[!UICONTROL 觀察者]或[!UICONTROL 發佈者]）。

   | 角色 | 說明 |
   |--- |--- |
   | [!UICONTROL 核准者] | 可以建立、編輯和啟動或停止活動。 |
   | [!UICONTROL 編輯器] | 可以在活動上線之前建立和編輯活動，但無法核准活動的啟動。 |
   | [!UICONTROL 觀察者] | 可以檢視活動，但無法建立或編輯活動。 |
   | [!UICONTROL 發行者] | 類似[!UICONTROL 觀察者]角色（可以檢視活動，但不能建立或編輯活動）。 但是，[!UICONTROL 發佈者]角色具有啟用活動的額外許可權。 |

如需詳細資訊，請參閱&#x200B;*企業版使用手冊*&#x200B;中的[在 Admin Console 中管理產品權限和角色](https://helpx.adobe.com/tw/enterprise/help/manage-permissions-and-roles.html)。

## 培訓影片：如何設定 Adobe Target 工作區 ![教學課程徽章](/help/main/assets/tutorial.png)

學習目標:

* 從 Adobe Target 介面存取 Adobe Admin Console (三個方式)
* 在 Adobe Admin Console 中設定工作區
  * 新增使用者至工作區
  * 新增屬性至工作區
* 瞭解預設工作區

>[!NOTE]
>
>[!DNL Target] [!UICONTROL 管理]功能表UI （先前稱為[!UICONTROL 安裝程式]）已經過重新設計，可提供改良的效能、縮短發布新功能所需的維護時間，並改善整個產品的使用者體驗。 以下影片中的資訊通常是正確的，但是選項的位置可能略有不同。 我們很快就會發佈更新的影片。

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}

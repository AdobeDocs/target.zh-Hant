---
keywords: 管理;核准者角色;核准者
description: 在收到Adobe Experience Cloud的電子郵件邀請後，執行Adobe Target管理員應該採取的首要工作。
title: 管理員入門
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 4%
---
# 管理員入門 {#start-target}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Target]管理員在收到[!DNL Adobe Experience Cloud]的邀請後完成的前幾個工作。

>[!ENDSHADEBOX]

第一項工作為受邀、接受邀請並連結[!DNL Target]帳戶，以及指派&#x200B;**[!UICONTROL 核准者]**&#x200B;角色。 完成這些工作後，請依照[管理使用者](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)的說明，設定[!DNL Target Standard]或[!DNL Target Premium]的使用者。

準備好設定帳戶預設值時，請參閱[開始管理Target](/help/main/administrating-target/administrating-target.md)。 如需在UI中尋找&#x200B;**[!UICONTROL 管理]**&#x200B;的協助，請參閱[瞭解 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md)。

## 受邀加入[!DNL Target] {#get-invited}

[!DNL Adobe Admin Console]中的系統管理員必須透過邀請管理員加入來將管理員新增為[!DNL Target]中的使用者。 系統管理員也應將其新增到一個或多個特定於角色的產品設定檔（使用者群組）。 這兩項工作都是在[Adobe Admin Console](https://adminconsole.adobe.com)中完成。

如需逐步指南，請參閱Adobe Enterprise檔案中的[瞭解如何管理使用者和產品設定檔](https://helpx.adobe.com/tw/enterprise/using/users.html)。

系統管理員完成這些步驟後，會傳送邀請電子郵件。

## 接受邀請 {#accept-invitation}

邀請加入[!DNL Adobe Experience Cloud]之後，請接受邀請、登入並接受&#x200B;**[!UICONTROL 使用者授權合約]** (EULA)。

請使用下列步驟接受邀請，並將[!DNL Target]連結至[!DNL Experience Cloud]帳戶：

1. 接受 [!DNL Adobe Experience Cloud] 的邀請。
1. 出現提示時，請建立Adobe ID （如果尚未存在），或使用現有的Adobe ID登入。
1. 接受&#x200B;**[!UICONTROL 使用條款]**。
1. 檢閱目前已完成步驟的摘要，然後按一下[繼續前往Experience Cloud] **&#x200B;**。
1. 登入[!DNL Adobe Experience Cloud]並按一下&#x200B;**[!UICONTROL 連結帳戶]**。

   >[!NOTE]
   >
   >如果未連結帳戶，則無法存取[!DNL Target]。

   所有&#x200B;**[!UICONTROL Experience Cloud]**&#x200B;產品都會出現在連結的頁面上。 按一下&#x200B;**[!UICONTROL 連結目標]**，然後輸入[!DNL Target]使用者名稱和密碼。
1. 按一下&#x200B;**[!UICONTROL 繼續前往Experience Cloud]**。

   此時，可能還沒有可連結許可權的產品設定檔。 系統管理員可以在[!DNL Adobe Admin Console]中指派這些專案。
1. 或者，您可以觀看介紹[!DNL Adobe Experience Cloud]的影片。
1. 若要重新整理許可權並開啟產品，請登出[!DNL Adobe Experience Cloud]，然後重新登入。

下一個任務是[指派核准者角色](#assign-approver)。

## 指派核准者角色 {#assign-approver}

接受邀請並登入之後，請確認[!DNL Target]出現在[!DNL Experience Cloud]帳戶中，然後為[!DNL Target]指派&#x200B;**[!UICONTROL 核准者]**&#x200B;角色。

此指引取決於組織的授權：

* 如需[Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905)授權，請參閱[瞭解如何指定角色和許可權](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)。
* 如需[Target Premium](/help/main/c-intro/intro.md#premium)授權，請參閱[步驟6：指定角色和許可權](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles)。



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}

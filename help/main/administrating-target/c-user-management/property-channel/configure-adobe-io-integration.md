---
keywords: 整合;角色;使用者權限;admin console
description: 瞭解如何以Adobe Target中的所需角色，授予現有Adobe I/O整合功能可存取所有工作區的許可權。
title: 授予 Adobe I/O 整合功能對工作區的存取權並指派角色
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 16%
---
# 授予 Adobe I/O 整合功能對工作區的存取權並指派角色 {#grant-io-access}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何授與現有Adobe I/O整合功能對組織工作區的存取權，以及在[!DNL Target Premium]中指派角色給他們。

>[!ENDSHADEBOX]

**[!UICONTROL 企業許可權]**&#x200B;可讓[!DNL Target]客戶使用單一組織，但將其分割為多個工作區以供其不同團隊或工作流程使用。 此功能可促進跨團隊最佳化程式的有效資源排程。

>[!NOTE]
>
>屬性和權限功能屬於 [Target Premium](/help/main/c-intro/intro.md#premium) 解決方案的一部分。 在沒有 [!DNL Target Standard] 授權的 [!DNL Target Premium] 中無法使用。

## 需要動作 {#action-needed}

如果客戶目前使用API在所有工作區的資源（活動、受眾、選件和報表）上執行CRUD作業，則須根據使用案例，授予其現有Adobe I/O整合功能可使用所需角色存取所有工作區的許可權。 若要這麼做，請在[!DNL Adobe Admin Console]中選取每個[!DNL Target] **[!UICONTROL 產品設定檔]**，並在&#x200B;**[!UICONTROL 整合]**&#x200B;索引標籤中新增整合。 在9月版之前，無論從&#x200B;**[!UICONTROL 產品角色]**&#x200B;下拉式清單進行何種選擇，所有整合功能都是以&#x200B;**[!UICONTROL 核准者]**&#x200B;存取權來運作。 現在可以選擇所需的角色。

>[!NOTE]
>
>如果未執行此動作，在2019年9月[!DNL Target]發行後，如果這是組織目前設定的方式，則存取控制啟動和存取許可權會限製為預設工作區。 預先設定整合功能並不會有任何不利的反應，因此越早進行此變更越好。 根據組織內的工作區數量，此程式只需要按幾下滑鼠，即可使用所需角色將現有整合功能新增至工作區。

## 授與存取權並指派角色 {#grant-access}

1. 開啟&#x200B;**[Adobe Admin Console](https://adminconsole.adobe.com)**。

1. 按一下&#x200B;**[!UICONTROL 產品]**&#x200B;標籤，然後選取所需產品的名稱。

   ![在 Adobe Admin Console 中選擇產品](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. 選取所需的工作區 (產品設定檔)。

   ![選取產品設定檔](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. 按一下「**[!UICONTROL 整合]**」標籤。

1. （視條件而定）若要新增整合，請按一下[新增整合] **&#x200B;**，選取想要的整合，然後按一下[儲存] **&#x200B;**。

1. 從&#x200B;**[!UICONTROL 產品角色]**&#x200B;下拉式清單中，選取該工作區的所需角色。 如需每個角色的描述，請參閱[辭彙與定義](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}

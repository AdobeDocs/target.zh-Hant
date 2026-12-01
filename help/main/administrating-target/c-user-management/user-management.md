---
keywords: 新增使用者; 管理使用者; 使用者權限
description: 瞭解如何在Adobe [!DNL Target] Standard中管理使用者，以及如何在Adobe [!DNL Target] Premium中管理企業屬性和許可權。
title: 如何設定使用者管理？
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: 3bf0c23c-7382-43d2-af54-734221063872
TQID: 'https://experienceleague.adobe.com/07Lay5EQLeUlmi4I5N097q936tXWXCFt7I9VZ7dfNvQ'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '226'
ht-degree: 51%
---
# 使用者管理

有關在[!DNL Target] Standard中管理使用者以及在[!DNL Target] Premium中管理企業[!UICONTROL 屬性]和[!UICONTROL 許可權]的資訊。

{{permissions-update}}

>[!NOTE]
>
>[!UICONTROL 屬性]和[!UICONTROL 許可權]功能屬於[!DNL Target Premium]解決方案的一部分。 如果沒有 [!DNL Target Premium] 授權，就無法在 [!DNL Target Standard] 中使用它們。 如需有關進階 [!DNL Target] Premium 功能的詳細資訊，請參閱 *Target 簡介*&#x200B;中的 [Target Premium](/help/main/c-intro/intro.md#premium)。

您可以分辨貴組織是擁有Standard還是Premium授權，方法是按一下[!DNL Target] UI上方的[!UICONTROL 管理]連結。

* **Target Standard 客戶：**&#x200B;如果貴組織擁有 [!DNL Target] Standard 授權，您將會在 [!DNL Target] UI 中觀察到以下情況：

  * 您將會看到[!UICONTROL 使用者]索引標籤（ [!UICONTROL 管理] > [!UICONTROL 使用者] ）
  * 您將&#x200B;*不會*&#x200B;看到[!UICONTROL 屬性]標籤（ [!UICONTROL 管理] > [!UICONTROL 屬性] ）

  [!DNL Target] Standard 客戶應該遵循[使用者](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)中的指示，在 Adobe Admin Console 中新增使用者和指派權限。

* **Target Premium 客戶：**&#x200B;如果貴組織擁有 [!DNL Target] Premium 授權，您將會在 Target UI 中觀察到以下情況：

  * 您將會看到[!UICONTROL 屬性]索引標籤（ [!UICONTROL 管理] > [!UICONTROL 屬性] ）
  * 您將&#x200B;*不會*&#x200B;看到[!UICONTROL 使用者]索引標籤（ [!UICONTROL 管理] > [!UICONTROL 使用者] ）

    [!DNL Target] Premium 客戶應該遵循[企業使用者權限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#concept_E396B16FA2024ADBA27BC056138F9838)和[設定企業權限](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#concept_22F2855DBF0D4754B9460F5D68749C71)中的指示，在 [!DNL Adobe Admin Console] 中新增使用者和指派權限。

下圖顯示[!DNL Target Premium]帳戶的[!UICONTROL 管理]頁面：

![「管理」索引標籤](/help/main/administrating-target/assets/premium.png)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-user-management.md}}

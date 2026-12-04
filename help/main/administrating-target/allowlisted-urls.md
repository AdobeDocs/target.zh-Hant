---
keywords: 允許清單；遠端選件；管理；URL模式；驗證；活動；選件；萬用字元；規則運算式
description: 瞭解如何在Adobe Target管理區段中檢視、搜尋、新增和刪除遠端選件的允許清單URL，包括驗證行為和全帳戶範圍。
title: 已加入允許清單的URL
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# 已加入允許清單的URL {#allowlisted-urls}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何檢視、搜尋、新增和刪除遠端選件的允許清單URL模式。

>[!ENDSHADEBOX]

列入允許清單的URL定義受信任的URL模式，組織可在此建立並執行[!DNL Adobe Target]體驗，包括使用遠端或重新導向選件時。 此清單可與[主機管理](/help/main/administrating-target/hosts.md)和[環境](/help/main/administrating-target/environments.md)搭配使用，但特別適用於允許的遠端選件URL模式和相關驗證。

若要管理加入允許清單的URL，請按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 加入允許清單的URL]**。

![已加入允許清單的URL頁面顯示URL清單、搜尋欄位和新增URL控制項](../administrating-target/assets/allowlist-1.png)

## 管理加入允許清單的URL {#add-url}

主表格會以單一欄列出每個允許清單的圖樣。 支援的專案可包含精確的URL、萬用字元路徑或組織接受用於遠端體驗的其他模式格式。

新增URL：

1. 按一下&#x200B;**[!UICONTROL 新增URL]**。

   ![](../administrating-target/assets/allowlist-2.png)

1. 在對話方塊中，輸入組織必須允許的URL或模式。

   ![](../administrating-target/assets/allowlist-3.png)

1. 儲存變更。

   在模式加入允許清單後，使用者可以建立或執行依賴該URL的活動和選件，但受限於其他[!DNL Target]規則。

若要搜尋清單，請使用&#x200B;**[!UICONTROL 搜尋URL]**&#x200B;欄位來篩選表格。

若要刪除URL，請尋找不再需要的模式列，然後按一下![刪除](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg)圖示。

![](../administrating-target/assets/allowlist-4.png)

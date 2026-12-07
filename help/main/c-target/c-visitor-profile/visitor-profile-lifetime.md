---
keywords: 概覽和參考
description: 瞭解訪客設定檔在Adobe Target中何時到期，以及如何延長設定檔存留期。
title: 訪客設定檔存留期
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '150'
ht-degree: 35%
---
# 訪客設定檔存留期 {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解訪客設定檔何時於[!DNL Adobe Target]到期，以及如何延長設定檔存留期。

>[!ENDSHADEBOX]

根據預設，[!DNL Adobe Target]中的訪客設定檔會在該訪客14天未使用後過期。 此設定檔存留期可延長至90天，不需額外付費。 若要擴充此功能，[請連絡客戶服務或Adobe顧問](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

延長設定檔存留期不需要下載新的[!DNL Platform Web SDK]檔案或at.js檔案。

不會重設現有設定檔的到期日：

* 如果先前訪客未在 15 天內返回，該描述檔即過期。
* 如果先前訪客在原始的 2 週描述檔過期前返回，描述檔將重設為延長的存留期。
* 所有新的訪客描述檔會設為延長的描述檔存留期。

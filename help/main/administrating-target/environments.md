---
keywords: 環境；疑難排解；最佳實務；ubox；重新導向；重新導向；白名單；黑名單；封鎖清單；允許清單
description: 瞭解如何使用Adobe [!DNL Target]中的環境來組織網站和生產前環境，以便輕鬆管理和分隔報表。
title: 環境
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 9%
---
# 環境 {#environments}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何新增、重新命名和刪除環境、設定報告的預設環境，以及依環境篩選Recommendations集合和排除專案。

>[!ENDSHADEBOX]

組織網站和生產前環境，以方便管理和分隔報表。

主機會整合至環境以便輕鬆管理。 例如，數十部主機可以分組到兩個或三個環境中。 預設環境是&#x200B;**[!UICONTROL 生產]**、**[!UICONTROL 測試]**&#x200B;和&#x200B;**[!UICONTROL 開發]**。 可以新增環境，也可以重新命名現有環境。

一個環境（預設環境）已預先命名為&#x200B;**[!UICONTROL 生產]**。 無法刪除此預設環境，即使已重新命名亦然。 [!DNL Target]假設這是提供最終核准活動與測試的地方。

從新網站或網域收到[!DNL Target]要求時，網域一律會出現在&#x200B;**[!UICONTROL 生產]**&#x200B;環境中。 無法變更&#x200B;**[!UICONTROL 生產]**&#x200B;環境的設定，因此可保證未知或新網站只會看到作用中且準備就緒的內容。 在啟動活動之前，主機管理還可以確保測試、測試和開發環境中新活動和內容的品質。

{{permissions-update}}

若要管理環境，請按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 環境]**。

## 管理環境 {#manage-environments}

>[!NOTE]
>
>無法刪除&#x200B;**[!UICONTROL 生產]**&#x200B;環境，但可以重新命名。

新環境群組主機超出預設集&#x200B;**[!UICONTROL 生產]**、**[!UICONTROL 測試]**&#x200B;和&#x200B;**[!UICONTROL 開發]**&#x200B;環境，以便更輕鬆管理和分開的報表。 不再需要環境時，也可以重新命名或刪除環境。

若要新增環境：

1. 從&#x200B;**[!UICONTROL 環境]**&#x200B;清單，按一下&#x200B;**[!UICONTROL 新增環境]**。

   ![](assets/env_create_1.png)

1. 為環境指定描述性名稱。

1. 為環境指定所需的使用中模式: **[!UICONTROL 使用中的活動]**&#x200B;或&#x200B;**[!UICONTROL 使用中或非使用中的活動]**。

   指定&#x200B;**[!UICONTROL 作用中和非作用中活動]**&#x200B;時，來自此環境的主機也會顯示非作用中活動。

   ![](assets/env_create_2.png)

1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

1. 若要管理您建立的&#x200B;**[!UICONTROL 環境]**，請按一下&#x200B;**[!UICONTROL 編輯]**&#x200B;圖示。

   ![](assets/env_create_3.png)

1. 若要在不再需要某個環境時將其刪除，請按一下&#x200B;**[!UICONTROL 刪除]**&#x200B;圖示。

1. 按一下「**[!UICONTROL 刪除]**」以確認刪除。

## 設定報告的預設環境 {#default-environment}

您可以選取一個環境作為所有活動報表的預設環境。 當&#x200B;**[!UICONTROL 生產]**&#x200B;為預設值時，所有未知的主機都會自動新增到該處，且來自這些主機的報表資料會包含在預設報表檢視中。 建立「乾淨」的環境可確保只包含核心網站和網域。

若要設定報表的預設環境，請從&#x200B;**[!UICONTROL 環境]**&#x200B;清單中按一下「星號」圖示。

![](assets/env_create_4.png)

>[!NOTE]
>
>[!DNL Recommendations]如果主機會切換主機群組， 的使用者必須重建其行為資料庫和產品資料庫。
>
>在 [!DNL Adobe Experience Platform] 資料流[&#128279;](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=zh-Hant#target){target=_blank}中指定預設環境時，此設定會覆寫[!DNL Target]中的設定。

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="檢視Target Premium包含的內容。"}建議：根據環境（主機群組）篩選集合和排除專案 {#recs-environment}

{{premium-note}}

您可以為選取的環境（主機群組）預覽Recommendations集合和排除專案的內容。 環境可用來將目錄中可用專案區分為不同用途，例如&#x200B;**[!UICONTROL 開發]**&#x200B;和&#x200B;**[!UICONTROL 生產]**&#x200B;環境、不同品牌或不同地理位置。

依預設，「目錄搜尋」、「集合」和「排除專案」中的預覽結果是根據預設主機群組。 可以使用&#x200B;**[!UICONTROL 環境]**&#x200B;篩選器選取不同的主機群組來預覽結果。 變更選取的環境後，按一下&#x200B;**[!UICONTROL 搜尋]**&#x200B;以更新傳回的結果。

依預設，除非在建立或更新專案時指定環境ID，否則新加入的專案可在所有主機群組中使用。

>[!NOTE]
>
>提供的建議取決於要求中指定的主機群組或環境ID。

看不到產品時，請確保使用正確的主機群組。 例如，當建議設定為使用測試環境且主機群組設定為測試時，可能需要在測試環境中重新建立集合，才會顯示產品。 若要查看每個環境中可用的產品，請對每個環境使用「目錄搜尋」。

**[!UICONTROL 環境]**&#x200B;篩選器可從[!DNL Target] UI中的下列位置使用：

* 目錄搜尋（**[!UICONTROL Recommendations]** > **[!UICONTROL 目錄搜尋]**）
* 建立集合對話方塊（**[!UICONTROL Recommendations]** > **[!UICONTROL 集合]** > **[!UICONTROL 新建]**）
* 更新集合對話方塊（**[!UICONTROL Recommendations]** > **[!UICONTROL 集合]** > **[!UICONTROL 編輯]**）
* 建立排除專案對話方塊（**[!UICONTROL 建議]** > **[!UICONTROL 排除專案]** > **[!UICONTROL 新建]**）
* 更新排除專案對話方塊（**[!UICONTROL 建議]** > **[!UICONTROL 排除專案]** > **[!UICONTROL 編輯]**）

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}

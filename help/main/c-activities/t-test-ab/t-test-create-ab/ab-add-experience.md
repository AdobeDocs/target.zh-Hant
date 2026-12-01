---
keywords: 鎖定目標; 體驗; 新增體驗; 體驗新增
description: 使用[!UICONTROL 視覺化體驗撰寫器] (VEC)將體驗新增至活動。
title: 如何在A/B活動中新增體驗？
feature: A/B Tests
role: User
level: Beginner, Intermediate
exl-id: c0f1b5a7-07b0-46c2-97f3-95dcc0fcbe3d
TQID: 'https://experienceleague.adobe.com/7qEiUXkfMbPmtB2eMio0LztOYM3naHxG-WRQZOyMmlU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '472'
ht-degree: 25%
---
# 新增體驗 {#ab-add-experience}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在A/B活動中新增和設計體驗，以及如何重新命名、重新導向、複製或刪除體驗。

>[!ENDSHADEBOX]

[!DNL Adobe Target] **[!UICONTROL 視覺化體驗撰寫器]** (VEC)提供用於新增及編輯您的頁面上體驗的視覺介面。 如需關於體驗的其他詳細資料，請參閱[體驗](/help/main/c-experiences/experiences.md)。

## 新增和設計體驗 {#add-experience}

若要新增體驗並變更該體驗的頁面：

1. 從VEC中的&#x200B;**[!UICONTROL 體驗]**&#x200B;頁面，按一下&#x200B;**[!UICONTROL 體驗]**&#x200B;窗格頂端的&#x200B;**[!UICONTROL 新增]**&#x200B;圖示（![新增圖示](/help/main/assets/icons/Add.svg)）。

   建立新活動後，VEC會在左側顯示兩個標籤：體驗A和體驗B。體驗A是控制體驗。 您可以對測試新增多個體驗。

1. Select您要變更的元素，並進行所需的變更。

   當您將滑鼠停留在頁面上的元素上時，這些元素會反白顯示。 任何強調顯示的元素可以使用 VEC 加以更改。 如果您在使用[!DNL Target Classic] （先前為[!DNL Test&Target]）的頁面上建立[!DNL Target]要求，該[!DNL Target]要求會顯示為顯示要求名稱的元素，且可如同任何其他元素般加以修改。

   如需可以在顯示頁面上執行元素以變更體驗的動作清單，請參閱[可視化體驗撰寫器選項](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)。

1. 完成體驗設計時，請按一下&#x200B;**[!UICONTROL 下一步]**。

>[!NOTE]
>
>如果您從主要頁面以外的來源 (例如在 `akamai.net` 上託管並在 `example.com` 上傳送的影像) 傳送影像，該影像不會顯示在流程圖中所顯示頁面的縮圖中。

## 重新命名體驗 {#rename-experience}

為體驗指定新名稱：

1. 按一下體驗旁的&#x200B;**[!UICONTROL 重新命名體驗]**&#x200B;圖示（ ![重新命名圖示](/help/main/assets/icons/Rename.svg) ）。

1. 指定新名稱，然後按一下[儲存]。**&#x200B;**

為體驗命名或重新命名時，不得使用下列字元：

| 字元 | 說明 |
|--- |--- |
| `/` | 正斜線 |
| `?` | 問號 |
| `#` | 數字符號 |
| `:` | 冒號 |
| `=` | 等號 |
| `+` | 加號 |
| `-` | 減號 |
| `@` | 「@」符號 |

## 將體驗重新導向至URL {#redirect-to-url}

若要將體驗的訪客傳送至其他URL，另請參閱[重新導向至URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md)：

1. 在&#x200B;**[!UICONTROL 體驗]**&#x200B;窗格中，按一下體驗旁的&#x200B;**[!UICONTROL 更多]**&#x200B;圖示（![更多圖示](/help/main/assets/icons/MoreSmall.svg) ），然後按一下&#x200B;**[!UICONTROL 重新導向至URL]**。

1. 指定您要重新導向體驗的URL。

1. （條件式） Select **[!UICONTROL 包含目前的查詢引數]**&#x200B;核取方塊。

1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

## 複製體驗 {#duplicate-experience}

您可以複製A/B測試中的體驗，不必重新建立體驗，即可進行微幅變更。 在&#x200B;**[!UICONTROL 體驗]**&#x200B;窗格中，按一下體驗旁的&#x200B;**[!UICONTROL 更多]**&#x200B;圖示（![更多圖示](/help/main/assets/icons/MoreSmall.svg) ），然後按一下&#x200B;**[!UICONTROL 複製]**。

## 刪除體驗 {#delete-experience}

在&#x200B;**[!UICONTROL 體驗]**&#x200B;窗格中，按一下體驗旁的&#x200B;**[!UICONTROL 更多]**&#x200B;圖示（![更多圖示](/help/main/assets/icons/MoreSmall.svg) ），按一下&#x200B;**[!UICONTROL 刪除]**，然後按一下&#x200B;**[!UICONTROL 刪除]**&#x200B;以確認動作。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-t-test-create-ab-ab-add-experience.md}}

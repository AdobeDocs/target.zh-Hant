---
keywords: 忽隱忽現，預先隱藏，預先隱藏，個人化，實作，防忽隱忽現， VEC，視覺化體驗撰寫器
description: 瞭解內容預先隱藏如何減少忽隱忽現情形：使用帳戶層級設定、輕量版頁面程式庫和每個活動的控制項，僅隱藏作用中Adobe Target個人化將變更的區域。
title: 個人化體驗的內容預先隱藏
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 0%
---
# 個人化體驗的內容預先隱藏 {#content-pre-hiding}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解內容預先隱藏如何減少忽隱忽現情形，以及如何針對帳戶和個別活動啟用它。

>[!ENDSHADEBOX]

當訪客載入頁面時，預設內容可能會短暫出現，然後由[!DNL Adobe Target]中的個人化內容取代。 這個可見的切換常稱為&#x200B;**忽隱忽現**，這是個人化方案的常見體驗問題。

內容預先隱藏只會隱藏活動在頁面載入期間個人化的頁面部分，藉此處理忽隱忽現情形，讓客戶看到的畫面閃爍情形和空白時間減少。

## 內容預先隱藏的運作方式

內容預先隱藏可透過頁面實作和每個活動的選擇，從帳戶預設運作：

1. 帳戶已啟用內容預先隱藏，以設定全域預設值。 預設為關閉。 如需詳細資訊，請參閱[啟用帳戶](#content-pre-hiding-enable-account)的內容預先隱藏。
1. 內容預先隱藏程式庫已新增至執行個人化活動之所有頁面的`<head>`。
1. [!DNL Target]從即時&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;和&#x200B;**[!UICONTROL 增強體驗撰寫器]**&#x200B;活動建置規則集。 規則集會列出傳送可能會變更的選擇器和區域。 不支援&#x200B;**[!UICONTROL 表單式撰寫器]**&#x200B;活動、自訂程式碼和重新導向體驗。
1. 程式庫會從Adobe CDN擷取該規則集，並僅在個人化內容仍在載入時預先隱藏相符的元素。
1. 在&#x200B;**[!UICONTROL 目標與設定]**&#x200B;中，可以為個別活動停用&#x200B;**[!UICONTROL 內容預先隱藏]**，但前提是在帳戶層級啟用。 如需詳細資訊，請參閱[啟用活動的內容預先隱藏](#content-pre-hiding-activity)。

## 啟用帳戶的內容預先隱藏 {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>只有&#x200B;**系統管理員**&#x200B;可以啟用執行個體的內容預先隱藏。

在啟用之前，會關閉例項的內容預先隱藏。 使用&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 實作]**&#x200B;開啟功能、設定預設值，並存取實作團隊的下載專案。

1. 在[!DNL Target]中，按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 實作]**。
1. 從&#x200B;**[!UICONTROL 內容預先隱藏]**&#x200B;功能表，啟用內容預先隱藏選項。

   ![](assets/content-pre-hiding-1.png)

1. 如有需要，請更新&#x200B;**[!UICONTROL 預先隱藏逾時]** （以秒為單位）。
1. 按一下&#x200B;**[!UICONTROL 儲存]**，將忽隱忽現管理設定套用至執行個體。
1. 按一下&#x200B;**[!UICONTROL 下載]**，然後將檔案新增至頁面`<head>`，使其在[!DNL at.js]或[!DNL Web SDK]之前載入。 如需完整的實作指示，請參閱[預先隱藏SDK的內容](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/client-side/prehide-sdk)。

   ![](assets/content-pre-hiding-2.png)

執行個體現在會使用儲存的內容預先隱藏和逾時設定，作為選擇加入之活動的預設值。

## 啟用活動的內容預先隱藏 {#content-pre-hiding-activity}

為執行個體啟用預先隱藏後，每個活動都可以在&#x200B;**[!UICONTROL 目標與設定]**&#x200B;中選擇加入或退出。 已啟用預先隱藏的活動會在即時時包含在目標行為中。 然後[!DNL Target]會從在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)中編寫的已上線活動中建置輕量型規則集，其中說明傳送可以變更的選擇器和區域。

建立或編輯活動時：

1. 開啟活動以啟用的預先隱藏選項。
1. 按一下&#x200B;**[!UICONTROL 編輯活動]**&#x200B;下拉式清單，然後選取&#x200B;**[!UICONTROL 編輯目標與設定]**。

   ![](assets/content-pre-hiding-3.png)

1. 從&#x200B;**[!UICONTROL 內容預先隱藏]**&#x200B;功能表，開啟&#x200B;**[!UICONTROL 啟用內容預先隱藏]**&#x200B;選項，以選擇加入或退出預先隱藏。

   ![](assets/content-pre-hiding-4.png)

1. 按一下&#x200B;**[!UICONTROL 「儲存並關閉」]**。

在儲存活動且活動上線或停用後，規則集會更新，以便預先隱藏與實際傳送的內容保持一致，而無須編輯每個啟動項的頁面程式碼。 在訪客端，程式庫會在每次頁面載入時從Adobe CDN擷取規則集，並僅在需要時預先隱藏相符元素，直到個人化內容準備就緒為止。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}

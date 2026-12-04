---
keywords: 主機；主機；主機群組；疑難排解；最佳實務；ubox；重新導向；重新導向；白名單；允許清單；黑名單；封鎖清單
description: 瞭解如何在Adobe [!DNL Target]中組織網站和生產前環境，以方便管理和分隔報表。
title: 主機
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 6%
---
# 主機 {#hosts}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Target]如何辨識主機、如何透過排序、搜尋、允許清單及刪除來管理主機，以及如何疑難排解常見的主機問題。

>[!ENDSHADEBOX]

組織網站和生產前環境，以便在[!DNL Adobe Target]中輕鬆管理和分隔報表。 主機管理的主要目標是確保網站上沒有意外出現非使用中的內容。 主機管理也會依[環境](/help/main/administrating-target/environments.md)來分隔報表資料。

主機是發出[!DNL Target]要求的任何網域。 在網站上，它通常是發出[!DNL Target]請求的URL的`location.hostname`屬性。

依預設，[!DNL Target]不會限制可以發出[!DNL Target]個要求並接收[!DNL Target]個回應的主機。 當新主機提出請求時，就會自動運作。 此程式也會啟用在未知或無法預期的不同網域上的測試。 若要覆寫此預設行為，請設定允許清單或封鎖清單，以限制哪些主機可搭配[!DNL Target]使用。

{{permissions-update}}

若要管理主機，請按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 主機]**。

## 辨識主機 {#recognizing-hosts}

>[!NOTE]
>
>無法刪除&#x200B;**[!UICONTROL 生產]**&#x200B;環境，即使已重新命名亦然。 我們假設此環境是提供最終作用中活動和測試的地方。 預設環境不允許檢視非使用中的行銷活動。

若要識別主機並將其新增至&#x200B;**[!UICONTROL 主機]**&#x200B;清單，必須符合下列條件：

* 主機上必須至少有一個[!DNL Target]要求。
* 主機上的頁面必須具備正確的at.js參考和[!DNL Target]要求，或自動產生的全域[!DNL Target]要求。
* 必須在瀏覽器中檢視具有[!DNL Target]要求的頁面。

檢視頁面之後，主機會列在&#x200B;**[!UICONTROL 主機]**&#x200B;清單中。 這可讓您在環境中管理主機，並預覽和啟動活動和測試。 這包括任何個人開發伺服器。

若要確定將主機新增至&#x200B;**[!UICONTROL 主機]**&#x200B;清單後，就能辨識該主機：

1. 按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 主機]**。

   ![主機功能表](assets/hosts.png)

1. 如果主機未列出，請重新整理瀏覽器。

   依照預設，新辨識的主機會置於&#x200B;**[!UICONTROL 生產]**&#x200B;環境中。 **[!UICONTROL 生產]**&#x200B;環境是最安全的環境，因為它不允許從這些主機檢視非作用中的活動。

1. 如有需要，請按一下「**[!UICONTROL 移動]**」圖示（「![移動」圖示](/help/main/assets/icons/MoveTo.svg)），將主機移至&#x200B;**[!UICONTROL 開發]**、**[!UICONTROL 測試]**&#x200B;或其他環境。

1. 若要排序&#x200B;**[!UICONTROL 主機]**&#x200B;清單，請按一下任何欄標題（**[!UICONTROL 名稱]**、**[!UICONTROL 環境]**&#x200B;或&#x200B;**[!UICONTROL 上次要求時間]**），以遞增或遞減順序排序清單。

1. 若要搜尋&#x200B;**[!UICONTROL 主機]**&#x200B;清單，請在&#x200B;**[!UICONTROL 搜尋主機]**&#x200B;方塊中輸入搜尋字詞。

1. 在&#x200B;**[!UICONTROL 主機]**&#x200B;清單中，按一下&#x200B;**[!UICONTROL 刪除]**&#x200B;圖示（![刪除圖示](/help/main/assets/icons/DeleteOutline.svg) ）。

1. 按一下「**[!UICONTROL 刪除]**」以確認刪除。

   >[!NOTE]
   >
   >如果有人瀏覽到主機上包含[!DNL Target]請求的頁面，則主機會再次列出。

## 建立允許清單 {#allowlist}

允許清單指定授權傳送[!DNL Target]要求給[!DNL Target]的主機（網域）。 所有其他產生請求的主機都會收到註銷的授權錯誤回應。

依預設，任何包含[!DNL Target]要求的主機都會在&#x200B;**[!UICONTROL 生產]**&#x200B;環境中向[!DNL Target]註冊，且可以存取所有使用中和已核准的活動。 當不需要此方法時，請使用允許清單來記錄適合發出[!DNL Target]要求並接收[!DNL Target]內容的特定主機。 所有主機都會繼續顯示在&#x200B;**[!UICONTROL 主機]**&#x200B;清單中，而環境仍可以將這些主機分組，並為每個主機指派不同的層級，例如主機是否可以看到使用中或非使用中的活動。

>[!IMPORTANT]
>
>**安全性最佳實務：**&#x200B;使用[!DNL Target]的ubox功能時，此允許清單也會控制[重新導向程式](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=zh-Hant){target=_blank}可瀏覽的網域清單。 當ubox屬於實作的一部分時，新增任何需要重新導向的網域。 如果允許清單未指定，[!DNL Adobe]將無法驗證重新導向URL，並防止可能的惡意重新導向。
>
>允許清單的優先順序高於環境。 在使用允許清單功能之前，請清除所有主機，以便只有允許清單允許的主機才會出現在主機清單中。 然後，主機就可以移至所需的環境。

若要建立允許清單：

1. 在&#x200B;**[!UICONTROL 主機]**&#x200B;清單中，按一下&#x200B;**[!UICONTROL 授權主機]**。

   ![主機功能表](assets/host_create.png)

1. 啟用&#x200B;**[!UICONTROL 啟用授權主機以進行內容傳送]**&#x200B;切換按鈕。

1. 在&#x200B;**[!UICONTROL 主機包含]**&#x200B;方塊中新增所需的主機。

   可新增多個主機，每個主機各一行。

   ![主機功能表](assets/host_create_2.png)

1. 若要建立無法將[!DNL Target]要求傳送至[!DNL Target]的主機（網域）封鎖清單，請在&#x200B;**[!UICONTROL 主機不包含]**&#x200B;方塊中新增所需的主機。

   可新增多個主機，每個主機各一行。

1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

如果未授權的主機發出[!DNL Target]要求，呼叫會以`/* no display - unauthorized mbox host */`回應。

在API呼叫中傳遞`mboxHost`時，會針對傳入的環境記錄轉換。 如果未傳遞任何環境，則呼叫中的主機預設為&#x200B;**[!UICONTROL 生產]**。

>[!NOTE]
>
>**[!UICONTROL 授權主機]**&#x200B;清單同時用於[!DNL Target]主機和預設重新導向主機。 新增所有已核准使用[!DNL Adobe Target] JavaScript SDK (at.js) *和*&#x200B;在ubox預設重新導向URL中使用的所有現有網域。 將來，新增任何類似的網域至允許清單。


## 疑難排解主機 {#troubleshooting-hosts}

當主機發生問題時，請嘗試下列疑難排解提示：

* **主機未出現在帳戶的清單中。**

  * 重新整理瀏覽器中的&#x200B;**[!UICONTROL 主機]**&#x200B;頁面。
  * 確認[!DNL Target]要求是否正確，包括at.js參考。
  * 嘗試瀏覽至主機上的其中一個[!DNL Target]要求。 主機上的任何[!DNL Target]請求都未曾在瀏覽器中轉譯。

* **隨機或未知的網域出現在[主機]清單中。**

  從網域向[!DNL Target]發出請求時（即網域呼叫at.js時），網域會顯示在清單中。 例如，當有人將網頁複製到另一台伺服器時，該網域會出現在清單中。 可能也會顯示來自爬蟲引擎、語言翻譯網站或本機磁碟機的網域。 當列出的網域不是團隊使用的網域時，按一下[刪除] **[!UICONTROL 以移除它。]**

* **[!DNL Target]要求傳回`/* no display - unauthorized mbox host */`.**

  此回應表示要求是在未獲授權的主機上發出。 請參閱[建立允許清單](#allowlist)。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}

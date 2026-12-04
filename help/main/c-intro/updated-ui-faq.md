---
keywords: target使用者介面；使用者介面；ui；常見問題集；faq
description: 有關更新[!DNL Target]t使用者介面的問答。
title: 我可以在哪裡找到有關已更新[!DNL Target] UI的常見問題集？
feature: Overview
hide: true
hidefromtoc: true
role: User, Admin, Developer
level: Intermediate
exl-id: 75db4791-ca51-472d-99dd-583f7a74b222
TQID: 'https://experienceleague.adobe.com/yMMNq7GL-lvpzJL9nw9mPm8QHmp0A0hgDK3spB1Z2r0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2010'
ht-degree: 1%
---
# [!DNL Target] UI更新常見問題集

2025年推出的新功能，[!DNL Adobe Target]重新設計的使用者介面可為所有使用者提供更乾淨、更直覺的體驗。 此常見問題集涵蓋[!DNL Target] UI和&#x200B;**[!UICONTROL Visual Experience Composer]** (VEC)的重要更新，包括導覽變更、功能放置和移除暫時UI切換。 無論您是行銷人員、開發人員或管理員，此指南都可協助您順利轉換及更聰明的工作流程。

## 淘汰Target UI版本切換的時間表是否已更新？

+++檢視詳細資料
[!DNL Target]團隊提供暫時功能，可讓您使用切換按鈕，在更新的[!DNL Target] UI和舊版之間切換。 此選項僅在UI轉出的最後階段可用。

![目標UI版本切換](/help/main/r-release-notes/assets/toggle.png)

轉出完成後，切換將會移除，且所有使用者都會永久轉換為更新後的UI。 [!DNL Adobe]建議提前規劃，因為此功能將很快淘汰。

### 淘汰時間表

由於最近發現的問題（主要與複雜的客戶自訂有關），[!DNL Target]團隊已調整淘汰時間表：

* **2025年6月17日**：所有IMS組織均已針對特定使用者或整個組織啟用更新的[!DNL Target] UI，以開始測試新體驗。

* **2025年6月30日**： [已更新 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md)成為已啟用UI版本切換之所有IMS組織的預設體驗。

  * 目前看到舊版UI的客戶，預設會在登入時看到更新的UI。
  * UI版本切換在7月底之前仍然可用，以便使用者在需要時切換回去。

  >[!IMPORTANT]
  >
  > [!DNL Adobe]強烈建議使用更新的[!DNL Target] UI。 只有在發生封鎖程式問題時，才能切換回舊版UI，因為切換切換行為[的限制](#limitations)。

* **2025年7月15日至7月30日**： UI版本切換將會分階段永久停用。 受影響的IMS組織無法再還原至舊版UI。

  * 例外會根據不同情況逐一審查。
  * 在封鎖程式問題解決期間，僅會短暫地允許切換式淘汰的延遲（幾天）。

如有任何疑慮或您預期在此轉換期間發生問題，請聯絡[Adobe客戶服務](/help/main/cmp-resources-and-contact-information.md#/help/main/cmp-resources-and-contact-information.md)。

### UI切換行為的限制 {#limitations}

下列資訊說明選擇使用版本切換時應該注意的限制：

* **新活動的可見性**：如果您切換回舊版使用者介面，在更新的UI中建立的活動將不可見。
* **編輯現有活動**：使用更新的UI時，對現有活動所做的變更（原本是在舊版UI中建立）會發佈至您的網站。 不過，如果您切換回去，這些更新不會顯示在舊版UI中；那裡只會顯示舊版UI進行的最後更新。
* **活動詳細資料的一致性**：無論您使用哪種UI，最新變更都會反映在您已上線的網站上。 不過，舊版UI只會顯示該版本的最新變更。 如果在更新的UI中編輯的活動看起來與您在舊版UI中看到的不同，這種情況可能會導致混淆。

### 深入瞭解更新UI的資源

* [[!DNL Target] UI更新常見問題集](/help/main/c-intro/updated-ui-faq.md)：此常見問題集解決有關新[!DNL Target] UI和&#x200B;**[!UICONTROL Visual Experience Composer]** (VEC)的常見問題，包括導覽變更、功能位置以及暫時性UI版本切換的淘汰。 無論您是行銷人員、開發人員或管理員，本FAQ可協助您順利轉換並充分運用更新後的UI。
* [[!DNL Target Standard/Premium] 25.2.1 （2025年2月17日）發行說明](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2)：提供&#x200B;**[!UICONTROL 活動]**、**[!UICONTROL Recommendations]**&#x200B;和&#x200B;**[!UICONTROL Visual Experience Composer]** (VEC)在[!DNL Target]中的主要UI變更摘要。
* [[!DNL Target Standard/Premium] 25.1.1 （2025年1月9日）發行說明](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1)：提供&#x200B;**[!UICONTROL 選件程式庫]**&#x200B;在[!DNL Target]中的主要UI變更摘要。
* [瞭解 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md)：提供簡短的總覽，協助您熟悉[!DNL Target]，並提供連結，以取得更深入的資訊和逐步指示。
* [[!UICONTROL 視覺化體驗撰寫器]變更](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)： [!DNL Adobe Target Standard/Premium] 25.2.1版本（2015年2月17日）推出更新的&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)。 本文說明VEC舊版和更新版本之間的差異。
* [[!UICONTROL 視覺化體驗撰寫器]選項](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)：本文說明更新的VEC UI及其選項。

+++

## 我可以在哪裡找到有關已更新[!DNL Target] UI的詳細資訊？

+++詳細資料
下列資源提供資訊以進一步瞭解更新的[!DNL Target] UI：

* [[!DNL Target Standard/Premium] 25.1.1 （2025年1月9日）發行說明](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1)：提供&#x200B;**[!UICONTROL 選件程式庫]**&#x200B;在[!DNL Target]中的主要UI變更摘要。

* [瞭解 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md)：提供簡短的總覽，協助您熟悉[!DNL Target]，並提供連結，以取得更深入的資訊和逐步指示。

* [[!UICONTROL 視覺化體驗撰寫器]變更](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)： [!DNL Adobe Target Standard/Premium] 25.2.1版本（2015年2月17日）推出更新的&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)。 本文說明VEC舊版和更新版本之間的差異。

* [[!UICONTROL 視覺化體驗撰寫器]選項](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)：本文說明更新的VEC UI及其選項。

+++

## 更新的UI是否可供所有目前的[!DNL Target]客戶（[!UICONTROL Standard]和[!UICONTROL Premium]）使用？

+++詳細資料
更新的UI可供所有[!DNL Target]客戶使用，**[!UICONTROL Standard]**&#x200B;和&#x200B;**[!UICONTROL Premium]**。 不需要升級授權或SKU。

如需有關轉出和取代暫時UI版本切換的詳細資訊，請參閱[您需要瞭解的時間性更新](/help/main/r-release-notes/release-notes.md#time-sensitive)。

+++

## 在舊版UI被取代之前，目前的Bug清單是否會得到修正？

+++詳細資料
[!DNL Target]團隊正在主動解決與新UI轉出相關的問題。 版本注意事項中會詳細說明更新和持續改善。

如需有關轉出和取代暫時UI版本切換的詳細資訊，請參閱[您需要瞭解的時間性更新](/help/main/r-release-notes/release-notes.md#time-sensitive)。

+++

## 如果客戶偏好使用舊版UI，可以申請UI版本切換以保留其帳戶嗎？

+++詳細資料
UI版本切換是暫時功能，可讓您使用切換按鈕，在更新的[!DNL Target] UI和舊版之間切換。 此選項僅在UI轉出的最後階段可用。 轉出完成後，切換將會移除，所有使用者將永久轉換為更新後的UI。

使用UI版本切換有幾項限制，包括新活動的可見性、現有活動的編輯，以及活動詳細資訊的一致性。

如需詳細資訊，請參閱[您需要瞭解的時間性更新](/help/main/r-release-notes/release-notes.md#time-sensitive)。

+++

## [!DNL Adobe]可以延遲移轉至更新的UI直到完整轉出完成嗎？

+++詳細資料
[!DNL Target]不提供延遲或自訂UI移轉時間的選項。 客戶會分階段轉換，轉出排程由[!DNL Adobe]管理。 如需最新更新，請參閱發行說明。

使用UI版本切換有幾項限制，包括新活動的可見性、現有活動的編輯，以及活動詳細資訊的一致性。

如需詳細資訊，請參閱[您需要瞭解的時間性更新](/help/main/r-release-notes/release-notes.md#time-sensitive)。

+++

## 更新後的VEC如何處理重新排列、調整大小、移動、隱藏和移除選項，這些選項與舊版VEC有何不同？ {#options}

+++詳細資料
**[!UICONTROL 重新排列]**：在舊版VEC中，重新排列選項會使用覆蓋來讓使用者在其同層級群組內重新定位元素。 移動僅限於變更同層級元素之間的順序。

在更新的VEC中，此功能會透過向前移動和向後移動動作而簡化。 這些控制項會以棧疊順序向前或向後移動元素，來調整元素在版面中的位置（水平與垂直）。

**調整大小**： **[!UICONTROL 調整大小]**&#x200B;功能位於&#x200B;**[!UICONTROL 大小]**&#x200B;區段下的&#x200B;**[!UICONTROL 屬性]**&#x200B;面板中。 使用者可以直接調整元素的寬度和高度。 進階設定包括：

* 最小/最大寬度和高度控制項
* 溢位行為設定。
* 媒體元素的物件符合度選項

這些工具可精確控制元素維度和版面配置行為。

**移動**：在&#x200B;**[!UICONTROL 位置]**&#x200B;區段下的&#x200B;**[!UICONTROL 屬性]**&#x200B;面板中找到&#x200B;**[!UICONTROL 移動]**&#x200B;選項。 此選項可讓使用者：

* 設定元素的位置（例如，絕對、相對、固定）
* 定義分層的z索引
* 選擇定位型別

更新的&#x200B;**[!UICONTROL 屬性]**&#x200B;邊欄也支援自訂的內嵌樣式，可在預設集選項不符合版面配置需求時提供彈性。

**[!UICONTROL 隱藏]**： **[!UICONTROL 隱藏]**&#x200B;功能位於&#x200B;**[!UICONTROL 屬性]**&#x200B;面板。 選取元素後，按一下&#x200B;**[!UICONTROL 隱藏元素]**&#x200B;以將其從檢視中移除，而不將其刪除。 這對於在設計或預覽期間管理可見性很有用。

**[!UICONTROL 移除]**： **[!UICONTROL 移除]**&#x200B;功能可透過&#x200B;**[!UICONTROL 屬性]**&#x200B;面板存取。 選取元素後，按一下移除元素，即可將其從頁面中刪除。 此動作會從版面中永久移除元素。

+++

## 我可以收合[!UICONTROL 元件]、[!UICONTROL 修改]和[!UICONTROL 屬性]導軌，以便放大[!UICONTROL 設計]面板嗎？ {#collapse}

+++詳細資料

可以，您可以收合這些邊欄，讓您展開&#x200B;**[!UICONTROL 設計]**&#x200B;畫布，更輕鬆進行編輯。 方法如下:

>[!NOTE]
>
>**[!UICONTROL 顯示元件]**&#x200B;圖示（![顯示元件圖示](/help/main/assets/icons/Add.svg)）和&#x200B;**[!UICONTROL 顯示修改]**&#x200B;圖示（![顯示修改邊欄](/help/main/assets/icons/History.svg)）可作為切換來顯示適當的選項。

**收合[!UICONTROL 元件]邊欄**

若要收合&#x200B;**[!UICONTROL 元件]**&#x200B;邊欄並放大&#x200B;**[!UICONTROL 設計]**&#x200B;畫布，當&#x200B;**[!UICONTROL 元件]**&#x200B;邊欄開啟時，請按一下（![顯示元件圖示](/help/main/assets/icons/Add.svg) ）圖示。

**收合[!UICONTROL 修改]邊欄**

若要收合&#x200B;**[!UICONTROL 修改]**&#x200B;邊欄並放大&#x200B;**[!UICONTROL 設計]**&#x200B;畫布，當&#x200B;**[!UICONTROL 修改]**&#x200B;邊欄開啟時，請按一下&#x200B;**[!UICONTROL 顯示修改]**&#x200B;圖示（![顯示修改邊欄](/help/main/assets/icons/History.svg) ）圖示。

**收合[!UICONTROL 屬性]邊欄**

若要收合&#x200B;**[!UICONTROL 屬性]**&#x200B;邊欄並放大&#x200B;**[!UICONTROL 設計]**&#x200B;畫布，請按一下邊欄右側的&#x200B;**[!UICONTROL 顯示/隱藏屬性]**&#x200B;圖示（ ![屬性圖示](/help/main/assets/icons/Propertie.svg)）以收合或顯示&#x200B;**[!UICONTROL 屬性]**&#x200B;邊欄。

+++

## [!UICONTROL 另存為草稿]和[!UICONTROL 正在同步]狀態是否仍然可用？

+++詳細資料
隨著使用者介面的最新更新，**[!UICONTROL 另存為草稿]**&#x200B;和&#x200B;**[!UICONTROL 正在同步]**&#x200B;狀態已無法使用。 如需詳細資訊，請參閱[將篩選器套用至活動清單](/help/main/c-activities/activities.md#filters)下的狀態。

+++

## 如何判斷活動是在舊版UI或更新的UI中建立或編輯的？

+++詳細資料
在更新的UI中建立或編輯的活動會遵循相同的引導式、三個步驟工作流程，並且可能包含UI特定的中繼資料或舊版建立活動中不存在的格式。 雖然介面中沒有可見的標籤或標籤，但版面、結構或可用選項（例如增強型鎖定目標或預覽功能）中的差異可指出使用的UI。 如需詳細識別資訊，請檢查活動的變更記錄，或查閱您的實作記錄。

+++

## 在舊版和更新的UI中建立優惠方案有何不同？ 是否需要其他屬性？

+++詳細資料
**[!UICONTROL 選件程式庫]** UI要求所有選件的屬性定義一致。 建立僅限於此活動（臨機）的選件時，使用者也必須指定選件名稱。 此資訊會顯示在&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;中，如此一來，您就更容易辨識優惠方案，而不需檢閱程式碼或內容。

+++

## 更新後的UI中的優惠方案預覽連結有什麼改變？

+++詳細資料
**[!UICONTROL 體驗片段]**&#x200B;預覽連結可在&#x200B;**[!UICONTROL 快速資訊]**&#x200B;彈出視窗中使用，按一下與所選片段對應的資訊圖示（ ![資訊圖示](/help/main/assets/icons/InfoOutline.svg)）時顯示。

+++

## 使用更新的UI編輯現有活動時，我必須停用[!UICONTROL 增強體驗撰寫器]。 [!DNL Adobe]是否觀察到與其他客戶類似的行為？

+++詳細資料
是. 使用[!DNL Adobe Experience Cloud] [!DNL Visual Editing Helper extension]時，您可能需要停用&#x200B;**[!UICONTROL 增強體驗撰寫器]** (EEC) 。

如需詳細資訊，請參閱「[Visual Editing Helper 擴充功能](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)」。

+++

## 您可以將加入允許清單的新IP的詳細資料指向我嗎？

+++詳細資料
如需可加入允許清單之IP位址的詳細資訊，請參閱下列文章：

* **增強體驗撰寫器(EEC)**：請參閱[EEC不會載入無法在公用IP上存取的內部QA URL](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md#eec-ip-addresses)
* **[!UICONTROL 建議]**：檢視Recommendations摘要處理伺服器使用的[IP位址](/help/main/c-recommendations/c-recommendations-faq/ip-addresses-marketing-cloud.md)。

+++

## 環境是否會依預設在新的Recommendations UI上重設為測試？

+++詳細資料
環境現在預設為客戶使用的最後一個環境。 若要切換環境，請使用&#x200B;**[!UICONTROL 目錄搜尋]** UI右上角的&#x200B;**[!UICONTROL 環境]**&#x200B;選取器。

![環境引數](/help/main/c-intro/assets/environmnent.png)

+++

## 將[!DNL Adobe Analytics]或[!DNL Customer Journey Analytics]連線到[!DNL Target]有多複雜？

+++詳細資料
將[!DNL Adobe Analytics] (AA)或[!DNL Customer Journey Analytics] (CJA)與[!DNL Target]整合的範圍包括中度到進階工作，視您目前的設定而定。 如果您使用[!DNL Adobe Experience Platform]並已實作[!DNL Platform Web SDK]，則整合會更簡化。 不過，使用at.js或AppMeasurement的舊版實作可能需要額外的設定，包括：

* 啟用[Analytics for Target (A4T)整合](/help/main/c-integrating-target-with-mac/a4t/a4t.md)
* 將[[!DNL Target] 報告整合至 [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)。
* 對應報表套裝和資料檢視
* 確保一致的身分解析(ECID)
* 驗證資料收集和歸因設定

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-updated-ui-faq.md}}

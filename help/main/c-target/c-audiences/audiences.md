---
keywords: 客群;客群規則;建立客群;建立客群;鎖定目標客群;報表客群;報表客群;區段;自訂輪廓參數;客群定義;客群清單
description: 瞭解如何在[!DNL Adobe Target]中使用對象。
title: 如何使用「對象清單」？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 7af7f101-f550-4fdc-bcd9-90e4107b0415
TQID: https://experienceleague.adobe.com/nILXQc8jdwte7CL1S0v7NDmyeh72N8yeI-gwBP2wz8g
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1022'
ht-degree: 10%
---
# 開始使用對象清單 {#get-started-audiences-list}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解對象如何在[!DNL Adobe Target]中運作、如何使用&#x200B;**[!UICONTROL 對象]**&#x200B;清單，以及如何檢視對象定義和使用情況。

>[!ENDSHADEBOX]

[!DNL Adobe Target]中的對象會決定哪些人可以看到鎖定目標活動中的內容與體驗。 可使用鎖定目標之處皆可使用對象。 鎖定目標活動時，可使用下列選項：

* 從&#x200B;**[!UICONTROL 對象]**&#x200B;清單中Select可重複使用的對象。
* [建立活動特定對象](/help/main/c-target/creating-activity-only-audience.md)並鎖定該對象。
* [結合多個對象](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)以建立隨選對象。

[!DNL Adobe Analytics]所收集的對象資料也可在[!DNL Target]和其他[!DNL Adobe Experience Cloud]應用程式中用於即時鎖定目標和個人化。 如需詳細資訊，請參閱[Experience Cloud對象](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=zh-Hant&?lang=zh-Hant)。

[!DNL Target]中有兩種型別的對象：

* **鎖定目標對象**：傳送不同的內容給不同型別的訪客。
* **報表對象**：判斷不同型別的訪客如何回應相同的內容，以便分析測試結果。

在[!DNL Target]中，只有在[!DNL Target]是報表來源時，才能設定報表對象。 如果[Adobe Analytics是報表來源](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)，則報表對象必須在[!DNL Analytics]內設定。

也可以鎖定自訂設定檔引數和`user.`引數。 建立對象時，將用於定位活動的屬性拖曳至對象產生器視窗。 如果未顯示所需的屬性，表示該屬性並未由mbox觸發。 在&#x200B;**[!UICONTROL 「自訂參數」]**&#x200B;下拉式清單中可取得其他自訂 mbox 參數。

## 使用對象清單 {#use-list}

若要存取&#x200B;**[!UICONTROL 對象]**&#x200B;清單，請按一下頂端功能表列中的&#x200B;**[!UICONTROL 對象]**。

![[!UICONTROL 對象]清單](assets/audiences_list.png)

**[!UICONTROL 對象]**&#x200B;清單包含可用於活動的對象。 用它來建立、編輯、複製、複製或合併對象。 可以編輯任何對象，包括使用[!DNL Adobe Target] API或[[!DNL Adobe Target] MCP伺服器](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md)建立的對象。 此清單也顯示原本建立對象的來源：

* [!DNL Adobe Target]
* [!DNL Adobe Target] API
* [!DNL Adobe Target] MCP伺服器
* [!DNL Adobe Target Classic]
* [!DNL Experience Cloud]
* [!DNL Adobe Experience Platform]

  >[!NOTE]
  >
  >使用[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=zh-Hant){target=_blank}的所有[!DNL Target]客戶都可使用[!DNL Adobe Experience Platform]來源。 來自[!DNL Adobe Experience Platform]的可用對象可依原樣使用，或[與現有對象](/help/main/c-target/combining-multiple-audiences.md)結合。
  >
  >使用者在[!DNL Target]中必須具有&#x200B;**[!UICONTROL 核准者]**&#x200B;或以上狀態才能在AEP/RTCDP ([!DNL Real-time Customer Data Platform])中設定[!DNL Target] **[!UICONTROL 目的地]**&#x200B;卡片。
  >
  >如需詳細資訊，請參閱[使用來自Adobe Experience Platform的對象](#aep)。

無法重新命名預先定義的對象，例如&#x200B;**[!UICONTROL 新訪客]**&#x200B;和&#x200B;**[!UICONTROL 再度訪問的訪客]**。

當使用最初在[!DNL Experience Cloud]或[!DNL Adobe Experience Platform]中建立的對象時，如果活動參考了已在[!DNL Experience Cloud]或[!DNL Adobe Experience Platform]中刪除的對象，[!DNL Target]會顯示警示：

* 警告圖示會顯示在&#x200B;**[!UICONTROL 對象]**&#x200B;清單和對象選擇器中。 [!DNL Target] UI中的工具提示也表示對象已在[!DNL Experience Cloud]或[!DNL Adobe Experience Platform]中刪除。
* 嘗試將多個對象與已刪除的對象合併，或儲存參考已刪除對象的活動時，系統會顯示警告訊息。

## 在清單中尋找對象 {#find}

使用下列選項在&#x200B;**[!UICONTROL 對象]**&#x200B;清單中尋找對象：

* **篩選器：**&#x200B;使用&#x200B;**[!UICONTROL 篩選器]**&#x200B;按鈕，依來源篩選清單： [!DNL Adobe Target]、[!DNL Adobe Target Classic]、[!DNL Experience Cloud]和[!DNL Adobe Experience Platform]。

  [!UICONTROL 對象]清單![&#128279;](assets/filters.png)中的篩選器選項

* **搜尋：**&#x200B;使用&#x200B;**[!UICONTROL 搜尋對象]**&#x200B;方塊來搜尋清單。 搜尋對象名稱的任何部分，或將特定字串括在引號中。
* **排序：**&#x200B;按一下欄標題，依對象名稱或上次修改日期來排序清單，然後選取升序或降序。

## 使用受眾清單中的同事 {#coworker}

如果您的組織可以存取[!DNL Coworker]，**[!UICONTROL 對象]**&#x200B;清單會在[!DNL Target]中建立的每個對象旁提供&#x200B;**[!UICONTROL 詢問同事]**&#x200B;功能表。 功能表不適用於匯入的對象、僅限於此活動的對象或活動的對象選擇器。

![對象清單的同事功能表](assets/audience_coworker.png){zoomable="yes"}

選擇下列其中一個專案，以開啟[!DNL Coworker]並詢問關於該對象的問題：

* **[!UICONTROL 說明此對象的規則]**：請[!DNL Coworker]以簡單的語言說明對象的規則。
* **[!UICONTROL 建立改善的復本]**：讓[!DNL Coworker]根據選取的對象建立新對象，並提出改善建議。 此專案僅在可以編輯和複製對象時可用。
* **[!UICONTROL 尋找重複或重疊的對象]**：讓[!DNL Coworker]將對象的規則與資料庫中的其他對象進行比較，並建議是否要合併、保留或刪除這些對象。
* **[!UICONTROL 檢查此對象的使用位置]**：請[!DNL Coworker]列出使用對象的活動，並標示對象變更將影響的已上線活動。
* **[!UICONTROL 向同事詢問此對象]**：開啟[!DNL Coworker]，將對象作為內容，然後詢問您自己的問題。

如需詳細資訊，請參閱[Adobe Target的同事技能](/help/main/c-intro/coworker-skills.md)。

## 檢視對象定義 {#section_11B9C4A777E14D36BA1E925021945780}

您可在[!DNL Target] UI中不同位置的快顯示卡上檢視對象定義詳細資料，而不需開啟對象。 此功能適用於在[!DNL Target Standard/Premium]中建立的對象，以及從[!DNL Target Classic]匯入或使用API建立的對象。

例如，按一下所需對象的&#x200B;**[!UICONTROL 檢視詳細資料]**&#x200B;圖示，即可存取下列對象定義卡：

![活動 > 客群定義](assets/audience_definition_list.png)

按一下活動&#x200B;**[!UICONTROL 總覽]**&#x200B;頁面上的&#x200B;**[!UICONTROL 檢視詳細資料]**&#x200B;圖示，即可存取下列對象定義卡：

![活動 > 客群定義](assets/view-details-activity-overview.png)

對象定義卡片會顯示對象的型別、來源和屬性。 按一下[檢視完整詳細資料] **檢視參考該對象的其他活動（如果適用）。**&#x200B;在活動的&#x200B;**[!UICONTROL 總覽]**&#x200B;頁面上，按一下&#x200B;**[!UICONTROL 對象使用狀況]**。

對象使用資訊有助於避免在編輯對象時意外影響其他活動。 此資訊包括&#x200B;**[!UICONTROL 已上線的活動]**、**[!UICONTROL 非使用中的活動]**、**[!UICONTROL 已封存的活動]**&#x200B;和&#x200B;**[!UICONTROL 正在同步的活動]**。 此功能適用於所有對象（資料庫對象和[僅限於此活動的對象](/help/main/c-target/creating-activity-only-audience.md#activity-only-audience)）。

如果對象是[與其他對象](/help/main/c-target/combining-multiple-audiences.md)結合，且結合的對象是用來建立活動，則兩個對象的使用資訊會列出該新建立的活動。

<!--
The following audience definition card is for an audience imported from the Adobe Experience Cloud. In this instance, the audience was imported from Adobe Audience Manager (AAM).

![Usage tab on Audience Definition card](assets/audience_definition_mc.png)

The following details are available for these imported audience types:

| Audience Type | Details |
|--- |--- |
|Mobile audience|Marketing Name, Vendor, and Model.<br>The `matches | does not match` operator displays instead of `equals | does not equal`<br>![Imported Mobile Audience](/help/main/c-target/c-audiences/assets/imported_mobile_audience.png).|
|Visitor-behavior audience|**user.categoryAffinity:** `categoryAffinity` with `FAVORITE` parameter.<br>![Imported Category Affinity](/help/main/c-target/c-audiences/assets/imported_category_affinity.png)<br>**Monitoring:** Monitoring service equals true.<br>**No Monitoring Service:** Monitoring service equals false.<br>![Imported Monitoring](/help/main/c-target/c-audiences/assets/imported_monitoring.png)|
|Audiences using the NOT operator|**Single Rule:** Target displays the audience in the format `[All Visitor AND [NOT [rule]`. Single NOT rule displays with AND with `AllVisitor` audience.<br>![Imported Not Audience](/help/main/c-target/c-audiences/assets/imported_not_audience.png)|

Keep the following points in mind as you work with imported audiences:

* Expression target audiences are no longer supported in Target Standard/Premium. 
* Target Standard/Premium does not support some deprecated audiences or has improved operators for ease of use. Because of this, the definition of an imported audience, although working as per definition, does not mean that same is now available for creation in the Standard/Premium interface. For example, Social Audiences are visible with their rules but Target Standard/Premium does not allow social audiences to be created.
-->

## 使用來自 [!DNL Adobe Experience Platform] 的客群 {#aep}

在[!DNL Adobe Experience Platform]中建立的對象可提供更豐富的客戶資料，從而帶來更具影響力的個人化。 如需詳細資訊，請參閱[使用來自 [!DNL Adobe Experience Platform]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#aep)的對象。

## 訓練影片 {#training-video}

+++ 使用對象

此影片包含使用對象的相關資訊：

* 說明詞語「對象」
* 說明將對象用於最佳化的兩個方式
* 在對象清單中尋找對象
* 將活動鎖定至對象
* 對活動中的被動報表使用對象

>[!VIDEO](https://video.tv.adobe.com/v/17398)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-audiences.md}}

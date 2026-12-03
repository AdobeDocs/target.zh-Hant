---
keywords: 發行說明；新功能；發行；更新；更新；發行；增強功能；增強功能；修正；錯誤修正；更新；目前更新
description: 了解 [!DNL Adobe Target] 目前版本包含的新功能、加強功能和錯誤修正，其中包括 SDK、API 和 JavaScript 程式庫。
landing-page-description: 深入了解 [!DNL Adobe Target] 目前版本所包含的新功能、增強功能和修正。
short-description: 深入了解 [!DNL Target] 目前版本所包含的新功能、增強功能和修正。
title: 目前發行的版本包含哪些內容？
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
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
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: af21c863c43314dab2c3c7f03e72b5c28d2f017d
workflow-type: tm+mt
source-wordcount: '835'
ht-degree: 20%
---
# [!DNL Target] 發行說明 (最新)

探索[!DNL Adobe Target]的最新功能、增強功能和修正。 這些發行說明也涵蓋了[!DNL Target] API、SDK、[!DNL Adobe Experience Platform Web SDK]、at.js和其他平台元件（如適用）的更新。

問題編號（例如TGT-12345）供[!DNL Adobe]內部使用。

## [!DNL Target Standard/Premium] 26.12.1 （2026年12月10日）

<table>
<thead>
<tr>
<th><strong>「對象」和「選件」資料庫中新增了同事功能表</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>如果您的組織可以存取[!DNL Coworker]，<strong>對象</strong>資料庫中的每個對象，以及<strong>選件</strong>資料庫中的每個代碼選件，現在都會有<strong>詢問同事</strong>功能表。 選擇問題以開啟包含所選對象或選件相關提示的[!DNL Coworker]，或選擇最後一個專案以開始與對象或選件聊天作為內容。</p>
<ul>
<li>針對在[!DNL Target]中建立的對象，功能表可協助您說明對象規則、建立改良的復本、尋找重複或重疊對象，以及檢查對象的使用位置。 如需詳細資訊，請參閱<a href="../c-target/c-audiences/audiences.md#coworker">使用對象清單中的同事</a>。</li>
<li>針對代碼選件，功能表可協助您檢查選件是否有錯誤、撰寫A/B測試變體、個人化對象的選件、將選件複製到另一個工作區，以及檢查選件的使用位置。 如需詳細資訊，請參閱<a href="../c-experiences/c-manage-content/assets-working.md#coworker">使用代碼選件程式庫中的同事</a>。</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>問題參考：TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1 （2026年11月12日）

<table>
<thead>
<tr>
<th><strong>同事進入點已新增至活動清單</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>如果您的組織可以存取[!DNL Coworker]，則<strong>活動</strong>清單現在包含每個活動的<strong>檢閱我的即時測試</strong>按鈕和<strong>詢問同事</strong>功能表。 使用它們來讓[!DNL Coworker]檢閱您的已上線活動或回答有關特定活動的問題。</p>
<p>如需詳細資訊，請參閱<a href="../c-activities/activities.md#coworker">活動清單</a>。</p>
<p>問題參考：TGT-56536</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.10.2 （2026年10月15日）

<table>
<thead>
<tr>
<th><strong>Adobe Target新增Safari支援</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] [!DNL Safari]瀏覽器現在支援。 請注意，[!DNL Safari]不支援視覺化體驗撰寫器和[!DNL Enhanced Experience Composer]。 因此，[!DNL VEC]中現在會出現覆蓋，以通知使用者必須切換至[!DNL Chrome]才能使用編輯器。</p>
<p>如需詳細資訊，請參閱<a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">瀏覽器需求</a>。</p>
<p>問題參考：TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 活動] | **活動總覽中顯示的目標設定不正確**<br>&#x200B;修正活動的&#x200B;**[!UICONTROL 總覽]**&#x200B;頁面中顯示的目標設定不正確的問題。 例如，`https://`已新增至頁面URL，而且&#x200B;**[!UICONTROL URL包含]**&#x200B;條件未顯示，即使實際目標設定正確。 | TGT-56326 |
| [!UICONTROL 推薦] | **即時活動中更新促銷活動後所顯示的備用建議**<br>&#x200B;修正了在即時[!DNL Recommendations]活動中編輯促銷活動導致[!DNL Target]建立新促銷活動和建議單位的問題，即使其定義未變更亦然。 | TGT-56369 |
| [!UICONTROL 報表] | **兩週後刪除報表預設集**<br>&#x200B;修正使用者為活動儲存的報表預設集在約兩週後自動刪除的問題。 | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 （2026年10月13日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 目標分析] | **A4T報告失敗並出現「發生錯誤」錯誤**<br>&#x200B;修正使用新新增報告套裝的[!DNL A4T]活動在[!DNL Target]報告中顯示「發生錯誤」錯誤而非結果的問題。 按一下Analytics中的&#x200B;**[!UICONTROL 檢視]**&#x200B;也會顯示「不相容的報告套裝」訊息，但遺失[!DNL Analytics for Target]分類資訊。 | TGT-56389 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **顯示原始HTML而非透過mbox傳遞的[!DNL Experience Fragments]的選件名稱**<br>&#x200B;修正透過mbox傳遞[!DNL Experience Fragment]時，**[!UICONTROL 修改]**&#x200B;面板顯示原始HTML/程式碼而非選件名稱的問題。 | TGT-56241 |

## 您需要瞭解的時間性更新 {#time-sensitive}

>[!IMPORTANT]
>
>針對與[!DNL Adobe Target]和您的實作相關的時效性更新，[!DNL Adobe]會透過[!UICONTROL Experience League]提供詳細的發行說明和檔案。 檢閱與您的實作相關的下列重要摘要。

### [!DNL Target] UI版本切換為棄用

如需詳細資訊，請參閱[[!DNL Target] UI更新常見問題](/help/main/c-intro/updated-ui-faq.md)。

## 其他資源

| 資源 | 詳細資料 |
|---|---|
| [發行說明：Adobe Target Platform Experience Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=zh-Hant) | 有關 Platform Web SDK 各版本變更的詳細資料。 |
| [at.js 版本詳細資料](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank} | 有關 [!DNL Adobe Target] at.js JavaScript 程式庫每個版本中的變更的詳細資料。 |
| [文件變更](/help/main/r-release-notes/doc-change.md) | 本指南未包含在這些發行說明中的更新詳細資訊。 |
| [舊版的發行說明](/help/main/r-release-notes/release-notes-for-previous-releases.md) | 有關舊版Target Standard和Target Premium中的新功能和增強功能的資訊。 |
| [Adobe Experience Cloud發行說明](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=zh-Hant){target=_blank} | Adobe Experience Cloud解決方案的最新發行說明。 |

## 搶鮮版版本資訊 {#section_5D588F0415A2435B851A4D0113ACA3A0}

下列資源可讓您檢視下一個[!DNL Target]版本即將推出的內容。

| 資源 | 詳細資料 |
|---|---|
| [Adobe 優先產品更新](https://www.adobe.com/tw/subscription/priority-product-update.html){target=_blank} | 收到對 [!DNL Target] 以及其他 [!DNL Adobe Experience Cloud] 解決方案未來產品增強功能的提前通知。 |
| [Target 發行說明 - 搶鮮版](/help/main/r-release-notes/target-release-notes.md){target=_blank} | 本月的[!DNL Target]版本相關資訊，包括發行前資訊。 |

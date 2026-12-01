---
keywords: SPA VEC; React; Angular; react.js; SPA 可視化體驗撰寫器; SPA 體驗撰寫器選項; 單一頁面應用程式; SPA; 行動體驗選項; Target 檢視
description: 瞭解如何在Adobe [!DNL Target]中使用SPA VEC，在SPA上自己動手建立測試並個人化內容，無需持續開發的相依性。
title: 開始使用SPA視覺化體驗撰寫器
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1030'
ht-degree: 13%
---
# 開始使用SPA視覺化體驗撰寫器 {#spa-vec}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用[!DNL Adobe Target] **[!UICONTROL 視覺化體驗撰寫器]** (VEC)在單頁應用程式上建立A/B測試和體驗鎖定目標活動。

>[!ENDSHADEBOX]

**[!UICONTROL 視覺化體驗撰寫器]** (VEC)可讓行銷人員透過[!DNL Adobe Target]的全域mbox，自己動手建立傳統多頁應用程式上的活動並個人化體驗。 此方法仰賴頁面載入時或透過後續伺服器呼叫擷取選件，而這會造成延遲，如下圖所示。 對於單頁應用程式(SPA)，此延遲會降低使用者體驗和應用程式效能。

![傳統生命週期與 SPA 生命週期的比較](/help/main/c-experiences/assets/trad-vs-spa.png)

適用於SPA的VEC能讓行銷人員在SPA上建立測試並個人化內容，無需持續開發的相依性。 它可用來在熱門架構（例如React和Angular）上建立[A/B測試](/help/main/c-activities/t-test-ab/test-ab.md)和[體驗鎖定目標](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活動。

## 檢視和單頁應用程式 {#spa-views}

適用於SPA的VEC仰賴稱為「檢視」的概念：視覺化元素的邏輯群組，共同構成SPA體驗。 SPA會根據使用者互動，視為透過檢視（而非URL）進行轉換。 檢視可代表整個網站或網站內的一組視覺元素。

下表列出在React中實作的假設性電子商務網站的檢視範例。 這些連結會在新的瀏覽器標籤中開啟示範網站。

<table>
<thead><tr><th>頁面</th><th>「檢視」涵蓋的內容</th><th>檢視名稱</th><th>範例</th></tr></thead>
<tbody>
<tr><td>首頁</td><td>整個首頁，其中包括宣傳復活節特賣和最新產品的主圖影像。</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="首頁網站熒幕擷圖" width="600"></td></tr>
<tr><td>產品網站</td><td>整個產品頁面，或該頁面上顯示的四個產品（當它們群組為檢視時）。</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="產品網站熒幕擷圖" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="四個產品群組為檢視的產品網站熒幕擷圖" width="600"></td></tr>
<tr><td>在<strong>載入更多</strong>後點選產品網站</td><td>只有第二列產品。 URL不會變更。</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="包含第二列產品的產品網站熒幕擷圖" width="600"></td></tr>
<tr><td>結帳</td><td>交貨選項（一般交貨或快捷交貨）。</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="結帳熒幕擷圖" width="600"></td></tr>
<tr><td>已選取<strong>正常傳遞</strong>並結帳</td><td>每個傳遞偏好設定都有一個檢視，以根據選擇來個人化內容。</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="已選取「一般傳遞」的結帳熒幕擷圖" width="600"></td></tr>
<tr><td>已選取<strong>快捷配送</strong>結帳</td><td>每個傳遞偏好設定都有一個檢視，以根據選擇來個人化內容。</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="已選取「快捷配送」並結帳熒幕擷圖" width="600"></td></tr>
</tbody>
</table>

透過這些檢視，行銷人員可執行A/B測試，以瞭解當選取&#x200B;**[!UICONTROL 快捷配送]**&#x200B;時，相較於讓這兩種配送選項的按鈕保持藍色，按鈕從藍色變為紅色是否會增加轉換次數。

## 設定和使用SPA VEC {#spa-vec-workflow}

在SPA上使用VEC涉及一次性開發人員設定，然後由行銷人員建立活動。 下列頁面說明開發人員設定和進階案例，下一節則說明如何建立活動：

* [實作SPA VEC的檢視](/help/main/c-experiences/spa-implement-views.md)：安裝at.js 2.x並呼叫每個檢視的`triggerView()`。
* [SPA VEC的進階主題](/help/main/c-experiences/spa-advanced-topics.md)：使用最新的設定檔資料擷取檢視、使用Analytics for Target (A4T)並設定頁面傳送設定。

## 在VEC中建立活動 {#create-spa-activities}

在SPA上實作`adobe.target.triggerView()`時，檢視名稱會以引數形式傳遞（請參閱[SPA VEC的實作檢視](/help/main/c-experiences/spa-implement-views.md)），VEC會偵測這些檢視，而且使用者可以建立其A/B或XT活動的動作和修改。

>[!NOTE]
>
>適用於SPA的VEC與一般網頁上使用的VEC相同。 當實作`triggerView()`的SPA開啟時，可以使用其他功能。

[修改](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md)面板和動作的兩項改善可讓VEC搭配SPA使用。

* **修改面板：** **[!UICONTROL 修改]**&#x200B;面板會擷取為檢視建立的動作，並將檢視下所有動作分組。
* **動作：**&#x200B;按一下動作會醒目顯示套用該動作的網站元素。 在檢視下建立的每個動作都有功能表，此功能表會以&#x200B;**[!UICONTROL 更多]** (**...**)開啟 按鈕，其選項顯示在下列熒幕擷圖中。

![「修改」面板](/help/main/c-experiences/assets/modifications.png)

| 選項 | 說明 |
| --- | --- |
| 資訊 | 顯示此動作的詳細資料。 |
| 編輯 | 直接編輯動作的屬性。 |
| 套用至更多檢視 | 將動作套用至&#x200B;**[!UICONTROL 修改]**&#x200B;面板中的一或多個檢視，或套用至VEC中瀏覽及導覽的一或多個檢視。 該動作不需要存在於&#x200B;**[!UICONTROL 修改]**&#x200B;面板中。<br>**注意**：在此作業之後，使用&#x200B;**[!UICONTROL 瀏覽]**&#x200B;導覽至VEC中的檢視，以檢查動作是否有效。 無法將動作套用至檢視表時，便會顯示錯誤。 |
| 刪除修改 | 刪除動作。 |

>[!NOTE]
>
>在VEC中的頁面載入前，或甚至頁面無法載入時，可執行許多動作。 網站載入前無法編輯的動作會在介面中停用。

如需進階案例，請參閱[SPA VEC的進階主題](/help/main/c-experiences/spa-advanced-topics.md)。

## 支援的活動

| 活動類型 | 支援? |
| --- | --- |
| [A/B 測試](/help/main/c-activities/t-test-ab/test-ab.md) | 是 |
| A/B測試和體驗鎖定目標(XT)活動中的[選件形式的建議](/help/main/c-recommendations/recommendations-as-an-offer.md)<br> | 是 |
| [自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 是 |
| [體驗鎖定目標](/help/main/c-activities/t-experience-target/experience-target.md) | 是 |
| [多變數測試](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | 無 |
| [自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 無 |
| [自動個人化](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | 無 |
| [推薦](/help/main/c-recommendations/recommendations.md) | 無 |

SPA VEC不支援自動鎖定目標，但自動鎖定目標A/B活動仍可在已安裝at.js 2.x且已實作`triggerView()`的網站上執行。

## 支援的整合

| 整合 | 支援? |
| --- | --- |
| [目標分析 (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | 是 |
| [Experience Cloud 客群](/help/main/c-integrating-target-with-mac/mmp.md) | 是 |
| [客戶屬性](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=zh-Hant){target=_blank} | 是 |
| [AEM 體驗片段](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | 是 |

## 支援的功能 {#supported-features}

| 功能 | 支援? |
| --- | --- |
| [工作區與屬性](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | 是 |
| [QA 連結](/help/main/c-activities/c-activity-qa/activity-qa.md) | 是 |
| [表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md) | 無 |
| [自訂程式碼](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | 是 |
| [VEC 選項](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | 全部 |
| [點擊追蹤](/help/main/c-activities/r-success-metrics/click-tracking.md) | 是 |
| [多活動傳送](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | 是 |

## 訓練影片: 在 Adobe Target 中使用適用於 SPA 的 VEC

>[!VIDEO](https://video.tv.adobe.com/v/26249)

如需詳細資訊，請參閱[在Adobe Target中使用適用於單頁應用程式的視覺化體驗撰寫器(SPA VEC)](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html)。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}

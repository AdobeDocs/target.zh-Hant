---
keywords: SPA VEC；triggerView；檢視；at.js 2.x；react；單頁應用程式
description: 瞭解如何在單頁應用程式的檢視上安裝at.js 2.x和呼叫triggerView()，讓行銷人員可以在Adobe [!DNL Target] VEC中使用它們。
title: 實作檢視SPA VEC
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
source-wordcount: '604'
ht-degree: 4%
---
# 實作檢視SPA VEC {#implement-views}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在單頁應用程式的檢視上安裝at.js 2.x及呼叫`triggerView()`，讓行銷人員可以在[!DNL Adobe Target] **[!UICONTROL 視覺化體驗撰寫器]** (VEC)中使用這些程式。

>[!ENDSHADEBOX]

VEC只會偵測在SPA程式碼中定義的檢視。 此一次性開發人員設定可讓行銷人員使用檢視，然後使用這些檢視在VEC中執行A/B和XT測試。

## 安裝at.js 2.x

at.js 2.x是在開發時考慮到SPA。 舊版at.js不支援檢視和適用於SPA的VEC。

從[!DNL Target]介面下載at.js 2.x，位於&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 實作]**。

![實作詳細資料對話方塊](/help/main/c-experiences/assets/imp-200.png)

也可透過[Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html){target=_blank}中的標籤來部署at.js 2.x。 但是，標籤的[!DNL Adobe Target]擴充功能目前不是最新版本，或不受支援。

## 在每個檢視上呼叫triggerView() {#trigger-view}

定義執行A/B或XT測試的SPA檢視後，請針對每個檢視呼叫at.js 2.x的[triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html){target=_blank}函式，並將檢視名稱作為引數傳入。 此呼叫可讓行銷人員為VEC中的這些檢視設計和執行測試。

未針對檢視呼叫`triggerView()`時，VEC不會偵測到該檢視，因此行銷人員無法在A/B或XT測試中使用它。

**`adobe.target.triggerView(viewName, options)`**

此函式採用兩個引數：

* `viewName` （字串，必要）：代表檢視的任何字串。 此名稱會顯示在VEC的&#x200B;**[!UICONTROL 修改]**&#x200B;面板中，行銷人員可在此建立動作和執行其A/B和XT活動。 名稱必須符合下列規則：

  * 它沒有尾端空格，而且不是空的。
  * 所有頁面都是獨一無二的。
  * 開頭或結尾不是`/` （請參閱下列警告）。
  * 使用`{page: true}`選項不會連續多次觸發相同的檢視。

* `options` （物件，選用）：包含下列選項：

  * `page` （布林值，選用）：控制呼叫是否計為曝光。 下表列出這些值。

>[!WARNING]
>
>檢視名稱通常會從URL路徑擷取，「home」和「`/home`」是不同的檢視名稱。

| `page`值 | 效果 |
|---|---|
| **TRUE** （預設） | 通知會傳送至Edge伺服器以增加曝光計數。 |
| **FALSE** | 不會傳送通知以增加曝光計數。 使用此值可只重新呈現具有選件的頁面元件。 |

下列範例在React中呼叫假設電子商務SPA的`triggerView()`。

+++ 首頁

若要在整個首頁上執行A/B測試，可將檢視命名為「home」（從URL擷取）。

在React中![主網站](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ 產品網站

若要個人化產品網站的第二列，例如當訪客點選&#x200B;**[!UICONTROL 載入更多]**&#x200B;後，將價格標籤顏色變更為紅色，則檢視會在點選該按鈕時觸發。

React中的![產品網站](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ 結帳

若要根據選取的傳遞偏好設定來個人化內容，系統會為每個偏好設定建立檢視：選取&#x200B;**[!UICONTROL 正常傳遞]**&#x200B;時為「正常傳遞」，選取&#x200B;**[!UICONTROL 快速傳遞]**&#x200B;時為「快速傳遞」。

![在React中籤出](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

實施檢視後，行銷人員可以為他們建立活動。 如需詳細資訊，請參閱[在VEC中建立活動](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities)。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}

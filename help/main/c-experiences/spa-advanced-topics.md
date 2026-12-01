---
keywords: SPA VEC；getOffers；applyOffers；A4T；頁面傳送；檢視
description: 瞭解如何使用最新的設定檔資料擷取檢視、使用A4T並為Adobe [!DNL Target] SPA VEC設定頁面傳送設定。
title: SPA VEC的進階主題
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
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
source-wordcount: '1327'
ht-degree: 2%
---
# SPA VEC的進階主題 {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用最新的設定檔資料擷取檢視、使用Analytics for Target (A4T)並設定SPA VEC的頁面傳送設定。

>[!ENDSHADEBOX]

## 使用最新的設定檔資料擷取檢視 {#getoffers-applyoffers}

使用at.js 2.x時，網站載入時會快取所有檢視和動作，因此後續的使用者動作不會觸發伺服器呼叫來擷取選件。 若要擷取相依於最新設定檔資料（後續使用者動作可能已變更）的檢視，請使用最新對象或設定檔資料呼叫`getOffers()`和`applyOffers()`。

+++ 範例：電信SPA

例如，一家電信公司擁有使用at.js 2.x的SPA，且有以下目標：

* 對於登出或匿名的使用者，要對他們顯示最新的公司促銷活動，例如`http://www.telecom.com/home`上的「第一個月免費」主圖優惠。
* 對於登入的使用者，針對合約即將到期的使用者，顯示升級促銷優惠方案，例如「您符合免費手機的資格！」 例如在 `http://www.telecom.com/loggedIn/home` 上顯示「您符合獲得免費手機的資格!」。

開發人員為檢視命名，並呼叫`triggerView()`，如下所示：

* 針對`http://www.telecom.com/home`，檢視名稱為[首頁（登出）]，且已叫用`triggerView("Logged Out Home")`。
* 針對`http://www.telecom.com/loggedIn/home`，檢視名稱為[首頁（登入）]，且路由變更時叫用`triggerView("Logged In Home")`。

行銷人員在VEC中執行下列A/B活動：

* 針對引數為&quot;`loggedIn= false`&quot;的對象，搭配「第一個月免費」優惠的A/B活動會顯示在`http://www.telecom.com/home`，其檢視名稱為「首頁（登出）」。
* A/B活動會顯示「您符合取得免費手機的資格！」 針對引數為&quot;`loggedIn=true`&quot;的對象，選件顯示在`http://www.telecom.com/loggedIn/home`，其檢視名稱為「首頁（登入）」。

考量下列使用者流程：

1. 匿名的登出使用者登陸頁面。
1. 使用at.js 2.x時，引數&quot;`loggedIn = false`&quot;會在頁面載入時傳遞，以擷取符合該引數之使用中活動的所有檢視。
1. at.js 2.x會擷取「首頁（登出）」檢視與顯示「第一個月免費」優惠方案的動作，並將其儲存在快取中。
1. 當叫用`triggerView("Logged Out Home")`時，會從快取中擷取「第一個月免費」優惠，且無需伺服器呼叫即可顯示。
1. 使用者按一下&#x200B;**登入**&#x200B;並提供認證。
1. 網站是SPA，因此不會發生完整頁面載入。 已將使用者路由至`http://www.telecom.com/loggedIn/home`。

此時發生問題。 叫用`triggerView("Logged In Home")`的程式碼會置於路由變更中。 它會告訴at.js 2.x要從快取中擷取檢視與動作，但快取中唯一的檢視是「首頁（登出）」。 必須擷取「首頁（登入）」檢視，以顯示「您符合免費手機的資格！」 選件。 此外，所有後續動作都會從登入的角度執行，因此也必須為登入的使用者產生個人化優惠。

at.js 2.x的`getOffers()`和`applyOffers()`函式可解決此問題：

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

將`getOffers()`的回應傳遞給`applyOffers()`。 與「loggedIn = true」關聯的所有檢視和動作都會更新at.js快取。 換言之，at.js 2.x會擷取檢視、動作和選件，並隨選提供最新的對象資料。

+++

## 目標分析 (A4T) {#spa-a4t}

at.js 2.x透過`triggerView()`函式支援適用於SPA的A4T，前提是已實作Adobe Analytics和Experience Cloud訪客ID服務。 下圖顯示流程，而表格則說明每個步驟。

![目標流程](/help/main/c-experiences/assets/atjs-spa-flow.png)

| 步驟 | 說明 |
| --- | --- |
| 1 | 在SPA中呼叫`triggerView()`以轉譯檢視並套用動作，以修改與檢視相關聯的視覺元素。 |
| 2 | 從快取讀取檢視的目標內容。 |
| 3 | 目標內容會儘快出現，不會有忽隱忽現的預設內容。 |
| 4 | 系統會傳送通知要求至Target設定檔存放區，以計算活動中的訪客數和增加量度。 |
| 5 | Analytics資料傳送至資料收集伺服器。 |
| 6 | Target資料會透過SDID來比對Analytics資料，然後經過處理放入Analytics報表儲存體中。 然後就可以在Analytics與Target中，透過A4T報表來檢視Analytics資料。 |

>[!NOTE]
>
>若要避免在每次觸發檢視時，傳送通知給Adobe Analytics進行曝光計數，請將`{page: false}`傳遞給`triggerView()`函式。 如果元件持續再轉譯，而多次觸發檢視，此選項可防止增加曝光計數。 例如：
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## SPA VEC的頁面傳送設定 {#page-delivery-settings}

**[!UICONTROL 頁面傳送]**&#x200B;設定會設定規則，以判斷[!DNL Target]活動何時符合對象資格及執行。 若要從VEC的三步驟引導式活動建立工作流程開啟這些專案，請前往&#x200B;**[!UICONTROL 體驗]**&#x200B;步驟，然後按一下&#x200B;**[!UICONTROL 設定]** （齒輪圖示） > **[!UICONTROL 頁面傳送]**。

![頁面傳送選項對話方塊](/help/main/c-experiences/assets/page-delivery.png)

使用上方顯示的&#x200B;**[!UICONTROL 頁面傳送]**&#x200B;設定，當訪客直接在`https://www.adobe.com/tw` *上登陸或在任何包含`https://www.adobe.com/tw/products`的URL上執行*&#x200B;時，就會符合[!DNL Target]活動並加以執行。 此設定適用於任何多頁應用程式，其中與頁面的每次互動都會叫用頁面重新載入，因為at.js接著會擷取符合使用者導覽之目標URL的活動。

SPA的運作方式不同，因此&#x200B;**[!UICONTROL 頁面傳送]**&#x200B;的設定方式必須允許將所有動作套用至SPA VEC活動中定義的檢視。

### 範例使用案例

在此範例中，已進行下列變更：

![SPA VEC 修改面板](/help/main/c-experiences/assets/page-delivery-example.png)

* 在URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`下方的首頁檢視中，背景顏色已變更。
* 在URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`底下的[產品檢視]中變更了按鈕顏色。

考慮使用at.js 2.*x*&#x200B;的SPA中，**[!UICONTROL 頁面傳送]**&#x200B;設定僅包含`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`的情況。

![頁面傳送對話方塊](/help/main/c-experiences/assets/spa-page-delivery.png)

下圖顯示at.js 2.*x*&#x200B;中頁面載入請求的Target流程。

![Target 流程 - at.js 2.0 頁面載入要求](/help/main/c-experiences/assets/page-load-request.png)

+++ 使用者歷程1

* 使用者直接導覽至`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`。
* at.js 2.*x*&#x200B;會查詢Edge，找出是否必須為該URL執行任何活動。
* 在步驟6中，[!DNL Target] Edge會傳回「首頁」和「產品檢視」的動作，以便系統快取瀏覽器中的這些動作。

**結果**：使用者會在首頁檢視中看到綠色的背景顏色。 當使用者接著導覽到`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`時，按鈕的藍色背景顏色會顯示，因為動作已快取在瀏覽器中的產品檢視下。

瀏覽至產品頁面不會觸發頁面載入。

+++

+++ 使用者歷程2

* 使用者直接導覽至`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`。
* at.js 2.*x*&#x200B;會查詢Edge，找出是否必須為該URL執行任何活動。
* 沒有符合該URL的活動。
* 沒有符合的活動，因此不會快取任何動作和檢視以供at.js 2.*x*&#x200B;觸發。

**結果**：即使已為「產品檢視」定義`triggerView()`，且已對SPA VEC中的「產品檢視」執行動作，也不會顯示預期的動作。 **[!UICONTROL 頁面傳送]**&#x200B;設定中沒有包含`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`的規則。

+++

### 最佳實務

使用者可以登陸SPA的任何URL並導覽至任何其他頁面，這使得使用者旅程難以管理。 指定包含基底URL的&#x200B;**[!UICONTROL 頁面傳送]**&#x200B;規則，讓規則涵蓋整個SPA。 接著，就不需要考量使用者為了抵達執行A/B測試或體驗鎖定目標(XT)活動的頁面可能會採取的所有歷程和路徑。

例如，若要解決前一個範例的問題，請在&#x200B;**[!UICONTROL 頁面傳送]**&#x200B;設定中指定基底URL。

![頁面傳送對話方塊](/help/main/c-experiences/assets/conclusion.png)

透過此規則，這些動作會套用到訪客登陸SPA然後導覽至「首頁」或「產品」檢視的任何位置。

每當將動作新增至SPA VEC中的檢視時，快顯訊息就會提醒使用者考慮&#x200B;**[!UICONTROL 頁面傳送]**&#x200B;規則。 當第一個動作新增至檢視時，對於每個新活動，都會顯示訊息，並幫助確保組織中的所有人都瞭解如何正確套用這些規則。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}

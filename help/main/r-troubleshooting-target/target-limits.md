---
keywords: 字元限制;mbox 參數;批次傳送 api;輪廓參數;限制;內建輪廓;上限;限制;限制;字元;最佳實務;orderid;orderTotal;mbox3rdPartyID;類別;categoryID;疑難排解
description: 檢視影響[!DNL Adobe Target]中活動和其他元素的字元限制和其他限制清單。
title: '[!DNL Adobe Target]中的各種字元、大小和其他限制是什麼？'
feature: Troubleshooting
role: Admin, Developer
level: Intermediate
mini-toc-levels: 3
exl-id: b318ab16-1382-4f3a-8764-064adf384d6b
TQID: 'https://experienceleague.adobe.com/C9NXf7sgqNPwX-vH5VmU-GhJApj-tHzQcf7t7w-P8i4'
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
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: d0d868ba40d84043a1ca27146e363cc9c2675baf
workflow-type: tm+mt
source-wordcount: '1814'
ht-degree: 28%
---

# 限制 {#target-limits}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;尋找會對[!DNL Adobe Target]中的活動和其他元素造成影響的字元限制和其他限制（選件大小、對象、設定檔、值、引數等），並依區域分組。

>[!ENDSHADEBOX]

瞭解[!DNL Adobe Target]的限制，可協助您設計如預期般執行的活動、對象和實作。 在資料表中，**Type**&#x200B;資料行顯示限制是硬式限制還是建議限制。

>[!NOTE]
>
>本頁面所列的限制是硬性限制，除非指定為建議專案。
>
>接近或超過建議的限制時，效能可能會降低。 介面載入時間緩慢，也可能是由複雜的活動造成，例如一個活動中有許多客群、目標和體驗。
>
>與[!DNL Adobe] Consulting一起檢閱高度複雜的活動，並在將活動發佈到生產環境之前，在有限的環境中測試這些活動。

## 活動和體驗

| 項目 | 限制 | 類型 | 詳細資料 |
|---|---|---|---|
| 活動名稱 | 250 個字元 | 硬退回 | |
| 每個帳戶的使用中上線活動 | 10,000 | 建議 | |
| 每個帳戶使用中的已儲存（且未結束）活動 | 10,000 | 建議 | |
| 體驗名稱 | 50 個字元 | 硬退回 | |
| 每個&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT)、**[!UICONTROL A/B測試]**、**[!UICONTROL 多變數測試]** (MVT)和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動的體驗 | 2,000 | 硬退回 | |
| 每個Automated Personalization (AP)活動的體驗 | 30,000 | 硬退回 | |
| 根據體驗進行修改 | 50 | 硬退回 | 套用至任何活動。 |
| 每個活動的成功量度 | 200 | 硬退回 | |

## 受眾、目標定位和報表

| 項目 | 限制 | 類型 | 詳細資料 |
|---|---|---|---|
| 客群名稱 | 255 個字元 | 硬退回 | |
| 每個帳戶可重複使用的對象 | 20,000 | 建議 | |
| 每個mbox、量度或體驗的受眾 | 50 | 硬退回 | |
| 根據活動報告對象/區段 | 50 | 硬退回 | |
| 目標條件值 | 1,000 | 建議 | 目標文字區域中以行分隔的值數目，例如，在郵遞區號目標中輸入1,000個郵遞區號。 |

### 鎖定目標規則 {#targeting-rules}

| 項目 | 限制 | 類型 |
|---|---|---|
| 每個定位規則值的字元數 | 2,500 | 建議 |
| 各鎖定目標規則中每個對象的唯一值 | 50,000 | 建議 |
| 每個活動的唯一鎖定目標規則值 | 100,000 | 建議 |

## Mbox和引數

| 項目 | 限制 | 類型 |
|---|---|---|
| In-mbox 輪廓名稱 | 128 個字元 | 硬退回 |
| mbox 要求 URL | 2,083 個字元 | 硬退回 |
| mbox3rdPartyId 參數 | 256 個字元 | 硬退回 |

### mbox 名稱 {#mbox-names}

mbox名稱的限製為250個字元（硬限制）。

對於[!DNL Delivery API] (at.js 2.*x*)、批次mbox V2和[!DNL Adobe Experience Platform Web SDK] (alloy.js)整合，mbox名稱&#x200B;*可以*&#x200B;包含英數字元(A-Z、a-z、0-9)和下列任一字元：

```
- , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
```

對於at.js 1.*x*&#x200B;整合，mbox名稱&#x200B;*不可*&#x200B;包含下列任何字元：

```
' " %22 %27 < > %3C %3E 
```

### In-mbox 輪廓屬性值 {#in-mbox}

mbox內設定檔屬性值的限製為256個字元（硬限制）。

使用at.js 1.*x*&#x200B;時，超過256個字元的值會遭截斷。 使用at.js 2.*x*&#x200B;或[!DNL Adobe Experience Platform Web SDK]時，傳送超過256個字元的值會傳回錯誤訊息。 值不會自動截斷。

### mbox 參數 {#mbox-parameters}

下列限制適用於mbox引數（硬限制）。

+++ 對於標準mbox呼叫

| 引數型別 | 限制 |
|---|---|
| mbox 參數 | 每個mbox 500個 |
| 設定檔參數 | 每個mbox 500個 |
| 其他引數（URL、反向連結URL等） | 每個引數型別50個每個mbox |

除非要求因網頁瀏覽器限制而縮短，否則適用上述限制。

+++

+++ 批次傳送API使用

批次傳送API適用下列限制：

| 請求 | 限制 |
|---|---|
| 批次傳送API | 每個批次請求50個mbox |
| 行動服務SDK中的批次傳送API | 50個mbox引數、50個設定檔引數，以及每個引數型別50個 |

Mobile Services SDK的限制是API本身的限制，所以無法傳送包含超過這些數字的請求。 如果要求超過這些限制，API會傳回下列錯誤訊息：

「mboxParameters 的數目不能超過 50。」
+++

+++ 針對&#x200B;**批次mbox v2**&#x200B;和&#x200B;**傳送API**&#x200B;端點

已為&#x200B;**批次mbox v2**&#x200B;和&#x200B;**傳送API**&#x200B;端點設定下列限制（兩者的限制相同）：

| 參數 | 限制 |
|---|---|
| mbox 參數 | 100 |
| mbox引數名稱 | 最大長度128 |
| mbox引數值 | 不能為Null。 限製為5000。 |
| 設定檔參數 | 50 |
| 設定檔引數名稱 | 最大長度128 |
| 設定檔引數值 | 不能為Null。 最大長度為256。 |

+++

### sessionID

工作階段ID可以是任何可列印的字串，除了空格、問號( ？ )、大括弧( { } )或正斜線( / )。 長度必須介於1到128個字元之間。

## 內容傳遞和API呼叫

### Target API 呼叫

管理、報告和大量設定檔更新API的限製為每分鐘50次呼叫（硬性限制）。 此限制不適用於傳送和單一輪廓更新 API。

如果您每分鐘進行超過 50 次 API 呼叫，[!DNL Target] 會傳回「503 HTTP 狀態」錯誤訊息。

### 內容傳遞 {#content-delivery}

| 項目 | 限制 | 類型 |
|---|---|---|
| 每個使用者工作階段同時[!DNL Target]個內容傳遞請求 | 100 | 硬退回 |
| 每個[!DNL Target]內容傳遞批次mbox請求的mbox | 50 | 硬退回 |
| [!DNL Target]個內容傳遞請求的HTTP POST本文大小 | 60 MB | 硬退回 |
| 每個[!DNL Target]傳遞批次請求的通知 | 50 | 建議 |

#### 並行請求

如果針對特定使用者工作階段傳送了超過100個同時的[!DNL Target]內容傳遞請求，則會封鎖該使用者工作階段的所有後續請求。 如果在收到任何請求的回應之前，向 [!DNL Target] 伺服器傳送兩個或多個請求，則這些請求均視為同時。 [!DNL Target] 會依序處理相同工作階段的同時請求。

錯誤行為取決於整合：

| 整合 | 錯誤行為 |
|---|---|
| 傳送API和批次mbox v2 | 錯誤碼： HTTP 420請求數太多<br>錯誤訊息：「相同工作階段ID的請求數太多」 |
| 舊版mbox API | 預設內容與註解：「相同工作階段 ID 的請求數太多」 |
| at.js | 顯示預設內容 |

#### 批次mbox請求

每個[!DNL Target]內容傳遞批次mbox請求超過50個mbox會導致回應錯誤代碼`HTTP 400`，錯誤訊息`size must be between 0 and 50`。

批次mbox請求會依序處理，而增加每個反複專案的整體回應時間。 批次請求上的mbox越多，預期的回應延遲就越多，因此逾時的可能性就越大。 如果針對這些高延遲批次請求封鎖體驗呈現，延遲可能會導致使用者體驗降低，因為使用者會等待體驗呈現。

#### 要求內文大小

[!DNL Target]內容傳遞請求的HTTP POST內文大小超過60 MB時，會產生回應錯誤代碼`HTTP 413 Request Entity Too Large`。

#### 批次通知

若每[!DNL Target]個傳遞批次要求超過50個通知，可能會導致回應延遲和逾時增加。

批次通知請求會依序處理，增加每個反複專案的整體回應時間。 批次請求上的通知越多，預期的回應延遲就越多，因此逾時的可能性就越大。 有些客戶可能會接受批次通知請求上的其他延遲，但請注意，逾時和任何後續重試都可能導致更嚴重的延遲。

## 產品建議

| 項目 | 限制 | 類型 | 詳細資料 |
|---|---|---|---|
| 產品建議名稱 | 250 個字元 | 硬退回 | |
| 實體數 | 總共150,000個選件 | 硬退回 | 如果超過150,000個選件的限制，則會發生活動同步錯誤。 |

### 產品建議大小 {#offer-size}

下列大小限制適用於選件（硬限制）：

* HTML 產品建議為 1024 KB。
* UI 提供的視覺化產品建議有 1024 KB (每個體驗)。
* 來自 API 1024 KB.

如果使用全域 mbox，此上限適用於針對頁面傳回的整組內容。 限制產品建議大小可改進頁面載入時間。 如果超過限制，會顯示下列訊息：

「體驗的內容過大，無法傳送。 請修改體驗，降低影響的頁面代碼。」

## 設定檔與指令碼

| 項目 | 限制 | 類型 | 詳細資料 |
|---|---|---|---|
| 使用中的設定檔指令碼（已啟用者） | 300 | 建議 | |
| 每個帳戶的個人資料指令碼總數 | 2,000 | 建議 | |
| [!DNL Target] UI 中的指令碼輪廓輸入方塊 | 2,000 個字元 | 建議 | 此限制取決於編碼字串的大小，可能會比原始字串長很多。 如果字串太大，則會在達到[!DNL Adobe Target]之前失敗。 |
| 指令碼輪廓名稱 | 50 個字元 | 硬退回 | |
| 指令碼輪廓值 | 2,048個字元 | 硬退回 | 請參閱下節。 |

個人資料指令碼可以執行有限數量的指示。 如需限制設定檔指令碼複雜性的詳細資訊，請參閱[最佳實務](/help/main/c-target/c-visitor-profile/profile-parameters.md#best)。

### 指令碼輪廓值

基於效能考量，建議傳回的值不要超過256個字元。

* 針對字串傳回值，如果傳回值的大小超過2,048個字元，系統會停用指令碼。
* 針對陣列傳回值，如果陣列的連接值大小超過 2,048 個字元，系統會停用指令碼。

## 推薦

| 項目 | 限制 | 類型 | 詳細資料 |
|---|---|---|---|
| categoryId 參數 | 256 個字元 | 硬退回 | |
| orderId 參數 | 120 個字元 | 建議 | |
| orderTotal 參數 | 120 個字元 | 建議 | |
| productPurchasedId 參數 | 每個逗號分隔值50個字元，總共250個字元 | 硬退回 | 超過 50 個字元的個別值會被系統截斷。 超過 250 個字元的總長度會導致 400 錯誤。 |

### 實體數

| 項目 | 限制 | 類型 | 詳細資料 |
|---|---|---|---|
| 設計中所參照的實體（以硬式編碼或透過回圈參照） | 99 | 最大值 | |
| 目錄大小以獲得最佳效能 | 每個環境少於一百萬個專案，所有環境少於一千萬個專案 | 建議 | |
| 目錄大小 | 每個環境一千萬個專案，所有環境一億個專案 | 最大值 | 如果您在每個環境中擁有的專案介於一百萬個和一千萬個之間，**[!UICONTROL 目錄搜尋]** UI的效能會受到影響。 然而，[!DNL Target Recommendations] 會持續產生及傳送建議。 |

### 實體自訂屬性

自訂實體屬性的最大數量為100。 最大長度取決於屬性型別和語言。

| 屬性型別 | 限制 |
|---|---|
| 單值 | 單位元組和雙位元組UTF-8編碼語言的15,000個字元，例如英文和其他拉丁字母<br>單位元組UTF-8編碼語言的10,000個字元，例如中文、日文和韓文 |
| 多值 | 500個值，每個值100個字元 |

多值屬性所有值的字元總數必須符合單值實體自訂屬性的長度上限。

### entity.id

| 實施 | 限制 |
|---|---|
| 需要擷取購買資訊的實作 | 50 個字元 |
| 僅需檢視型演演算法的實施 | 1,000 個字元 |

由於`productPurchasedId` mbox引數擷取entity.ids，其字元計數限製為50，因此強制使用50個字元的限制。

檢視型演演算法包含檢視/檢視、最常檢視、最近檢視等。

### excludedIds {#excludedid}

POST要求的限製為5 KB，而GET要求的限製為2,083個字元減去URL的長度。

針對GET要求，雖然後端的限製為5 KB，Microsoft Internet Explorer仍將URL限製為2,083個字元，因此實際限製為2,083個字元減去目前的URL長度。

## 客戶屬性和屬性

| 項目 | 限制 | 類型 | 詳細資料 |
|---|---|---|---|
| 客戶屬性名稱 | 250 個字元 | 硬退回 | 透過摘要或API。 |
| 客戶屬性別名 ID | 50 個字元 | 硬退回 | |
| 使用HTTP方法上傳每個客戶屬性的檔案大小上限 | 100 MB | 硬退回 | |
| 使用FTP方法上傳每個客戶屬性的檔案大小上限 | 4 GB | 硬退回 | |
| 允許訂閱的客戶屬性 | [!DNL Target Standard]為5個，[!DNL Target Premium]為200個 | 硬退回 | |
| 屬性 | 5,000 | 建議 | |

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}

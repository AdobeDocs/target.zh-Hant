---
keywords: 網站頁面；目標網站頁面；鎖定目標；目前頁面；目標目前頁面；上一頁；目標上一頁；登陸頁面；目標登陸頁面；http標題
description: 瞭解如何使用[!DNL Adobe Target]鎖定網站上特定頁面的訪客。
title: 我可以根據網站頁面鎖定訪客嗎？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '967'
ht-degree: 9%
---
# 網頁 {#site-pages}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何根據訪客所檢視的頁面、來源頁面、登陸的頁面或要求的HTTP標題，鎖定對象中的訪客。

>[!ENDSHADEBOX]

對象產生器的[!UICONTROL 網站頁面]類別會鎖定使用存取網站上特定頁面的[!DNL Adobe Target]的訪客。

## 建立鎖定網站頁面為目標的對象 {#create}

根據訪客造訪的頁面或其請求HTTP標題中的資訊，建立對象以鎖定訪客。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。

1. 為對象命名並新增選擇性說明。

1. 將&#x200B;**[!UICONTROL 網站頁面]**&#x200B;拖放至對象產生器窗格。

   ![網頁客群](assets/target_site_pages.png)

1. 按一下&#x200B;**[!UICONTROL Select]**&#x200B;下拉式清單，選取[網站頁面選項](#site-page-options)中說明的其中一個選項，然後視需要設定規則。

   規則的後續下拉式清單中可用的選項和評估工具，會因選取的選項而異。 下圖顯示選擇&#x200B;**[!UICONTROL 目前頁面]**&#x200B;時可用的選項：

   ![目前頁面](assets/current-page.png)

1. （選用）為對象設定其他規則。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

## 網站頁面選項 {#site-page-options}

選擇&#x200B;**[!UICONTROL Select]**&#x200B;時，下列選項可在初始下拉式清單中使用。

| 選項 | 目標 | 第二個下拉式清單中的選項 |
| --- | --- | --- |
| **[!UICONTROL 目前頁面]** | 使用者正在檢視的頁面。 | **[!UICONTROL URL]**、**[!UICONTROL 網域]**、**[!UICONTROL 查詢]**、**[!UICONTROL 子網域]**、**[!UICONTROL 最上層網域]**、**[!UICONTROL 路徑]**、**[!UICONTROL 雜湊(#)片段]** |
| **[!UICONTROL 上一頁]** | 使用者在點按目前頁面之前所檢視的頁面。 | **[!UICONTROL URL]**，**[!UICONTROL 網域]**，**[!UICONTROL 查詢]**，**[!UICONTROL 子網域]**，**[!UICONTROL 最上層網域]**，**[!UICONTROL 路徑]** |
| **[!UICONTROL 登陸頁面]** | 訪客存取網站時看到的第一個頁面。 | **[!UICONTROL URL]**、**[!UICONTROL 網域]**、**[!UICONTROL 查詢]**、**[!UICONTROL 子網域]**、**[!UICONTROL 最上層網域]**、**[!UICONTROL 路徑]**、**[!UICONTROL 雜湊(#)片段]** |
| **[!UICONTROL HTTP 標題]** | [!DNL Target]請求的HTTP標頭中的資訊。 | [HTTP標頭](#http-header)中列出的HTTP標頭 |

如需[!DNL Target]如何評估URL的詳細資訊，請參閱[鎖定目標和對象常見問題集](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md)。

### 上一頁 {#previous-page}

使用者必須從上一頁按一下到目前頁面，才能追蹤頁面。 如果使用者在瀏覽器中鍵入新URL，則不會追蹤上一頁。 此頁面的實際內容取決於網站設計。 例如，如果目前頁面顯示特定產品的相關資訊，則前一個頁面可能是訪客選取特定專案的類別頁面（例如，顯示特定型別數個攝影機的頁面），也可能是導向最終頁面的首頁。

### 登陸頁面 {#landing-page}

登入頁面為存取網站時，訪客看到的第一個頁面。 例如，如果訪客在 Google 上點按一個連接進入類別頁面，那麼該類別頁面即為著陸頁面。 如果連結指向首頁，則首頁是登陸頁面。 訪客的工作階段會記住登陸頁面，因此可以根據此工作階段中訪客的登陸頁面，更深入地鎖定網站。

>[!NOTE]
>
>在變更子網域或直接更換 URL 時會重設 `landing.url` 物件。

### HTTP 標題 {#http-header}

此選項會評估[!DNL Target]要求的HTTP標頭中的資訊。 例如，如果HTTP標頭包含語言資訊，則包含`Accept-Language: es`條件的規則會鎖定以西班牙文存取頁面的訪客。

+++ 可用的HTTP標頭

**[!UICONTROL Accept]**，**[!UICONTROL Accept-Charset]**，**[!UICONTROL Accept-Encoding]**，**[!UICONTROL Accept-Language]**，**[!UICONTROL Authorization]**，**[!UICONTROL Cache-Control]**，**[!UICONTROL Connection]**，**[!UICONTROL Content-Length]**，**[!UICONTROL Content-MDS]**，**[!UICONTROL Content-Type]**，**[!UICONTROL 日期]**，**[!UICONTROL A期望]**，**[!UICONTROL 自]**，**[!UICONTROL 主機]**，**[!UICONTROL If-Match]**，**[!UICONTROL If-Modified-Since]**，**[!UICONTROL If-None-Match]**，**[!UICONTROL If-Range]**，**[!UICONTROL If-Unmodified-Since]**，**[!UICONTROL Max-Forwards]**，**[!UICONTROL Pragma]**，**[!UICONTROL 授權]**、**[!UICONTROL 範圍]**、**[!UICONTROL 反向連結]**、**[!UICONTROL TE]**、**[!UICONTROL 升級]**、**[!UICONTROL 使用者代理]**、**[!UICONTROL 通過]**&#x200B;和&#x200B;**[!UICONTROL 警告]**

+++

### 網域和查詢 {#domain-query}

若選擇&#x200B;**[!UICONTROL 目前頁面]**、**[!UICONTROL 上一頁]**&#x200B;或&#x200B;**[!UICONTROL 登陸頁面]**，則可使用&#x200B;**[!UICONTROL 網域]**&#x200B;和&#x200B;**[!UICONTROL 查詢]**&#x200B;選項。 選擇這些選項時，請考量下列事項：

* **網域:** 頁面的完整網域。 指定網域時，最佳做法是使用「包含」。 例如，「網域等於facebook.com」不接受`m.facebook.com`或`www.facebook.com`。 「網域包含facebook.com」接受facebook.com的任何變體。
* **查詢：**&#x200B;第一個問號(？)之後的URL內容。

  `foo.html?e0a72cb2a2c7`

### 使用者定義的查詢引數和標頭 {#user-defined}

網站頁面對象也可使用「使用者定義查詢引數」或「使用者定義標題」來建立。 使用:

* 若使用者選取的規則為&#x200B;**[!UICONTROL 目前頁面]**、**[!UICONTROL 登陸頁面]**&#x200B;或&#x200B;**[!UICONTROL 上一頁面]**，則查詢引數
* 標頭（如果使用者選取的規則是HTTP標頭）

## 疑難排解 {#ts}

* 為了讓登入頁面對象正常運作，請求必須設定`mboxReferrer`引數（針對傳送API、`context.address.referringUrl`引數），at.js JavaScript資料庫會使用`document.referrer`屬性從頁面中擷取該引數。 此`HTMLDocument`屬性會傳回使用者已導覽之頁面的URI。 當使用者直接導覽至頁面時（不是透過連結，而是例如透過書籤），此屬性的值是空字串。

  如果此行為不符合需求，請考慮執行下列其中一個動作：

  * 傳遞[mbox引數](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=zh-Hant){target=_blank}至[!DNL Target]以用於鎖定目標。
  * 使用[A/B測試活動](/help/main/c-activities/t-test-ab/test-ab.md)，而非登陸頁面活動。 A/B測試活動不會切換相同訪客的體驗。
  * 請改用[訪客設定檔](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md)。

* 對包含逗號的字串使用「開頭/結尾為」評估器時，這些字串會評估為一組值，其中每個值都以逗號分隔。 例如，標頭的值`Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7`符合以下條件：

  * 以zh開頭，
  * 開頭為en，
  * 結尾為0.7，
  * 結尾為0.8。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}

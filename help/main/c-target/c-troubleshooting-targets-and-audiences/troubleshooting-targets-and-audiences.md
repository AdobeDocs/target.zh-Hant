---
keywords: 疑難排解;常見問題集;FAQ;目標;客群
description: 檢視關於體驗鎖定目標和Adobe [!DNL Target]活動中使用之對象的常見問題(FAQ)。
title: 何處可以找到有關鎖定目標和對象的問題和回答？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# 鎖定目標和客群常見問題集 {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;在[!DNL Adobe Target]中尋找有關體驗鎖定目標和對象常見問題的解答。

>[!ENDSHADEBOX]

下列是有關體驗鎖定目標和對象，以及[!DNL Target]如何評估用來鎖定它們的值的常見問題。

## 評估URL和值 {#evaluate}

+++ [!DNL Target]如何在鎖定目標中評估URL？

[!DNL Target]會根據在建立活動時使用對象URL鎖定目標，或是在建立對象時使用URL鎖定目標，以不同方式評估URL。

考量下列URL：

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**對象URL目標定位**

若要在建立活動時套用對象URL目標定位，請在&#x200B;**[!UICONTROL 體驗]**&#x200B;頁面上（三步驟引導式工作流程的步驟一），按一下&#x200B;**[!UICONTROL 設定]**&#x200B;圖示（![設定圖示](/help/main/assets/icons/Setting.svg)）、按一下&#x200B;**[!UICONTROL 頁面傳送]**，然後指定所要的URL。

![頁面傳送URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

對象URL目標定位會尋找完全相符的URL。 如果URL相符，[!DNL Target]不會考慮進一步的邏輯。 在上述URL中，如果活動設定為在`www.example.com`上引發，則URL與下列URL相符，因為對象URL目標定位與查詢無關：

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

除了URL上的對象鎖定目標以外，也可以指定查詢中的特定值。

透過&#x200B;**[!UICONTROL 範本規則]**&#x200B;新增的受眾URL目標定位和URL目標定位評估為URL目標定位（請參閱下列URL目標定位）。

**URL目標定位**

若要在建立對象時套用URL目標定位，請將&#x200B;**[!UICONTROL 網站頁面]**&#x200B;拖放至&#x200B;**[!UICONTROL 建立對象]**&#x200B;窗格，按一下&#x200B;**[!UICONTROL 網站頁面]**，從第一個下拉式清單中選取選項（**[!UICONTROL 目前頁面]**、**[!UICONTROL 上一頁]**&#x200B;或&#x200B;**[!UICONTROL 登陸頁面]**），從第二個下拉式清單中選取&#x200B;**[!UICONTROL URL]**，指定評估器，然後指定所要的URL。

![網站頁面>目前頁面> URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

URL鎖定目標會將URL轉換為一組要評估的規則：

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* 網域= `example.com`
* 路徑= `path1/path2/path3`
* 查詢= `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ 建立複雜的URL字串時，[!DNL Target]會評估整個URL嗎？

若在URL字串中多次使用相同的引數名稱，HTTP會考量第一個引數名稱，並忽略後續的同名引數。

例如，在以下URL字串中：

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

已評估`Category`引數的第一個執行個體，並忽略第二個`Category`引數。

最佳實務是將多個值與單一類別相關聯，如下所示：

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ [!DNL Target]如何比較代表數字的字串？

代表數值的字串 (亦支援浮點數) 以數值形式比較。 如果等於運算式的左右兩部分可以剖析為數值，這兩個部分都會剖析為數值，而不是字串。

例如:

| 值 | 鎖定目標條件 | 結果 |
| --- | --- | --- |
| 1.0 | 等於 1 | true |
| 1 | equalsIgnoreCase 1.0 | true |
| 1.230 | 等於 1 | true |
| 1.500 | 等於 1.5 | true |
| 1.200 | 小於 2 | true |
| 2 | 大於 3.0 | false |
| 045 | 等於 45 | true |

以科學標籤法撰寫的數字一律會以字串形式比較。 例如，「4e-2」只等於「4e-2」。 它&#x200B;*不*&#x200B;等於&quot;0.04&quot;。

+++

## 對象和設定檔 {#audiences-profiles}

+++ 建置對象時，為何會在其他類別下找到[!DNL Target]資料庫下的預先建置對象？

Target 資料庫類別中預先建置的對象為舊版對象，並且存在於其他類別。 舉例來說，舊版「Target 資料庫 > 新訪客」對象有更新的對應項:「訪客設定檔 > 新訪客」。

最佳實務是使用較新的對象，因為它們已改善效能。 部分客戶可能使用舊版預先建立的對象，因此這些對象並未從[!DNL Target]介面中移除。

+++

+++ 在[!DNL Target]、Adobe Audience Manager (AAM)和核心服務中的對象資料庫中，同一對象的名稱為何不同？

[!DNL Target]中的對象名稱是唯一的。 但是，在[!DNL AAM]和[!DNL Audience Library]中，相同名稱可用於多個對象（如果它們在不同的資料夾中）。 當[!DNL Target]遇到與[!DNL AAM]或[!DNL Audience Library]對象對應的對象名稱時，[!DNL Target]會在名稱后面附加&quot;#&lt;number>&quot;。

例如，可能會看到下列對象：「電腦使用者」（在[!DNL AAM]中）和「電腦使用者#1」（在[!DNL Target]中）。

+++

+++ 為何無法重新命名對象？

部分[!DNL Target]對象已預先定義，例如「新訪客」和「回訪訪客」。 使用者無法重新命名這些對象。

+++

+++ 為何所有設定檔引數都未顯示在[!DNL Target]使用者介面中？

[!DNL Target] 具有每個 mbox 呼叫 50 個獨特輪廓屬性的限制。 如果超過50個設定檔屬性必須傳遞至[!DNL Target]，請使用&#x200B;**[!UICONTROL 設定檔更新]** API方法來傳遞它們。 如需詳細資訊，請參閱[設定檔更新](https://developers.adobetarget.com/api/#authentication-tokens)。

+++

+++ 為何透過API建立之對象所做的變更未反映在[!DNL Target] UI中？

與選件和設定檔指令碼不同，API對透過[!DNL Target Standard]建立的對象所做的變更目前未同步回[!DNL Target] UI。

+++

## 體驗和流量 {#experiences-traffic}

+++ 如何知道客群之間如何分割流量?

依預設，流量會在體驗之間平均分割。 不過，可以為每個體驗指定百分比目標。 在這種情況下會產生亂數，使用此數字選擇顯示的體驗。 產生的百分比可能不會完全符合指定的目標，但更多流量表示體驗會分割成更接近目標目標的部分。

+++

+++ 如果使用者符合活動的資格，而該活動包含多個體驗和多個合格客群，將會顯示哪一個體驗?

使用者符合活動之&#x200B;**[!UICONTROL Target]**&#x200B;頁面上顯示的第一個體驗/對象資格。

例如，假設體驗/對象將Windows列為體驗A，將iOS列為體驗B，並將加州列為體驗C。 來自加州且使用Windows裝置的使用者同時符合體驗A （Windows對象）和體驗C （加州對象）的資格。 此使用者之所以顯示體驗A，是因為它顯示在&#x200B;**[!UICONTROL 目標]**&#x200B;頁面上體驗C上方的清單中。

+++

+++ 訪客在AP活動中為何看到不應該看到的體驗？

在每個工作階段都會評估一次自動個人化活動。 如果存在符合特定體驗資格的使用中工作階段，且之後已新增選件，則使用者會看到新內容以及先前顯示的優惠。 之前符合這些體驗資格的使用者在工作階段期間仍可看到這些體驗。 若要在每次單頁造訪時評估此值，請變更為體驗鎖定目標(XT)活動型別。

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}

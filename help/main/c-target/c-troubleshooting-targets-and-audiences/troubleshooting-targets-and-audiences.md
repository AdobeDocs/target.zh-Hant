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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 49%
---
# 鎖定目標和客群常見問題集

關於體驗鎖定目標和客群常見問題集 (FAQ) 的清單。

## [!DNL Target]如何在鎖定目標中評估URL？ {#url}

Target會根據您在建立活動時使用對象URL鎖定目標，或您在建立對象時是否使用URL鎖定目標，以不同方式評估URL。

考量下列URL：

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

### 對象URL目標定位

若要在建立活動時套用對象URL目標定位，請在&#x200B;**[!UICONTROL 體驗]**&#x200B;頁面上（三步驟引導式工作流程的步驟一），按一下&#x200B;**[!UICONTROL 設定]**&#x200B;圖示（![設定圖示](/help/main/assets/icons/Setting.svg)）、按一下&#x200B;**[!UICONTROL 頁面傳送]**，然後指定所要的URL。

![頁面傳送URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

對象URL目標定位會尋找完全相符的URL。 如果URL相符，Target不會考慮進一步的邏輯。 在上述URL中，如果活動設定為在`www.example.com`上引發，則URL與下列URL相符，因為對象URL目標定位與查詢無關：

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

除了URL上的對象鎖定目標以外，您也可以指定查詢中的特定值。

透過&#x200B;**[!UICONTROL 範本規則]**&#x200B;新增的受眾URL目標定位和URL目標定位評估為URL目標定位（請參閱下列URL目標定位）。

### URL目標定位 {#url-targeting}

若要套用URL目標定位，在建立對象時，請按一下&#x200B;**[!UICONTROL 網站頁面]**&#x200B;並將其拖放至&#x200B;**[!UICONTROL 建立對象]**&#x200B;窗格，按一下&#x200B;**[!UICONTROL 網站頁面]**，從第一個下拉式清單中選取選項（**[!UICONTROL 目前頁面]**、**[!UICONTROL 上一頁]**&#x200B;或&#x200B;**[!UICONTROL 登陸頁面]**），從第二個下拉式清單中選取&#x200B;**[!UICONTROL URL]**，指定評估器，然後指定所要的URL。

![網站頁面>目前頁面> URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

URL鎖定目標會將URL轉換為一組要評估的規則：

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* 網域= `example.com`
* 路徑= `path1/path2/path3`
* 查詢= `queryStringParam1=test123&queryStringParam2=test7`

## 建立複雜的URL字串時，[!DNL Target]會評估整個URL嗎？

如果您在URL字串中多次使用相同的引數名稱，HTTP會考量第一個引數名稱，並忽略後續的同名引數。

例如，在以下URL字串中：

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

已評估`Category`引數的第一個執行個體，並忽略第二個`Category`引數。

最佳實務是將多個值與單一類別相關聯，如下所示：

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

## 建置對象時，為何會在其他類別下找到[!DNL Target]資料庫下的預先建置對象？ {#section_9EBF5B0F9DF94168A15B92B905CCF7E0}

Target 資料庫類別中預先建置的對象為舊版對象，並且存在於其他類別。 舉例來說，舊版「Target 資料庫 > 新訪客」對象有更新的對應項:「訪客設定檔 > 新訪客」。

最佳做法是使用較新的對象，因為效能更好。 部分客戶使用的可能是舊版、預先建立的對象，因此尚未從 Target 介面中移除。

## 如何知道客群之間如何分割流量? {#section_067EEFB956E7465CBF77EC86834470AB}

依預設，流量會在體驗之間平均分割。 不過，您可以為每個體驗指定百分比目標。 在這種情況下會產生亂數，使用此數字選擇顯示的體驗。 結果百分比可能和指定目標不完全相同，但流量更多表示體驗分割就會更接近定位目標。

## 如果使用者符合活動的資格，而該活動包含多個體驗和多個合格對象，將會顯示哪一個體驗? {#section_94A60B11212D48FD8AB0803C6C7E7253}

使用者的資格會符合活動的 **[!UICONTROL Target]** 頁面上所顯示的第一個體驗/對象。

例如，假設體驗/對象將Windows列為體驗A，將iOS列為體驗B，並將加州列為體驗C。 來自加州且使用Windows裝置的使用者同時符合體驗A （Windows對象）和體驗C （加州對象）的資格。 此使用者會看到體驗 A，因為在目標頁面上，此體驗在清單中出現在體驗 C 上方。

## 在[!DNL Target] 、 Adobe Audience Manager (AAM)以及核心服務中的對象資料庫中，同一對象的名稱為何不同？ {#section_F67E61A607B6444C8DAA4F99C3E95AED}

客群名稱在 [!DNL Target] 中是唯一的；不過，在 [!DNL AAM] 和 [!DNL Audience Library] 中，多個客群可以有相同的名稱 (只要在不同資料夾中)。當 [!DNL Target] 遇到的客群名稱符合 [!DNL AAM] 或 [!DNL Audience Library] 客群時，[!DNL Target] 會在名稱後面附加 &quot;#&lt;number>&quot;。

例如，您可能會看到下列客群:「PC 使用者」(在 [!DNL AAM] 中) 和「PC 使用者 #1」(在 [!DNL Target] 中)。

## 為何無法重新命名對象？ {#section_54E420556F534D20836E261E253D8B97}

部分 Target 對象是預先定義的，例如「新訪客」和「再度訪問的訪客」。 使用者無法重新命名這些對象。

## 為何所有設定檔引數都未顯示在[!DNL Target]使用者介面中？ {#section_3CD947D15C984EE9AD19550220E0E8BD}

[!DNL Target] 具有每個 mbox 呼叫 50 個獨特輪廓屬性的限制。 如果您需要傳遞超過50個設定檔屬性至[!DNL Target]，可以使用&#x200B;**[!UICONTROL 設定檔更新]** API方法來傳遞它們。 如需詳細資訊，請參閱 Adobe Target API 文件中的[設定檔更新](https://developers.adobetarget.com/api/#authentication-tokens)。

## 訪客在AP活動中為何看到不應該看到的體驗？ {#section_41CECEAE0881446A8D9F3B016857914B}

在每個工作階段都會評估一次自動個人化活動。 如果特定體驗有合格的使用中工作階段，且現在該體驗中已新增產品建議，則除了先前顯示的產品建議，使用者還會看到新內容。 因為使用者先前已符合那些體驗的資格，所以在工作階段期間仍然會看見那些體驗。 如果每次造訪單頁時都想要評估此值，您應該變更為體驗鎖定目標(XT)活動型別。

## 為何透過API建立之對象所做的變更未反映在[!DNL Target] UI中？ {#section_6BEB237CAC004A06A290F9644E5BF0FB}

與產品建議和輪廓指令碼不同，API 對於 Target Standard 建立之客群所做的變更目前未同步回 Target UI。

## 代表數值的字串 (亦支援浮點數) 以數值形式比較。{#strings-that-represent-numbers}

如果等於運算式的左右兩部分可以剖析為數值，這兩個部分都會剖析為數值，而不是字串。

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

以科學記號撰寫的數字一律會以數值形式比較。

例如，

&quot;4e-2&quot; 只等於 &quot;4e-2&quot;， *不*&#x200B;等於 &quot;0.04&quot;。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}

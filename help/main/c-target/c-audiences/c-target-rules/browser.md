---
keywords: 瀏覽器選項;類型;瀏覽器類型;瀏覽器語言;語言;版本;瀏覽器版本
description: 瞭解如何在[!DNL Adobe Target]中建立受眾，鎖定造訪您的頁面時使用特定瀏覽器或特定瀏覽器選項的使用者。
title: 我可以根據瀏覽器型別鎖定訪客嗎？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 21%
---
# [!UICONTROL 瀏覽器] {#browser}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何根據對象使用的瀏覽器、語言或版本，以及如何更新iPad和iPhone屬性，來鎖定或排除對象中的訪客。

>[!ENDSHADEBOX]

對象產生器的[!UICONTROL 瀏覽器]類別會鎖定造訪頁面時使用特定瀏覽器或特定瀏覽器選項的使用者。 下列瀏覽器可鎖定作為目標:

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Opera]**
* [!DNL iPad]
* [!DNL iPhone]

## 選擇如何鎖定目標瀏覽器 {#how-to-target}

鎖定目標瀏覽器有兩種方式。

### 預先建立的對象 {#pre-built-audience}

使用預先建立的對象來鎖定使用特定瀏覽器造訪網站的訪客。 例如，對於[!DNL Chrome]副檔名，只針對[!DNL Chrome]位使用者。

設定活動時，從下拉式清單中選取瀏覽器。 此選項只會將活動的目標鎖定在使用指定瀏覽器的訪客。

![目標Chrome使用者](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### 自訂瀏覽器對象規則 {#customized-rule}

自訂對象鎖定多個瀏覽器，或針對特定瀏覽器、瀏覽器版本或瀏覽器語言設定規則或排除專案。 根據瀏覽器屬性來鎖定目標活動時，此功能可提供相當大的彈性。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。

1. 為對象命名並新增選擇性說明。

1. 將&#x200B;**[!UICONTROL 瀏覽器]**&#x200B;拖放至對象產生器窗格。

   ![規則>瀏覽器](assets/target_browser.png)

1. 按一下&#x200B;**[!UICONTROL Select]**，然後選取下列其中一個選項。 如需詳細資訊，請參閱[瀏覽器選項](#browser-options)。

   * **類型:** 將特定瀏覽器鎖定作為目標或排除。
   * **語言：**&#x200B;目標或排除設定為使用特定語言的特定瀏覽器。
   * **版本:** 將特定瀏覽器版本鎖定作為目標或排除。

1. （選用）為對象設定其他規則。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

下列範例顯示包含[!DNL Microsoft Edge]位版本91或92使用者的對象：

![目標Edge 91或92](assets/target_edge.png)

## 瀏覽器選項 {#browser-options}

根據活動加入者的瀏覽器型別、語言或版本來鎖定或排除活動加入者。 多個選項是使用「或」連接。

| 選項 | 使用它可以 | 運算子 |
| --- | --- | --- |
| **[!UICONTROL 類型]** | 將特定瀏覽器鎖定作為目標或排除。 選取一或多個瀏覽器。 | **[!UICONTROL 等於]**&#x200B;會鎖定選取的瀏覽器。 **[!UICONTROL 不等於]**&#x200B;排除選取的瀏覽器。 |
| **[!UICONTROL 語言]** | 將設為使用特定語言的特定瀏覽器鎖定作為目標或排除。 選取一或多種語言。 | **[!UICONTROL 等於]**&#x200B;會鎖定選取的瀏覽器語言。 **[!UICONTROL 不等於]**&#x200B;排除選取的瀏覽器語言。 |
| **[!UICONTROL 版本]** | 將特定瀏覽器版本鎖定作為目標或排除。 | **[!UICONTROL 等於]**，**[!UICONTROL 不等於]**，**[!UICONTROL 大於]**，**[!UICONTROL 大於或等於]**，**[!UICONTROL 小於]**&#x200B;且&#x200B;**[!UICONTROL 小於或等於]** |

### 語言 {#language}

例如，如果選件只有英文版，將目標瀏覽器設為其語言為英文。 或者，如果頁面未啟用雙位元組，請排除設定為東亞語言的瀏覽器。

在語言比位置更重要的情況下，透過包含或排除瀏覽器語言來鎖定目標訪客，將會比根據地理來鎖定目標更準確。 例如，若想提供以英文撰寫的文章，可將目標定位為英語國家/地區或設定為英語的瀏覽器。 對於不以英文為母語的國家/地區中說英語的人，鎖定目標瀏覽器可讓他們閱讀這篇文章。

可以鎖定或排除下列瀏覽器語言：英文、法文、德文、日文、韓文、葡萄牙文、俄文、西班牙文和繁體中文。

### 版本 {#version}

例如，如果頁面未正確顯示在[!DNL Internet Explorer]版本11或更早版本中，請建立排除這些版本的對象。 設定瀏覽器型別等於[!DNL Internet Explorer]的規則，並新增版本小於或等於11的第二個規則。

在文字欄位中僅能輸入主要版本。 指定的版本包含此次發行的任何次要版本。 例如，若指定版本10，則也會包含版本10.1的訪客。

### 使用[!DNL Target] UI建立的對象 {#ui}

您之後可以使用下列設定：

* **瀏覽器符合[!DNL Apple]**： **[!UICONTROL 行動裝置]** > **[!UICONTROL 裝置廠商]** **[!UICONTROL 符合]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **對於符合平板電腦的瀏覽器**： **[!UICONTROL 行動裝置]** > **[!UICONTROL 是平板電腦]** > **[!UICONTROL true]**

  ![行動裝置是平板電腦](/help/main/r-release-notes/assets/is-tablet.png)

* **瀏覽器符合iPad**： **[!UICONTROL 行動裝置]** > **[!UICONTROL 裝置行銷名稱]** **[!UICONTROL 符合]** [!DNL iPad]，其中的And容器為&#x200B;**[!UICONTROL 行動裝置]** > **[!UICONTROL 是平板電腦]**&#x200B;是[!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **瀏覽器符合iPhone**： **[!UICONTROL 行動裝置]** > **[!UICONTROL 裝置行銷名稱]** **[!UICONTROL 符合]** [!DNL iPhone]，其中的And容器為&#x200B;**[!UICONTROL 行動裝置]** > **[!UICONTROL 是行動電話]**&#x200B;是[!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

例如，當條件被否定時，許多其他設定也是可能的。 否定條件的範例包括：

* **對於瀏覽器不符合iPhone**： **[!UICONTROL 行動裝置]** > **[!UICONTROL 裝置廠商]** **[!UICONTROL 不符合]** **[!UICONTROL Apple]**，其中的Or容器為&#x200B;**[!UICONTROL 行動裝置]** > **[!UICONTROL 是行動電話]**&#x200B;為&#x200B;**[!UICONTROL false]**

  ![不是行動電話](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **對於瀏覽器不符合iPad**： **[!UICONTROL 行動裝置]** > **[!UICONTROL 裝置廠商]** **[!UICONTROL 不符合]** **[!UICONTROL Apple]**，其中的Or容器為&#x200B;**[!UICONTROL 行動裝置]** > **[!UICONTROL 是平板電腦]**&#x200B;是&#x200B;**[!UICONTROL false]**

  ![不是平板電腦](/help/main/r-release-notes/assets/tablet-false.png)

### 使用個人資料指令碼建立的對象 {#profile-scripts}

如果`user.browserType`用於舊版[!DNL Target Classic]對象或設定檔指令碼中，請進行下列變更：

* **BrowserType是iPhone：**&#x200B;以`profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`取代`user.browserType=="iphone"`。
* **BrowserType不是iPhone：**&#x200B;以`profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`取代`user.browserType!="iphone"`。
* **BrowserType是iPad：**&#x200B;以`profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`取代`user.browserType=="ipad"`。
* **BrowserType不是iPad：**&#x200B;以`profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`取代`user.browserType!="ipad"`。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}

---
keywords: 鎖定目標;a4t;地理;地理鎖定目標;地理鎖定目標準確度;國家;州;城市;郵遞區號;dma;行動電信業者;城市碼;區域碼;都市碼;輪廓指令碼;地理鎖定目標輪廓指令碼;地理鎖定目標行動
description: 瞭解如何在[!DNL Adobe Target]中建立受眾，根據使用者的地理位置鎖定使用者。
title: 我可以根據位置鎖定訪客嗎？
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 21%
---
# 地理 {#geo}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何根據使用者的地理位置來鎖定受眾中的使用者、地理鎖定目標有多準確，以及如何在設定檔指令碼和權杖中使用地理資訊。

>[!ENDSHADEBOX]

地理位置引數會根據訪客的地理位置鎖定目標活動和體驗。 可根據訪客的國家/地區、州/省、城市、郵遞區號、緯度、經度、DMA或行動電信業者來包含或排除訪客。 此資料會根據訪客的IP位址，與每個[!DNL Target]要求一併傳送。 這些引數的選取方式與其他鎖定目標值相同。

## 使用地理鎖定目標建立對象 {#create}

根據訪客存取活動的位置，建立對象以包含或排除訪客。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。

1. 為對象命名並新增選擇性說明。

1. 將&#x200B;**[!UICONTROL 地理]**&#x200B;拖放至對象產生器窗格。

1. 按一下&#x200B;**[!UICONTROL 「選取」]**，然後選取下列其中一個選項:

   * **[!UICONTROL 國家/地區]**
   * **[!UICONTROL 狀態]**
   * **[!UICONTROL 城市]**
   * **[!UICONTROL 郵遞區號]**
   * **[!UICONTROL 經度]**
   * **[!UICONTROL 緯度]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL 行動電信業者]**

1. 指定運運算元和適當的值。

1. （選用）為對象設定其他規則。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

下圖顯示某個受眾，鎖定從緯度大於44度和經度小於22度之位置存取活動的使用者。

![target_geo影像](assets/target_geo.png)

### 如何判斷地理資訊 {#geo-determined}

訪客的地理資訊是根據[!DNL Target]位置要求（mbox要求）的原始IP位址所決定。 IP 對地理位置的解析是在新工作階段的首次呼叫時完成。 也就是說，如果訪客的IP位址在工作階段期間變更，地理資訊仍會根據首次呼叫的IP位址。

針對&#x200B;**[!UICONTROL 行動電信業者]**，[!DNL Target]會使用IP位址註冊資料（擁有IP位址區塊），使用[行動國碼(MCC)和行動網路碼(MNC)](https://www.mcc-mnc.com)來決定適當的行動電信業者。

## 準確度 {#accuracy}

地理鎖定目標的準確度取決於數個因素：

* WiFi 連線比行動電話通訊網路更準確。 行動通訊基地台網路連線可能比有線或 WiFi 連線更不準確。
* 當訪客使用行動資料連線時，地理查閱的準確度會受到一些因素的影響，包括位置、提供者與[DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester)的資料關係，以及其他因素。
* 訪客的IP位址可能會對應至訪客的ISP位置，而此位置可能與訪客的實際位置不同。

某些行動地理位置問題可以使用[地理位置API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)來解決。

下表顯示 [DigitalEnvoy](https://www.digitalelement.com/solutions/) 針對有線或 WiFi 網際網路連線所提出的 IP 型地理位置資訊的準確度。 全球正確率在國家層級超過99.9%，在城市層級高達97%。 準確度資訊不適用於行動通訊基地台網路。

| 國家 | 狀態 | 城市 | 地區 |
|--- |--- |--- |--- |
| 美國 | 99.99% | 96% | 94% |
| 加拿大 | 99.99% | 96% | 94% |
| 歐洲 | 99.99% |  |  |
| 英國 | 99.99% |  | 87% |
| 德國 | 99.99% | 95% | 93% |
| 斯堪地那維亞 | 99% | 90% 出頭 | 約 85% |
| 西班牙 | 99.99% | 約 90% | 95% 以上 |
| 亞洲 | 99% | 約 95% | 90% 出頭 |
| 日本 | 99.99% | 約 95% | 90% 出頭 |
| 澳大利亞 | 99.99% | 94% | 91% |

## 在設定檔指令碼和權杖中使用地理資訊 {#profile-scripts-tokens}

地理資訊可用於設定檔指令碼，而`profile.geolocation`值可直接用作選件、外掛程式和其他位置中的Token。

| 值 | 設定檔指令碼 | 權杖 |
| --- | --- | --- |
| 國家 | `profile.geolocation.country` | `${profile.geolocation.country}` |
| 狀態 | `profile.geolocation.state` | `${profile.geolocation.state}` |
| 城市 | `profile.geolocation.city` | `${profile.geolocation.city}` |
| 郵遞區號 | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| 網域名稱 | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| ISP名稱 | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| 連線速度 | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| 行動電信業者 | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| 緯度 | | `${profile.geolocation.latitude}` |
| 經度 | | `${profile.geolocation.longitude}` |

例如，名為「來自北美」的目標運算式可以使用下列程式碼撰寫：

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## 地理定位常見問題集 {#faq}

以下是有關地理定位的常見問題。

+++ 如何指定緯度和經度？

* 經緯度的值應為以度為單位的數值。
* 經緯度的值最多可精確至五位小數。
* 緯度的值應該介於 -90 和 90 之間。
* 經度的值應該介於 -180 和 180 之間。

+++

+++ 行動裝置的地理鎖定目標如何運作？

大部分行動裝置使用者透過WiFi存取內容，這表示[!DNL Target]以IP為基礎的地理鎖定目標與桌上型電腦一樣準確。 因為訪客的IP位址是以訊號擷取的立式為基礎，所以以蜂窩立式為基礎的連線可能較不準確。 某些行動地理位置問題可以使用[地理位置API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)來解決。

+++

+++ 地理功能如何處理來自AOL的訪客？

由於AOL代理其流量的方式，[!DNL Target]只能在國家層級鎖定這些流量。 例如，以法國為目標的促銷活動已成功以法國的AOL使用者為目標。 但以巴黎為目標的促銷活動無法成功鎖定巴黎的AOL使用者。 若要特別針對AOL使用者，請將地區欄位設為「aol」。 例如，可指定兩個鎖定目標條件以鎖定美國AOL使用者：國家/地區完全符合「美國」，而地區完全符合「aol」。

+++

+++ 地理鎖定目標提供的位置精度如何？

* 國家/地區 - 全球
* 州/省/區域 - 全球
* 城市 - 全球
* 郵遞區號 - 美國、德國、加拿大
* DMA/ITV (英國) - 美國、英國
* 行動電信業者 - 全球

+++

+++ 如何將活動當成訪客來自不同位置來進行測試？

* **at.js 1.*x***：使用`mboxOverride.browserIp` URL引數，以其他位置的IP位址覆寫IP位址。 例如，如果公司位於英國，但其全球促銷活動目標訪客位在紐西蘭的奧克蘭，則使用這種URL，假設`60.234.0.39`是奧克蘭的IP位址：

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  在測試活動之前清除Cookie。

  >[!NOTE]
  >
  >只有at.js 1.*x*&#x200B;支援`mboxOverride.browserIp`。 at.js 2.*x*&#x200B;不支援此功能。

* **at.js 2.*x***：若要使用at.js 2.*x*覆寫IP位址，請安裝瀏覽器擴充功能/外掛程式（例如Chrome或Firefox的X-Forwarded-For標頭）。 此擴充功能會傳遞頁面請求中的x-forwarded-for標頭。

+++

+++ 波多黎各和香港等領土如何對應至地理定位結構？

波多黎各、香港和其他地區視同個別的「國家/地區」值。

+++

+++ 以地理位置定位功能鎖定活動時，[!DNL Target]是否會擷取（及儲存）如郵遞區號的資訊？

否，[!DNL Target]只會在工作階段期間使用地理資料，然後會捨棄資料。

+++

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}

---
keywords: 鎖定目標;網路;目標網路;isp;網域名稱;連線速度;目標 isp;目標網域名稱;目標連線速度
description: 瞭解如何根據網路詳細資料在[!DNL Adobe Target]中建立對象。
title: 我可以根據網路選項鎖定訪客嗎？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 35%
---
# 網路 {#network}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在[!DNL Adobe Target]中根據網路詳細資料（例如ISP、網域名稱和連線速度）建立對象。

>[!ENDSHADEBOX]

對象產生器的[!UICONTROL 網路]類別會根據網路詳細資料（例如ISP、網域名稱和連線速度）來鎖定訪客。

## 根據網路詳細資料建立對象 {#create}

建立受眾，以根據訪客存取網站所使用的網路來包含或排除訪客。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。

1. 為對象命名並新增選擇性說明。

1. 將&#x200B;**[!UICONTROL 網路]**&#x200B;拖放至對象產生器窗格。

1. 按一下&#x200B;**[!UICONTROL Select]**，然後選取下列其中一個選項。 如需詳細資訊，請參閱[網路選項](#network-options)。

   * **ISP：**&#x200B;為訪客提供網際網路存取的組織。
   * **網域名稱：**&#x200B;訪客IP位址的網域名稱。
   * **連線速度：**&#x200B;訪客的網際網路連線型別。

1. （選用）為對象設定其他規則。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

下圖顯示將目標鎖定於使用AT&amp;T且連線速度為&#x200B;**[!UICONTROL 行動]**&#x200B;之訪客的受眾。

![網路目標](assets/target_network.png)

## 網路選項 {#network-options}

### ISP {#isp}

ISP是一個為使用者提供網際網路存取的機構，通常是繳月費或年費。 許多 ISP 都提供額外服務，例如虛擬主機或電子郵件。 ISP 欄位是商業 ISP (例如 Comcast 或 TimeWarner) 或另一個實體，例如商業或教育機構。

>[!NOTE]
>
>根據 ISP 來鎖定目標時，請使用 ISP 名稱，而不是熱門名稱。 確定規則建置為不區分大小寫，或一律使用小寫格式。

可以測試ISP和網域名稱值。 [https://www.whoismyisp.org](https://www.whoismyisp.org)是鎖定目標用途上不錯的資源。 使用下表提供的範例IP位址，或輸入其他IP位址。 然後使用`mboxOverride.browserIp=` URL引數來模擬該IP位址。

以下為美國境內幾個熱門 ISP 的例子:

| 熱門名稱 | ISP 名稱 | 網域名稱 | IP 位址範例 |
|---|---|---|---|
| Cablevision | Cablevision Systems Corp. | &#42;.optonline.net | 68.196.130.239 |
| CenturyLink | Qwest Communications Company, LLC | &#42;.centurylink.net | 64.40.65.0 |
| Charter Communications | Charter Communications | &#42;.charter.com | 71.85.225.124 |
| Comcast | Comcast Cable Communications, Inc. | &#42;.comcast.net | 76.27.24.28 |
| Cox | Cox Communications Inc. | &#42;cox.net | 68.224.174.22 |
| Speakeasy | MegaPath Corporation | &#42;.speakeasy.net | 66.93.240.0 |
| Time Warner | Time Warner Cable Internet LLC | &#42;.res.rr.com | 72.229.28.185 |
| Verizon FiOS | MCI Communications Services, Inc. d/b/a Verizon Business | &#42;.fios.verizon.net | 173.68.112.34 |
| Vivint | Smartrove Inc. | &#42;.vivintwireless.net | 170.72.26.105 |
| AT&amp;T Wireless | AT | &#42;.mycingular.net |  |
| Sprint mobile | Sprint Personal Communications Systems | IP 位址 |  |
| T-Mobile | T-Mobile USA, Inc. | IP 位址 | 208.54.86.0 |
| Verizon Wireless | Cellco合作關係DBA Verizon Wireless | &#42;.myvzw.com | 70.195.74.199 |

### 網域名稱 {#domain-name}

網域名稱是訪客IP位址的網域名稱。 它不是與[!DNL Target]搭配使用的網站的網域名稱。 此網域名稱與訪客的IP位址有關，有時稱為主機名稱。 它類似ISP名稱。 如果公司已更改 ISP 名稱，但未變更網域名稱，則主機名稱有時是指公司的舊名稱。

### 連線速度 {#connection-speed}

連線速度是訪客連線至網際網路的速度。 選項包括：寬頻、纜線、撥號、行動裝置、oc3、oc12、衛星、t1、t2、無線和xdsl。

此欄位是根據連線的類型，而不是本身的實際速度。 [!DNL Target] 無法判斷連線的確切連線速度。 如果沒有跡象顯示有其他連線型別，則會使用寬頻連線型別，因此無法選擇特定型別。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包含使用對象類別的相關資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}

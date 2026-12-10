---
keywords: 建議摘要；摘要；SAINT；ftp；sftp；csv；分類；analytics分類
description: 瞭解摘要如何使用CSV檔案、[!DNL Google Product Search]摘要格式和[!DNL Analytics]產品分類將實體匯入至[!DNL Adobe Target] [!DNL Recommendations]。
title: 如何在[!DNL Target Recommendations]中使用[!UICONTROL 摘要]？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
exl-id: 7b336a9e-23f4-4b09-9c8f-b9cb68162b1b
TQID: 'https://experienceleague.adobe.com/lXXX8XEXGtt1DDMI63Ck4AbCGDjzkxs60oW2nEnc0Go'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 54b57ef19de22df37ca3c04c0c07bca25e097e98
workflow-type: tm+mt
source-wordcount: '1996'
ht-degree: 24%
---
# 摘要 {#feeds}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解摘要如何將實體匯入至[!DNL Adobe Target Recommendations]、可用的來源型別，以及如何建立和測試摘要。

>[!ENDSHADEBOX]

使用摘要來將實體匯入[!DNL Adobe Target Recommendations]。 可以使用CSV檔案、[!DNL Google Product Search]摘要格式和[!DNL Adobe Analytics]產品分類來傳送實體。

## 摘要概觀 {#concept_D1E9C7347C5D4583AA69B02E79607890}

摘要可讓您傳遞[entities](/help/main/c-recommendations/c-products/products.md)，或使用頁面上沒有提供或不安全的資訊（直接從頁面傳送）來增加mbox資料。 例如，利潤、銷貨成本(COGS)等。 摘要也可讓您將詳細的專案資訊傳遞至[!DNL Recommendations]，例如產品ID、類別、名稱、訊息和其他屬性。

您可以選取要將[!DNL Target]產品分類檔案或[!DNL Google Product Search]檔案中的哪些欄位傳送至[!DNL Recommendations]伺服器。

然後，有關每個專案的這些資料片段可用於：

* 在設計中顯示值
* 定義條件包含規則
* 將專案排序為不同的集合
* 將排除專案套用至建議

可使用摘要或mbox將專案說明傳遞至[!DNL Target]。 如果[!DNL Target]同時使用實體摘要和mbox來收集資料，則最新的資料會獲勝。 通常最近的資料是來自 mbox，因為它較常被檢視。 同時點選實體摘要資料和 mbox 資料的情形不常見，這時會使用 mbox 資料。

上傳的實體和實體屬性會在61天後過期。 這表示:

* 您的摘要應至少每月執行一次，以確保您的目錄內容不會過期。

* 從摘要檔案中移除專案並不會從目錄中移除該專案。 若要從目錄移除專案，請透過[!DNL Target] UI或API手動刪除專案。 或者，修改料號屬性（例如inventory），以確保不會考慮該料號。

* 至少每60天上傳摘要檔案，以免建議活動中斷。 如果專案未至少每隔60天包含在摘要檔案（或其他實體更新方法）中，[!DNL Target]會推斷該專案已不再相關，並且會將其從目錄中移除。

### 摘要清單

**[!UICONTROL 摘要]**&#x200B;清單（**[!UICONTROL Recommendations]** > **[!UICONTROL 摘要]**）提供您已建立的任何摘要的相關資訊。 它包含下列欄：

| 欄 | 說明 |
|---|---|
| **名稱** | 建立期間指定的摘要名稱。 若要編輯摘要的名稱，您必須編輯摘要本身。 當您以新名稱儲存摘要時，摘要會重新整理。 |
| **狀態** | 摘要的目前狀態。 有問題的摘要顯示&#x200B;**[!UICONTROL 上傳失敗]**&#x200B;或&#x200B;**[!UICONTROL 已部分匯入]**。 Select摘要以開啟其詳細資料對話方塊。<!--Links to restore when feed-statuses.md is visible: [status](/help/main/c-recommendations/c-products/feed-statuses.md) and [Find out why a feed failed](/help/main/c-recommendations/c-products/feed-statuses.md#upload-errors).--> |
| **類型** | 型別包括[CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA)、[[!DNL Google Product Feed]](/help/main/c-recommendations/c-products/feeds.md#section_8EFA98B5BC064140B3F74534AA93AFFF)和[Analytics分類](/help/main/c-recommendations/c-products/feeds.md#section_79E430D2C75443BEBC9AA0916A337E0A)。 |
| **項目** | 顯示摘要中的專案數。 |
| **排程** | 顯示摘要的更新排程： **[!UICONTROL 每日]**、**[!UICONTROL 每週]**、**[!DNL Every 2 Weeks]**&#x200B;或&#x200B;**[!UICONTROL 永不]**。 |
| **上次更新時間** | 顯示上次更新摘要的日期與時間，以及更新摘要的使用者名稱。 |

* 按一下&#x200B;**[!UICONTROL 自訂表格]**&#x200B;圖示（![自訂表格圖示](/help/main/assets/icons/ColumnSetting.svg)）以選取或取消選取您要顯示的欄。
* 按一下「**[!UICONTROL 資訊]**」圖示（「![資訊」圖示](/help/main/assets/icons/InfoOutline.svg)）以顯示顯示上次上傳日期與摘要網址。
* 按一下&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg)）以存取下列動作： **[!UICONTROL 停用]**、**[!DNL Edit]**、**[!UICONTROL 檢視上傳歷程記錄]**、**[!UICONTROL 複製]**&#x200B;以及&#x200B;**[!UICONTROL 刪除]**。

## Source型別 {#source-types}

以下各節說明可用於傳送實體的來源型別。

### CSV {#section_65CC1148C7DD448FB213FDF499D35FCA}

您可以使用[!DNL Adobe]專有的CSV上傳格式來建立.csv檔案。 此檔案包含產品的保留屬性和自訂屬性相關的顯示資訊。 若要上傳實作特有的屬性，請以您要使用的屬性名稱取代標題列中的 `CustomN`。 在下列範例中,`entity.Custom1` 已取代為 `entity.availability`。 然後您可以將檔案大量上傳至 [!DNL Recommendations] 伺服器。

使用.csv格式比[!DNL Google]摘要格式的優點如下：

* .csv格式不需要欄位對應。
* .csv格式支援多值屬性（請參閱下面的範例）。
* .csv格式支援最多100個自訂屬性。 如果需要超過 100 個自訂屬性，您可以建立第二個摘要檔案，並指定一組不同的自訂屬性。

如果您的頁面上沒有mbox，或您想要使用網站上沒有的專案來補充您的顯示資訊，請使用大量上傳方法來傳送顯示資訊。 例如，您可能想要傳送未在網站上發佈的庫存資訊。

使用.csv檔案、Google產品摘要或[!DNL Analytics]產品分類摘要來上傳的任何資料會覆寫資料庫中現有的實體屬性值。 如果您透過 mbox 要求傳送價格資訊，之後又以檔案傳送不同的價格數值，則檔案中的值會覆寫以 mbox 要求設定的值。 `categoryId` 實體屬性是此作法的例外，類別值會附加其後而不會覆寫，但有最多 250 個字元的上限。

>[!IMPORTANT]
>
>請勿在您的 .csv 檔案中將值含括在雙引號 ( &quot; ) 中，除非是刻意的操作。 如果您將值含括在雙引號中，則必須藉由將它們含括在另一組雙引號中才能將其逸出。 未逸出的雙引號會使建議摘要無法正確載入。

例如，下列語法不正確:

```
"Apples "Bananas" Grapes"",
```

下列語法正確:

```
"Apples ""Bananas"" Grapes""",
```

請注意，您不能以空白值覆寫現有值。 在其位置傳遞另一個值以覆寫現有值。 若是售價，常見的解決方案是傳入實際的「NULL」或其他訊息。 然後，您可以撰寫範本規則來排除含有該值的項目。

產品在成功上傳其實體大約兩小時之後，就可以在管理介面中使用。

+++ 範例.csv檔案

```
## RECSRecommendations Upload File 
## RECS''## RECS'' indicates a Recommendations pre-process header. Please do not remove these lines. 
## RECS 
## RECSUse this file to upload product display information to Recommendations. Each product has its own row. Each line must contain 19 values and if not all are filled a space should be left. 
## RECSThe last 100 columns (entity.custom1 - entity.custom100) are custom. The name 'customN' can be replaced with a custom name such as 'onSale' or 'brand'. 
## RECSIf the products already exist in Recommendations then changes uploaded here will override the data in Recommendations. Any new attributes entered here will be added to the product''s entry in Recommendations. 
## RECSentity.id,entity.name,entity.categoryId,entity.message,entity.thumbnailUrl,entity.value,entity.pageUrl,entity.inventory,entity.margin,entity.last_updated_by,entity.multi_english,entity.availability,entity.tax_country,entity.tax_region,entity.tax_rate,entity.product_type,entity.item_group_id,entity.color,entity.size,entity.brand,entity.gtin 
na3456,RipCurl Watch with Titanium Dial,Watches & Sport,Cutting edge titanium with round case,https://example.com/s7/na3456_Viewer,425,https://example.com/shop/en-us/na3456_RipCurl,24,0.25,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Titanium,44mm,RipCurl,"075380 01050 5" 
na3457,RipCurl Watch with Black Dial,Watches & Sport,Cutting edge matte black with round case,https://example.com/s7/na3457_Viewer,275,https://example.com/shop/en-us/na3457_RipCurl,24,0.27,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Black,44mm,RipCurl,"075340 01060 7"
```

+++

### [!DNL Google] {#section_8EFA98B5BC064140B3F74534AA93AFFF}

>[!NOTE]
>
>您不需要將資料提交至[!DNL Google]。 您可以匯入自己的資料和排程更新，前提是檔案使用預先定義的[!DNL Google]屬性名稱。

[!DNL Google Product Search]摘要型別使用[!DNL Google]格式，而非[!DNL Adobe]專屬CSV格式。 您可以重複使用現有的[!DNL Google Product Feed]，將產品資料匯入[!DNL Recommendations]。

[!DNL Recommendations]接受遵循[!DNL Google]摘要規格的.xml、.txt和.tsv檔案，並使用Google[&#128279;](https://support.google.com/merchants/answer/188494?hl=en&topic=2473824&ctx=topic#US)定義的屬性。 指定摘要的URL或FTP位置，讓[!DNL Recommendations]伺服器可以擷取檔案並建置您的目錄。

請注意，主控[!DNL Google]摘要的伺服器必須允許POST方法。

請牢記以下要求和限制：

* 仍需要產品頁面mbox才能在該頁面上顯示建議或追蹤檢視型演演算法的產品檢視。
* [!DNL Google]摘要不支援自訂屬性的多個值。

摘要會在您儲存並啟動時執行，然後每天比初始執行時間晚一個小時。

+++ 範例[!DNL Google Product Search]摘要，格式為.xml

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?> 
<feed xmlns="https://www.w3.org/2005/Atom" xmlns:ns2="https://base.google.com/ns/1.0" xmlns:ns3="https://base.google.com/cns/1.0"> 
    <title>Product Feed</title> 
    <link href="https://example.com"/> 
    <updated>2017-12-13T08:45:04.918-08:00</updated> 
    <author> 
        <name>Product Feed Author</name> 
    </author> 
    <id>https://example.com</id> 
    <entry> 
        <title>RipCurl Watch with Titanium Dial</title> 
        <description>Cutting edge Titanium with Round case</description> 
        <ns2:id>na3452</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3452_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 01050 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3452_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3452_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>425</ns2:price> 
        <ns2:product_review_average>5.0</ns2:product_review_average> 
        <ns2:product_review_count>30</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>375</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
    <entry> 
        <title>RipCurl Watch with Black Dial</title> 
        <description>Cutting edge matte black with Round case</description> 
        <ns2:id>na3453</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3453_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 013450 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3453_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3453_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>275</ns2:price> 
        <ns2:product_review_average>4.8</ns2:product_review_average> 
        <ns2:product_review_count>23</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>249</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
</feed> 
```

+++

+++ .tsv格式的範例[!DNL Google Product Search]摘要

```
id    title    description    link    price    condition    availability    image_link    tax    shipping_weight    shipping    google_product_category    product_type    item_group_id    color    size    gender    age_group    pattern    brand    gtin    mpn 
na3454    RipCurl Watch with Titanium Dial    Cutting edge titanium with round case    https://example.com/shop/en-us/na3454_RipCurl    425    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075380 01050 5    DZ1437 
na3455    RipCurl Watch with Black Dial    Cutting edge matte black with round case    https://example.com/shop/en-us/na3455_RipCurl    275    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075340 01060 7    DZ1446
```

+++

### [!DNL Analytics]產品分類 {#section_79E430D2C75443BEBC9AA0916A337E0A}

[!DNL Adobe Analytics]產品分類是建議唯一可用的分類。 如需此分類檔案的詳細資訊，請參閱[關於分類](https://experienceleague.adobe.com/docs/analytics/components/classifications/c-classifications.html?lang=zh-Hant)。 目前的實作中不一定有建議所需的所有資訊，因此，如果您想要新增至分類檔案，請遵循此使用者指南。

>[!IMPORTANT]
>
>在使用[!DNL Analytics]產品分類將實體資料匯入到[!DNL Recommendations]之前，請注意這不是推薦的方法。
>
> 請注意下列警告:
>
>* 更新實體屬性會引起額外延遲，最多 24 小時。
>* [!DNL Target]僅支援&#x200B;**[!UICONTROL 產品分類]**。 [!DNL Analytics]產品SKU必須對應到與[!DNL Recommendations] `entity.id`相同的等級。 可使用&#x200B;**[!UICONTROL Adobe Consulting服務]**&#x200B;設計自訂[!DNL Analytics]分類。 如有疑問，請聯絡您的客戶經理。

## 建立摘要 {#steps}

建立摘要以將關於您的產品或服務的資訊插入 [!DNL Recommendations]。

來源會決定[!DNL Recommendations]在何處擷取建置您目錄的實體資料。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 建議]** > **[!UICONTROL 摘要]** > **[!UICONTROL 建立摘要]**。

   ![建立摘要頁面](../assets/feeds_1.png)

1. 為摘要指定描述性名稱。

1. Select a **[!UICONTROL Source型別]**。

   * **[!UICONTROL CSV]**
   * **[!UICONTROL Google產品摘要]**
   * **[!UICONTROL Analytics分類]**

   如需&#x200B;**[!UICONTROL CSV]**&#x200B;和&#x200B;**[!UICONTROL Google產品摘要]**&#x200B;摘要型別的相關資訊，請參閱[Source型別](#source-types)。 您也可以[下載模型CSV指南](/help/main/c-recommendations/c-products/assets/EntityFileUploadTemplate.csv)，協助您正確地格式化摘要。

   ![建立摘要頁面](../assets/feeds_2.png)

1. （視條件而定）如果您已選取&#x200B;**[!UICONTROL CSV]**&#x200B;或&#x200B;**[!UICONTROL Google產品摘要]**，請指定可存取摘要的位置。

   * **FTP**: 如果您已選取 FTP，請提供 FTP 伺服器資訊、登入認證、檔案名稱和 FTP 目錄。 您可以使用FTP搭配SSL (FTPS)，以更安全地上傳。

     +++ 支援的FTP伺服器設定

     * FTP 和 FTPS 必須設定為使用被動式 FTP。
     * 對於FTPS，請將伺服器設定為接受明確FTPS連線。
     * 您可以手動指定起始連線的連線埠（例如，`ftp://ftp.yoursite.com:2121`）。 如果您未指定連接埠，則會使用預設 FTP 或 FTPS 連接埠。

     +++

   * **SFTP**：輸入您的SFTP伺服器主機名稱或IP位址、連線埠（預設值： 22）、使用者名稱、目錄和檔案名稱。 如需驗證，請提供密碼、SSH私密金鑰或兩者。

     +++ 支援的SFTP伺服器設定和限制

     * 驗證使用密碼、SSH私密金鑰或兩者。 至少需要一個。
     * 客戶產生並擁有金鑰組。 在SFTP使用者的`authorized_keys`檔案中安裝公開金鑰，然後將私密金鑰貼入Target做為PEM文字。 接受的金鑰型別為RSA、Ed25519和ECDSA，格式為PEM (`-----BEGIN RSA PRIVATE KEY-----`)、PKCS#8 (`-----BEGIN PRIVATE KEY-----`)或OpenSSH (`-----BEGIN OPENSSH PRIVATE KEY-----`)。
     * 不支援受密碼保護的私密金鑰，摘要無法連同一個摘要一起儲存。
     * Target會儲存加密的私密金鑰，且不再顯示。 若要旋轉摘要，請編輯摘要並輸入新索引鍵。
     * 輸入不含前置詞`sftp://`的裸主機名稱或IP位址、連線埠或路徑。 將「連線埠」欄位用於非預設的連線埠。
     * 第一次連線時接受伺服器主機金鑰，不需要與Adobe交換指紋。
     * Target介面和Recommendations API提供SFTP，舊版Recommendations Classic管理介面中不提供。 Adobe不託管SFTP端點，使用客戶託管的伺服器。
     * SFTP伺服器必須可從網際網路連線，並允許來自Adobe Target下載位址的傳入連線。

     +++

   * **URL**：如果您選取&#x200B;**[!UICONTROL URL]**，請指定URL。

1. （視條件而定）如果您已選取&#x200B;**[!UICONTROL Analytics分類]**，請從下拉式清單選擇報表套裝。

<!--
1. Before you save the feed, you can click **[!UICONTROL Test Connection]** to check that [!DNL Target] can reach your feed over URL, FTP, or SFTP. 

    Note that the test does not save the feed, so you can find and fix problems with the URL or the credentials before the feed starts to fail.

    ![Create Feed page](../assets/feeds_9.png)
-->

1. 按一下&#x200B;**[!UICONTROL 下一步]**&#x200B;箭頭以顯示&#x200B;**[!UICONTROL 排程]**&#x200B;選項並選取更新選項：

   * **[!UICONTROL 每日]**
   * **[!UICONTROL 每週]**
   * **[!UICONTROL 每2週]**
   * **[!UICONTROL 從不]**：不排程更新。 如果不想執行此摘要，請選取此選項。

   ![建立摘要頁面](../assets/feeds_3.png)

1. 指定您要執行摘要的時間。

   此選項是根據瀏覽器中使用的時區。 如果要使用不同時區的時間，則必須根據您的時區來計算該時間。

1. 按一下&#x200B;**[!UICONTROL 下一步]**&#x200B;箭頭以顯示&#x200B;**[!UICONTROL 對應]**&#x200B;選項，然後指定如何將資料對應到[!DNL Target]定義。

   ![建立摘要頁面](../assets/feeds_4.png)

1. (可選) 如果要讓摘要屬於某個環境 (主機群組)，請選取主機群組。

   依預設，摘要會屬於所有主機群組。 這可確保此摘要中的項目可以在任何環境中使用。 如需詳細資訊，請參閱[主機](/help/main/administrating-target/hosts.md#hosts)。

1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

<!--
After you create or edit a feed, it runs immediately, then updates according to your settings. The feed must sync, process, and index before its data is available. Processing continues even if you close [!DNL Target], and you can follow the progress in the **[!UICONTROL Feeds]** list with the [feed status](/help/main/c-recommendations/c-products/feed-statuses.md#status).
-->

在編制索引期間，產品和摘要標題會顯示在個別值之前，因此您可以搜尋產品並建立集合、排除專案、設計和活動。

「成功」狀態表示已找到檔案且已正確剖析。 其資料僅在索引後才能使用，這在大型檔案中需要較長的時間。 錯誤的原因可能是URL或FTP資訊不正確、檔案遺失或剖析錯誤。

## 培訓影片

以下影片含有本文章探討之概念的詳細資訊。

+++ 瞭解Recommendations中的摘要

此影片包含下列資訊:

* 瞭解摘要的用途
* 瞭解摘要的值

>[!VIDEO](https://video.tv.adobe.com/v/27695)

+++

+++ 建立摘要

此影片包含下列資訊:

* 設定摘要
* 瞭解要使用哪種摘要類型

>[!VIDEO](https://video.tv.adobe.com/v/27696)

+++

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-feeds.md}}

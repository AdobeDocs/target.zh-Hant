---
keywords: 遠端選件；快取內容；動態內容；url型別
description: 瞭解如何建立在[!DNL Target]外部託管內容的遠端選件，以及如何選擇快取與動態遠端選件。
title: 建立遠端選件
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# 建立遠端選件 {#create-remote-offers}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立在[!DNL Target]外部託管內容的遠端選件，以及如何選擇快取與動態遠端選件。

>[!ENDSHADEBOX]

遠端選件包含在[!DNL Adobe Target]外部託管的內容。 [!DNL Target]參考此內容並將其傳送至網站。 基於方便使用或安全性理由，內容可以位於內容管理系統(CMS)或其他系統中。

遠端選件的範例包括：

* 不同版本的交叉銷售
* 動態購物車訊息
* 表單
* 計算器
* 利率更新
* 電子郵件
* 資訊站
* 語音助理

>[!NOTE]
>
>可以在&#x200B;**[!UICONTROL 選件]** > **[!UICONTROL 代碼選件]**&#x200B;頁面或[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)中建立遠端選件。 無法在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)中建立或套用這些內容，因為內容會插入到[!DNL Target]要求位置，而此位置很可能不適合全域[!DNL Target]要求。

## 使用遠端選件的最佳作法 {#section_7718512D08E14121B6F6B8C38134F4BC}

下列最佳實務適用於活動中的遠端選件。

* 支援遠端選件，位置如下：

  * A/B活動
  * 體驗鎖定目標 (XT) 活動
  * 表單式工作流程

* 不支援遠端選件：

  * [進階功能](/help/main/c-intro/intro.md#premium)： Automated Personalization (AP)、自動鎖定目標和Recommendations
  * Multivariate Testing (MVT)仰賴VEC且VEC不支援遠端選件

* 當優惠方案與[!DNL Target]請求位於相同的網域時，**[!UICONTROL 站上快取]**&#x200B;選項可允許優惠方案位置的相對URL。 當活動從中繼伺服器移至生產環境時，內容仍可存取，無需手動變更URL。

* 對於涉及伺服器動態產生資料的測試，**[!UICONTROL 站上動態]**&#x200B;選項可能是正確的選擇。
* 若要僅測試現有遠端選件內容的外觀，請使用&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;來變更內容管理系統傳回內容的外觀與風格。
* [遠端選件選擇矩陣](#reference_B23BEDD29DDD47709A7651AFD27E776B)有助於選擇最適合特定案例的選件型別。 如有疑問，請洽詢客戶代表。

## [!UICONTROL 站上快取]和[!UICONTROL 站上動態] URL {#url-type}

遠端選件的URL型別會決定內容是從[!DNL Target]提供還是從主控它的系統提供。

### [!UICONTROL 站上快取] URL {#onsite-cached}

快取遠端選件的內容是從[!DNL Target]提供。

每兩小時，[!DNL Target]會從遠端URL擷取內容，並將其儲存在[!DNL Target]中。 當訪客載入的網站具有包含遠端選件的體驗時，[!DNL Target]會傳遞選件。

快取的遠端選件提供增強的安全性：登入[!DNL Target]的使用者無法變更內容。 變更內容需要登入內容管理系統或其他系統並在那裡變更它。

快取遠端選件接受絕對或相對URL。

### [!UICONTROL 站上動態] URL {#onsite-dynamic}

動態遠端選件是由內容管理系統或其他系統提供，而非由[!DNL Target]提供。

動態遠端選件會呼叫裝載內容的系統，而不是在訪客載入網站時由[!DNL Target]定期快取及傳送的內容。 特定資訊可在該呼叫中傳遞，因此每個使用者傳回的選件可以是動態或不同的。 例如，當使用者登入信用卡網站，體驗中包含動態遠端選件時，包含使用者帳戶資訊的引數可傳遞至URL。 然後，網站會提供使用者特有的資訊，例如帳戶餘額。

若要新增一或多個[!DNL Target]要求或要求引數，請按一下[新增引數]。**&#x200B;**

### 動態遠端選件如何運作 {#concept_CC2A969420B34364A9FA78C1CE251818}

動態遠端選件會使用網站的動態頁面技術將值傳遞至選件。

選件會在頁面轉譯之後執行。 不可見的iFrame會收集資料、從框架中複製資料，並將資料以傳遞的值插入頁面上。

![訪客瀏覽器、網站和Target之間動態遠端選件的五個步驟圖表](assets/remote_offer_howitworks_2.png)

1. 訪客的瀏覽器會向伺服器要求頁面。
1. 瀏覽器會轉譯頁面，包括mbox。
1. `mboxCreate`呼叫包含轉譯動態內容所需的引數。
1. [!DNL Target]傳回包含動態內容位置及其引數的URL，並在mbox區域中設定iFrame。
1. 瀏覽器會要求URL並轉譯頁面中的內容。

### 遠端選件選擇矩陣 {#reference_B23BEDD29DDD47709A7651AFD27E776B}

遠端選件選擇矩陣可協助您決定要選擇的遠端選件型別： **[!UICONTROL 現場快取]**&#x200B;或&#x200B;**[!UICONTROL 現場動態]**。

| 功能 | 站上快取 | 站上動態 |
|--- |--- |--- |
| 每次訪客請求時更新 | 無 | 是 |
| 內容更新 | 每兩小時快取一次 | 每次要求時立即更新 |
| 載入時間 | 更快 | 較慢，因為處理請求 |
| 可在頁面上看到 JavaScript | 是 | 否，但可以透過 URL 傳遞 |
| 產品建議可以包含 JavaScript | 是 | 是 |
| 產品建議 URL | 絕對或相對 | 相對 |
| 請求的電腦 | Adobe 伺服器 | 訪客的電腦，其中包含訪客的Cookie |

## 從[!UICONTROL 代碼選件]頁面建立遠端選件 {#create-from-code-offers}

在&#x200B;**[!UICONTROL 代碼選件]**&#x200B;頁面上建立的遠端選件會參考在CMS或其他系統中託管的內容，因此[!DNL Target]可以在活動中傳遞此內容。

1. 按一下&#x200B;**[!UICONTROL 「選件」]**，然後選取&#x200B;**[!UICONTROL 「代碼選件」]**&#x200B;索引標籤。
1. 按一下&#x200B;**[!UICONTROL 建立選件]** > **[!UICONTROL 遠端選件]**。

   ![變更重新導向選件對話方塊，選取一個重新導向選件並新增按鈕](assets/remote_offer_2.png)

1. 在&#x200B;**[!UICONTROL 建立遠端選件]**&#x200B;對話方塊中，輸入選件的描述性名稱。

   描述性名稱可協助使用者在&#x200B;**[!UICONTROL 選件]**&#x200B;資料庫中快速找到選件。

1. （視條件而定）若為[[!DNL Target Premium] 帳戶](/help/main/c-intro/intro.md#premium)，請選取[工作區](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)。

1. Select URL型別，**[!UICONTROL 現場快取]**&#x200B;或&#x200B;**[!UICONTROL 現場動態]**。 請參閱[站上快取與站上動態URL](#url-type)。

   ![變更重新導向選件對話方塊，選取一個重新導向選件並新增按鈕](assets/remote_offer_1.png)

1. 輸入選件的遠端URL。

1. 按一下&#x200B;**[!UICONTROL 建立]**。

## 在[!UICONTROL 表單式體驗撰寫器]中建立遠端選件 {#create-from-form-composer}

在[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)中建置活動時，也可以建立遠端選件，以直接在該活動的位置使用裝載的內容。

1. 建立活動時，請選取位置以顯示&#x200B;**[!UICONTROL 內容]**&#x200B;區段。

1. 按一下&#x200B;**[!UICONTROL 內容]**&#x200B;下拉式清單，按一下&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg) ），然後按一下&#x200B;**[!UICONTROL 變更遠端選件]**。

   ![變更重新導向選件對話方塊，選取一個重新導向選件並新增按鈕](assets/remote_offer_3.png)

1. 按一下&#x200B;**[!UICONTROL 建立選件]** > **[!UICONTROL 遠端選件]**。

   ![變更重新導向選件對話方塊，選取一個重新導向選件並新增按鈕](assets/remote_offer_4.png)

1. 輸入優惠方案的描述性名稱。

   描述性名稱可協助使用者在&#x200B;**[!UICONTROL Assets]**&#x200B;資料庫中快速找到選件。

1. （視條件而定）若為[[!DNL Target Premium] 帳戶](/help/main/c-intro/intro.md#premium)，請選取[工作區](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)。

1. Select URL型別，**[!UICONTROL 現場快取]**&#x200B;或&#x200B;**[!UICONTROL 現場動態]**。 請參閱[站上快取與站上動態URL](#url-type)。

   ![變更重新導向選件對話方塊，選取一個重新導向選件並新增按鈕](assets/remote_offer_1.png)

1. 輸入選件的遠端URL。

1. 按一下&#x200B;**[!UICONTROL 建立]**。

## 在活動中使用遠端選件 {#use-remote-offers}

遠端選件套用至[[!UICONTROL 表單式體驗撰寫器]](/help/main/c-experiences/form-experience-composer.md)，這是用來建立體驗和選件的非視覺化介面。 當&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;無法使用或不實用的情況下，撰寫器在&#x200B;**[!UICONTROL A/B測試]**、**[!UICONTROL 體驗鎖定目標]** (XT)、**[!UICONTROL Automated Personalization]** (AP)及&#x200B;**[!UICONTROL Recommendations]**&#x200B;活動中相當實用，例如建立使用遠端選件的體驗。 目前無法在&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)中套用遠端選件。

1. 在&#x200B;**[!UICONTROL 表單式體驗撰寫器]**&#x200B;中建立或編輯活動。

   如需詳細逐步指示，請參閱[表單式體驗撰寫器](/help/main/c-experiences/form-experience-composer.md)。

1. 指定位置並新增任何必要的對象細分。

1. 按一下&#x200B;**[!UICONTROL 內容]**&#x200B;下拉式清單，按一下&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg) ），然後按一下&#x200B;**[!UICONTROL 變更遠端選件]**。

   ![變更重新導向選件對話方塊，選取一個重新導向選件並新增按鈕](assets/remote_offer_3.png)

1. 在&#x200B;**[!UICONTROL 變更遠端選件]**&#x200B;對話方塊中Select遠端選件，然後按一下&#x200B;**[!UICONTROL 新增]**。

1. 完成活動的設定。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}

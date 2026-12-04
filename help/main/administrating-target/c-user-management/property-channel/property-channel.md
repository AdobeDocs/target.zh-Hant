---
keywords: 工作區；管理屬性；許可權；產品設定；產品設定檔；角色；專案；觀察者；編輯器；核准者；發佈者
description: 瞭解如何建立個別的工作區（產品設定檔），然後為使用者指派個別頁面、屬性或網站的不同角色和許可權。
title: 企業使用者權限
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 838abe87-dba7-4274-97b4-31a7905846dc
TQID: https://experienceleague.adobe.com/-BGfedOu33CmhLMoKT543SebVtnp-H3DiWhmwO9OkCw
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: e22d67ea-317b-44f8-abd1-52e07f636ca8
    internal-label: Reporting
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '2994'
ht-degree: 21%
---
# 企業使用者權限 {#enterprise-permissions}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解企業使用者許可權在[!DNL Target Premium]中的運作方式：術語、許可權模型、範例案例、警告以及常見問題的解答。

>[!ENDSHADEBOX]

>[!NOTE]
>
>**[!UICONTROL 屬性和許可權]**&#x200B;功能屬於[!DNL Target] Premium解決方案的一部分。 如果沒有 [!DNL Target] Premium 授權，就無法在 [!DNL Target] Standard 中使用它們。
>
>[!DNL Target]實作可以使用任何版本的at.js或[!DNL Adobe Experience Platform Web SDK]。

企業使用者許可權是一種正式管理整個企業的[!DNL Adobe Target]使用者存取許可權的方法。 根據不同的部門、全域位置、管道和其他邏輯群組，將使用者新增至[!DNL Target]、根據其角色指派許可權，以及建立團隊的工作區。 可以指派使用者擔任&#x200B;**[!UICONTROL 觀察者]**、**[!UICONTROL 編輯者]**、**[!UICONTROL 核准者]**&#x200B;或&#x200B;**[!UICONTROL 發佈者]**&#x200B;的角色。

{{permissions-update}}

[!DNL Target Premium]客戶依照本文和[設定企業許可權](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)中的指示進行。 若要判斷哪個授權適用於組織，請參閱[管理使用者](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)。

>[!IMPORTANT]
>
>在繼續使用企業許可權之前，請先閱讀[注意事項](#caveats)區段。

## 辭彙和定義 {#terms}

本文使用了下列字詞，並且對想要在[!DNL Target] Premium中使用屬性和許可權功能的使用者來說，可能是新字詞。

| 術語 | 定義 |
|---|---|
| 屬性 | 屬性的本質類似於[!DNL Adobe Experience Platform]中的屬性，因為它們使用唯一的程式碼片段來加以區分。 Web屬性是規則程式庫和一個內嵌程式碼，可為一或多個網域和子網域的任何群組。<br><br>將特定名稱/值組新增為引數，再搭配任何呼叫（Target呼叫、API呼叫等）至[!DNL Target]，即可啟用屬性。 屬性屬於特定管道 (Web、行動電話、電子郵件或 API/其他)。 |
| 工作區 (產品設定檔) | 工作區可讓組織將特定一組使用者指派至特定一組屬性。 工作區有許多地方皆與 [!DNL Adobe Analytics] 中的報表套裝相似。 工作區在[!DNL Adobe Admin Console for Enterprise]中稱為&#x200B;**[!UICONTROL 產品設定檔]**。<br><br>使用者可以屬於多個工作區，甚至可以在每個工作區中有不同的角色。 使用者可在工作區之間移動，以擁有不同的[!DNL Adobe Target]檢視，這類似於[!DNL Analytics]使用者在報表套裝之間移動，以擁有不同的[!DNL Analytics]檢視。 工作區可包含完全不同的對象、代碼選件和活動。<br><br>在移轉至新的企業許可權模型之前建立的所有對象和活動，都會分組到「預設Workspace」中。 所有透過[!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services]和[!DNL Adobe Target Classic]建立的活動也是「預設Workspace」的一部分。 |
| 預設工作區 | 在組織移轉至新的企業許可權模型期間，[!DNL Admin Console]內的所有現有工作區（產品設定檔）都會合併到稱為「預設Workspace」的單一工作區中。 所有使用者角色和對所有[!DNL Target]功能的存取權都會維持與移轉前相同。 |
| 使用者群組 | 您可以建立使用者群組（例如開發人員、分析人員、行銷人員及主管），接著可以在多個Adobe產品和工作區之間指派許可權。 指派新團隊成員跨不同Adobe產品的所有適當許可權，就像將團隊成員新增至特定使用者群組一樣簡單。 |
| 角色和許可權 | 角色和許可權會決定使用者在[!DNL Target]實作中建立和管理活動所需的存取層級。 下表說明這些角色。 |
| 頻道 | 頻道是指傳遞[!DNL Target]活動的內容型別：網頁、行動應用程式、電子郵件訊息等。 會在目前選取的工作區中建立活動，且第一個對話方塊會提供頻道選擇選項，以為活動選擇所需的頻道：網頁、行動應用程式、電子郵件或其他/API。 |

>[!IMPORTANT]
>
>請勿刪除預設工作區。

在[!DNL Target]中，角色包含下列專案：

| 角色 | 說明 |
|---|---|
| **[!UICONTROL 核准者]** | 可以建立、編輯和啟動或停止活動。 |
| **[!UICONTROL 編輯器]** | 可以在活動上線之前建立和編輯活動，但無法核准活動的啟動。 |
| **[!UICONTROL 觀察者]** | 可以檢視活動，但無法建立或編輯活動。 |
| **[!UICONTROL 發行者]** | 類似&#x200B;**[!UICONTROL 觀察者]**&#x200B;角色（可以檢視活動，但不能建立或編輯活動）。 但是，**[!UICONTROL 發佈者]**&#x200B;角色具有啟用活動的額外許可權。 |

## 許可權總覽 {#permissions-overview}

下列資訊說明先前在[!DNL Target]中強制執行許可權的方式，以及如何透過&#x200B;**[!UICONTROL 屬性]**&#x200B;和&#x200B;**[!UICONTROL 許可權]**&#x200B;功能強制執行許可權。

[!DNL Target] **[!UICONTROL 許可權]**&#x200B;模型有下列許可權角色：觀察者、編輯者和核准者。 本文插圖中未顯示觀察者角色。

![許可權_1影像](assets/permissions_1.png)

如[辭彙與定義](#terms)所述，每個角色都有不同等級的許可權。

### 先前 {#permissions-previous}

每個使用者的角色已套用至帳戶中包含[!DNL Target]標籤的每個頁面、屬性或網站，如下所示：

![許可權_2影像](assets/permissions_2.png)

### 現在 {#permissions-now}

新的&#x200B;**[!UICONTROL 許可權]**&#x200B;功能允許建立不同的專案（在[!DNL Adobe Admin Console for Enterprise]中稱為「產品設定檔」）。 專案允許將不同的許可權指派給單一使用者，支配該使用者對每個專案的存取許可權。 這些獨特的專案可與 [!DNL Adobe Analytics] 中報表套裝的運作方式比較。 每個專案可以有特定的使用者具有適用一組屬性的特定角色。 結果，客戶可以根據區域、環境（開發/舞台/prod）、頻道或其他自訂條件，限制其使用者的檢視、編輯和核准存取權，如下所示：

![許可權影像](assets/permissions.png)

例如，特定使用者可能會有美國網站的「核准」存取權，但只有歐洲行動應用程式的「檢視」存取權。 該相同使用者可能沒有 APAC 區域中 Web 和行動屬性上提供的活動的任何存取權 (甚至是檢視)。

新[!DNL Target] **[!UICONTROL 許可權]**&#x200B;模型具有相同的三個許可權角色（觀察者、編輯者和核准者）。 不過，個別頁面、屬性或網站可以個別指派使用者的許可權角色，如下所示：

![許可權_3影像](assets/permissions_3.png)

在此範例中，Jan 具有美國首頁和美國網站的核准者權限，以及法國網站的觀察者權限。

此外，Jan在[!DNL Target]中看不到她沒有許可權檢視的頁面、屬性或網站，如下所示：

![許可權_4影像](assets/permissions_4.png)

在此範例中，Jan 看不到產品頁面、俄羅斯網站和求職網站。

## 使用案例情境 {#use-cases}

下列使用案例可能有助於瞭解屬性、專案、角色和許可權如何能協助您使用[!DNL Target]達成行銷目標：

### 多國組織

多國組織可能會有一個工作區用於歐洲網頁、屬性或網站，以及另一個工作區用於美國網頁、屬性或網站。 重組後，使用上圖中的角色，工作區和許可權的設定可能類似於以下內容：

* **Jan：** Jan是組織的美國網頁、屬性和網站的Center of Excellence的最佳化領導者。 她很可能在[!DNL Adobe Experience Cloud]中擁有系統管理員許可權。

  在她的角色中，她具有美國首頁和美國網站的核准者權限。 透過核准者許可權，她可以建立、編輯、啟動或停止活動。

  Jan也會諮詢法國的最佳化團隊，因此擁有法國網站的觀察者許可權，因此能以唯讀方式存取活動。 Jan 可以檢視活動，但無法建立或編輯活動。

  因為 Jan 沒有需要她看到產品頁面、俄羅斯網站或求職網站的角色，她看不到這些網站的活動。

* **Ernie:** Ernie 是組織的行銷經理，負責在美國的行銷。

  因為Ernie是組織的新人，並且對[!DNL Target]沒有經驗，他具有美國首頁、美國網站和產品頁面的編輯者許可權。 擁有編輯器許可權，Ernie可以在活動上線之前建立和編輯活動。 他無法核准活動的啟動。 具有核准許可權的使用者（例如Jan）必須先核准活動，才能將其投入生產。

  因為 Ernie 沒有需要他看到俄羅斯網站、法國網站或求職網站的角色，他看不到這些網站的活動。

* **Diana：** Diana現在是組織的分析師，並且已獲得美國首頁、美國網站、產品頁面、俄羅斯網站和法國網站的觀察者許可權，該許可權提供她對活動的唯讀存取。 Diana 可以檢視活動，但無法建立或編輯活動。

  因為Diana沒有角色需要她看見Careers網站，她無法看到該網站的活動。

### 多品牌組織

多品牌組織可能針對每個品牌的網頁、屬性或網站擁有不同的工作區。 重組後，使用上圖中的角色，專案和許可權的設定可能類似於以下內容：

* **Jan：** Jan是在醫院產品和消費者產品領域運作的醫療保健組織的Center of Excellence的最佳化領導者。 她很可能在[!DNL Adobe Experience Cloud]中擁有系統管理員許可權。

  在她的角色中，她具有醫院網站的核准者權限。 透過核准者許可權，她可以建立、編輯、啟動或停止活動。

  Jan也會諮詢消費者產品領域的最佳化團隊，因此具有該網站的觀察者許可權，可讓她以唯讀方式存取活動。 Jan 可以檢視活動，但無法建立或編輯活動。

* **Ernie:** Ernie 是組織的行銷經理，負責消費者產品空間的行銷。

  因為Ernie是組織的新人，並且對[!DNL Target]沒有經驗，他具有消費者網站的編輯者許可權。 擁有編輯器許可權，Ernie可以在活動上線之前建立和編輯活動。 他無法核准活動的啟動。 擁有消費者網站核准許可權（但在此案例中不是Jan）的使用者，必須先核准活動，才能將其投入生產。

  因為 Ernie 沒有需要他看到醫院網站的角色，他看不到該網站的活動。

* **Diana：** Diana現在是組織的分析師，並且已獲授與醫院網站和消費者網站的觀察者許可權，該許可權提供她對活動的唯讀存取。 Diana 可以檢視活動，但無法建立或編輯活動。

## 屬性和許可權的[!DNL Target] UI接觸點 {#touch-points}

您可以在[!DNL Target] UI的多個位置看到新的許可權功能：

* **工作區 (產品設定檔) 下拉式清單:**「工作區」下拉式清單顯示在&#x200B;**[!UICONTROL 「活動」]**、**[!UICONTROL 「對象」]**&#x200B;和&#x200B;**[!UICONTROL 「選件」]**&#x200B;頁面的頂部。 Select所需的工作區，可篩選清單以僅顯示該工作區中的專案。
* **活動建立：**&#x200B;已在目前選取的工作區中建立活動。 第一個對話方塊提供頻道選擇選項，用於為活動選擇所需的頻道：網頁、行動應用程式、電子郵件或其他/API。
* **對象建立：**&#x200B;對象已在目前選取的工作區中建立。
* **對象清單：**&#x200B;可以使用&#x200B;**[!UICONTROL 對象]**&#x200B;頁面上的&#x200B;**[!UICONTROL 更多動作]** > [!DNL Move]選項，在工作區之間移動對象。
* **優惠方案建立：**&#x200B;已在目前選取的工作區中建立優惠方案。
* **屬性頁面（管理>屬性）：**&#x200B;使用&#x200B;**[!UICONTROL 搜尋]**&#x200B;方塊來搜尋&#x200B;**[!UICONTROL 屬性]**&#x200B;清單。

## 注意事項 {#caveats}

在[!DNL Target] Premium中使用或設定屬性和許可權時，請考慮下列事項。

**工作區**

* **重要:** 請勿刪除具有活動的工作區。 如果刪除具有活動的工作區，請洽詢Client Care以復原這些活動。
* 使用者無法將資源從一個工作區 (產品設定檔) 移動至另一個。 不過支援複製。
* 使用「所有我的工作區」檢視時:

  * 使用者擁有適當角色和存取許可權的所有工作區皆可看見活動、對象和選件。
  * 選取「**[!UICONTROL 我的所有工作區]**」檢視會將欄新增至「活動」、「對象」和「選件」頁面。 此欄列示專案的工作區以及與該專案相關聯的使用者許可權（觀察者、編輯者或核准者）。
  * 在「我的所有工作區」檢視中建立活動、對象或選件時，必須選取要建立專案的工作區。 只能選取使用者擁有「編輯者」或「核准者」許可權的工作區。
  * 在「我的所有工作區」檢視中複製活動、對象或選件時，必須選取要複製專案的工作區。 只能選取使用者擁有「編輯者」或「核准者」許可權的工作區。

**系統管理設定**

* 下列&#x200B;**[!UICONTROL 管理]**&#x200B;頁面上的任何設定可由任何工作區的任何&#x200B;**[!UICONTROL 核准者]**&#x200B;控制： **[!UICONTROL 視覺化體驗撰寫器]**、**[!UICONTROL 報告]**、**[!UICONTROL Scene7設定]**、**[!UICONTROL 實作]**、**[!UICONTROL 屬性]**、**[!UICONTROL 主機]**、**[!UICONTROL 環境]**、**[!UICONTROL 回應權杖]**&#x200B;和&#x200B;**[!UICONTROL 使用者]**。

**企業許可權模型中的資源**

* 在[!DNL Target Standard]或[!DNL Target Premium]內建立的活動、對象和代碼選件，可在客戶啟用許可權後使用。 客戶必須有權使用[!DNL Target Premium]。
* 屬性可以新增到預設Workspace中的現有活動。 不過，此方法可能會有所變更。
* 只有在[!DNL Target Premium]內啟用企業許可權之後建立的新資源（例如活動、代碼選件和對象）才可由許可權限制。
* 外部資源僅可供預設工作區中的使用者使用。 預設Workspace中的使用者角色適用於全域（所有[!DNL Target]請求和所有[!DNL Target]資源）。

**企業許可權模型以外的資源**

* 影像選件。 儲存在`https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library`下的Assets目前無法透過企業許可權模型控制。
* 所有Recommendations資源，包括條件資料庫、設計資料庫、目錄和Recommendations設定。
* 在啟用企業許可權之前於[!DNL Target Premium]內建立的現有資源（例如活動、代碼選件和對象）可供複製，但無法移至其他工作區。
* 使用下列解決方案或方法建立的活動、對象、代碼選件、影像選件或任何其他資源，無法透過企業許可權模型控制，但屬於預設Workspace的一部分： [!DNL Target Classic]、[!DNL Adobe Experience Manager] (AEM)、[!DNL Adobe Mobile Services]和透過API建立的資源。 透過API建立的資源包括活動、對象、代碼選件和影像選件。
* Adobe Developer API呼叫不支援「企業使用者許可權」功能。

**點選追蹤和重新導向**

* 當目的地連結或目的地頁面屬於包含在活動中的屬性時，`clickTracking`和重新導向會運作。 此外，使用`targetPageParams()`函式時，`clickTracking`可能無法運作。 建議使用`targetPageParamsAll()`函式。
* [!DNL Target]目前需要在發生追蹤所在的任何頁面上具有`at_property`權杖。 如果Token (1)不存在，(2)未在活動設定（VEC內）時偵測到，或(3)未透過`targetPageParamsAll()`函式傳遞至`clickTracking` [!DNL Target]呼叫，則量度不會遞增，並會顯示為「0」。
* 這同樣適用於使用重新導向的活動。 目的地頁面必須具有 `at_property` Token，並且需在 VEC 內設定時辨識。
* 在未來的版本中，[!DNL Target]將處理不存在`at_property`權杖的頁面或存在不同`at_property`權杖的頁面。

**已知問題**

* 從&#x200B;**[!UICONTROL 「對象」]**&#x200B;頁面檢視對象時，頁面載入的速度會低於預期。 以任何方式與搜尋列互動，都會讓對象顯示得更快。 此問題已知，並將在即將推出的更新中修正。 這不會影響在活動建立工作流程期間選取對象。

## 常見問題集 {#faqs}

+++ 如果使用者擁有多個角色和許可權，會發生什麼情況？{#multiple-roles}

如果使用者擁有多個角色和許可權，則會套用具有更高許可權的角色。 例如，如果使用者具有&#x200B;**[!UICONTROL 觀察者]**&#x200B;和&#x200B;**[!UICONTROL 核准者]**&#x200B;角色，則會套用&#x200B;**[!UICONTROL 核准者]**&#x200B;角色。

+++

+++ 我可以將活動從一個工作區移動至另一個工作區嗎?

活動不能從一個工作區移動至另一個工作區。 不過，活動可以複製到任何工作區，但報表資料不會延續。 如需詳細資訊，請參閱[使用工作區時複製/編輯活動](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6)。

移轉之前建立的活動會繼續在「預設工作區」中以相同方式執行，除非它們是經過編輯和指派的屬性。 特定工作區下的活動會遵循指派給該工作區的屬性，因此，行為可能會與移轉前不同。

+++

+++ 我可以將對象從一個工作區移動至另一個工作區嗎？{#move-audience}

可以，在&#x200B;**[!UICONTROL 對象]**&#x200B;頁面上使用&#x200B;**[!UICONTROL 更多動作]**&#x200B;選項，可在工作區之間移動對象。

1. 按一下&#x200B;**[!UICONTROL 更多動作]**&#x200B;按鈕（三個點），然後按一下&#x200B;**[!UICONTROL 移動]**。

   ![更多動作>移動](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. 從&#x200B;**[!UICONTROL Workspace]**&#x200B;下拉式清單中Select所需的工作區，然後按一下&#x200B;**[!UICONTROL 移動]**。

   ![要移至新工作區的Select所需對象](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>使用者必須擁有適當的許可權才能編輯對象。 此外，對象不得用於其他活動。 如果對象用於其他活動，但仍需要移動到另一個工作區，請從使用該對象的其他活動中將其移除。

+++

+++ 即使在已指派屬性的情況下，為何仍出現錯誤訊息，指出沒有任何與此活動相關聯的屬性?

如果[!DNL Target]是使用[!DNL Adobe Experience Platform]中的標籤實作，而錯誤訊息指出沒有與活動相關聯的屬性，請使用`targetPageParams`函式傳遞`at_property`引數。

+++

+++ 如果重新導向的頁面和活動URL屬於不同屬性，是否會記錄點選追蹤轉換？

如果頁面和活動URL屬於不同屬性，系統則不會在該頁面上記錄點選追蹤。

假設有下列情況:

* Page1 屬於 Property1。
* Page2 屬於 Property2。
* 在活動中，Page1 會重新導向到 Page2，這包含點擊追蹤。

當訪客在瀏覽器中開啟Page1時，訪客會被重新導向至Page2。 由於Page2不符合傳送活動的資格，因此其[!DNL Target]呼叫在其回應中不會包含點選追蹤。

如果重新導向頁面和活動 URL 屬於相同的屬性，點擊追蹤會如運期般運作。 如需詳細資訊，請參閱[點擊追蹤](/help/main/c-activities/r-success-metrics/click-tracking.md)。

+++

## 培訓影片 {#training-videos}

以下影片含有本文章探討之概念的詳細資訊。

+++ 企業許可權訓練影片

學習目標:

* [!DNL Adobe Target]個使用者可以擁有的三個角色層級
* 屬性和工作區的概念，以及這些邊界和群組如何運作以允許控制使用者的存取層級
* 組織應考慮的不同屬性範例

>[!VIDEO](https://video.tv.adobe.com/v/19042/)

+++

+++ 營業時間：Target Premium工作區

這支影片記錄了「辦公時間」，「辦公時間」是一項由 Adobe 客戶服務團隊主導的計劃。 內容涵蓋下列主題：

* 建立工作區 (產品設定檔)
* 選擇屬性。
* 新增使用者
* 更新實施

[!DNL Target] **[!UICONTROL 管理]**&#x200B;功能表UI （先前稱為&#x200B;**[!UICONTROL 安裝程式]**）已經過重新設計，可提供改良的效能、縮短發布新功能所需的維護時間，並改善整個產品的使用者體驗。 以下影片中的資訊正確，但選項的位置可能略有不同。

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}

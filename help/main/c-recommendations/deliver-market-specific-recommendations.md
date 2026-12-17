---
keywords: Recommendations；市場；multi-market；區域；區域；環境；集合；專案屬性；設定檔屬性；備份
description: 瞭解如何在Adobe Target Recommendations中顯示符合其市場的訪客建議。
title: 提供市場特定建議
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
hide: hide-from-toc
feature: Recommendations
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 9278d86974eaa7ae441b4a2f8da62d22f93f1e39
workflow-type: tm+mt
source-wordcount: '2425'
ht-degree: 0%
---
# 提供市場特定建議

在數個國家或地區銷售的企業通常需要每個市場檢視其自己的產品，依該市場中的購物者實際檢視和購買的專案排名。 若沒有額外的設定，[!DNL Adobe Target Recommendations]會為整個目錄建置一個候選集區，讓訪客可以收到不在本機銷售的產品，或是本機目錄很小時的空位置。

您可以使用[!DNL Recommendations]的現有功能解決此問題。 此頁面可協助您決定適合目錄和網站的方法，然後說明如何設定，以及如何使用少量資料處理市場。

## 開始之前

* 您的帳戶包含[!DNL Target Premium]，提供&#x200B;**[!UICONTROL Recommendations]**&#x200B;活動。
* 您的實作可分辨訪客在哪個市場購物。 以訪客選取的店面或運送區域為依據，而非實際地點。
* 目錄、請求引數、設定檔屬性和活動設定會使用相同的市值。 此頁面上的範例使用`UK`和`FR`，而且屬性名稱是說明性的。

如需一般實作需求，請參閱[計畫和實作Recommendations](/help/main/c-recommendations/plan-implement.md)。

## 決定要使用的方法

特定市場的體驗可回答兩個不同的問題：

* 資格會決定訪客可接收哪些產品。

* 排名會決定哪些產品會先出現，以及哪個行為會驅動該訂單。

以下每個方法都可回答一個或兩個問題。

| 如果您的情況是…… | 使用 | 由它控制 |
|---|---|---|
| 產品具有為其市場命名的屬性，而您想要該市場中的熱門產品 | [依專案屬性的人氣](#item-attribute) | 產品群組內的排名 |
| 每個市場都有自己的網域，例如`example.co.uk`和`example.fr` | [不同的環境](#environments) | 資格和排名，因為每個環境都會計算自己的結果 |
| 在指定的市場只銷售某些產品，您可以鎖定該市場的訪客 | [具有對象的集合](#collections) | 僅限資格 |
| 無論產品來自何處，您想要受到市場購物者歡迎的產品 | [個人檔案屬性的熱門度](#profile-attribute) | 依購物者市場排名 |

這兩種熱門方法因所屬群組而異。 假設一種產品在英國和法國都銷售，而法國消費者購買它的頻率要高得多。 **[!UICONTROL 依專案屬性的熱門程度]**&#x200B;會詢問英國產品群組中哪些產品整體上受到熱門程度，而法國人的行為仍會計入。 **[!UICONTROL 依設定檔屬性的熱門度]**&#x200B;會詢問哪些產品在英國購物者中受歡迎，因此只有英國行為會計入。 集合永遠不會變更排名。 它只會移除市場看不到的產品。

您可以合併方法。 例如，使用&#x200B;**[!UICONTROL 個人資料屬性的人氣指數]**&#x200B;來排名，並使用系列來取得資格，讓購物者看到其市場的人氣產品以及可用的產品。

以屬性為基礎的方法僅適用於&#x200B;**[!UICONTROL 檢視次數最多]**&#x200B;和&#x200B;**[!UICONTROL 最暢銷商品]**&#x200B;的條件。 他們不會讓其他演演算法瞭解市場。

## 選項1：依專案屬性使用人氣 {#item-attribute}

當每個產品都攜帶屬性來命名其市場或地區時，且您想要訪客市場上檢視次數最多或最暢銷的產品時，請選擇此方法。

此方法使用：

代表專案市場的型錄專案屬性。
代表訪客選定市場的訪客設定檔屬性。

1. 在型錄專案上填入市場屬性。

1. 使用與目錄相同的值，以市場填入訪客設定檔屬性。

1. 存取&#x200B;**[!UICONTROL Recommendations]** > **[!UICONTROL 條件]**&#x200B;功能表並選取&#x200B;**[!UICONTROL 建立條件]**。

   ![](assets/uc-reco-3.png)

1. 選擇&#x200B;**[!UICONTROL 以人氣為基礎的]**&#x200B;作為您的&#x200B;**[!UICONTROL 演演算法型別]**。

1. 從&#x200B;**[!UICONTROL 演演算法]**&#x200B;下拉式清單中，選取&#x200B;**[!UICONTROL 依專案屬性檢視次數最多]**&#x200B;或&#x200B;**[!UICONTROL 依專案屬性最暢銷商品]**。

   ![](assets/uc-reco-4.png)

1. Select市場&#x200B;**[!UICONTROL 專案屬性]**&#x200B;和相符的&#x200B;**[!UICONTROL 設定檔屬性]**，然後完成其餘的設定。

   請參閱[建立條件](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md)。

1. 在活動中使用條件，並測試具有不同市值的訪客。

例如，市場屬性為`UK`的專案會針對訪客設定檔值`UK`進行評估。 驗證產生的建議，而非僅依賴屬性名稱。

請記住以下重點：

* 此設定僅適用於上面列出的以人氣為基礎的條件。 其他演演算法會維持全球範圍。

* 這兩個屬性扮演不同的部分：專案屬性會標籤產品，而設定檔屬性會提供標籤必須符合的值。

* 分組會依循產品的市場，而非檢視或購買產品的購物者的市場。 若要依市場中的購物者行為排名，請改用設定檔屬性[&#128279;](#profile-attribute)的人氣。

* 向您的實作團隊確認如何儲存和比對屬於數個市場的產品。

* 測試具有遺失或意外市值的訪客和專案，並決定他們應收到的內容。

* 排名會涵蓋您設定的回顧期間，而資料來源會決定其重新整理的頻率。 因此，新行為需要一些時間來變更清單。

如需此條件型別的詳細資訊，請參閱[讓建議以建議金鑰為依據](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)。

## 選項2：使用不同的環境 {#environments}

[環境](/help/main/administrating-target/environments.md)是您[!DNL Target]帳戶中的已命名主機群組。 這不是獨立的帳戶，也不會複製您的活動或對象。 每個演演算法會針對每個環境分別計算其建議，這會使其成為最強的分隔形式。 此外也加入最完整的維護作業，因為每個市場都需要各別的主機對應、目錄更新和驗證作業。

當市場共用主機，且僅因URL路徑或訪客選擇不同時，此方法就不適用。

若要設定：

1. 將每個市場主機對應至環境，包括開發和預備主機。

1. 存取&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 環境]**&#x200B;功能表並選取&#x200B;**[!UICONTROL 新增環境]**。

   針對客戶對向主機，選取&#x200B;**[!UICONTROL 作用中的活動]**&#x200B;作為&#x200B;**[!UICONTROL 活動模式]**。

   ![](assets/uc-reco-1.png)

1. 然後，在&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 主機]**&#x200B;下指派主機。 請參閱[主機](/help/main/administrating-target/hosts.md)。

1. 決定專案要如何抵達每個環境。 新專案可在所有主機群組使用，除非您在建立或更新時指定環境ID，以便與您的實作團隊合作設定市場專屬的內嵌。

1. 存取&#x200B;**[!UICONTROL Recommendations]** > **[!UICONTROL 目錄搜尋]**，選取一個環境，並確認它包含預期的專案。 請參閱[目錄搜尋](/help/main/c-recommendations/c-products/catalog-search.md)。

   ![](assets/uc-reco-2.png)

1. 為每個市場設定條件、系列和活動目標定位。 環境中的成員資格不會取代活動資格規則。

1. 向每個市場的實際主機請求建議，並確認請求已解析至預期環境。

請記住以下重點：

* 主機指派不是專案指派。 現有專案會保留在原處，而且不會因為您指派的主機而成為環境的專屬專案。

* 預設主機群組只設定&#x200B;**[!UICONTROL 目錄搜尋]**&#x200B;預覽的環境。 傳送請求仍會使用傳送該請求之主機的環境，因此預覽不會確認訪客收到的內容。

* 將現有主機移至其他主機群組會強制重建建議與產品資料庫。 在進行變更前，請與您的實作團隊一同排程變更。

* 如果您的網站在傳送API呼叫中選取的環境是ID，而非主機，請自行驗證路由。

如需目錄和預覽行為，請參閱[設定Recommendations的設定](https://experienceleague.adobe.com/zh-hant/docs/target-dev/developer/recommendations#configure-recommendations-settings)。

## 選項3：搭配對象使用集合 {#collections}

當目錄已能識別每個產品的市場，而且您可以識別每個市場的訪客時，請選擇此方法。 對象會選取收到體驗的人。 [集合](/help/main/c-recommendations/c-products/collections.md)會選取符合資格的產品。

1. 識別將產品標示為可在市場上使用的目錄屬性，並根據真正的目錄專案檢查規則。

1. 存取&#x200B;**[!UICONTROL 建議]** > **[!UICONTROL 集合]**&#x200B;功能表，然後按一下&#x200B;**[!UICONTROL 建立集合]**。

1. 然後，建立其條件選取市場產品的集合。

1. 在正確的環境中預覽它，並確認沒有來自其他市場的產品。

1. 在&#x200B;**[!UICONTROL Recommendations]**&#x200B;活動中，將對象設定為市場的訪客，並在活動選項中選取集合。 請參閱[建立建議活動](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md)。

1. 新增可用性規則所需的包含規則和備份設定。

1. 使用屬於對象和不屬於對象的訪客進行測試。

請記住以下重點：

* 集合會作用於條件傳回的專案。 排名本身會維持全球性，因此某個系列可以隱藏產品以避免其他市場進入，但無法讓排名僅反映當地行為。

* 篩選可能會留下比設計需求更少的專案。 規劃該案例的備份和預設內容行為。

* **[!UICONTROL 最近檢視的專案]**&#x200B;索引鍵也會遵循您選取的集合，因此會套用相同的市場集合。 在您的測試中包含此金鑰。

* 每當集合的條件執行時，集合就會重新整理，因此變更可用性的產品會保持可見或隱藏，直到下次執行為止。 比較您的市場可用性變更頻率與延遲情形。

* 每當目錄或市場涵蓋範圍變更時，請檢閱收集規則。 若產品在多個市場銷售，在依賴預期單一值的規則之前，請先檢查屬性如何儲存多個值。

## 選項4：依設定檔屬性使用人氣 {#profile-attribute}

當您想要依訪客特性分組的人氣清單（例如訪客購物所在的市場）時，請選擇此方法。

依賴設定檔屬性檢視次數最多的&#x200B;**[!UICONTROL 個]**&#x200B;和設定檔屬性最暢銷的&#x200B;**[!UICONTROL 個]**&#x200B;條件。 [!DNL Target]會針對設定檔屬性的每個值個別為產品排名。 在傳送時，它會傳回符合為訪客儲存之值的清單。

1. 建立並啟用擷取市場的設定檔指令碼。 指令碼名稱必須以`recsAttribute`開頭，例如`recsAttributeRegion`，而[!DNL Target]會將結果儲存為`user.recsAttributeRegion`。 值可能來自請求引數、Cookie或指令碼可讀取的任何其他來源。 傳回一致的值。

1. 如果值來自請求引數，請調整[設定檔屬性演演算法](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md#profile-attribute-algorithms)中的指令碼範例。

1. 存取&#x200B;**[!UICONTROL Recommendations]** > **[!UICONTROL 條件]**&#x200B;功能表並選取&#x200B;**[!UICONTROL 建立條件]**。

   ![](assets/uc-reco-3.png)

1. 選擇&#x200B;**[!UICONTROL 以人氣為基礎的]**&#x200B;作為您的&#x200B;**[!UICONTROL 演演算法型別]**。

1. 從&#x200B;**[!UICONTROL 演演算法]**&#x200B;下拉式清單中，選取&#x200B;**[!UICONTROL 依設定檔屬性檢視次數最多]**&#x200B;或&#x200B;**[!UICONTROL 依設定檔屬性最暢銷商品]**。

   ![](assets/uc-reco-4.png)

1. 從清單中Select屬性。 其標籤未顯示`recsAttribute`首碼。

1. 設定資料來源和回顧期間、新增產品資格的集合或包含規則，以及設定備份行為。

1. 測試每個受支援市值、切換市場的訪客以及沒有市值的訪客。

請記住以下重點：

* 反映市場購物者的清單無法證明每件產品都在該處銷售，因此請將其與適用性規則（例如系列）配對。

* 條件只接受設定檔指令碼在`recsAttribute`命名規則下提供的屬性。 您必須先建立指令碼，才能使用現有的設定檔屬性（包括來自Adobe Experience Platform的設定檔屬性）。

* 在重新命名或複製生產設定檔指令碼之前，請檢查哪些活動和儲存的設定檔資料與其相依。

* 只有很少流量或很少相關行為的市場傳回的專案可能會少於設計需求。 設定遞補行為並進行測試，而不是從一開始就預期完整清單。

## 處理適用性規則中缺少的市場值

如果您使用動態包含規則來強制實施市場可用性，請明確設定空白值的行為。 **[!UICONTROL 設定檔屬性比對]**&#x200B;與&#x200B;**[!UICONTROL 引數比對]**&#x200B;預設為&#x200B;**[!UICONTROL 當比對值為空時，忽略此篩選規則]**。

若為必要的市場限制，請選擇刻意的替代方案，例如&#x200B;**[!UICONTROL 不要顯示此條件的任何結果]**&#x200B;或&#x200B;**[!UICONTROL 使用代表已核准遞補市場的靜態值]**。 同時測試備份與預設內容行為。 缺少市值不得以無訊息方式移除資格限制。

請參閱[使用動態和靜態包含規則](/help/main/c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)。

## 設定稀疏市場的遞補行為

市場可能只有很少的合格內容或行為資料來填滿設計。 決定訪客在這種情況下應該看到的內容。

### 備份建議

內建的備份功能會使用整個網站中檢視次數最多的產品。 因此，備用建議不會像主要演演算法那樣依市場分組。

若要讓備份符合市場需求，請套用下列作法：

* 使用受支援的市場集合。 備用Recommendations會使用為活動選取的集合。
* Select **[!UICONTROL 當包含規則強制執行市場資格時，套用包含規則以備份建議]**。
* 保留相關的全域排除專案。
* 測試哪些產品實際會顯示為各市場的備份。 備份不得僅為了填滿更多位置而放鬆必要的市場限制。

如果適用性規則遺漏的備份專案太少，設計仍可能會不足或回覆為預設內容。 備份內容無法保證完整的結果集。

### 部分呈現和預設內容

下表顯示&#x200B;**[!UICONTROL 部分設計呈現]**&#x200B;和&#x200B;**[!UICONTROL 顯示備份內容]**&#x200B;選項的每種組合的結果。

| [!UICONTROL 部分設計呈現] | [!UICONTROL 顯示備份內容] | 結果 |
|---|---|---|
| 已停用 | 已停用 | 如果主要建議無法填滿設計，則會改為顯示預設內容。 |
| 已啟用 | 已停用 | 設計會以可用的建議呈現，且可包含空格。 |
| 已啟用 | 已啟用 | 備份會儘可能填滿剩餘的插槽。 如果包含規則留下的備份太少，則設計會呈現部分內容。 如果沒有主要建議，且包含規則保留零備份，則會顯示預設內容。 |
| 已停用 | 已啟用 | 備份會儘可能填滿剩餘的插槽。 如果包含規則留出的備份太少而無法填滿設計，則會改為顯示預設內容。 |

選擇容許部分結果的設計，或提供預設的市場內容。 請參閱[建立條件](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#content)和[使用備份建議](/help/main/c-recommendations/c-algorithms/backup-recs.md)。

## 啟動前測試

測試完整體驗，而不僅僅是對象或目錄規則。

請確認每個市場的下列專案：

* 訪客會收到預期的體驗，且只會收到符合資格的產品。
* 變更市場的訪客會收到新市場的結果。
* 具有缺少或無法辨識之市場的訪客會收到預期的遞補內容，而且沒有來自錯誤市場的產品。
* 屬於數個市場的產品會如預期般符合。
* 具有少量資料或小型目錄的市場，其運作方式會依備份、部分轉譯和預設內容的設定而定。
* 主要條件傳回的專案太少時，備份仍符合市場資格。
* 產品可用性變更會符合您所需的排程建議。
* 對於環境，請求的主機群組和選擇預覽的環境都是正確的。

如果結果集是空的或小於預期，請檢閱請求或設定檔中的市值、目錄屬性、選取的環境、集合成員資格、包含規則、行為資料和備份設定。 如果這些方法都不適合您的情況，請聯絡您的Adobe客戶團隊或實作團隊。

---
keywords: faq;常見問題集;analytics for target;a4T;報表;檢視報表;計數方法;曝光次數;訪客;造訪;預設量度;活動轉換;未指定
description: 尋找使用Analytics for [!DNL Target] (A4T)時經常詢問關於檢視報表問題的回答。 A4T可為[!DNL Target]個活動啟用Analytics報告。
title: 檢視報表 - A4T 常見問答集
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: a02eeb34-3975-424b-a046-e51f10ae1823
TQID: 'https://experienceleague.adobe.com/H1hpX9csogL5grp85Zn1HZleM9GF85W5LU-y-k9MSyc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '2641'
ht-degree: 14%
---
# 檢視報表 - A4T 常見問答集 {#a4t-faq-viewing-reports}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解使用[!DNL Analytics]做為[!DNL Target] (A4T)的報告來源時，關於檢視報告的常見問題解答，包括[!DNL Analysis Workspace]、計數和歸因、持續性和[!UICONTROL 自動鎖定目標]活動。

>[!ENDSHADEBOX]

此頁面回答有關使用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源時檢視報告的常見問題。

## Analysis Workspace和區段

+++ 在Analysis Workspace中檢視Target活動資料

[!DNL Analysis Workspace]可用來分析[!DNL Target]個活動和體驗。 [Analytics for Target面板](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=zh-Hant&?lang=zh-Hant)最多會顯示三個成功量度的提升度和可信度。 表格和視覺效果可用來進一步分析資料。

如需詳細資訊和範例，請開啟[!UICONTROL Adobe Experience League]提供的[Analytics &amp; Target： Analysis最佳實務教學課程](https://express.adobe.com/page/Lo3Spm4oBOvwF/)。

+++

+++ 在Analysis Workspace中套用區段

區段最常用於面板頂端的區段放置區。 區段會套用至面板中的所有表格和視覺效果。 這項技術對於檢視測試如何影響一部分人最有用（例如，如何對英國人進行測試）。

區段也可以直接在自由表格中分層。 若要保留A4T面板中的提升度和可信度計算，區段必須覆蓋整個表格。 目前面板中不支援欄級區段。

+++

+++ Analysis Workspace中使用的Attribution IQ模型

在[!DNL Analysis Workspace]中使用[!DNL Target]活動曝光次數和轉換時，「同一次接觸」Attribution IQ模型是套用至量度的預設模型，以確保計數準確。 此模型在99%的情況下都運作良好。 不過，您可以在Attribution IQ中覆寫此標準歸因。

+++

+++ 將點選區段套用至Target活動時，會傳回不相關的體驗

傳送至 [!DNL Target] 的 [!DNL Analytics] 變數有 90 天的預設期限。 如有需要，客戶服務可調整此有效期。 當訪客在此有效期限內瀏覽網站時，他們屬於許多[!DNL Target]活動的一部分，這些活動全都收集在維度中。

將區段套用至要存在於點選中的活動時，會傳回屬於該活動的所有體驗，以及&#x200B;*加*&#x200B;保留在該點選上的任何其他體驗。

+++

+++ 在Analysis Workspace中追蹤活動曝光數

套用相同接觸點歸因模型時，活動曝光次數在[!DNL Analysis Workspace]中計算準確。

1. 在[!DNL Target] UI中，按一下&#x200B;**[!UICONTROL 在Analytics中檢視]**。

1. 將&#x200B;**[!UICONTROL 活動曝光次數]**&#x200B;欄新增至[[!DNL Analytics Workspace]](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/home.html?lang=zh-Hant){target=_blank}報表。

1. 在&#x200B;**[!UICONTROL 活動曝光次數]**&#x200B;欄中，按一下&#x200B;**[!UICONTROL 齒輪]**&#x200B;圖示。

1. 按一下&#x200B;**[!UICONTROL 使用非預設歸因模型]**。

1. Select **[!UICONTROL 相同接觸模式]** > **[!UICONTROL 套用]**。

+++

## 計數和歸因

+++ 標準化量度（計數方法）：訪客、造訪或活動曝光數

在A4T報告中標準化量度有數個選項。 此量度（也稱為計數方法）會成為提升度計算的分母。 也會影響在套用可信度計算前彙總資料的方式。

* ***不重複訪客***&#x200B;在使用者首次符合活動資格時增加一次。
* 使用者（不重複訪客）進入活動後，即使後續造訪中未檢視該活動，每個工作階段也會增加&#x200B;***造訪***。
* 每次提供活動內容時，***活動曝光次數***&#x200B;都會增加。 （由[!DNL Target]測量。）

訪客檢視包含活動的頁面時，系統會為該訪客設定包含活動名稱的變數。

考慮以下事項:

* 當使用者符合活動資格，且從[!DNL Target]傳回內容時，會觸發前述量度。 這不一定表示使用者已經看到產品建議。 如果活動體驗位於下半部，且使用者未向下捲動頁面，則[!DNL Target]已提供選件，但使用者並未看到選件。
* **[!UICONTROL 活動曝光次數]** （由[!DNL Target]測量）與&#x200B;**[!UICONTROL 執行個體]** （由[!DNL Analytics]測量）相等，除非相同活動的相同頁面上有多個mbox呼叫。 這會導致系統計算多個活動曝光次數，但僅有單一例項。

如需詳細資訊，請參閱&#x200B;*Adobe Target教學課程*&#x200B;中的[如何在Analysis Workspace中為自動鎖定目標活動設定A4T報告](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=zh-Hant)。

+++

+++ Analysis Workspace中的活動曝光數和活動轉換數高於Reports &amp; Analytics

[!DNL Reports & Analytics]將同一次接觸歸因模型套用至「活動曝光數」和「活動轉換」，但[!DNL Analysis Workspace]會顯示原始量度，由於[!DNL Target]維度的持續存在，這些量度可能會膨脹。

若要在[!DNL Analysis Workspace]中評估正確的&#x200B;**[!UICONTROL 活動曝光次數]**&#x200B;和&#x200B;**[!UICONTROL 活動轉換]**&#x200B;量度，請確定這兩個量度皆已套用&#x200B;**[!UICONTROL 相同接觸]**&#x200B;歸因模型。 若要套用模型，請按一下欄設定齒輪，啟用&#x200B;**[!UICONTROL 非預設歸因模型]**，然後選取&#x200B;**[!UICONTROL 相同接觸]**。 如需歸因的詳細資訊，請參閱&#x200B;*Attribution IQ工具指南*&#x200B;中的[Analytics概觀](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/attribution.html?lang=zh-Hant)。

+++

+++ 在活動設定期間選取Analytics量度時的「活動轉換」含義

如果已選取[!DNL Analytics]量度作為活動的轉換量度，「活動轉換」為空白。

+++

+++ Analytics和A4T中的不同不重複訪客數

執行A/B測試(使用[Welch的t測試](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} （信賴度量度）以選擇測試的獲勝者)時，其中一個假設是有固定的時間範圍。 除非觀察到固定的樣本大小，否則測試在統計上無效。

只有在檢視的期間短於實際測試時，**[!UICONTROL 不重複訪客]**&#x200B;在[!DNL Analytics]和[!DNL Target]中的量度才會不同。 如果尚未達到樣本大小，測試就不那麼可靠。 如需詳細資訊，請參閱[Evan Miller網站](https://www.evanmiller.org/index.html)上的[如何不執行A/B測試](https://www.evanmiller.org/how-not-to-run-an-ab-test.html)。

**[!UICONTROL 不重複訪客]**&#x200B;量度會顯示特定時段內接觸到測試以及造訪過網站的人數。 這些人是測試的一部分，應該被計入。 若要只檢視一週內曝光的人數，請建立具有活動曝光的訪客區段，並將其套用至報表。

[!DNL Target]變數持續存在的時間可以縮短至工作階段。 不過，對於轉換事件不太可能在相同工作階段發生的測試而言，這是有問題的。

+++

+++ 在Analytics中，同一訪客被計入多個體驗

由於下列原因，同一個訪客可在[!DNL Analytics]中的多個體驗中計算：

* [!DNL Target]設定檔已過期，但[!DNL Analytics] Cookie仍然存在。 在此情況下，[!DNL Target]會重新評估使用者，但[!DNL Analytics]會將訪客視為同一個人。
* 如果訪客使用`mbox3rdPartyId`，當匿名訪客與第三方ID設定檔合併時，[!DNL Target]可能會將訪客安排到不同的體驗，以符合第三方ID。 如需詳細資訊，請參閱 [mbox3rdPartyID 的即時輪廓同步](/help/main/c-target/c-visitor-profile/3rd-party-id.md#concept_BF4113593F614987B1D3E359AE1C5732)。
* [!DNL Analytics]可能會以與[!DNL Target]不同的方式追蹤作為相同訪客的不同裝置，以追蹤這些裝置： [!DNL Target]中設定的協力廠商ID與[!DNL Analytics]中設定的不同。

+++

## 未指定的資料和持續性

+++ Analytics報表中的「未指定」

在其他報表中，「未指定」表示資料不符合分類規則，但在A4T中絕不應該發生這種情況。 如果顯示「未指定」，表示分類服務尚未執行。 一般需要24到72小時，活動資料才會出現在報表中。 即使在此之前活動不會顯示在此報表中，但這些活動相關的所有訪客資料皆會擷取並在分類完成時顯示。

分類期過後，從網站收集完資料的大約一小時後，資料就會出現在這些報表中。 報表中的所有量度、區段和值都來自設定活動時選取的報表套裝。

如果已對活動完成分類，且報告中仍顯示「未指定」列，請確定報告未使用非[!DNL Target]量度來顯示資料。 除非報表使用[!DNL Target]特定量度，否則該「未指定」列包含與[!DNL Target]無關之呼叫的事件。 該列不包含任何[!DNL Target]相關資訊（例如訪客、造訪次數或曝光數）。

+++

+++ 停用活動後傳送至Analytics的Target量度

傳送至 [!DNL Target] 的 [!DNL Analytics] 變數有 90 天的預設期限。 如有需要，客戶服務可調整此有效期。 不過，此設定全域適用所有活動，因此不應針對一個案例進行調整。

[!DNL Target]變數可在到期日之後傳送至[!DNL Analytics]，因為到期日為90天，但前提是該使用者從未看到其他啟用A4T的[!DNL Target]活動。 如果使用者在第 45 天回到網站並看到另一個活動，則整個 A4T eVar 值的計數器會重設為 90 天。 這表示從第1天起的第一個行銷活動現在可以持續最多45 + 90 = 135天。 如果使用者持續回訪，則較舊活動的量度可能會出現在報表中。 當使用者刪除Cookie且沒有返回網站時，該活動中的數字會下降，但仍可看到。

這表示對於在活動期間成為活動一部分的訪客，活動最多可在活動結束後的90天內持續取得頁面檢視、造訪次數等。 不過，**[!UICONTROL 活動曝光次數]**&#x200B;量度在活動結束後不應顯示任何曝光次數。

這是正常可預期的情況。 A4T變數的運作方式與任何其他eVar類似：該值會與使用者建立關聯，直到它達到有效期（90天）為止。 因此，如果活動僅活躍兩週，則至少接下來的90天中，該值仍與使用者相關聯。

最佳實務是僅檢視活動上線期間該活動的報表。 在[!DNL Analytics]中檢視活動時，預設會正確設定日期，因此除非手動延長日期，否則從報表的角度來看，這應該不是問題。

例如，假設A4T變數在90天後過期，且測試從1月1日起至1月15日有效。

在 1 月 1 日，使用者來到網站並看到活動 XYZ 一次，之後有五次頁面檢視。 在接下來兩週，使用者皆沒有回到網站。 此使用者的資料看起來像這樣：

| 活動名稱 | 例項 (曝光次數) | 頁面檢視 | 瀏覽次數 | 獨特訪客 |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 5 | 1 | 1 |

使用者於2月1日回訪，檢視了另外五個頁面，且沒有再遇到任何[!DNL Target]活動，原始活動也不再有效。 即使活動已不再進行，仍然會透過 eVar 持續性來追蹤使用者。 現在，資料看起來像這樣:

| 活動名稱 | 例項 (曝光次數) | 頁面檢視 | 瀏覽次數 | 獨特訪客 |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 10 | 2 | 1 |

使用者在 3 月 1 日回來，看到新的活動 ABC。 使用者還檢視五個頁面。 活動XYZ仍透過持續性在追蹤使用者，然後此使用者設定了ABC，因此報告中會出現兩行專案：

| 活動名稱 | 例項 (曝光次數) | 頁面檢視 | 瀏覽次數 | 獨特訪客 |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 15 | 3 | 1 |
| ABC | 1 | 5 | 1 | 1 |

接著，使用者在 4 月 1 日回來，檢視另外五個頁面並購物。 第一個eVar值的90天有效期限將在4月1日重設，報表會反映這一點。 使用者看到的所有[!DNL Target]活動都會收到轉換的評分，但轉換總數會去除重複專案：

| 活動名稱 | 例項 (曝光次數) | 頁面檢視 | 瀏覽次數 | 獨特訪客 | 訂單 |
|--- |--- |--- |--- |--- |--- |
| XYZ | 1 | 20 | 4 | 1 | 1 |
| ABC | 1 | 10 | 2 | 1 | 1 |
| 總計 | 2 | 20 | 3 | 1 | 1 |

這兩個體驗都在轉換前看到，因此它們都會獲得訂單的「評分」。 但是，系統中只發生了一個訂單，總計反映了這一點。 對於[!DNL Target]報告，[!DNL Target]活動不會針對另一個活動來檢視哪個比較成功，因此使用者看到的所有活動獲得點數並不重要。 系統會比較單一活動中兩個專案的結果。 使用者不可能在同一個活動中看到不同的體驗，因此不需要擔心訂單點數的交叉汙染。

如需詳細資訊，請參閱&#x200B;*Analytics管理指南*&#x200B;中的[轉換變數(eVar)](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/conversion-var-admin.html?lang=zh-Hant)。

+++

+++ 停用活動後的更多曝光數

A4T活動停用後的報表中的曝光來源可以是QA模式流量。 [!DNL Target]通常不會記錄已停用活動的事件，但[!DNL Analytics]無法得知曝光來自QA模式。 從[!DNL Analytics]擷取[!DNL Target]活動報告時，會顯示這些曝光數。 這是正常運作，因為即使活動未啟用，客戶仍需要一種透過QA模式檢視A4T報表的方式。

+++

## 活動設定和報表套裝

+++ 無法存取目標量度的進階設定

對於使用[!DNL Analytics]作為報告來源(A4T)的活動，目標量度會在每次曝光&#x200B;**設定上使用**&#x200B;[!UICONTROL &#x200B;遞增計數並保留活動中的使用者&#x200B;]&#x200B;**和**。 這些設定是&#x200B;*不可設定的*。

如需詳細資訊，請參閱[量度定義 — A4T常見問題集](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)中的「目標量度無法存取進階設定」。

+++

+++ 虛擬報表套裝

雖然虛擬報表套裝未包含在&#x200B;**[!UICONTROL 報表套裝]**&#x200B;清單中，但與連結至[!DNL Analytics]中虛擬報表套裝的報表套裝共用的任何A4T資料都可以存取該資料。 請注意，任何從虛擬報表套裝建立的對象都不能共用回[!DNL Target]。

+++

+++ 在活動啟動後變更流量分配百分比

若在活動啟用後變更該活動中的流量分配百分比，可能會導致[!DNL Analytics]中的報表不一致，因為此變更只會影響新訪客。 再度訪問的訪客不會受到影響。

最佳實務是停止現有活動，然後建立新活動，而不是在啟用後變更百分比。 新活動的報表會從新訪客開始，而來自再度訪問的訪客的資料不會導致不一致的報表。

+++

## 自動鎖定目標

+++ 在使用A4T的自動鎖定目標活動中計算造訪次數和分配轉換點數

當訪客符合、檢視內容或在A4T活動中轉換時，[!DNL Target]會將事件資料傳送至[!DNL Analytics]。 此事件資料允許[!DNL Analytics]將頁面上發生的轉換事件和其他點按資料流事件歸因於相關的[!DNL Target]活動和體驗。

檢視[!DNL Analytics]報表時，請謹記下列要點：

* 一般來說，最佳實務是報告期間應從活動的開始日期開始。
* 如果轉換發生在報表的視窗之外，則轉換不會顯示在[!DNL Analytics]中。
* 當在[!UICONTROL 自動鎖定目標]活動的「已鎖定目標」流量部分時，訪客可能會在不同工作階段中看到不同的體驗。 例如，訪客的設定檔或內容可能已變更，而[!DNL Target]的機器學習演演算法會判斷訪客較可能轉換至新體驗。 當訪客從體驗移至體驗時，每個已檢視體驗的造訪計數都會增加。 這不同於一般A/B測試活動，因為此活動會針對跨造訪的訪客提供不粘性的體驗。
* 如果訪客在跨造訪中看到多個體驗，則任何轉換都會一律歸因於訪客看到的最後一個體驗。 如前所述，造訪計數會隨著訪客所看到的每個體驗而增加。 在[!DNL Adobe Analytics]報表的&#x200B;**[!UICONTROL 已鎖定目標]**&#x200B;維度下檢視體驗時，這可能會人為地降低每個體驗的轉換率。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-viewing-reports.md}}

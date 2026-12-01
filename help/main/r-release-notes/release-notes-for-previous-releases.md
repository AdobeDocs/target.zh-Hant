---
keywords: 發行說明；發行前說明；未來的增強功能；未來的修正；未來的功能；即將發行的版本
description: 檢視 Adobe Target 舊版版本包含的功能、增強功能與修復清單。
title: 舊版版本包含哪些功能？
feature: Release Notes
exl-id: e4d261a1-d3aa-46ea-b1ce-efa76a90dc71
TQID: 'https://experienceleague.adobe.com/cjheajZKokzwCNspfQckh6PHh5ecetdj7vZrrq9IqXw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '6542'
ht-degree: 4%
---
# 舊版發行說明

舊版 [!DNL Adobe Target] 的發行說明包括 [!DNL Target Standard/Premium]、[!DNL Target] 平台和 [!DNL Target]Javascript 程式庫 (at.js) 的發行說明。

發行說明以發行年月由新到舊順序列出。

[!BADGE 新]{type=Positive}標籤新功能或增強功能。 問題編號（例如TGT-12345）供[!DNL Adobe]內部使用。

>[!NOTE]
>
>請參閱 [Target 發行說明 (最新)](/help/main/r-release-notes/release-notes.md)，以取得本月 Target 版本 (平台和 Target Standard/Premium) 的資訊。

## 發行說明 — 2026

## [!DNL Target Standard/Premium] 26.9.8 （2026年9月30日）

### 功能

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>樣本大小電腦</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>樣本大小計算器可協助您在啟動前計畫實驗，方法是估計所需的流量、測試持續時間、體驗數量，或您可以可靠偵測的最小影響。 它可透過「活動」功能表取得，會使用您的輸入來協助您決定測試所需的資源和執行階段。</p>
<p>樣本大小計算器功能目前以Beta版形式提供。</p>
<p>如需詳細資訊，請參閱<a href="../c-activities/sample-size-calculator.md">詳細文件</a>。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>AI Insights</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>AI深入分析可為A/B測試活動提供由AI產生的實驗學習和最佳化機會，並包含手動流量分配。 當實驗達到統計顯著性時，深入分析會強調成功體驗中可能對其效能有所貢獻的屬性。 建議的機會包括新的體驗構想、假設和實作指引，以協助改善轉換率。</p>
<p>AI深入分析功能目前是以Beta版的形式提供。</p>
<p>如需詳細資訊，請參閱<a href="../c-activities/ai-insights.md">詳細文件</a>。</p>
</td>
</tr>
</tbody>
</table>

### 功能改善

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 管理] | **無法授予AI許可權給使用者**<br>&#x200B;具有產品管理員和系統管理員存取許可權的使用者無法授予AI許可權給其他使用者。 嘗試啟用AI許可權導致`Unauthorized`錯誤，即使組織已啟用AI亦然。 | TGT-56261 |

## [!DNL Target Standard/Premium] 26.9.7 （2026年9月28日）


| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 推薦] | **視覺化體驗撰寫器中的「使用者輸入無效」錯誤**<br>&#x200B;在視覺化體驗撰寫器中編輯Recommendations活動時，嘗試儲存並關閉活動時出現「使用者輸入無效」錯誤。 |  |


## [!DNL Target Standard/Premium] 26.9.6 （2026年9月24日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **透過視覺化體驗撰寫器存取SSO驗證的頁面時，出現無盡的重新導向回圈**<br>&#x200B;當載入到視覺化體驗撰寫器的頁面URL通過SSO/登入重新導向流程時，視覺化體驗撰寫器會進入無盡的重新導向回圈，但從未到達預期的頁面。 | TGT-56233 |

## [!DNL Target Standard/Premium] 26.9.5 （2026年9月21日）

### 功能

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>內容預先隱藏</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>內容預先隱藏僅會隱藏Adobe Target個人化即將變更的部分，有助於減少頁面閃爍情形，在內容載入時提供更流暢的體驗。 此方法可避免隱藏整個頁面，並有助於在啟動新活動時將實作工作量降至最低。</p>
<p>先前以「有限可用性」發行，現在此功能可用於所有環境（一般可用性）。</p>
<p>如需詳細資訊，請參閱<a href="../administrating-target/content-pre-hiding.md">詳細文件</a>。</p>
</td>
</tr>
</tbody>
</table>

### 功能改善

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 目標分析] | **未在[!DNL Target] UI中產生A4T報告連結**<br>&#x200B;對於[!DNL A4T]活動，未在&#x200B;**[!UICONTROL 報告]**&#x200B;區段中產生報告連結，即使基礎報告資料顯示在[!DNL Target] UI和[!DNL Adobe Analytics] UI中。 | TGT-56247 |

## [!DNL Target Standard/Premium] 26.9.4 （2026年9月17日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **[!UICONTROL 在最上方的頁面元素上，無法存取[!DNL Experience Fragments]的插入前]控制項**<br>&#x200B;在視覺化體驗撰寫器中，選取頁面最上方的元素會向上捲動頁面，導致&#x200B;**[!UICONTROL 插入前]**&#x200B;控制項在無法選取的可見檢視區上方呈現。 | TGT-55829 |

## [!DNL Target Standard/Premium] 26.9.3 （2026年9月16日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 報告] | **在某些[!DNL A4T Auto-Target]個報表中遺失[!UICONTROL 提升度]和[!UICONTROL 信賴度]值**<br>&#x200B;針對使用&#x200B;**[!UICONTROL 最大化造訪轉換率]**&#x200B;最佳化目標的[!DNL A4T Auto-Target]個活動，預設的&#x200B;**[!UICONTROL 我的主要量度]**&#x200B;報表量度未正確解析，將&#x200B;**[!UICONTROL 提升度]**&#x200B;和&#x200B;**[!UICONTROL 信賴度]**&#x200B;保留為空白。 | TGT-56137 |
| [!UICONTROL 目標分析] | **[!UICONTROL 對於沒有[!DNL Analytics]存取權的已上線活動，報告Source]欄位現在為唯讀**<br>&#x200B;以前，當已上線活動擁有者沒有[!DNL Adobe Analytics]的存取權時，**[!UICONTROL 報告Source]**&#x200B;欄位及其相關欄位仍可編輯。 | TGT-56089 |

## [!DNL Target Standard/Premium] 26.9.2 （2026年9月8日）


| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 推薦] | **[!DNL New]使用者介面對摘要URL的編碼不正確**<br>&#x200B;從新[!DNL Target]介面中的URL建立建議摘要時，摘要URL編碼不正確，導致摘要建立失敗，出現未知錯誤。 | TGT-56084 |
| [!UICONTROL 報告] | **自動化區段報告無法一致地顯示屬性值**<br>&#x200B;自動化區段報告無法一致地顯示[!DNL Automated Personalization]和[!DNL Auto-Target]活動的屬性值和範圍。 有些自動化區段只顯示屬性名稱，而不會顯示關聯的值或範圍。 | TGT-55855 |

## [!DNL Target Standard/Premium] 26.9.1 （2026年9月1日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 客群] | **複製只有活動對象的活動無法儲存**<br>&#x200B;當A/B活動使用只有活動（本機範圍）對象規則和「自訂程式碼」修改時，複製活動並儲存副本會失敗並出現「對象ID無效」錯誤。 | TGT-55785 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] MCP伺服器 — 建議工具（公用Beta）</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] MCP伺服器現在會公開Recommendations工具，讓您列出、檢查、建立及更新條件、集合、設計、促銷活動和排除專案，以及直接從您的AI助理搜尋產品目錄。</p>
<p>此功能需要具有<strong>Target Premium</strong>且已啟用Recommendations的租使用者；此功能在非Premium帳戶中無法使用。</p>
<p>如需詳細資訊，請參閱<a href="../c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md">MCP伺服器工具參考</a>。</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.8.5 （2026年8月18日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 推薦 | **排除和集合的Null值篩選器**<br>&#x200B;您現在可以使用&#x200B;**存在**&#x200B;且&#x200B;**不存在值**&#x200B;運運算元，在[!DNL Recommendations]中定義排除規則和集合篩選器時。 | TGT-55790 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **儲存活動後VEC編輯器中未顯示的點選量度元素**<br>&#x200B;修正您在[!UICONTROL 視覺化體驗撰寫器]中編輯活動的目標與量度時，先前設定的點選量度無法顯示的問題，即使量度在活動報表中持續受到正確追蹤亦然。 | TGT-55826 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **VEC中間歇性的「沒有修改」訊息**<br>&#x200B;修正&#x200B;**[!UICONTROL 修改]**&#x200B;面板針對使用中體驗鎖定目標活動中的現有修改間歇性顯示「沒有修改」的問題。 | TGT-55842 |

## [!DNL Target Standard/Premium] 26.8.3 （2026年8月13日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動、選件和對象 | **已為API/MCP建立的活動、選件和對象啟用編輯**<br>&#x200B;透過[!DNL Adobe Target] Admin API和[!DNL Target] MCP建立的活動、選件和對象現在可以在[!DNL Target] UI中進行編輯。 在UI中編輯API建立的活動後，會將其視為UI已修改。 先前限制的動作（包括[!UICONTROL 複製]和[!UICONTROL 刪除]）變為可用，但取決於您的許可權和活動狀態。 | TGT-55116 |

## [!DNL Target Standard/Premium] 26.8.2 （2026年8月11日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 對象 | **無法使用僅限於此活動的受眾在活動中複製並儲存自訂程式碼修改**<br>&#x200B;修正了在您新增自訂程式碼修改後，複製使用僅限於此活動的受眾的活動無法儲存且出現「無效受眾ID」錯誤的問題。 | TGT-55785 |
| 本地化 | **活動URL中的多位元組字元損毀**<br>&#x200B;修正活動URL中的多位元組字元在[!UICONTROL 視覺化體驗撰寫器]和&#x200B;**[!UICONTROL 衝突]**&#x200B;索引標籤上損毀的問題。 | TGT-55708 |
| 本地化 | **開啟已刪除的設計時未當地語系化的錯誤訊息**<br>&#x200B;修正您嘗試開啟已被其他使用者刪除的設計時，找不到&#x200B;**[!UICONTROL 要求的資源]**&#x200B;錯誤訊息未當地語系化的問題。 | TGT-50902 |

## [!DNL Target Standard/Premium] 26.8.1 （2026年8月4日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **在[!UICONTROL 體驗對象]面板中截斷的圖示**<br>&#x200B;修正活動建立期間，**[!UICONTROL 體驗對象]**&#x200B;面板中的&#x200B;**[!UICONTROL 新增]**&#x200B;和展開/摺疊圖示隱藏或截斷的問題。 | TGT-55372 |

## [!DNL Target Standard/Premium] 26.7.5 （2026年7月30日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | [!DNL A/B Test (Manual)]活動的&#x200B;**Bayesian統計資料**<br>[!DNL A/B Test (Manual)]&#x200B;活動現在支援Bayesian統計資料作為Welch的t檢定的替代方法。 在[!UICONTROL 目標與設定]中選擇統計方法：貝葉斯活動的報告會顯示以機率為基礎的決策量度，例如[!UICONTROL 成功控制的機會]，以及可信的區間，而不是頻率信賴區間。 |  |
| 活動 | 除了[!DNL Target]和[!DNL Adobe Analytics] (A4T)之外，[!DNL Auto-Allocate]活動&#x200B;**<br>[!DNL Auto-Allocate]的**[!DNL Customer Journey Analytics]&#x200B;報告現在還可以使用[!DNL Customer Journey Analytics]作為其報告來源。 |  |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **無法選取或修改活動中的HTML選件**<br>&#x200B;修正將特定HTML或體驗片段選件新增至活動時，導致[!UICONTROL 視覺化體驗撰寫器]當機，導致無法選取或修改選件的問題。 | TGT-55732 |

## [!DNL Target Standard/Premium] 26.7.4 （2026年7月23日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 報表 | **轉換率圖表不適用於特定行動對象**<br>&#x200B;修正未針對特定行動對象呈現[!UICONTROL 轉換率]圖表的問題。 | TGT-55611 |
| 報表 | **從下拉式清單中選取時，「已檢視mbox」轉換目標無法運作**<br>&#x200B;修正從[!UICONTROL 目標與設定]的下拉式清單中，針對「已檢視mbox」轉換目標選取mbox時，無法正確儲存mbox名稱，導致無法記錄轉換的問題。 | TGT-55588 |
| 對象 | **對象庫頁面上的版面配置問題**<br>&#x200B;修正側面導覽摺疊時，[!UICONTROL 對象庫]頁面上啟用篩選器時發生的版面配置問題。 | TGT-55502 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **行動版未正確載入**<br>&#x200B;修正[!UICONTROL 視覺化體驗撰寫器]無法重新整理，導致行動檢視無法正確載入的問題。 | TGT-54408 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **編輯或刪除修改動作無法運作**<br>&#x200B;修正從[!UICONTROL 編輯體驗]檢視中編輯或刪除修改無法運作的問題。 | TGT-55250 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **活動載入後，瀏覽模式無回應**<br>&#x200B;修正[!UICONTROL 瀏覽]模式對包含修改的體驗無回應的問題，以防止進一步的導覽和編寫。 | TGT-55306 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **無法選取Salesforce LWC （影子DOM）內的元素**<br>&#x200B;修正[!UICONTROL 視覺化體驗撰寫器]無法選取使用影子DOM巢狀於Salesforce Lightning Web元件內的元素，而導致「找不到選取器」錯誤的問題。 | TGT-54956 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **在[!UICONTROL 視覺化體驗撰寫器中出現重複選件]**<br>修正修改和選件在活動編寫UI中間歇出現重複的問題。 | TGT-55685 |
| 管理 | **已將內容產生助理重新命名為[!UICONTROL 產生內容]**<br>已將「AI助理」內容產生功能重新命名為[!UICONTROL 產生內容]所有[!DNL Target]個UI介面。 | TGT-55689 |
| 推薦 | **使用設定檔屬性的熱門度建議**<br>[!DNL Target]&#x200B;現在支援依訪客設定檔屬性（例如國家、偏好的語言或成員層級）動態地分組熱門度建議、檢視次數最多和最暢銷商品。 （錐度–7614） |  |
| 推薦 | **建議集合在[!UICONTROL 集合]與活動設定之間不相符**<br>&#x200B;修正從活動設定檢視時，與[!UICONTROL 建議] > [!UICONTROL 集合]檢視相比，[!UICONTROL 建議]集合傳回額外且不符合資格的實體的問題。 | TGT-55554 |

## [!DNL Target Standard/Premium] 26.7.2 （2026年7月16日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **[!UICONTROL 活動概覽]頁面上的目標資訊不正確**<br>&#x200B;修正[!DNL Automated Personalization]活動的[!UICONTROL 活動概覽]頁面顯示其他目標而非最佳化目標的問題。 | TGT-55553 |
| 活動 | **以[!UICONTROL 瀏覽]模式瀏覽頁面時熒幕無回應**<br>&#x200B;修正以[!UICONTROL 瀏覽]模式瀏覽頁面時，熒幕無回應的問題。 | TGT-55565 |
| 首頁 | **[!UICONTROL 最佳執行者的UI變更]和[!UICONTROL 儲存]**<br>更新最佳執行者的UI並儲存體驗。 | TGT-54975 |
| 對象 | **[!UICONTROL 建立設定檔指令碼]對話方塊中的未當地語系化字串**<br>&#x200B;修正[!UICONTROL 建立設定檔指令碼]對話方塊中的字串未當地語系化的問題。 | TGT-51527 |

## [!DNL Target Standard/Premium] 26.7.1 （2026年7月9日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **在[!UICONTROL 活動]、[!UICONTROL 對象]和[!UICONTROL 選件]頁面上顯示的來源不一致**<br>&#x200B;修正在[!UICONTROL 活動]、[!UICONTROL 對象]和[!UICONTROL 選件]頁面上顯示的來源不一致的問題。 | TGT-55247 |
| 活動 | **透過UI編輯時活動來源變更**<br>&#x200B;修正透過UI編輯活動時變更原始活動來源的問題。 | TGT-55248 |
| 對象 | **編輯對象時預設工作區不正確**<br>&#x200B;修正編輯對象後預設工作區不正確的問題。 | TGT-55510 |
| 報表 | **五月報表的CSV下載失敗**<br>&#x200B;修正五月報表的CSV下載失敗的問題。 | TGT-55524 |

## [!DNL Target Standard/Premium] 26.6.8 （2026年6月24日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **適用於API和MCP已建立資源的Source篩選器**<br>&#x200B;修正依[!UICONTROL Adobe Target API]或[!UICONTROL Adobe Target MCP]進行篩選時，無法在活動、對象和選件清單頁面上運作的問題。 | TGT-55236 |
| 活動 | **活動來源篩選器值**<br>&#x200B;修正[!UICONTROL Adobe Target API]或[!UICONTROL Adobe Target MCP]來源篩選器未顯示新API建立的對象的問題。 | TGT-55237 |
| 本地化 | **[!UICONTROL 建立JSON選件]強制回應視窗中的未當地語系化字串**<br>&#x200B;修正[!UICONTROL 建立JSON選件]強制回應視窗中的字串（包括[!UICONTROL 名稱]和[!UICONTROL Workspace]）在建立活動期間未當地語系化的問題。 | TGT-50084 |
| 本地化 | **在[!UICONTROL Recommendations]活動中新增未本地化的快顯通知訊息**<br>&#x200B;修正了在表單式[!UICONTROL Recommendations]活動中新增建議時，出現未本地化的快顯通知訊息的問題。 | TGT-50463 |
| 本地化 | **[!UICONTROL 集合]與[!UICONTROL 排除專案]對話方塊中的未當地語系化字串**<br>&#x200B;修正[!UICONTROL Recommendations]中的[!UICONTROL 集合]與[!UICONTROL 排除專案]對話方塊中的「專案裝載」字串未當地語系化的問題。 | TGT-51542 |
| 本地化 | **在[!UICONTROL 對象]標籤**<br>&#x200B;中未當地語系化的「核准者」字串修正[!UICONTROL 對象庫]頁面上的[!UICONTROL Workspace]欄中未當地語系化的「核准者」字串問題。 | TGT-51751 |

## [!DNL Target Standard/Premium] 26.6.5 （2026年6月17日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **活動使用在來源處刪除的對象時發生錯誤**<br>&#x200B;修正您可能會看到錯誤訊息，指出活動使用一或多個在來源處刪除的對象。 | TGT-55272 |
| [!UICONTROL Analytics for Target] (A4T) | **A4T報告不可見**<br>&#x200B;修正[!UICONTROL Analytics for Target] (A4T)報告未顯示的問題。 | TGT-55432 |

## [!DNL Target Standard/Premium] 26.6.4 （2026年6月16日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | 在更新的[!DNL Target] UI中&#x200B;**[!UICONTROL 儲存並關閉]**<br>&#x200B;已還原更新的[!DNL Target] UI中的&#x200B;**[!UICONTROL 儲存並關閉]**&#x200B;選項。 | TGT-55152 |
| 活動 | 在更新的[!DNL Target] UI中的&#x200B;**QA URL**<br>&#x200B;修正QA URL在更新的[!DNL Target] UI中無法正確運作的問題。 ([TGT-55110](https://jira.corp.adobe.com/browse/TGT-55110)) |  |
| 本地化 | **活動概觀圖表報告中的未當地語系化百分比格式**<br>&#x200B;修正&#x200B;**[!UICONTROL 活動概觀]**&#x200B;頁面上&#x200B;**[!UICONTROL 報告]**&#x200B;索引標籤上&#x200B;**[!UICONTROL 圖表檢視]**&#x200B;中的百分比格式未當地語系化的問題。 | TGT-50100 |
| 本地化 | **活動URL中的日文字元**<br>&#x200B;修正活動URL中的日文字元在&#x200B;**[!UICONTROL 活動概覽]**&#x200B;頁面及活動清單中，在您儲存活動後出現損毀的問題。 | TGT-53459 |
| 本地化 | **預設活動名稱中的未當地語系化時間戳記**<br>&#x200B;修正您在活動建立期間保留預設活動名稱時，活動標題中的時間戳記未當地語系化的問題。 | TGT-53273 |
| [!UICONTROL 推薦] | **建立摘要後URL中的多位元組字元**<br>&#x200B;修正您在建立摘要後，URL中的多位元組字元損毀的問題。 | TGT-54793 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.6.3 （2026年6月11日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 本地化 | **在活動建立期間，在對象行事曆模式中一週的第一天未本地化**<br>&#x200B;修正活動建立期間，**[!UICONTROL 建立]**、**[!UICONTROL 編輯]**&#x200B;和&#x200B;**[!UICONTROL 重複對象]**&#x200B;模式中一週的第一天未本地化行事曆的問題。 | TGT-50510 |
| 本地化 | **活動概觀報表中的未當地語系化百分比格式**<br>&#x200B;修正&#x200B;**[!UICONTROL 活動概觀]**&#x200B;頁面的&#x200B;**[!UICONTROL 報表]**&#x200B;索引標籤上的表格未當地語系化百分比格式的問題。 | TGT-50094 |
| 本地化 | **在[!UICONTROL 建立條件]對話方塊中未當地語系化的數字格式**<br>&#x200B;修正在&#x200B;**[!UICONTROL 建議]**&#x200B;的&#x200B;**[!UICONTROL 建立條件]**&#x200B;對話方塊中未當地語系化的數字格式問題。 | TGT-52250 |

## [!DNL Target Standard/Premium] 26.6.1 （2026年6月4日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **[!UICONTROL 活動概覽]**<br>上的活動URL不完整[!UICONTROL 活動概覽]未顯示活動的完整URL。 | TGT-54029 |
| 活動 | **活動報表中的未當地語系化日期格式**<br>&#x200B;修正從&#x200B;**[!UICONTROL 預設日期範圍]**&#x200B;下拉式清單中選擇&#x200B;**最近X天**&#x200B;選項時，**[!UICONTROL 報表]**&#x200B;索引標籤上的日期格式未當地語系化的問題。 | TGT-51637 |
| 活動 | **無法在[!UICONTROL 位置]**<br>中儲存含特定GB18030字元的表單式活動。修正當&#x200B;**[!UICONTROL &#x200B;位置&#x200B;]**&#x200B;欄位包含特定GB18030字元時，您無法儲存表單式活動的問題。 | TGT-46980 |
| [!UICONTROL 客群] | **建立簡體和繁體中文對象流程中未本地化的行事曆**<br>&#x200B;修正建立對象流程期間，**[!UICONTROL 時間範圍]**&#x200B;屬性的&#x200B;**[!UICONTROL 開始]**&#x200B;和&#x200B;**[!UICONTROL 結束]**&#x200B;欄位中的行事曆，未以簡體中文(CHS)和繁體中文(CHT)地區設定進行本地化的問題。 | TGT-50619 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **更新的「活動產生器」中未本地化的工具提示**<br>&#x200B;修正更新的[!UICONTROL 視覺化體驗撰寫器]活動產生器中&#x200B;**[!UICONTROL 細分]**&#x200B;與&#x200B;**[!UICONTROL 內容]**&#x200B;資訊工具提示未本地化的本地化問題。 | TGT-53721 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **[!UICONTROL 體驗對象]**<br>中未當地語系化的[!UICONTROL 所有訪客]修正左側邊欄&#x200B;**[!UICONTROL &#x200B;體驗對象&#x200B;]**&#x200B;中的&#x200B;**[!UICONTROL &#x200B;所有訪客&#x200B;]**&#x200B;字串未在[!UICONTROL 視覺化體驗撰寫器]中當地語系化的問題。 | TGT-50086 |
| [!UICONTROL 報表] | **在[!UICONTROL 建立預設集]視窗中未本地化的日期格式**<br>&#x200B;修正&#x200B;**[!UICONTROL 建立預設集]**&#x200B;視窗的&#x200B;**[!UICONTROL 日期範圍]**&#x200B;欄位中未本地化的日期格式。 | TGT-49239 |
| 本地化 | **GB18030字元在多個區域顯示**<br>&#x200B;修正部分私人使用區域字元在&#x200B;**[!UICONTROL 對象]** UI、**[!UICONTROL 管理]** > **[!UICONTROL 屬性]**、行動檢視區設定和快顯通知中錯誤顯示為字母的問題。 | TGT-49622、TGT-49623、TGT-49624和TGT-49625 |

## [!DNL Target Standard/Premium] 26.5.2 （2026年5月14日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 管理 | **允許的URL的Regex驗證**<br>&#x200B;修正了在&#x200B;**[!UICONTROL 允許的URL]**&#x200B;欄位中輸入無效規則運算式而沒有正確驗證的問題。 | TGT-55095 |
| 對象 | **在[!UICONTROL 編輯對象]對話方塊中的按鈕**<br>&#x200B;修正&#x200B;**[!UICONTROL 編輯對象]**&#x200B;對話方塊中的按鈕不再正確呈現的問題。 | TGT-54638 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] MCP伺服器（公用Beta）</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] 現在提供MCP （模型內容通訊協定）伺服器，直接在任何MCP相容應用程式中呈現實驗、個人化和報告作業。 透過這項整合，行銷和技術人員可以檢查A/B測試、分析效能報表，以及探索對象和選件 — 全部使用自然語言提示，而不是導覽多個UI熒幕或針對[!DNL Adobe Target] REST API撰寫查詢。 此功能目前可在<strong>Claude Web</strong>、<strong>Claude Desktop</strong>、<strong>Claude Code</strong>、<strong>Cursor</strong>和<strong>ChatGPT</strong>中使用。</p>
<p>此功能適用於公開Beta中的所有客戶。</p>
<p>如需詳細資訊，請參閱[[!DNL Adobe Target] MCP伺服器](../c-integrating-target-with-mac/mcp/target-mcp.md)。</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.5.3 （2026年5月21日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 新增功能]頁面 | **新[!UICONTROL 新功能]頁面**<br>&#x200B;已在[!DNL Adobe Target]使用者介面中新增新&#x200B;**[!UICONTROL 新功能]**&#x200B;頁面，協助您探索最新功能、增強功能和更新，而不需離開產品。 | TGT-55137 |
| 活動 | **在[!UICONTROL Automated Personalization]活動中編輯鎖定目標時選取了錯誤的體驗**<br>&#x200B;修正了在[!UICONTROL Automated Personalization] (AP)活動中編輯&#x200B;**[!UICONTROL 鎖定目標]**&#x200B;步驟時，可能會選取錯誤體驗的問題。 | TGT-55176 |
| 活動 | **關閉排程活動時的較早日期**<br>&#x200B;修正無法選取較早日期來關閉排程活動的問題。 | TGT-55163 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.5.1 （2026年5月7日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **[!UICONTROL 圖表檢視]與表格和下載不同步**<br>&#x200B;修正某些日期範圍之活動報告在&#x200B;**[!UICONTROL 圖表檢視]**&#x200B;中可能顯示缺少或零量度的問題，即使&#x200B;**[!UICONTROL 表格檢視]**&#x200B;和下載的報告仍顯示正確的值。 | TGT-54998 |
| [!UICONTROL 客群] | **對象使用情況清單未完全轉譯**<br>&#x200B;修正對象詳細資料中的&#x200B;**[!UICONTROL 使用情況]**&#x200B;區段可能只顯示對應活動的子集的問題，即使其他活動與該對象相關聯。 | TGT-55094 |
| [!UICONTROL 管理] | **針對最後八位元IP模糊化進行更清晰的確認**<br>&#x200B;當您在&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 實作]**&#x200B;上將&#x200B;**[!UICONTROL 模糊化訪客IP位址]**&#x200B;變更為&#x200B;**[!UICONTROL 最後一個八位元]**&#x200B;時，確認對話方塊現在會說明[!DNL Target]會隱藏訪客IP位址的最後一個八位元。 | TGT-44821 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **使用增強體驗撰寫器(EEC)的空白或不完整頁面**<br>&#x200B;修正啟用&#x200B;**[!UICONTROL 增強體驗撰寫器]**&#x200B;時，[!UICONTROL 視覺化體驗撰寫器]無法在編輯器中載入網站的問題。 | TGT-54576 |

## [!DNL Target Standard/Premium] 26.4.4 （2026年4月28日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **報表中的對象篩選器發生錯誤**<br>&#x200B;修正在&#x200B;**[!UICONTROL 目標與設定]**&#x200B;中變更對象篩選器導致[!DNL Target]使用者介面的「報表」區段發生錯誤的問題。 | TGT-55006 |
| 活動 | **依優先順序排序活動**<br>&#x200B;使用&#x200B;**[!UICONTROL 優先順序]**&#x200B;欄標題在活動清單上新增依優先順序排序，其遞增和遞減順序與其他可排序的欄一致。 | TGT-54948 |
| 活動 | **儲存後未保留其他活動屬性**<br>&#x200B;修正儲存及重新開啟活動後，某些&#x200B;**[!UICONTROL 屬性]**&#x200B;選取範圍未持續存在的問題。 | TGT-53889 |
| 本地化 | **適用於[!UICONTROL 頁面傳送]規則運運算元的日文標籤**<br>&#x200B;修正日文使用者介面中頁面傳送規則運運算元標籤無法讀取或損毀的字串。 | TGT-53097 |
| API | **針對`segmentId`**<br>的報告[!DNL GraphQL] API支援已將`segmentId`新增至報告[!DNL GraphQL] API。 | TGT-55021 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **編輯器中錯誤體驗上顯示的修改**<br>&#x200B;修正在[!UICONTROL 視覺化體驗撰寫器]中的體驗之間切換後，刪除或其他修改可能會顯示在錯誤體驗上的問題。 | TGT-54955 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **刪除插入HTML時移除的修改**<br>&#x200B;修正刪除額外的&#x200B;**[!UICONTROL HTML]**&#x200B;區塊的問題，此區塊新增了&#x200B;**[!UICONTROL 插入在]**&#x200B;之前，或是&#x200B;**[!UICONTROL 插入在]**&#x200B;之後，也移除了沒有CSS選取器的連結修改。 | TGT-54530 |

## [!DNL Target Standard/Premium] 26.4.3 （2026年4月9日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **某些活動中遺漏位置**<br>&#x200B;修正某些活動中遺漏&#x200B;**[!UICONTROL 位置]**&#x200B;的問題。 | TGT-54951 |
| 活動 | **報告量度資料行順序**<br>&#x200B;更新的[!DNL Target]介面允許報告量度重新排序，而不需要清除完整的選取範圍並按順序重新新增量度。 過去，使用者必須取消選取所有量度，然後依所需順序再次選取，啟用許多量度以及調整欄位以限制水準捲動時，這項作業相當耗時。 | TGT-53044 |

<!--
|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.4.2 （2026年4月7日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **套用至其他檢視時保留自訂程式碼**<br>&#x200B;修正套用至一個&#x200B;**[!UICONTROL 檢視]**&#x200B;的自訂程式碼在同一&#x200B;**[!UICONTROL 活動]**&#x200B;中新增或儲存另一個&#x200B;**[!UICONTROL 檢視]**&#x200B;的自訂程式碼時，可能會遭到移除的問題。 | TGT-53933 |

## [!DNL Target Standard/Premium] 26.4.1 （2026年4月2日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **在「活動」檢視中顯示的對象屬性**<br>&#x200B;修正從&#x200B;**[!UICONTROL 活動]**&#x200B;檢視的對象規則詳細資料，未顯示從&#x200B;**[!UICONTROL 對象]**&#x200B;區段開啟相同對象時顯示的特定屬性的問題。 | TGT-54742 |
| 活動 | **在活動清單頁面上匯出CSV**<br>&#x200B;新增&#x200B;**[!UICONTROL 匯出CSV]**&#x200B;動作，這樣您就可以從使用者介面匯出活動清單（包括套用篩選器時），而不需要仰賴API進行例行匯出。 | TGT-51466 |
| 活動 | **找不到選取器時標幟的體驗修改**<br>&#x200B;體驗修改現在會執行選取器存在性檢查；在頁面上找不到選取器時，修改會標幟為無效。 | TGT-54815 |
| 活動 | **[!UICONTROL 自動個人化]活動**<br>&#x200B;修正使用者無法可靠地建立、編輯或管理Automated Personalization活動的介面和活動載入問題，這封鎖了行銷活動設定並延遲個人化使用案例。 | TGT-54421 |
| 對象 | **從活動建立對象時顯示的對象名稱和說明**<br>&#x200B;修正從活動流程建立或編輯對象時，對象&#x200B;**[!UICONTROL 名稱]**&#x200B;和&#x200B;**[!UICONTROL 說明]**&#x200B;欄位與直接在&#x200B;**[!UICONTROL 對象]**&#x200B;下建立對象相比，不明確的問題。 | TGT-54837 |
| 洞察 | **[!UICONTROL 已上線活動]計入深入分析**<br>&#x200B;修正深入分析儀表板上的&#x200B;**[!UICONTROL 已上線活動]**&#x200B;量度回報的活動總數，可能高於在&#x200B;**[!UICONTROL 所有活動]**&#x200B;中顯示為已上線的活動數的問題。 | TGT-54788 |
| 推薦 | **在[!UICONTROL 全域排除]**<br>中的長ID清單修正在&#x200B;**[!UICONTROL &#x200B;全域排除&#x200B;]**&#x200B;中貼上或輸入長ID清單時，在更新介面中可能會與舊版相比截斷，導致排除清單不完整的問題。 | TGT-54422 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **在[!UICONTROL 視覺化體驗撰寫器中增強體驗撰寫器(EEC)狀態指示器]**<br>EEC指示器表示是否啟用增強體驗撰寫器。 其顯示方式已經過修訂，因此不再類似互動式切換，因為它僅作為非互動式狀態顯示。 | TGT-54828 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **在[!UICONTROL 視覺化體驗撰寫器中的可摺疊左側邊欄]**<br>現在可以在活動開啟進行編輯時摺疊左側邊欄。 這可改善包含多個對象和頁面的活動（包括在較小的顯示器上）對&#x200B;**[!UICONTROL &#x200B;元件&#x200B;]**&#x200B;和&#x200B;**[!UICONTROL &#x200B;屬性&#x200B;]**&#x200B;的存取權。 | TGT-54269 |

## [!DNL Target Standard/Premium] 26.3.7 （2026年3月26日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 對象 | **受眾介面中的受眾來源標籤準確度**<br>&#x200B;修正來自Adobe Experience Platform中Adobe Target v2目的地的受眾可能以&#x200B;**Adobe Experience Cloud**&#x200B;而非&#x200B;**Adobe Experience Platform**&#x200B;作為來源的問題。 此更新可改善篩選和檢閱對象時來源標籤的一致性。 | TGT-54802 |

## [!DNL Target Standard/Premium] 26.3.6 （2026年3月23日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **在新的視覺化體驗撰寫器UI中驗證後出現間歇性的灰色畫面**<br>&#x200B;修正使用者在登入新的視覺化體驗撰寫器後可能會間歇性地看到灰色畫面的問題，以防止進一步編輯。 此更新改善了驗證後載入的可靠性。 | TGT-54626 |

## [!DNL Target Standard/Premium] 26.3.4 （2026年3月19日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **視覺化體驗撰寫器網頁編輯器中可見的設計/瀏覽模式選項**<br>&#x200B;此修正可解決在「設計」、「瀏覽」和「預覽」模式之間切換可正常運作，但介面中未明確指示作用中模式的問題。 選取的模式現在會明顯反白顯示，以便您檢視您處於哪個模式。 | TGT-54790 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | 除非允許本機網路存取，否則Visual Experience Composer (Chrome)**<br>Chrome中的&#x200B;**&#x200B;私人網路URL可以封鎖私人網路上的頁面。 &#x200B;** [!UICONTROL 視覺化體驗撰寫器]**&#x200B;現在會要求框架化Experience Cloud中使用的許可權，因此Chrome可以顯示允許提示而不是無訊息地失敗。 在您允許存取後，當您的環境支援內部URL時，VEC中可以載入該URL。 | TGT-54346 |

## [!DNL Target Standard/Premium] 26.3.2 （2026年3月10日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **體驗中的直接優惠變更未儲存**<br>&#x200B;此修正解決了在活動體驗內對直接優惠所做的修改未儲存的問題。 先前，使用者開啟直接選件、進行變更並儲存時，變更似乎會在最初反映但重新開啟選件時遺失。 此修正可確保直接選件的變更會正確儲存，並在重新開啟選件時持續存在。 | TGT-54653 |
| 實施 | **在[實作]畫面中新增忽隱忽現管理切換**<br>&#x200B;已在[!UICONTROL 實作]畫面中新增切換以控制啟用忽隱忽現管理設定。 此切換可讓管理員直接從「實施」畫面設定忽隱忽現管理。 | TGT-52247 |
| 概述 | **在總覽頁面中顯示對象和體驗的全名**<br>&#x200B;此增強功能會更新[!UICONTROL 總覽]頁面以顯示對象和體驗的全名。 以前，長名稱會被截斷，而且無法完全顯示，因此使用者必須按三下才能選取所有文字來檢視完整名稱。 此更新可確保看到完整的對象和體驗名稱，讓使用者更容易識別和檢閱活動設定。 | TGT-53323 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **使用Shadow DOM (Salesforce Lightning Web Components)的網站未反映VEC變更**<br>&#x200B;此修正解決使用Lightning Web Components (LWC)的Salesforce網站在Adobe Target中所做的變更（例如CTA色彩變更）未儲存或反映在即時網站的問題。 CMS不接受來自Target活動的更新，且此問題在A/B測試和其他活動型別中持續發生。 | TGT-54059 |

### [!DNL Target Standard/Premium] 26.3.1 （2026年3月3日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **套用至其他檢視的自訂程式碼遺失**<br>&#x200B;此修正解決新增自訂程式碼並套用至其他檢視時，套用至一個檢視的自訂程式碼遺失的問題。 先前，當使用者將自訂程式碼套用至活動中的多個檢視時，先前套用的自訂程式碼將會消失。 此修正可確保在套用修改至其他檢視時，所有檢視中都會正確保留自訂程式碼。 | TGT-54230 |
| 條件 | **設定檔引數「介於」規則未儲存在條件中**<br>&#x200B;此修正解決對設定檔引數使用&#x200B;**介於**&#x200B;運運算元的條件規則未正確儲存的問題。 先前，當使用者設定具有&#x200B;**介於**&#x200B;之間運運算元的規則並輸入範圍值時，條件似乎已成功儲存，但在重新開啟或編輯條件時，規則會消失。 此修正可確保正確儲存&#x200B;**介於**&#x200B;之間的規則，並在重新開啟條件時持續保留。 | TGT-54498 |
| 洞察 | **變更所有活動之後的深入分析頁面位置**<br>&#x200B;已更新&#x200B;**深入分析頁面**&#x200B;位置，以顯示於導覽中的&#x200B;**所有活動**&#x200B;頁面之後。 「所有活動」頁面現在是Target應用程式的預設頁面。 | TGT-54672 |
| 導覽 | **使左側導覽可摺疊**<br>&#x200B;左側導覽現在可摺疊且可展開所有索引標籤。 摺疊時，圖示會顯示工具提示。 展開時，圖示和文字都會顯示。 此增強功能可提供使用者在需要時更多熒幕空間，同時維持可快速存取導覽選項。 | TGT-54608 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **當後端傳回null時，將Default experienceEditorType預設為「visual」**<br>&#x200B;此修正解決某些案例中傳回`experienceEditorType`值為null，導致UI中編輯器型別未正確初始化的意外行為的問題。 | TGT-54690 |

### [!DNL Target Standard/Premium] 26.2.2 （2026年2月16日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **無法新增影像至活動 — 未知錯誤**<br>&#x200B;此修正解決使用者嘗試在活動中新增或取代影像時遇到「未知錯誤」的問題。 此問題與Scene7 URL同步和驗證失敗有關。 此修正可確保在Visual Experience Composer中正確新增和取代影像。 | TGT-54137 |

### [!DNL Target Standard/Premium] 26.2.1 （2026年2月8日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 屬性 | **屬性代號在移除後不會自動重新新增**<br>&#x200B;此修正解決在編輯活動時，使用者已取消選取的屬性代號會自動重新新增的問題。 先前，當使用者移除自動偵測到的屬性並在步驟之間導覽時，系統將重新引入已移除的屬性而不出現任何警報或提示，導致在意外的屬性上啟用活動。 此更新可確保一旦屬性代號被移除後，它會在所有後續的編輯和導覽期間保持被移除狀態。 | TGT-54040 |

### [!DNL Target Standard/Premium] 26.1.2 （2026年1月30日）

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Adobe Target Insights儀表板</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Target現在包含新的深入分析儀表板，提供貴組織如何將Target用於實驗與個人化的高階檢視。 控制面板會顯示關鍵量度，例如已上線活動、已上線與已修改的活動、已完成的活動、已發佈的活動，以及A/B測試活動。 使用時間範圍選擇器來探索不同期間的趨勢，包括2025年的回顧檢視。 此儀表板仍會持續提供以追蹤一段時間內的採用和活動。</p>
<p>檢視<a href="/help/main/c-activities/insights-dashboard.md">Adobe Target Insights儀表板</a></p>
</td>
</tr>
</tbody>
</table>

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 管理 | **已加入允許清單的URL管理功能**<br>&#x200B;新的「已加入允許清單的URL」管理功能已新增至[!UICONTROL 管理]區段，以管理允許的遠端選件URL模式。 此功能包括在表格中顯示允許列出的URL、搜尋和篩選URL、透過模組對話方塊新增新的URL以及在確認後刪除URL的功能。 此功能可協助客戶控制哪些URL可用於遠端選件，進而改善安全性和合規性。 | TGT-54486 |
| 洞察 | **GraphQL中對createdAt和modifiedAt篩選的支援**<br> GraphQL API已新增對`createdAt`和`modifiedAt`日期欄位篩選活動的支援。 此增強功能可啟用Target UI中的準確篩選、減少使用者端資料處理，且不需要多個API呼叫來擷取已篩選的活動資料。 | TGT-54499 |


### [!DNL Target Standard/Premium] 26.1.1 （2026年1月18日）

| 區域圖 | 變更 | 問題 |
|---|---|---|
| 活動 | **無法複製活動 — 無效的使用者輸入**<br>&#x200B;已修正導致使用者在複製活動時看到無用的「無效的使用者輸入」錯誤的問題。 先前，複製活動時，不會保留其工作區特有的屬性指派，導致後端拒絕儲存請求，因為ABActivity至少需要一個屬於非預設工作區的屬性。 這種不匹配在UI中觸發了一般錯誤，導致使用者沒有指引。 此修正可確保工作區指派在復製作業期間正確保留，讓使用者可儲存複製的活動而不需修改，並防止誤導性的驗證錯誤。 | TGT-54282 |
| 活動 | **啟用Web編輯器選件的工作區欄**<br>&#x200B;此更新解決了[!UICONTROL 預設Workspace]的選件出現在Web編輯器中的其他工作區所造成的客戶混淆。 雖然此行為如預期般運作，但[!UICONTROL 預設Workspace]選件會在所有工作區中刻意顯示，客戶回報UI未明確工作區來源，尤其是在非預設工作區（例如「核准者」）中建立活動時更是如此。 為了提高清晰度，[!UICONTROL Workspace]欄現在已在網頁編輯器的選件清單中啟用，可讓使用者輕鬆區分每個選件屬於哪個工作區，並防止誤解顯示的其他選件。 | TGT-54138 |
| 活動 | **在新索引標籤中開啟具有target=&quot;_blank&quot;的連結**<br>&#x200B;此修正解決當在[!UICONTROL 瀏覽]模式中按一下時，所編寫的網站包含具有~target=&quot;_blank&quot;~的連結會在新瀏覽器索引標籤中開啟，中斷編輯器內預覽體驗的問題。 發生此行為是因為編寫頁面的原生連結屬性沒有受到擴充功能插入的JavaScript攔截，不像在舊版UI中，錨點元素會進行轉換，且其目標會覆寫，以保留在編輯器內的導覽。 更新可確保使用~target=&quot;_blank&quot;~的連結現在可在網頁編輯器中正確處理，因此在編寫期間不再開啟外部索引標籤。 | TGT-54134 |
| 活動 | **取消選取屬性警告**<br>&#x200B;此更新會引入視覺警告，當使用者在活動編輯器中取消選取自動偵測的屬性時，會明確通知使用者。 以前，移除自動偵測的屬性時，並不會指出該屬性會被永久刪除，而這會造成目標設定意外遺失。 此修正會新增警告圖示，與舊版UI中的行為一致，以通知使用者取消選取屬性會將其從活動中移除。 | TGT-54121 |
| 活動 | **[!UICONTROL 工作區]在[!UICONTROL 使用者]區段中的下拉式清單限製為20個**<br>&#x200B;此修正解決了[!UICONTROL 管理] > [!UICONTROL 使用者]區段中的[!UICONTROL 工作區]下拉式清單只顯示20個工作區的問題，即使使用者擁有更多工作區的存取權亦然。 `licenseGroups`的基礎GraphQL呼叫也限製為20個結果，導致使用者擁有組織中更多工作區的存取權，UI仍會顯示不完整的清單。 更新會移除此硬性限制，因此現在會傳回完整的可用工作區集，並正確顯示。 | TGT-53820 |
| 活動 | **修正優惠模式未顯示工作區欄的問題**<br>&#x200B;修正優惠模式未在更新的UI中顯示工作區欄的問題。 這會導致客戶感到困惑，因為來自[!UICONTROL 預設Workspace]的選件會與來自所選工作區的選件一起出現，而不會指出其來源。 工作區欄現已啟用，客戶可清楚識別每個選件所屬的工作區。 | TGT-52320 |
| 屬性 | **如果已移除活動，則活動編輯不應該新增自動偵測的屬性**<br>&#x200B;此修正可解決編輯活動會自動重新引入使用者先前已移除的自動偵測屬性的問題。 重新開啟活動以進行編輯時，系統錯誤地還原了移除的屬性，導致[!UICONTROL 屬性清單]中的行為不一致和混淆。 此更新可確保在移除自動偵測到的屬性後，該屬性會在所有後續編輯期間保持被移除狀態，且除非使用者明確將其新增回，否則其不會重新出現。 | TGT-54182 |
| 屬性 | **若已移除，請勿新增自動偵測的屬性**<br>&#x200B;此修正可確保一旦使用者從活動中手動移除自動偵測的屬性，系統就不會在活動編輯器中的後續導覽期間重新引入該屬性。 先前，如果使用者取消選取自動偵測的屬性，並移至[!UICONTROL 鎖定目標]步驟，然後返回[!UICONTROL 體驗]，則編輯器會根據活動編輯器狀態片段中儲存的自動偵測清單重新填入移除的屬性。 更新後的邏輯現在會將自動偵測到的屬性與~ActivityState~磁碟片段中的目前屬性進行比較，並防止重新加入使用者已移除的任何自動偵測到的屬性。 這會產生跨步驟的一致行為並尊重使用者意圖。 | TGT-54181 |
| 屬性 | **將自動偵測到的文字新增至屬性清單**<br>&#x200B;此增強功能會更新[!UICONTROL 屬性清單]，以清楚標示系統自動偵測到的任何屬性。 當自動偵測的屬性也出現在使用者可見的[!UICONTROL 屬性清單]中時，它現在會使用~ActivityEditorSlice~狀態中儲存的值，在其名稱旁邊顯示「（自動偵測）」文字。 這反映了舊版UI的行為，並幫助使用者輕鬆區分手動選取的屬性和自動識別的屬性。 | TGT-54120 |
| 屬性 | **將自動偵測的[!UICONTROL 屬性]新增至狀態**<br>&#x200B;此更新可確保~ActivityEditorSlice.ExperienceEditor~狀態一致地維護所有自動偵測的屬性ID的最新清單，這些屬性ID是從Web編輯器傳遞至Activity [!UICONTROL 體驗]索引標籤的。 每次使用者導覽至[!UICONTROL 體驗]索引標籤時，都會使用任何新偵測到的屬性重新整理狀態，同時避免重複專案，確保準確追蹤且可靠的下遊行為。 | TGT-54119 |
| 推薦 | **[!UICONTROL 環境]下拉式清單僅顯示100個結果**<br>&#x200B;此修正解決具有超過100個環境的客戶在[!UICONTROL Recommendations]內的[!UICONTROL 環境]下拉式清單中只能看到前100個專案的限制。 基礎GraphQL查詢(~getEnvironmentsV2~)已使用100的硬式編碼頁面大小進行分頁，導致UI即使有其他頁面可用，也只顯示部分清單。 對於擁有超過100個環境的客戶，此問題會導致缺少選項和不完整的選擇體驗。 更新會增加上限，因此所有環境都會傳回和顯示，確保完整可見性（無論環境計數為何）。 | TGT-53903 |
| 報表 | **修正[!UICONTROL 報表]箭頭未明確指出可擴充欄的問題**<br>&#x200B;修正報表表格未明確顯示可在更新的UI中擴充其他欄的問題。 在欄標題附近的[!UICONTROL 報表]箭頭新增了消失的工具提示，以幫助客戶瞭解有更多欄可用。 | TGT-53479 |
| 檢視 | **無法刪除套用至檢視表的修改**<br>&#x200B;此修正解決使用者無法刪除活動內修改的問題，除非修改已先重新套用至其他檢視表。 編輯活動時（例如活動ID 302467），嘗試刪除任何修改都沒有效果，導致使用者無法移除不需要的變更。 不過，使用「套用至更多檢視」重新套用修改並指派給`Page Load`事件後，刪除突然如預期般運作。 | TGT-54088 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **[!UICONTROL 體驗片段]名稱在新的VEC UI**<br>&#x200B;中被截斷 | TGT-54312 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **無法對[!UICONTROL 收入]量度使用[!UICONTROL 進階設定]**<br>&#x200B;此修正解決在[!UICONTROL 目標與設定]中[!UICONTROL 收入]量度設定[!UICONTROL 進階設定]時，使用者遇到403「存取遭拒」錯誤的問題。 新增與主要目標繫結的相依性條件時發生問題；後端不正確地要求編輯者許可權，即使使用者已經有足夠的許可權可建立和編輯活動。 因此，儘管設定有效，儲存活動仍會失敗。 更新會更正許可權檢查，使具有適當存取許可權的使用者可以成功新增收入量度相依性，而不會觸發禁止的資源錯誤。 | TGT-54092 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **修正[新增]按鈕未套用至所選取影像的問題**<br>&#x200B;修正客戶在活動建立程式中選取或更新影像時，無法新增特定影像的問題。 例如，當客戶搜尋特定資產時，搜尋&quot;ipp&quot;時傳回的影像，按一下[!UICONTROL 新增]按鈕未套用選取的影像，且未建立任何修改。 選取其他影像（例如`Homepage-banner-1-moz.jpg`）可繼續如預期運作。 此更新可確保所有有效影像都能在更新後的UI中一致地套用。 | TGT-53610 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **修正刪除URL條件會重設目標量度組態的問題**<br>&#x200B;修正移除[!UICONTROL 目標]量度中的單一URL條件會導致整個組態在更新的UI中重設的問題。 當客戶嘗試刪除[!UICONTROL 轉換] > [!UICONTROL 已檢視頁面]下儲存的URL條件時，目標型別意外地切換為[!UICONTROL 已檢視Mbox]，且先前設定的所有設定都已移除。 此更新可確保只刪除選取的URL條件，而其餘的所有目標設定都會保持不變。 | TGT-53271 |
| [!UICONTROL 視覺化體驗撰寫器] (VEC) | **修正搜尋未檢視子資料夾的問題**<br>&#x200B;修正搜尋優惠未從更新UI的子資料夾傳回結果的問題。 客戶只有在手動導覽至儲存選件的資料夾時，才能找到選件，導致搜尋行為與API功能不一致。 搜尋現在支援遞回檢視資料夾，因此客戶可以找到選件，而無需個別開啟每個資料夾。 | TGT-51954 |

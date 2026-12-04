---
keywords: 視覺化體驗撰寫器選項；體驗撰寫器選項；體驗選項；編輯文字；編輯html；編輯文字/html；編輯背景顏色；背景顏色；插入元素；編輯連結；連結；視覺化體驗撰寫器連結；編輯css類別；CSS類別；交換選件；選件交換；交換影像；影像交換；移除專案；專案移除；隱藏專案；重新排列；移動元素；元素移動；調整元素大小；元素大小；展開選取範圍；導覽至此連結；導覽連結；導覽；連結；復原；還原/重做；自訂事件；網頁元件；選件決定；選件決策
description: 探索[!DNL Adobe Target] [!UICONTROL 視覺化體驗撰寫器] (VEC)中可用的選項。
title: 可視化體驗撰寫器選項
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# [!UICONTROL 視覺化體驗撰寫器]選項 {#vec-options}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解更新的[!DNL Adobe Target]視覺化體驗撰寫器&#x200B;**(VEC)的選項：導軌、**&#x200B;[!UICONTROL &#x200B;設計&#x200B;]&#x200B;**畫布、影像、文字和HTML的編輯選項，以及DOM路徑。**

>[!ENDSHADEBOX]

更新的&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)已在[!DNL Adobe Target Standard/Premium] 25.2.1版本中引入。 此頁面說明其介面和提供的選項。

>[!TIP]
>
>若要瞭解更新的VEC與舊版VEC有何不同，請參閱[視覺化體驗撰寫器變更](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)。

>[!IMPORTANT]
>
>更新的&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;需要[!DNL Adobe Experience Cloud] [[!UICONTROL Visual Editing Helper]擴充功能](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)，此擴充功能可在[!DNL Chrome Web Store]上取得。

VEC會在建立或編輯活動時開啟。

![可視化體驗撰寫器 (VEC)](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## VEC UI總覽

以下小節說明&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動的更新VEC選項。 可用選項會因活動型別而異。

### [!UICONTROL 體驗]邊欄

VEC左側的&#x200B;**[!UICONTROL 體驗]**&#x200B;邊欄會管理活動的體驗：它會檢視、建立、重新命名和移除體驗。

![體驗邊欄](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

**[!UICONTROL 體驗]**&#x200B;邊欄中有以下選項：

* **檢視體驗**：按一下體驗，即可在&#x200B;**[!UICONTROL 設計]**&#x200B;畫布中顯示。
* **新增體驗**：按一下&#x200B;**[!UICONTROL 新增]**&#x200B;圖示（![新增圖示](/help/main/assets/icons/Add.svg)）以建立體驗，然後視需要加以設定。
* **重新命名體驗**：按一下&#x200B;**[!UICONTROL 重新命名]**&#x200B;圖示（![重新命名圖示](/help/main/assets/icons/Rename.svg)）以顯示&#x200B;**[!UICONTROL 重新命名體驗]**&#x200B;對話方塊。 指定新名稱，然後按一下[儲存]。**&#x200B;**
* **複製、刪除或重新導向體驗**：按一下&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmall.svg) ），然後選擇&#x200B;**[!UICONTROL 複製]**、**[!UICONTROL 刪除]**&#x200B;或&#x200B;**[!UICONTROL 重新導向至URL]**。

### 活動設定/設定 {#settings}

按一下&#x200B;**[!UICONTROL 設計]**&#x200B;畫布頂端的&#x200B;**[!UICONTROL 設定]**&#x200B;圖示（![設定圖示](/help/main/assets/icons/Setting.svg)）以顯示活動屬性功能表。

![活動設定選項](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

可使用下列選項:

* **[!UICONTROL 屬性]**：將屬性指派給活動或從活動中移除屬性。 **[!UICONTROL 屬性]**&#x200B;是[[!DNL Target Premium]](/help/main/c-intro/intro.md#premium)功能。 如需詳細資訊，請參閱[企業使用者權限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)。
* **[!UICONTROL 頁面傳送]**：在網站的類似頁面上傳送相同的體驗。 此選項適用於共用範本或類似元素的頁面，以測試類似結構化的頁面元素或整個網域的變數。 如需詳細資訊，請參閱[在類似頁面上包含相同體驗](/help/main/c-experiences/c-visual-experience-composer/temtest.md)。
* **[!UICONTROL 網站偏好設定]**：設定網站偏好設定，以指定[!DNL Target]如何產生CSS選取器。 如需詳細資訊，請參閱[設定[!UICONTROL 視覺化體驗撰寫器]](/help/main/administrating-target/visual-experience-composer-set-up.md)中的&#x200B;_CSS選取器_。
* **新增其他頁面**：將頁面新增至活動，以建立多頁活動，數個頁面的劇本說明，每個頁面都有專屬的設計。 如需詳細資訊，請參閱[多頁活動](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md)。
* **單一對象**：將單一對象用於活動。
* **多個對象**：將多個對象指派給活動。 按一下「新增對象」圖示（ ![新增圖示](/help/main/assets/icons/Add.svg) ），然後從清單中選取一或多個對象。 對象也可以是從&#x200B;**[!UICONTROL 新增對象]**&#x200B;對話方塊中[合併](/help/main/c-target/combining-multiple-audiences.md)或[建立](/help/main/c-target/c-audiences/create-audience.md)。

### [!UICONTROL 設計]/[!UICONTROL 瀏覽]模式

使用&#x200B;**[!UICONTROL 設計]**&#x200B;畫布頂端的&#x200B;**[!UICONTROL 設計]**/**[!UICONTROL 瀏覽]**&#x200B;切換功能，可在設計模式和瀏覽模式之間切換。

![設計和瀏覽切換](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

**[!UICONTROL 瀏覽]**&#x200B;模式瀏覽網站，以挑選要更新的檢視或頁面。 **[!UICONTROL 設計]**&#x200B;模式新增或編輯變更。

### [!UICONTROL 復原]/[!UICONTROL 取消復原]

按一下「**[!UICONTROL 復原]**」圖示（「![復原」圖示](/help/main/assets/icons/Undo.svg)）以復原變更。

VEC中的![復原圖示](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

若要重做動作，請展開&#x200B;**[!UICONTROL 復原]**/**[!UICONTROL 重做]**&#x200B;按鈕群組並選擇&#x200B;**[!UICONTROL 重做]**。

### [!UICONTROL 元件]邊欄 {#components}

**[!UICONTROL 元件]**&#x200B;邊欄將元件插入網頁。 您可以視需要編輯插入的元件。

![元件邊欄](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>當&#x200B;**[!UICONTROL 修改]**&#x200B;邊欄顯示在此區域而非&#x200B;**[!UICONTROL 元件]**&#x200B;邊欄時，請按一下&#x200B;**[!UICONTROL 顯示元件]**&#x200B;圖示（![顯示元件圖示](/help/main/assets/icons/Add.svg)）。 **[!UICONTROL 「顯示元件」]**&#x200B;圖示和&#x200B;**[!UICONTROL 「顯示修改」]**&#x200B;圖示（![「顯示修改」邊欄](/help/main/assets/icons/History.svg)）可作為切換來顯示適當的選項。
>
>若要收合&#x200B;**[!UICONTROL 元件]**&#x200B;邊欄並放大&#x200B;**[!UICONTROL 設計]**&#x200B;畫布，請在邊欄開啟時按一下&#x200B;**[!UICONTROL 顯示元件]**&#x200B;圖示（![顯示元件圖示](/help/main/assets/icons/Add.svg)）。

若要新增元件至體驗：

1. 按一下要新增的元件，將其反白顯示。

   可用的元件會分組為邏輯容器：

   * **[!UICONTROL 基本]**
     * **[!UICONTROL 分隔線]**
     * **[!UICONTROL HTML]**
     * **[!UICONTROL 影像]**
   * **[!UICONTROL 文字]**
     * **[!UICONTROL 標題]**
     * **[!UICONTROL 段落]**
     * **[!UICONTROL 連結]**
   * **[!UICONTROL 動態]**
     * [[!UICONTROL 建議]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL 體驗片段]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL HTML選件]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. 將元件拖曳到&#x200B;**[!UICONTROL 設計]**&#x200B;畫布中的現有頁面元素上。
1. 選擇取代選取的元素，或將元件插入其之前或之後。

### [!UICONTROL 修改]邊欄

若要開啟&#x200B;**[!UICONTROL 修改]**&#x200B;邊欄，請按一下&#x200B;**[!UICONTROL 元件]**&#x200B;邊欄中的&#x200B;**[!UICONTROL 顯示修改]**&#x200B;圖示（![顯示修改邊欄](/help/main/assets/icons/History.svg)）。

![修改邊欄](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>**[!UICONTROL 顯示元件]**&#x200B;圖示（![顯示元件圖示](/help/main/assets/icons/Add.svg)）和&#x200B;**[!UICONTROL 顯示修改]**&#x200B;圖示（![顯示修改邊欄](/help/main/assets/icons/History.svg)）可作為切換來顯示適當的選項。
>
>若要收合&#x200B;**[!UICONTROL 修改]**&#x200B;邊欄並放大&#x200B;**[!UICONTROL 設計]**&#x200B;畫布，請在邊欄開啟時按一下&#x200B;**[!UICONTROL 顯示修改]**&#x200B;圖示。

**[!UICONTROL 修改]**&#x200B;邊欄會顯示&#x200B;**[!UICONTROL 視覺化體驗撰寫器]** (VEC)中對頁面所做的所有變更，並允許其他變更，例如CSS選取器、Mbox和自訂程式碼。

按一下邊欄標題中的&#x200B;**[!UICONTROL 更多選項]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmall.svg)）以新增修改、刪除所有修改或刪除所有無效修改。 按一下&#x200B;**[!UICONTROL Select]**&#x200B;以執行大量作業： **[!UICONTROL 套用至所有頁面]**&#x200B;或&#x200B;**[!UICONTROL 刪除]**。

按一下修改旁的&#x200B;**[!UICONTROL 更多選項]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmall.svg)）以檢視其資訊、將其刪除或套用至更多檢視。

### [!UICONTROL 設計]畫布

**[!UICONTROL 設計]**&#x200B;畫布可選取檢視區，包括符合熒幕大小、**[!UICONTROL 案頭]**、**[!UICONTROL 平板電腦]**、**[!UICONTROL 行動裝置橫向]**&#x200B;和&#x200B;**[!UICONTROL 行動裝置縱向]**。 依預設，畫布會配合頁面與熒幕，以及[管理](/help/main/administrating-target/visual-experience-composer-set-up.md)區段中定義的檢視區。

![檢視區選項](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

按一下縮放圖示以放大（ ![放大圖示](/help/main/assets/icons/ZoomIn.svg) ）或縮小（ ![縮小圖示](/help/main/assets/icons/ZoomOut.svg) ）。

按一下&#x200B;**[!UICONTROL 設計]**&#x200B;畫布中的頁面元素會開啟包含該元素型別可用選項的功能表，並在頁面底部顯示用於導覽頁面結構的DOM路徑。

VEC會將其動作分組為功能表選項，以加速工作：

![VEC 選項功能表](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>可用的選項取決於活動型別以及已建立或編輯的元素。 如需在&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動中編輯影像和選件的詳細資訊，請參閱[使用[!UICONTROL 設計]畫布](#design)編輯元素。

### [!UICONTROL 屬性]邊欄

**[!UICONTROL 屬性]**&#x200B;邊欄會編輯所選專案的屬性，不論是HTML專案或[!DNL Target]專屬的物件，例如建議或選件。

![屬性邊欄](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

邊欄頂端的圖示可編輯HTML程式碼，或刪除、複製或隱藏元素。 產生的變更會出現在&#x200B;**[!UICONTROL 修改]**&#x200B;邊欄中。

若要放大&#x200B;**[!UICONTROL 設計]**&#x200B;畫布，請收合邊欄右側具有&#x200B;**[!UICONTROL 顯示/隱藏屬性]**&#x200B;圖示（![屬性圖示](/help/main/assets/icons/Propertie.svg)）的&#x200B;**[!UICONTROL 屬性]**&#x200B;邊欄。 再次按一下圖示以顯示邊欄。

## 使用[!UICONTROL 設計]畫布編輯元素 {#design}

**[!UICONTROL 設計]**&#x200B;畫布搭配&#x200B;**[!UICONTROL 元件]**、**[!UICONTROL 修改]**&#x200B;和&#x200B;**[!UICONTROL 屬性]**&#x200B;導軌，提供建立活動體驗的工具。 以下各節說明如何編輯影像和文字。

影像和文字在&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動中共用VEC的下列部分：

* **[!UICONTROL 元件]框架**：選取左側框架中的元件，插入[[!UICONTROL 元件]邊欄](#components)區段中列出的元素。
* **框架頂端的圖示**：編輯HTML （![插入HTML圖示](/help/main/assets/icons/Code.svg)）、複製元素（![重複圖示](/help/main/assets/icons/Duplicate.svg)）、刪除元素（![刪除圖示](/help/main/assets/icons/Delete.svg)）或隱藏元素（![隱藏圖示](/help/main/assets/icons/VisibilityOff.svg)）。 如需有關編輯HTML的詳細資訊，請參閱[編輯HTML](#html)。
* **[!UICONTROL 屬性]窗格**：右側的窗格會設定專案的其他屬性。

### 影像選項

在&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動中選取影像時，VEC看起來類似下圖：

已選取影像的![VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

影像頂端的功能表會執行下列動作：

* 插入連結（ ![插入連結圖示](/help/main/assets/icons/Link.svg) ）。
* 變更影像（ ![選擇影像圖示](/help/main/assets/icons/Images.svg) ）。
* 新增個人化（![新增Personalization圖示](/help/main/assets/icons/PersonalizationField.svg) ）。
* 刪除影像（ ![刪除圖示](/help/main/assets/icons/Delete.svg) ）。

右方框架中的選項會執行下列動作：

* 編輯CSS類別。
* 設定影像的屬性（來源、標題、替代文字）。
* 編輯連結URL
* 設定影像的大小（高度和寬度）。 按一下&#x200B;**[!UICONTROL 顯示進階選項]**，設定最小和最大大小、寬度、高度、溢位和物件大小。
* 設定影像在頁面上的位置（絕對、固定、相對、靜態或粘著）。
* 設定元素的間距，包括邊界和邊距。
* 設定元素的效果（不透明度）。 按一下&#x200B;**[!UICONTROL 「顯示進階選項」]**&#x200B;來設定影像的棕褐色、灰階、對比、亮度和模糊值。 也可以反轉或旋轉影像。
* 設定影像的內嵌樣式。

### 文字選項

在&#x200B;**[!UICONTROL A/B測試]**&#x200B;活動中選取文字時，VEC看起來類似下圖：

已選取文字的![VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

按一下&#x200B;**[!UICONTROL 顯示修改]**&#x200B;圖示（![顯示修改圖示](/help/main/assets/icons/History.svg)）以顯示體驗的修改。

文字元素頂端的功能表會執行下列動作：

* 設定文字的屬性（標題層級、段落、區塊引號或等寬）。
* Select文字的色彩（ ![文字色彩圖示](/help/main/assets/icons/TextColor.svg) ）。
* 設定文字的屬性（粗體、斜體、底線或刪除線） （ ![選擇文字屬性圖示](/help/main/assets/icons/Text.svg) ）。
* 設定文字的對齊方式（靠左、置中、靠右或左右對齊） （ ![文字對齊方式圖示](/help/main/assets/icons/TextAlignCenter.svg) ）。
* 插入連結（ ![插入連結圖示](/help/main/assets/icons/Link.svg) ）。
* 以HTML選件[體驗片段](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)或[建議](/help/main/c-recommendations/recommendations-as-an-offer.md)取代內容。
* 編輯HTML （![插入HTML圖示](/help/main/assets/icons/Code.svg) ）。
* 新增個人化（![新增Personalization圖示](/help/main/assets/icons/PersonalizationField.svg) ）。
* 刪除文字（ ![刪除圖示](/help/main/assets/icons/Delete.svg) ）。

右方框架中的選項會執行下列動作：

* 編輯CSS類別。
* 設定文字的背景顏色和影像。
* 設定文字的印刷樣式（標題樣式、字型大小、字型粗細、行高、對齊方式、文字顏色和文字樣式：粗體、斜體、加底線或刪除線）。
* 設定清單，包括專案符號、編號或A、B、C。
* 選擇邊框顏色。
* 設定文字方塊的大小（高度和寬度）。 按一下&#x200B;**[!UICONTROL 顯示進階選項]**，設定最小和最大大小、寬度、高度、溢位和物件大小。
* 設定文字方塊在頁面上的位置（絕對、固定、相對、靜態或粘性），並設定從上、右、下和左的畫素數量。
* 設定元素的間距，包括邊界和邊距。
* 設定元素的效果（不透明度）。 按一下&#x200B;**[!UICONTROL 「顯示進階選項」]**&#x200B;來設定棕褐色、灰階、對比、亮度和模糊值。 也可以反轉或旋轉文字。
* 設定內嵌樣式。

## 編輯HTML {#html}

HTML編輯器會處理HTML程式碼和自訂JavaScript，您可以編輯和插入這些程式碼。

**[!UICONTROL A/B]**&#x200B;和&#x200B;**[!UICONTROL 體驗鎖定目標]**&#x200B;活動可提供文字和HTML的RTF格式，例如字型、字型樣式、文字對齊方式和其他標準選項。 修改HTML時，程式碼檢視和豐富編輯檢視都可供使用。

以下是可巢狀的 HTML5 標記:

| 標記 | 允許的巢狀標記 |
| --- | --- |
| `<a>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>` |
| `<ins>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>` |
| `<del>` | `<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>` |
| `<label>` | `<p>` |

## 使用DOM路徑導覽元素 {#dom-path}

按一下頁面上的元素會開啟VEC選項功能表，並在頁面底部顯示對應的DOM路徑。

![DOM 路徑](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

當DOM路徑未顯示時，請按一下&#x200B;**[!UICONTROL 顯示DOM]**&#x200B;圖示（ ![顯示DOM圖示](/help/main/assets/icons/LayersBringToFront.svg) ）。

DOM路徑會顯示所選元素的型別、ID和類別。 在路徑中向上或向下移動會選取所需的父項、同層級專案或子項元素。

設定[點擊追蹤](/help/main/c-activities/r-success-metrics/click-tracking.md)時，也可使用 DOM 路徑功能。

## 有關已更新UI的更多資訊

* [[!DNL Target Standard/Premium] 25.2.1 （2025年2月17日）發行說明](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2)： **[!UICONTROL 活動]**、**[!UICONTROL Recommendations]**&#x200B;和&#x200B;**[!UICONTROL Visual Experience Composer]** (VEC)在[!DNL Target]中的主要UI變更摘要。
* [[!DNL Target Standard/Premium] 25.1.1 （2025年1月9日）發行說明](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1)： **[!UICONTROL 選件程式庫]**&#x200B;在[!DNL Target]中的主要UI變更摘要。
* [瞭解 [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md)：熟悉[!DNL Target]的簡短概觀，其中包含更深入資訊的連結和逐步指示。
* [[!UICONTROL 視覺化體驗撰寫器]變更](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)：舊版和更新版VEC之間的差異。
* [[!DNL Target] UI更新常見問題集](/help/main/c-intro/updated-ui-faq.md)：有關新[!DNL Target] UI和&#x200B;**[!UICONTROL Visual Experience Composer]** (VEC)的常見問題解答，包括導覽變更、功能位置以及暫時性UI版本切換的淘汰。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}

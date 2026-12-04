---
keywords: 歡迎套件;target 歡迎套件;介紹;簡介;開始
description: 開始使用Adobe [!DNL Target]中的第一個活動，以取得投資報酬率。
title: 第 7 章：建立和執行第一個 [!DNL Target] 活動
feature: Overview
role: User
level: Beginner
exl-id: 4d07b088-a577-4c82-b35f-18d0be8428d8
TQID: 'https://experienceleague.adobe.com/q9wWzcT6SV-CjcPBnxGmf4Nqwh8hIFBclxBo5O8nQ-M'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1596'
ht-degree: 13%
---

# 第 7 章：建立和執行第一個 [!DNL Target] 活動 {#welcome-kit-7}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何選擇路線、產生構想，以及使用Activity Planner規劃第一個[!DNL Target]活動，然後再建置和啟動它。

>[!ENDSHADEBOX]

網站、行動網站或行動應用程式的前[!DNL Target]個活動不需要過於複雜，但可提供快速的投資報酬率，並顯示使用[!DNL Target]進行測試和個人化的潛力。 視組織及其重點而定，第一個活動有三個路徑。

第一個活動的關鍵是要建立要改善的業務量度基準，例如收入、點進、表單提交或完成的註冊。 在A/B測試中，目前的體驗或選件通常可用作「控制」，而該體驗或選件的變體影響會針對其進行測量。 使用大部分的個人化活動時，目前體驗的效能最好在個人化版本啟動前決定。 這可讓您測量個人化的影響。

## 選擇第一個活動的路由

### 方法 1：對所有訪客流量進行 A/B 測試

基本[A/B測試活動](/help/main/c-activities/t-test-ab/test-ab.md)會針對一或多個其他變數來測試選件或體驗的一個變數，以檢視訪客偏好的變數。 當只需要成功變體時，AI可以在A/B測試設定工作流程的第二個步驟中選取[自動分配](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)，以更快提供結果。

範例：一家媒體公司在其網站或行動網站首頁上測試其目前的贈品訂閱方案，以瞭解哪些變化可讓更多訪客購買贈品訂閱。 使用自動分配時，活動會在測試執行時將更多流量移至成功變體。 否則，成功體驗會在測試結束後手動即時推送。

### 方法 2：個人化至特定的客群

[體驗鎖定目標](/help/main/c-activities/t-experience-target/experience-target.md) (XT)活動會鎖定特定對象，而已知該對象對於能夠引起共鳴的選件或體驗非常有價值。

範例：一家航空公司以鉑級會員為目標，提供特別優惠，將他們下次購買航班時的點數加倍，以獎勵他們，並進一步提高客戶忠誠度。

### 方法3：套用AI和自動化以大規模個人化個別訪客

在A/B測試設定工作流程的第二個步驟中選取[自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md)，AI驅動的活動便可為每位訪客提供數種體驗中最佳的體驗。 如果不知道哪些體驗會引起不同訪客的共鳴，針對第一個活動使用自動鎖定目標會很有用。 透過自動鎖定目標，機器學習會即時評估預測屬性並加以評分，並決定訪客的哪些屬性對決定要提供哪些體驗最為重要。

範例：銷售多種手機品牌和機型的電信公司開啟自動鎖定目標，使用自動化和機器學習來判斷其首頁或行動應用程式開啟畫面上的4種不同體驗或產品建議中，哪一種最能引起廣大訪客的共鳴。

## 產生活動構想

可以使用基本按鈕顏色或副本變更測試，但顯示[!DNL Target]如何移動重要業務量度的測試更有價值。 理想情況下，活動也會吸引C-suite主管和業務單位領導者的注意。

以下是一些提出活動構想的方法，這些構想易於實施，但可產生重大的業務影響：

* **使用已知的。** 客戶可能已經很熟悉，他們很清楚什麼會與之引起共鳴。 使用您的分析解決方案。
* **使用分析解決方案。** 尋找客戶在網站上退出購買流程或跳離頁面的位置。 請先檢閱頁面，並假設可能導致這些頁面退出的原因，然後再採取所需的動作。
* **使用觀察。** 檢視網站上的幾個關鍵頁面，並運用直覺來識別需要改進的專案。 產品詳細資料頁面可能太擁擠、太勞累，請簡化。 可能很難找到購買按鈕，請將它移至更顯眼的位置。
* **檢視競爭者。** 快速檢視競爭者網站，可能會發現設計、選件、復本和其他在推動業務成果方面看似非常有效的元素。 考慮在網站上嘗試這些方法的方法。
* **使用客戶意見回饋。** 客戶可能透過線上調查或客戶服務電話建議改善其體驗。 找出幾個人提到的痛點，並提出可能消除它的體驗。

建議的測試構想應可加以解釋，最好是搭配資料，說明為何可改善客戶體驗及對業務而言重要的量度。

## 使用活動規劃工具計畫活動

[Adobe Target活動規劃師](/help/main/assets/activity-planner.pdf)已作為獨立PDF納入，可以一次又一次地儲存和使用。 按一下連結以檢視PDF檔案，然後按一下滑鼠右鍵即可下載。 必須完成供需規劃員的每個區域，才能執行有效活動。 當與他人腦力激盪想法以進行測試和個人化活動時，請使用規劃師。

![Adobe Target 活動規劃師](/help/main/c-intro/assets/activity-planner.png)

下列清單說明規劃師各區域的思維型別：

* **有什麼可以改善的？**

  Select要改善的頻道或接觸點。 新增項目的 URL 或加以說明。 在此情況下，請新增已規劃測試變數或個人化體驗之網頁的URL。

* **您的假設是什麼？**

  清楚說明目前網頁體驗的問題，包括任何用於識別問題的資料或來源。 說明計畫變更的專案，以及認為變更會改善客戶體驗的原因。 最後，解釋預期的結果，並描述相信新體驗能帶來的業務價值（以業務成功量度衡量）。

* **需要哪種型別的活動？**

  Select要執行的活動型別的核取方塊。 [Target活動型別](/help/main/c-activities/target-activities-guide.md)和[第2章：Target總覽](/help/main/c-intro/target-welcome-kit-2.md)說明可用的不同活動型別。

* **目標對象是誰？**

  例如，在具有控制體驗和變體的A/B測試中，可以包含整個訪客人口。 預設情況下，[!DNL Target] 將 50% 發送給控制項，50% 發送給變體。 個人化時，請說明要個人化的目標對象。 使用AI時，請注意AI會個人化個人。 假設應說明為什麼為活動選擇特定對象（如果已選擇對象）。

* **測量活動影響的主要和次要量度為何？**

  說明可指出活動成功的業務量度，例如每位訪客增加收入(RPV)、轉換率或平均訂單值(AOV)。 將影響與業務盈虧底線聯絡得越緊密越好，因此將影響與收入聯絡起來是理想之選。

  次要量度會遵循相同方法。 Select有助於測量活動對業務影響的量度。

* **需要涉及哪些資源和團隊？**

  如果活動需要設計人員、網頁開發人員或資料分析人員的協助，請記載到這裡，說明每個人在活動過程中需要做什麼。

* **如果執行測試，此測試需要執行多久才能達到重要程度？**

  測試族群中必須有特定數量的訪客，才能從測試中得出統計上顯著的結論。 例如，如果只有兩個參與者，就不會對結果有太大信心。

  [!DNL Target]依賴統計原則來判斷測試結果在統計上是否有效。 [!DNL Adobe Target] [樣本大小電腦](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6)可協助根據結果中所需的信賴度來判斷測試的執行時間。 按一下供需規劃員此方塊中的&#x200B;**[!UICONTROL 深入瞭解]**&#x200B;連結，以開啟並使用計算器。

* **此活動有多重要？**

  任何組織都沒有無限的資源來執行其想要的所有測試和個人化活動。 使用此區域可指派數字（例如從1到5）或標籤（例如低、中或高），以反映活動對業務的相對重要性。 在許多情況下，活動會透過考量設定的投入程度、時間和成本來排定優先順序，也會比對它可能產生的收益程度進行設定。

* **結果為何？**

  活動完成後，請記錄結果，將其連結至原始假設、活動中使用的任何重要對象，以及上述主要和次要成功量度。 [第8章：傳達您的活動結果](/help/main/c-intro/target-welcome-kit-8.md)說明如何傳達這些結果。

* **活動中需要改進哪些內容？ 後續步驟為何？**

  活動結果通常會提供後續動作的深入分析。 如果體驗變化非常成功，或許值得將其硬式編碼到網站中。 您或許有機會將此成功套用至其他類似頁面。 結果也可能指向改善頁面上客戶體驗所需的更多工作。 使用此區域記錄活動中的關鍵學習內容，以及根據這些學習內容將執行的操作。

## 開啟Target並建立及啟動活動

活動規劃工具完成後，在[!DNL Target]中建立活動。 在[!DNL Target]中，可以在[視覺化體驗撰寫器](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md#vec-overview)中修改網頁。 如需逐步指示，請參閱[建立A/B測試活動](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md#create-ab-activity)。

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-7.md}}

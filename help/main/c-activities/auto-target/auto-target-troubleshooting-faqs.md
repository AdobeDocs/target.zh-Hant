---
keywords: 自動鎖定目標;鎖定目標;流量分配;常見問答;faq;疑難排解;疑難排解;流量
description: 探索有關[!UICONTROL 自動鎖定目標]活動的疑難排解主題和常見問題。
title: 如何疑難排解[!UICONTROL 自動鎖定目標]活動？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Auto-Target
role: User
level: Intermediate, Experienced
exl-id: 934f738e-560a-4847-9608-432ecfa2afe7
TQID: 'https://experienceleague.adobe.com/LXOa1Ma0y8VbncCPN1Az33p-GDsd-bW-BDqJjSGbVQU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1841'
ht-degree: 10%
---
# [!UICONTROL 自動鎖定目標]常見問題集和疑難排解 {#auto-target-faqs}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;尋找有關&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動的常見問題解答，以及常見問題的建議解決方案。

>[!ENDSHADEBOX]

此頁面回答常見問題(FAQ)，並說明[!DNL Adobe Target]中&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動的疑難排解步驟。

## 常見問題集 {#section_5C120A2B11D14D9BAF767BBAB50FED23}

使用&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動時，請查詢下列問題和答案。

+++ 設定[!UICONTROL 自動鎖定目標]活動的最佳實務是什麼？

* 決定每次造訪&#x200B;**[!UICONTROL 收入]** (RPV)成功量度的商業值是否值得額外的流量需求。 相較於轉換，RPV通常需要每個體驗至少1,000次轉換，活動才能運作。
* 在開始活動之前，根據您的目標，決定控制與個人化體驗之間的配置。
* 判斷執行&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動的頁面是否有足夠的流量，而能夠在合理的時間內建立個人化模型。
* 如果您正在測試個人化演演算法，請勿在活動上線時變更體驗，或新增或移除設定檔屬性。
* 請考慮針對您打算在&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動中使用的不同選件和位置進行A/B活動，以確定位置和選項件對最佳化目標具影響力。 如果A/B活動未展現明顯的差異，則&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;可能也無法帶來提升度。

  如果A/B測試顯示體驗之間沒有統計上的顯著差異，您考慮的選件彼此之間的差異可能不足、您選取的位置不會影響成功量度，或是轉換funnel中的最佳化目標太遠，無法受到您選取的選件影響。

* 請勿在活動期間對體驗進行重大變更。

+++

+++ Adobe是否建議以90 （控制項） / 10 （目標鎖定）的分割使用自動鎖定目標，直到建立模型為止？

最佳流量分配分割取決於您想要達成的目的。

如果您的目標是儘可能使最多的流量個人化，在活動期限內，您可以維持90%目標配置和10%控制。 如果您的目標是執行比較個人化演演算法與控制項的實驗，則50/50的分割比例最適合活動期限。

最佳實務是維持活動期限的流量分配分割，讓訪客不會在目標鎖定和控制項體驗之間切換。

<!-- 
### Do the check marks indicating a model is built for that experience update if the report date range changes?

No, check marks for model generation show only the models built to date. There is no way to go back and see when a model was completed.
-->

+++

+++ 如果訪客沒有看到[!UICONTROL 自動鎖定目標]活動就轉換，該轉換會計入我的活動中嗎？

無. 只有合格並檢視&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動的訪客才會計入報表中。

+++

+++ 我的[!UICONTROL 自動鎖定目標]活動為何沒有帶來任何提升度？

如需產生提升度所需的四個因素以及建議的解決方案，請參閱疑難排解專案[我的自動鎖定目標活動未產生任何提升度](#section_23995AB813F24525AF294D20A20875C8)。

+++

+++ 何時應該停止[!UICONTROL 自動鎖定目標]活動？

**[!UICONTROL 自動鎖定目標]**&#x200B;可用作「隨時待命」且持續最佳化的個人化。 尤其對於歷久不衰的內容，不需要停止您的&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動。

如果您想要對&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動中的內容進行重大改變，最佳實務是啟動新的活動，使其他檢閱報告的使用者不會將過去的結果與不同內容混淆或聯絡起來。

+++

+++ 模型建置需要等候多久？

在&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動中建立模型所需的時間，通常取決於流向您所選活動位置的流量，以及與您的活動成功量度關聯的轉換率。

**[!UICONTROL 自動鎖定目標]**&#x200B;不會嘗試為指定的體驗建立個人化模型，直到該體驗至少有50個轉換為止。 此外，如果建立的模型品質不佳（使用稱為AUC[&#128279;](https://en.wikipedia.org/wiki/Receiver_operating_characteristic#Area_under_the_curve)的量度對保留「測試」資料進行離線評估所決定），則模型不會用於個人化的流量。

關於在&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;中建立模型，請記住下列要點：

* 活動上線後，**[!UICONTROL 自動鎖定目標]**&#x200B;在嘗試建立模型時最多會考慮過去45天隨機提供的資料。 例如，控制流量，加上一些由演演算法截留的額外隨機提供資料。
* 當&#x200B;**[!UICONTROL 每次造訪收入]**&#x200B;是成功量度時，這些活動通常需要更多資料才能建立模型，因為造訪收入中的差異通常會高於轉換率。
* 模型是以每次體驗為基礎而建立，因此以一次體驗取代另一次體驗意味著在重建個人化模型之前，必須為新體驗收集足夠的流量（至少50次轉換）。

如果您的模型建置時間過長，請參閱[我的自動鎖定目標活動建置模型時間過長](#section_23995AB813F24525AF294D20A20875C8)。

+++

+++ 我的活動中已建立一個模型。 對該體驗的的造訪是否經過個人化？

無. 您的活動內必須建立至少兩個模型，個人化才能開始。

+++

+++ 何時可以開始檢視[!UICONTROL 自動鎖定目標]活動的結果？

至少有兩個體驗已建立模型（綠色勾號）後，您就可以開始檢視&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動的結果。

+++

+++ 是否可以指定要用來作為控制的特定體驗？

建立[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md) (AP)或[自動鎖定目標](/help/main/c-activities/auto-target/auto-target-to-optimize.md) (AT)活動時，您可以選取要用來作為控制的體驗。

此功能可讓您根據活動中設定的流量分配百分比，將整個控制流量傳送至特定體驗。 接著，您可以根據該體驗的控制流量，評估個人化流量的效能報表。

如需詳細資訊，請參閱[使用特定體驗作為控制](/help/main/c-activities/t-automated-personalization/experience-as-control.md)。

+++

+++ 我可以在[!UICONTROL 自動鎖定目標]活動中途變更目標量度嗎？

Adobe不建議您在活動中途變更目標量度。 雖然在活動期間有可能使用 [!DNL Target] UI 變更目標量度，您應該總是開始一個新的活動。 如果您在活動執行後變更目標量度，Adobe不保證會發生什麼事。

此建議適用於使用[!DNL Target]或[!DNL Analytics] (A4T)作為報告來源的&#x200B;**[!UICONTROL 自動分配]**、**[!UICONTROL 自動鎖定目標]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活動。

+++

+++ 我在執行[!UICONTROL 自動鎖定目標]活動時可以使用[!UICONTROL 重設報告資料]選項嗎？

不建議對&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動使用&#x200B;**[!UICONTROL 重設報告資料]**&#x200B;選項。 雖然此選項會移除可見的報告資料，但不會移除&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;模型中的所有訓練記錄。 不要使用&#x200B;**[!UICONTROL 重設報告資料]**&#x200B;選項，請建立新活動並停用原始活動。

此指引也適用於&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;活動。

+++

+++ 如果我從[!UICONTROL 自動鎖定目標]活動中移除單一體驗，會發生什麼情況？

[!DNL Target]會為每個體驗建立一個模型，因此移除一個體驗意味著[!DNL Target]會少建立一個模型，不會影響其他體驗的模型。

例如，假設您有一個包含八個體驗的&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動，而您不喜歡其中一個體驗的效能。 您可以移除該體驗，這不會影響其餘七個體驗的模型。

+++

## 疑難排解[!UICONTROL 自動鎖定目標] {#section_23995AB813F24525AF294D20A20875C8}

有時活動不會如預期般進行。 下列專案說明使用&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;時可能遇到的挑戰，以及建議的解決方案。

+++ 我的[!UICONTROL 自動鎖定目標]活動花費太長的時間建立模型。

幾項活動設定變更可減少建立模型的預期時間，包括&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動中的體驗數量、流向您網站的流量，以及您選取的成功量度。

**解決方案：**&#x200B;檢閱您的活動設定，並檢視您是否願意進行任何變更以提高建立模型的速度。

* 如果您的成功量度設為&#x200B;**[!UICONTROL RPV]**，可以變更為轉換嗎？ 轉換活動傾向需要較少流量來建置模型。 如果將成功量度從RPV變更為轉換，則不會遺失活動資料。
* 您的成功量度是否遠低於您的活動體驗的銷售漏斗？ 較低的活動轉換率會增加要建立模型的流量需求，因為需要最低轉換次數。
* 是否有您可以從活動中捨棄的一些體驗？ 減少活動中的體驗數量會減少建立模型的時間。
* 是否有更高流量的頁面可讓此活動更成功？ 活動位置的流量和轉換次數越多，建立模型的速度就越快。

如需模型所需時間的詳細資訊，請參閱[模型建置需要等候多久？](#section_5C120A2B11D14D9BAF767BBAB50FED23)。

+++

+++ 我的[!UICONTROL 自動鎖定目標]活動未帶來任何提升度。

**[!UICONTROL 自動鎖定目標]**&#x200B;活動需要四個因子才能產生提升度：

* 選件差異必須足以影響訪客。
* 選件必須位於對最佳化目標有所影響的位置。
* 測試中必須有足夠的流量和統計「能力」，才能偵測提升度。
* 個人化演算法必須正常運作。

**解決方案:**&#x200B;首先，請確定活動已將流量個人化。 如果沒有為所有體驗建立模型，您的&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動仍會隨機處理很大一部分的造訪，以儘快建立所有模型。 如果未建立模型，則&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;不會個人化流量。

接下來，使用簡易、非個人化的A/B測試，確定優惠方案和活動位置對整體回應率真的有產生影響。 提前計算樣本大小以確保有足夠的能力來檢視合理的提升度，並在固定期間內執行A/B測試而不停止它或進行任何變更。 如果A/B測試結果顯示一或多個體驗在統計上顯著提升，則個人化活動可能會正常運作。 即使體驗的整體回應率沒有差異，Personalization仍可運作。 通常，問題源自選件和位置對最佳化目標的影響不足以用統計顯著性偵測到。

+++

+++ 相依於轉換量度的任何量度永遠不會轉換。

這是預期中的情形。

在&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動中，轉換量度（無論是最佳化目標或事後目標）一旦轉換，即會從體驗中釋放使用者，而活動也會重新啟動。

例如，有一個活動具有轉換量度 (C1) 和另一個量度 (A1)。 A1相依於C1。 當訪客首次進入活動，且不符合轉換A1和C1的條件時，由於成功量度相依性，量度A1未轉換。 如果訪客轉換C1然後轉換A1，A1仍不會轉換，因為轉換C1時，訪客會釋放。

+++

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-auto-target-auto-target-troubleshooting-faqs.md}}

---
keywords: faq;常見問題集;analytics for target;a4T;提升度;隨選;報表產生器;可信度
description: 為[!DNL Target] (A4T)使用Analytics時，尋找提升度和可信度的相關問題解答。 A4T可為[!DNL Target]個活動啟用Analytics報告。
title: 提升度和可信度 - A4T 常見問答集
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# 提升度和可信度 - A4T 常見問答集 {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解使用[!DNL Analytics]做為[!DNL Target] (A4T)的報告來源時，提升度和可信度常見問題的解答。

>[!ENDSHADEBOX]

此頁面回答使用[!DNL Adobe Analytics]做為[!DNL Adobe Target] (A4T)的報告來源時，關於提升度和可信度的常見問題。

+++ A4T的離線計算

可以對A4T執行離線計算，但是它們需要在[!DNL Analytics]中進行資料匯出的步驟。 如需詳細資訊，請參閱[A/Bn測試中的統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

+++

+++ 如何計算提升度和可信度

**提升度**&#x200B;是控制頁結果與成功測試變體之間的百分比差異。

**信賴度**&#x200B;是以百分比表示的機率，等於`1 - p-value`，其中`p-value`是從t檢定的計算。 如需詳細資訊，請參閱[A/Bn測試中的統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)。

+++

+++ 提升度和可信度在計算量度上無法使用

提升度和可信度函式目前不支援計算量度。 [!DNL Analytics]在彙總層級計算量度，而不是在訪客層級計算。 信賴度尤其是一種訪客層級的計算。

提升度和可信度支援非計算（標準）事件。 它們會成為提升度函式中的分子。 分子不能是計算本身。 分母是標準化量度（曝光數、造訪次數或訪客）。 標準事件的部分範例包括訂購、收入、活動轉換、自訂事件1-1000等。 提升度和可信度支援常見的最佳化量度，例如轉換率（訂單/訪客）和RPV （收入/訪客）。

不支援的量度或使用案例包括：

* 平均訂購值（收入/訂購、每位訪客）。 不支援AOV，因為分子是計算量度。 建議改為考量AOV的兩個影響量度：每位訪客帶來的收入和轉換率。
* 作為標準事件總和的計算量度。 例如，您可以在十個不同的事件中追蹤10個不同的潛在客戶表單，然後將其新增在一起，以取得潛在客戶提交的總數。 若要追蹤這些事件，建議在[!DNL Analytics]中實作單一銷售機會提交事件，然後使用eVar收集銷售機會表單的型別。 此方法所需的變數較少，並確保在提升度和信賴函式中可以使用單一銷售機會提交量度。

+++

+++ A4T中的信賴度計算

[!DNL Adobe Analytics]將所有量度視為非二進位，因此計算可信度和p值的方式與在一般t測試中使用二進位量度不同。 具體來說，A4T使用的計算允許每個使用者都有連續的量度結果（不僅僅是每個使用者的1或0），因此每個體驗的變異數（或相關的標準差）必須適當地計算。 極端訂單不予考慮。 此外，信賴度計算不會針對多個選件套用Bonferroni校正。

+++

+++ Ad Hoc Analysis和Report Builder中的提升度和可信度

提升度和可信度在Ad Hoc Analysis或Report Builder中無法運作，且無法手動計算連續變數。 您可以手動計算二進位量度的值。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}

---
keywords: a/b；a/a；aa；
description: 瞭解A/A測試是什麼、為何要執行A/A測試、應執行測試多久以及如何解讀結果。
title: 什麼是A/A測試？
feature: A/B Tests
role: User
level: Intermediate
exl-id: 7489f4f5-3655-45f9-a743-651ba1c23c53
TQID: 'https://experienceleague.adobe.com/-kLz0mG8LaFqEbB-9M89vJWTFjfypupbcOQ3MjQz-jQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '915'
ht-degree: 1%
---
# A/A 測試 {#aa-testing}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解A/A測試是什麼、為何要執行A/A測試、為何會在相同的體驗之間看到提升度，以及在[!DNL Target]中執行A/A測試的最佳作法。

>[!ENDSHADEBOX]

A/A測試會在兩個相同的體驗之間分割流量，因此測試是檢查活動、實作和報告是否如預期般運作的方法。 即使如此，相同的體驗有時也會顯示提升度的差異。 瞭解為何可協助您執行測試並正確解讀結果。

## 什麼是A/A測試？ {#what-is-aa}

A/A測試與標準A/B測試的流量分配方式與您要學習的內容不同：

* **A/B測試：**&#x200B;流量已分配給兩個或更多不同的體驗。 一種體驗通常是「控制」，會針對控制項測試體驗的變化，以檢視哪個體驗會在指定量度中建立最大的提升度。 您通常想要了解轉換中的提升度。
* **A/A測試：**&#x200B;流量分配給兩個相同的體驗，通常使用50/50流量分配分割。 您的目標通常是判斷相同體驗之間的提升度是否有&#x200B;*no*&#x200B;差異。

## 為何要執行A/A測試？ {#why-aa}

某些組織在實作新的測試工具（例如[!DNL Target]）時執行A/A測試，以判斷：

* 活動已正確設定
* 程式碼已正確實作
* 報表準確

雖然很少組織執行A/A測試，但實作工具之後或執行可能影響轉換和收入的A/B測試之前，最好將這些測試當成健全性檢查實驗來執行，以建立信任。

## 相同體驗為何可顯示提升度 {#why-lift}

您可能看到某個體驗比另一個（相同）體驗提升的主要原因有二：

### 會持續監視A/A測試 {#data-peeking}

執行任何型別的測試（包括A/A測試）時，常見的問題是持續檢視結果，並在您看到統計顯著性時過早停止測試，以及宣告成功體驗。 分析人員經常會進行「資料窺視」。 資料窺視包括及早及經常檢視測試資料，同時嘗試判斷哪些體驗的執行效能較佳。 風險是過早停止測試，這可能會導致結果失效。

在A/A測試中，資料窺視通常可導致分析師看到單一體驗中的提升度，但實際上應該沒有差異，因為兩個體驗是相同的。 事實上，在連續窺視的情況下，A/A測試在測試期間的某個時間點會有&#x200B;*保證*&#x200B;顯示「統計顯著性」（也就是高於特定臨界值的信賴度，例如95%）。

### 統計顯著性會影響測試結果 {#statistical-significance}

測試的顯著性水準決定測試報告兩個不同體驗之間轉換率顯著差異的可能性，實際上並沒有實際差異。 這稱為誤判或Type I錯誤。 顯著水準是使用者指定的臨界值，而且在選擇適當顯著水準時，必須包含於測試中的誤判容許度與訪客數量之間會進行折衷。

A/A和A/B測試中常用的顯著水準是5%，這對應至95%的信賴水準（信賴水準= 100% — 顯著水準）。 95%的信賴度水準表示每次執行測試時，偵測統計顯著提升的機會為5%，即使體驗之間沒有差異亦然。

假設您想透過A/A測試達到95%的信賴水準。 在95%信賴水準下，20分之1的A/A測試可顯示轉換在統計上的顯著提升。 在90%信賴水準下，10分之一的測試在測試相同體驗時可顯示轉換的提升度。

## 最佳實務 {#best-practice}

如果您認為組織需要進行A/A測試，請注意，相同的體驗可能會暫時與控制項不同。 根據允許執行測試的時間，這可能是正常的。 假設有更多時間和訪客，差異應該會縮小。 根據測試的顯著水準，一個體驗也有可能在提升度方面顯示差異，甚至被宣告為獲勝者。

使用一般A/B測試方法：

1. 根據影響大小下限（影響對您的企業來說並不重要的最低提升度）、功率和顯著性等級，預先決定要使用的樣本大小。 **[!UICONTROL Adobe Target樣本大小電腦]**&#x200B;是重要的工具，可協助您決定要瞄準的樣本大小以及測試執行的時間長度。 請參閱[Adobe Target樣本大小電腦](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6)。

1. 在得出任何結論之前，請留出足夠的時間和訪客。 在A/A測試中，目標是在您的測試達到所需的樣本大小後&#x200B;*未*&#x200B;看到統計顯著的結果。

如需活動執行時間長短的相關資訊，以及其他實用秘訣與技巧，請參閱下列文章：

* [A/B 測試該執行多久？](/help/main/c-activities/t-test-ab/sample-size-determination.md)
* [十個常見的A/B陷阱和避免方法](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-aa-testing.md}}

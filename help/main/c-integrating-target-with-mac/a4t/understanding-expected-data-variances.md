---
keywords: 資料差異;analytics;差異;差別;a4t;analytics for target;analytics 作為報表來源
description: 瞭解Adobe [!DNL Target]與Analytics之間未使用Analytics for [!DNL Target] (A4T)時的預期資料差異，其可完全消弭資料差異。
title: Target與Analytics之間的預期資料差異
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '722'
ht-degree: 15%
---
# [!DNL Target]和[!DNL Analytics]之間的預期資料差異 {#expected-data-variances}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解使用[!DNL Analytics]且未用作報表來源(A4T)時，預期在[!DNL Adobe Target]和[!DNL Adobe Analytics]之間的資料差異。

>[!ENDSHADEBOX]

當Analytics *不是*&#x200B;用作報表來源時，應該會出現[!DNL Target]和[!DNL Analytics]之間的資料差異。 A4T 可大幅減少資料差異.

## 使用A4T時的預期資料差異 {#expected-using-a4t}

使用A4T時，活動的[!DNL Analytics]與[!DNL Target]報告都僅使用[!DNL Analytics]資料，因此[!DNL Target]活動報告中的解決方案之間沒有差異。 但是，在某些情況下，客戶會將[!DNL Target]資料與A4T整合範圍以外的[!DNL Analytics]資料進行比較，因此，會體驗本節中所述的差異問題。

A4T允許[!DNL Target]點選（頁面頂端）發生的可能性，但不允許[!DNL Analytics]點選（頁面底部）發生。 例如，訪客載入頁面，但在觸發[!DNL Analytics]呼叫之前關閉瀏覽器。 在這些情況下，A4T會從資料中排除[!DNL Target]點選。 若允許[!DNL Target]個點選（同樣位於頁面頂端）在沒有實際[!DNL Analytics]呼叫的情況下計為[!DNL Analytics]個點選，則會造成與[!DNL Analytics]中的資料集不一致（訪客膨脹等）。

如果在[!DNL Target]中設定重新導向測試以分割流量50/50 （或25/25/25/25/25等），使用者行為可能無法平均分割。 不平均的分割表示某個使用者群組無法在登入頁面上執行[!DNL Analytics]呼叫的頻率高於其他群組。 由於某個群組無法執行[!DNL Analytics]呼叫，導致該使用者的[!DNL Target]點選遭到排除，造成不均勻性。

Adobe希望在Adobe團隊致力於Adobe Experience Platform上的A4T的同時，能在未來解決這個問題。 Adobe團隊正在決定如何處理頁面上不同時間發生的這些不同事件。

## 不使用A4T時的預期資料差異 {#expected-not-using-a4t}

未使用[!DNL Analytics]作為報表來源時，預期差異取決於兩個系統的計數方式。

| 變異數 | 含義 |
|---|---|
| 15-20% | 一般，即使是類似的資料集。 |
| 35-50% | 系統若有不同計算方式則可能發生。 |
| 較高 | 有時候，差異可能更高。 |

雖然實際的資料可能會大幅不同，但趨勢通常會是一致的。 只要差異與趨勢保持一致，這些資料還是十分重要而且非常有用。 如果差異與趨勢不一致，可能表示某個設定不正確。 在此情況下，請聯絡客戶代表以尋求協助。

[!DNL Analytics] 使用的系統是根據瀏覽次數與交易，但是 使用的是以訪客為主的度量。[!DNL Target] 無論訪客何時開啟頁面，都會將其計為[!DNL Analytics]中的一次造訪，但在符合活動中設定的條件之前，[!DNL Target]不會計算該次造訪。

[!DNL Target]中的報表根據定義活動時選取的轉換mbox來顯示效能。 不過，此轉換mbox資料不會傳送至[!DNL Analytics]，其專用的轉換變數是由[!DNL Analytics]標籤實作所定義。 在需要相同資料的地方（例如，如果retailer的訂單確認頁面同時包含轉換mbox和[!DNL Analytics]購買事件），資料可能會因這些標籤的位置而有所不同。 一般而言，這兩種產品報表中的趨勢都類似。

預期的資料差異可能是因為技術與業務差異所致。

### 技術差異範例 {#section_C3B50ED2E2F9416FAC91437CF1A87369}

下列的技術差異可能造成資料差異:

* [!DNL Target]位訪客必須允許Cookie與JavaScript。
* 第一方和第三方Cookie的處理方式不同。 因此，這些Cookie型別的資料不相符。
* 標籤在頁面上的相對位置，以及訪客在頁面完全載入前退出頁面所造成的「洩漏」。
* 時區考量事項。
* 可計算裝置的差異。

### 業務差異範例 {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

下列的業務差異可能造成資料差異:

* 訪客和造訪量度之間的差異。
* 對活動進行定位會排除一些訪客。
* 多個頁面上的單一mbox，計算每個頁面上的訪客。
* 活動優先順序可包含頁面上的一些訪客，並排除其他訪客。
* 重新進入活動時，轉換一次的訪客可再次計算。
* [!DNL Analytics]會計算所有瀏覽和訪客的所有轉換次數，但[!DNL Target]只會計算活動中包含之瀏覽和訪客的轉換次數。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}

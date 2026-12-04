---
keywords: 報表；統計方法；統計計算；統計；平均值；轉換率；每位訪客帶來的收入；rpv；信賴區間；提升度；welch t測試；離線計算
description: 瞭解在[!DNL Adobe Target]中的手動[!UICONTROL A/B測試]活動中使用的統計計算。
title: 如何瞭解[!UICONTROL A/B測試]活動中使用的統計計算？
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 0%
---
# A/Bn測試中的統計計算 {#statistical-calculations}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解[!DNL Adobe Target]如何使用Welch的t-test和Bayesian方法計算手動A/Bn測試的轉換率、提升度和信賴度。

>[!ENDSHADEBOX]

本文記錄了[!DNL Adobe Target]中手動A/Bn測試使用的詳細統計計算。 它提供&#x200B;**[!UICONTROL 轉換率]**、**[!UICONTROL 轉換率的信賴區間]**、**[!UICONTROL 提升度]**、**[!UICONTROL 提升度的信賴區間]**、**[!UICONTROL 信賴度]**&#x200B;以及&#x200B;**[!UICONTROL 貝葉斯]**&#x200B;決定度量的定義。

## 統計方法

**[!UICONTROL A/B測試]** （手動）活動支援兩種統計方法，您可以在[目標與設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology)中為每個活動選取這兩種方法：

| 方法 | 詳細資料 | 可用性 |
|--- |--- |--- |
| [Welch的t檢定](#welchs-t-test) | 一種頻率方法，會根據固定樣本大小的假設測試，報告&#x200B;**[!UICONTROL 信賴]**&#x200B;百分比和信賴區間。 | 用於具有&#x200B;**[!UICONTROL 收入]**&#x200B;或&#x200B;**[!UICONTROL 參與]**&#x200B;主要目標的活動。 |
| [貝葉斯](#bayesian-statistics) | 一種將結果報告為機率的方法，例如&#x200B;**[!UICONTROL 擊敗控制項]**&#x200B;的機率以及根據每個體驗之目標量度的完整後驗分佈計算出的可信區間。 | 僅適用於主要目標量度為&#x200B;**[!UICONTROL 轉換]**&#x200B;的活動。 |

## 韋爾奇的t檢定 {#welchs-t-test}

以下各節說明報表欄位背後的計算，如下圖所示。

![顯示A/B測試活動的[!UICONTROL 轉換率]、[!UICONTROL 平均提升度和信賴區間]以及[!UICONTROL 信賴]的目標報告。](/help/main/c-reports/statistical-methodology/img/target_report.png)

### 轉換率和每位訪客帶來的收入(RPV)

下圖顯示[!DNL Target]報表中的&#x200B;**[!UICONTROL 轉換率]**、**[!UICONTROL 轉換率的信賴區間]**&#x200B;以及&#x200B;**[!UICONTROL 轉換]**&#x200B;數目。 例如，第一行顯示，體驗A的&#x200B;**[!UICONTROL 轉換率]**&#x200B;為25.81%，**[!UICONTROL 信賴區間]**&#x200B;為±7.7%，並且記錄了32次轉換。 假設有124位訪客看過該體驗，這等於32/124 = 25.81%。

<p style="text-align:center;"><img width="25%" src="img/conv_rate.png"></p>

實驗中的每個體驗&#x200B;*ν*&#x200B;的轉換率，或&#x200B;**平均值**，*μ<sub>ν</sub>*，定義為量度總和與指派給該量度的單位數之比，*N<sub>ν</sub>*：

<p style="text-align:center;"><img width="125px" src="img/mean_definition.png"></p>

在此公式中：

* *Y<sub>iν</sub>*&#x200B;是指派給指定體驗&#x200B;*ν*&#x200B;之每個單位&#x200B;*i*&#x200B;的量度值。

* 單位&#x200B;*i*&#x200B;的總和取決於計數方法的選擇：

  * 如果使用&#x200B;**[!UICONTROL 訪客]**&#x200B;做為計數方法，則每個單位都是不重複訪客，定義為活動期限內的不重複參與者。
  * 如果使用&#x200B;**[!UICONTROL 造訪]**&#x200B;作為計數方法，則每個單位都是唯一的造訪，定義為在[!DNL Target]工作階段期間體驗的唯一參與者（具有唯一的`sessionId`）。 當`sessionId`變更時，或訪客達到轉換步驟時，即會計為新造訪。
  * 如果使用&#x200B;**[!UICONTROL 活動曝光次數]**&#x200B;做為計數方法，則每個單位都是唯一的曝光次數，定義為每次訪客載入活動的任何頁面時。

### 平均值的信賴區間（轉換率）

轉換率的信賴區間是與基礎資料一致的可能轉換率範圍。

當您執行實驗時，體驗的轉換率是&quot;true&quot;轉換率的&#x200B;*預估*。 若要量化此估計中的不確定性，[!DNL Target]會使用信賴區間。 [!DNL Target]一律會報告95%的信賴區間，這表示到最後，95%的已計算信賴區間都會包含體驗的真正轉換率。

轉換率&#x200B;*μ<sub>ν</sub>*&#x200B;的95%信賴區間定義為值的範圍：

<p style="text-align:center;"><img width="30%" src="img/confidence_interval.png"></p>

平均值的標準誤差定義為：

<p style="text-align:center;"><img width="75px" src="img/se_conv_continuous.png"></p>

使用樣本標準差的無偏估計值：

<p style="text-align:center;"><img width="200px" src="img/stdev_definition.png"></p>

當行銷活動為轉換率行銷活動時（即轉換量度為二進位時），標準錯誤會減少為：

<p style="text-align:center;"><img width="150px" src="img/se_conv.png"></p>

### 提升度

下圖顯示[!DNL Target]報表中的&#x200B;**[!UICONTROL 提升度]**&#x200B;和提升度&#x200B;]**的**[!UICONTROL &#x200B;信賴區間。 數字代表提升度界限的平均值，而箭頭則反映提升度為正數或負數。 箭頭會以灰色顯示，直到信賴度超過95%為止。 信賴度超過此臨界值後，箭頭會根據提升度為正值或負值，變成綠色或紅色。

<p style="text-align:center;"><img width="35%" src="img/lift.png"></p>

體驗&#x200B;*ν*&#x200B;與控制體驗&#x200B;*ν<sub>0</sub>*&#x200B;之間的提升度是轉換率的相對「差異」，定義為：

<p style="text-align:center;"><img width="15%" src="img/lift_definition.png"></p>

個別的轉換率如上定義。 更簡單地說：

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

如果控制體驗&#x200B;*ν<sub>0</sub>*&#x200B;的轉換率為0，則沒有提升度。

### [!DNL Confidence Interval of Lift]

**[!UICONTROL 平均提升度和信賴區間]**&#x200B;資料行中的箱形圖代表提升度的平均值和95% **[!UICONTROL 信賴區間]**。 當非控制體驗的信賴區間與控制體驗的信賴區間重疊時，箱形圖就會呈現灰色。 當體驗的信賴區間高於或低於控制體驗的信賴區間時，箱形圖就會呈現綠色或紅色。

體驗&#x200B;*ν*&#x200B;與控制體驗&#x200B;*ν<sub>0</sub>*&#x200B;之間提升度的標準錯誤定義為：

<p style="text-align:center;"><img width="35%" src="img/se_lift.png" alt="量度平均值"></p>

提升度的95%信賴區間為：

<p style="text-align:center;"><img width="40%" src="img/lift_CI.png"></p>

此計算使用「差異」方法，此檔案](/help/main/assets/confidence_interval_lift.pdf)將更詳細地說明[。

### [!UICONTROL 信賴度]

[!DNL Target]報告的最後一欄顯示可信度。 目前領先或勝出體驗的旁邊會報告&#x200B;**[!UICONTROL 信賴度]**&#x200B;數字。 此數字只會在領先體驗的&#x200B;**[!UICONTROL 信賴度]**&#x200B;達到至少60%時報告。 如果活動中存在兩個體驗，數字代表體驗表現優於其他體驗的信賴等級。 如果存在兩個以上的體驗，數字代表體驗的執行效能優於定義的「控制」體驗的信賴等級。 如果「控制」體驗獲勝，則不會報告任何&#x200B;**[!UICONTROL 信賴度]**&#x200B;圖。

體驗的信賴度是指取得極端結果的機率（以百分比表示），當作觀察到的結果，因為空值假設為真。 就p值而言，顯示的信賴度為&#x200B;*1 - p值*。 直覺上，較高的信賴度表示控制體驗和非控制體驗擁有相同轉換率的可能性較低。

[!DNL Target]在測試體驗和控制體驗之間執行雙尾&#x200B;**Welch的t檢定**，以測試兩個體驗的方法是否相同。 在實驗執行之前，通常不知道兩個群組的樣本大小和差異是相同的，而且[!DNL Target]也可讓您傳送不相等的流量百分比給每個體驗。 基於這些原因，每個體驗的變異數並非假設相等，而是選擇Welch的t檢定，而非Student的t檢定。

計算包含四個步驟：

1. 計算&#x200B;*t*&#x200B;統計值。 定義為任何兩個獨立隨機變數（*ν*&#x200B;和&#x200B;*ν<sub>0</sub>*）的均數除以差異的標準誤差：

   <p style="text-align:center;"><img width="100px" src="img/t_value.png"></p>

   這裡，*μ<sub>v</sub>*&#x200B;和&#x200B;*μ<sub>v0</sub>*&#x200B;分別為&#x200B;*ν*&#x200B;和&#x200B;*ν<sub>0</sub>*&#x200B;的均值，並且由下列給出的&#x200B;*μ<sub>v</sub>*&#x200B;和&#x200B;*μ<sub>v0</sub>*&#x200B;之間差異的標準誤差：

   <p style="text-align:center;"><img width="150px" src="img/standard_error_diff.png"></p>

   其中，*σ<sup>2</sup><sub>v</sub>*&#x200B;和&#x200B;*σ<sup>2</sup><sub>v<sub>0</sub></sub>*&#x200B;分別為兩個體驗&#x200B;*ν*&#x200B;和&#x200B;*ν<sub>0</sub>*&#x200B;的變異，*N<sub>v</sub>*&#x200B;和&#x200B;*N<sub>v<sub>0</sub></sub>*&#x200B;分別為樣本大小&#x200B;*ν*&#x200B;和&#x200B;*ν<sub>0</sub>*。

1. 計算自由度。 對於Welch的t測試，自由度計算如下：

   <p style="text-align:center;"><img width="180px" src="img/degree_of_freedom.png"></p>

   *ν*&#x200B;和&#x200B;*ν<sub>0</sub>*&#x200B;的自由度定義為：

   <p style="text-align:center;"><img width="100px" src="img/df_v.png"></p>

   <p style="text-align:center;"><img width="100px" src="img/df_v0.png"></p>

1. 從&#x200B;*t* — 分佈尾部的區域計算p值：

   <p style="text-align:center;"><img width="20%" src="img/p_value.png"></p>

1. 計算[!DNL Target]中報告的信賴度：

   <p style="text-align:center;"><img width="20%" src="img/confidence.png"></p>

## 貝葉斯統計資料 {#bayesian-statistics}

**[!UICONTROL Bayesian]**&#x200B;活動的報表不是從近似分佈計算p值，而是將結果表示為機率，從每個體驗的目標量度的完整後驗分佈計算。 因此，您可以持續監視&#x200B;**[!UICONTROL Bayesian]**&#x200B;報告，因為在達到固定樣本大小之前檢查結果沒有統計上的懲罰，而且它在小樣本上的收斂速度比&#x200B;**[!UICONTROL Welch的t檢定]**&#x200B;更快。

**[!UICONTROL Bayesian]**&#x200B;方法也讓行銷人員根據過去實驗和控制變體的結果提供假設。

**[!UICONTROL Bayesian]**&#x200B;方法僅適用於主要目標量度為&#x200B;**[!UICONTROL 轉換]**&#x200B;的活動。 具有&#x200B;**[!UICONTROL 收入]**&#x200B;或&#x200B;**[!UICONTROL 參與]**&#x200B;主要目標的活動一律使用&#x200B;**[!UICONTROL Welch的t檢定]**。 如需選取方法的詳細資訊，請參閱[目標與設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology)。

### 平均提升度和可信區間

<p style="text-align:center;"><img width="35%" src="img/bayesian_1.png"></p>

平均提升度和可信區間一起測量&#x200B;**[!UICONTROL Bayesian]**&#x200B;活動中的效能改善及其不確定性。 平均提升度是處理與控制之間的平均百分比變更，而可信區間則定義真實提升度以指定機率下降的範圍。

### [!UICONTROL 擊敗控制項]的機會

<p style="text-align:center;"><img width="35%" src="img/bayesian_2.png"></p>

**[!UICONTROL 擊敗控制項的機會]**&#x200B;是體驗的目標量度優於&#x200B;**[!UICONTROL 控制項]**&#x200B;體驗的機率，例如「92%的機會B會擊敗A」。 這是&#x200B;**[!UICONTROL Bayesian]**&#x200B;活動的主要決定量度：當其&#x200B;**[!UICONTROL 擊敗控制項的機會]**&#x200B;達到活動的決定臨界值時，挑戰者體驗是取代&#x200B;**[!UICONTROL 控制項]**&#x200B;的候選專案。

## 離線執行計算

[下載的CSV報表](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)僅包含原始資料。 其中不包含計算量度，例如每位訪客帶來的收入、提升度或用於A/B測試的信賴度。

若要計算這些統計數量，請下載[!DNL Target] [完整可信度電腦](/help/main/assets/complete_confidence_calculator.xlsx) Excel檔案，並輸入活動的值。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}

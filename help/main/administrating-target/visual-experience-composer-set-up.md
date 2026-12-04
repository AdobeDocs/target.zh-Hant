---
keywords: 視覺化體驗撰寫器； VEC；預設URL；增強體驗撰寫器； EEC；混合內容；體驗快照；行動檢視區； CSS； CSS選取器
description: 瞭解如何透過指定其一般設定、行動檢視區設定和CSS選取器來設定Adobe [!DNL Target]視覺化體驗撰寫器(VEC)。
title: 設定視覺化體驗撰寫器(VEC)
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: cf6c9ece-6745-477e-81ac-a3e9a9fddb09
TQID: https://experienceleague.adobe.com/E1ck4-aG4txqaFLs3t3-8bN-BQIoY8stRASTRJfhZMY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '751'
ht-degree: 9%
---
# 設定視覺化體驗撰寫器(VEC) {#vec-set-up}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;的全帳戶預設值：一般設定、行動檢視區和CSS選取器。

>[!ENDSHADEBOX]

使用&#x200B;**[!UICONTROL 管理]**&#x200B;下的&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;索引標籤，設定[!DNL Adobe Target] **[!UICONTROL 視覺化體驗撰寫器]** (VEC)的全帳戶預設值。 當作者在VEC中建立或預覽體驗時，這些設定即適用。

若要開啟設定頁面，請按一下&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 視覺化體驗撰寫器]**。

>[!NOTE]
>
>此頁面上的設定適用於整個[!DNL Target]帳戶。

## 一般設定 {#general-settings}

在&#x200B;**[!UICONTROL 一般設定]**&#x200B;區段中，設定開啟VEC時使用的預設值。

![一般設定區段](/help/main/administrating-target/assets/general-settings.png)

有以下設定可使用：

* **預設URL：**&#x200B;每當新活動設定體驗時，**[!UICONTROL 視覺化體驗撰寫器]**&#x200B;會開啟的預設頁面，例如首頁。 如果未設定預設URL，則在建立每個活動時，都必須為每個活動輸入URL。
* **啟用增強體驗撰寫器：**&#x200B;允許在iFrame-busting網站和具有混合內容的網站上進行編輯。 部分網站可能與增強型版本不相容。 取消選取此選項以還原至原始&#x200B;**[!UICONTROL 視覺化體驗撰寫器]**。 此選擇不會影響網站上的活動傳送。 [!DNL Safari]不支援&#x200B;**[!UICONTROL 增強體驗撰寫器]**。 如需詳細資訊，請參閱[疑難排解可視化體驗撰寫器](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)。 **[!UICONTROL 增強體驗撰寫器]**&#x200B;也可以在活動層級啟用。 請參閱[瞭解如何在活動層級](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)啟用增強體驗撰寫器。
* **載入混合內容：**&#x200B;使用&#x200B;**[!UICONTROL 增強體驗撰寫器]** (EEC)開啟網站時，啟用混合內容。 啟用此選項可避免透過[!DNL Target]個Proxy伺服器載入靜態資源的額外負荷。 例如，此選項在下列情況下相當實用：
  * 啟用EEC時，網站的內容安全性原則(CSP)標頭允許不使用Proxy伺服器載入混合內容。
  * HTTP網站在EEC中的載入時間增加，因為透過Proxy載入JavaScript、影像等內容所需的時間較長。
* **在活動流程圖表中產生體驗快照：**&#x200B;在活動工作流程圖表中產生體驗的縮圖。 停用快照可能對部分使用者造成較快速的效能。

## 行動檢視區設定 {#mobile-viewport-configuration}

>[!NOTE]
>
>**[!UICONTROL 行動檢視區組態]**&#x200B;設定是[Target Premium](/help/main/c-intro/intro.md#premium)功能。

新增要在預覽體驗時使用的裝置。 每個裝置有相關聯的對象。

![行動檢視區設定區段](/help/main/administrating-target/assets/mobile-viewport-configuration.png)

使用下列步驟新增行動檢視區：

1. 按一下「**[!UICONTROL 新增]**」。
1. 指定行動檢視區的描述性名稱、指定寬度和高度，然後選取所需的作業系統。
1. 按一下&#x200B;**[!UICONTROL 「儲存」]**。

如需預覽和對象詳細資料，請參閱[瞭解如何將行動檢視區用於回應式體驗](/help/main/c-experiences/c-visual-experience-composer/mobile-viewports.md)。

## CSS選取器 {#css}

指定 [!DNL Target] 如何產生 CSS 選取器。

![CSS選取器區段](/help/main/administrating-target/assets/css-selectors.png)

這些選項可協助[!DNL Target]瞭解網站結構，以為內容傳遞產生更好的CSS選取器。 依預設，[!DNL Target] 會根據頁面上的元素 ID 產生選取器。 如果網站使用很少的ID，或是在相同頁面上重複的ID，使用類別可能是更好的選項。

您可以選擇以下一個或兩個選項：

* **使用元素ID：**&#x200B;如果多個元素使用相同的ID，或頁面載入時元素ID可能會變更，請取消選取此選項。
* **使用專案類別：**&#x200B;根據預設，[!DNL Target]僅使用專案ID。 不過，如果網頁的設計是要使用類別來識別專案，例如使用[!DNL Adobe Experience Manager]建立的網頁，請同時選取&#x200B;**[!UICONTROL 使用專案類別]**。 一般而言，使用ID時選取器的正確性最高，使用類別時較低，但若未選取任何選項，則最低值。 在VEC中測試頁面，確認選取器正確無誤。

  按一下&#x200B;**[!UICONTROL 設定]**&#x200B;齒輪圖示並選取&#x200B;**[!UICONTROL CSS選取器]**，即可為每個活動覆寫設定，當相同帳戶中的網站設定不同時，此功能相當實用。 在&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;或&#x200B;**[!UICONTROL Multivariate Testing]**&#x200B;活動中無法使用每個活動的覆寫。 如需選取器行為和疑難排解，請參閱視覺化體驗撰寫器中使用的[元素選取器](/help/main/c-experiences/c-visual-experience-composer/vec-selectors.md)。

## 訓練影片 {#training-video}

+++ 帳戶偏好設定(7:33)

[!DNL Target] **[!UICONTROL 管理]**&#x200B;功能表UI （先前稱為&#x200B;**[!UICONTROL 安裝程式]**）已經過重新設計，可提供改良的效能、縮短發布新功能所需的維護時間，並改善整個產品的使用者體驗。 以下影片中的資訊通常是正確的，但選項的位置可能略有不同。 我們很快就會發佈更新的影片。

此影片說明[!DNL Target Standard]中可用的帳戶設定。

>[!VIDEO](https://video.tv.adobe.com/v/3507634?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-visual-experience-composer-set-up.md}}

---
keywords: Automated Personalization；ap；上傳資料；離線資料；個人化演演算法；自動鎖定目標；自動鎖定目標；最佳實務
description: 瞭解如何在[!DNL Adobe Target] [!UICONTROL Automated Personalization] (AP)和[!UICONTROL 自動鎖定目標]活動中建立個人化模型時上傳離線資料。
title: 如何上傳用於Personalization演演算法的資料？
feature: Automated Personalization, Auto-Target
role: Developer, User
level: Intermediate, Experienced
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
exl-id: c750e0e5-8ebd-49a2-9705-05f593aaf0b9
TQID: 'https://experienceleague.adobe.com/B1vwWrii4DfQzXftwcmgzbhBkDAZFo5mDRn3a7dULj0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '365'
ht-degree: 7%
---
# 上傳[!DNL Target]個人化演演算法的資料 {#upload-data-personalization}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將離線和自訂資料傳送至&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;演演算法，以及要遵循的最佳實務。

>[!ENDSHADEBOX]

當您在[!DNL Adobe Target] **[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動中建立個人化模型時，離線資料（例如CRM資訊或客戶流失傾向分數）可能會非常有價值。

有幾種方式可以在&#x200B;**[!UICONTROL Automated Personalization]** (AP)和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;個人化演演算法中輸入資料。 除了[將資料傳入Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=zh-Hant){target=_blank}的方法以外，[!DNL Target]演演算法中也使用[!DNL Experience Cloud]共用對象(**[!UICONTROL Adobe Analytics]**， [!DNL Audience Manager])和活動內報表對象。

如需&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;個人化演演算法自動收集和使用之資料的相關資訊，請參閱[Automated Personalization資料收集](/help/main/c-activities/t-automated-personalization/ap-data.md)。

## 最佳做法 {#section_DE96C7B7D114491DBB67FB5B7DA3D37B}

上傳[!DNL Target]個人化演演算法的資料時，請遵循下列最佳實務：

* [!DNL Target]個人化演演算法可用的資料品質越高，您的&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動中產生的模型品質就越好。
* 限制使用具有相同用途的多個設定檔指令碼或屬性。
* 如果不需要唯一ID，例如工作階段ID，請勿傳遞。
* 檢閱[!DNL Target]自動收集哪些資料（[目標Personalization演演算法的資料收集](/help/main/c-activities/t-automated-personalization/ap-data.md)），如此一來您便不會傳送重複的資訊。 例如，[!DNL Target]使用IP位址來判斷訪客的郵遞區號。 不必以單獨的變數傳遞此資訊。
* 請勿在相同的屬性或變數中傳遞多個值。 如果串連多個變數，[!DNL Target]個人化演演算法會將每個字串視為唯一值，這會減少個人化資訊的值。
* 使用令人難忘且有意義的命名慣例，讓您的[Personalization Insights報表](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md)更易於理解。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-uploading-data-for-the-target-personalization-algorithms.md}}

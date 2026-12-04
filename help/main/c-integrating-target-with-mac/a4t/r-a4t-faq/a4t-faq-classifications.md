---
keywords: faq；常見問題集；analytics for target；a4T；分類；分類匯入程式；post-tnt-action；事件程式碼
description: 尋找有關分類和使用[!UICONTROL Analytics for Target] (A4T)問題的解答。
title: 分類 - A4T 常見問答集
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# 分類 - A4T 常見問答集 {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**在此頁面：**&#x200B;瞭解如何使用[!DNL Target] (A4T)的[!DNL Analytics]分類來比對`post_tnt_action`值與活動名稱。

>[!ENDSHADEBOX]

使用&#x200B;**[!UICONTROL Classifications Importer]**&#x200B;下載分類之後，`post_tnt_action`值就可以與活動名稱相符。 此頁面說明如何以及說明TNT字串的格式。

## 下載分類

A4T/TNT字串的分類可從管理工具[分類匯入工具](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=zh-Hant)下載。 匯出清單中的變數稱為「TNT」。 下載的資料包含活動、體驗等的易記名稱。

此查詢檔案對於接收[!DNL Adobe]點按資料流資料摘要的客戶非常有用。 此檔案提供易記名稱給 `post_tnt` 和 `post_tnt_action` 欄。

## TNT字串格式 {#tnt-string-format}

TNT字串的格式取決於活動型別。

| 活動類型 | 格式 |
|---|---|
| 標準&#x200B;**[!UICONTROL A/B測試]**&#x200B;和&#x200B;**[!UICONTROL 體驗鎖定目標]** (XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]** | `activityId:experienceId:targettype:algorithmId\|event` |

`targettype`和`algorithmId`值是&#x200B;**[!UICONTROL 自動分配]**&#x200B;和&#x200B;**[!UICONTROL 自動鎖定目標]**&#x200B;活動所使用的內部識別碼。

`event`值是下列其中一項：

| 事件 | 含義 |
|---|---|
| 0 | 體驗入口。 |
| 1 | 體驗造訪。 |
| 2 | 活動印象。 |
| 3-32766 | [!DNL Analytics]成功量度識別碼。 |
| 32767 | 活動轉換。 |
| -1或65535 | 使用者會從活動或體驗中移除。 訪客轉換時經常會發生這種情況。 訪客已從體驗中釋放，現在可以符合任何其他體驗的資格。 |

## 匯入分類檔案

可以使用[瀏覽器匯入](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=zh-Hant)或[FTP匯入](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=zh-Hant)，經常從UI匯入分類檔案。 也可以透過工程技術服務取得檔案作為查詢表以及點按資料流饋送。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}

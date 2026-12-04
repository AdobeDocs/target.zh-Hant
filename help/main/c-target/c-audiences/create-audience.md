---
keywords: 客群;客群規則;建立客群;建立客群
description: 瞭解如何建立自訂對象，並將其儲存至[!DNL Adobe Target] [!UICONTROL 對象]資料庫以用於活動。
title: 如何建立受眾？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '539'
ht-degree: 50%
---
# 在[!DNL Target]中建立對象

建立自訂對象，並將其儲存至[!DNL Adobe Target] **[!UICONTROL 對象]**&#x200B;資料庫以用於您的活動。 您也可以複製現有對象，然後編輯以建立類似的對象並合併多個對象。

## 客群概觀

客群是由可決定要從 [!DNL Target] 活動中包括或排除的規則定義。 對象定義可以包括多個規則，並且每個規則可以包括多個參數。 複雜的對象定義會使用布林值運算子 AND 和 OR 結合規則和參數，以讓您對哪些網站訪客會計入活動加入者能進行詳細控制。

當您結合規則或引數與AND時，任何可能的對象成員都必須符合&#x200B;*所有*&#x200B;已定義的條件，才能納入為加入者。 例如，如果您定義作業系統規則 AND 瀏覽器規則，則只會在活動中包括同時使用已定義作業系統&#x200B;*與*&#x200B;已定義瀏覽器的訪客。

使用 OR 結合規則或參數時，任何潛在的對象成員只需符合任何單一定義的條件，即可包括為加入者。 例如，如果您定義使用 OR 連接的多個行動規則，則將在活動中包括符合&#x200B;*任何*&#x200B;所定義條件的訪客。

您可以將這兩個布林運算子混合來建立複雜的規則; 不過，相同規則層級的運算子必須相符。 使用者介面會自動套用至正確的運算子。

例如，下列規則會鎖定在[!DNL Windows]電腦上使用[!DNL Chrome] *或* [!DNL Firefox]的訪客：

![建立客群](assets/audience_create.png)

>[!NOTE]
>
>請小心，避免建立規則來排除所有可能的客群成員。 例如，某人無法同時使用[!DNL Chrome] *和* [!DNL Firefox]來造訪頁面。

## 建立客群

1. 按一下頂端功能表列中的&#x200B;**[!UICONTROL 對象]**。

   ![受眾清單影像](assets/audiences_list.png)

1. 從&#x200B;**[!UICONTROL 對象]**&#x200B;清單中，按一下&#x200B;**[!UICONTROL 建立對象]**。

   或

   若要複製現有對象，請從&#x200B;**[!UICONTROL 對象]**&#x200B;清單中，按一下您要複製之對象的&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallListVert.svg) ），然後按一下&#x200B;**[!UICONTROL 複製]**。 然後您可以編輯客群以建立類似的客群。

1. 輸入不重複、描述性的對象名稱和選擇性說明。

   對象名稱的開頭不能為下列字元：

   `=  +  -  !  @`

   對象名稱不得包含下列任一字元順序：

   `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'`

1. 從左側的&#x200B;**[!UICONTROL 屬性]**&#x200B;清單將所需的屬性拖放至對象產生器窗格。

   ![拖放屬性](assets/drag-attribute.png)

   每個規則類型都有其專屬的參數。 請參閱[客群的類別](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#concept_E3A77E42F1644503A829B5107B20880D)，以取得關於設定每個類型的客群規則的詳細資訊。

1. 定義規則參數。

   例如，下列對象會使用[!DNL Macintosh]作業系統鎖定來自猶他州的訪客。

   ![猶他州/Macintosh對象](assets/adience-builder.png)

1. （視條件而定）繼續新增及定義所需的屬性。

   若要建立另一個容器，請按一下[新增容器] **&#x200B;**，或直接將另一個屬性拖曳到[對象產生器]窗格。 然後，您可以使用下拉式清單調整運運算元（AND或OR）。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

   新建立的對象會在處理延遲幾秒之後出現在清單中。 如果對象未立即在清單中顯示，請嘗試搜尋對象或重新整理清單。

## 訓練影片：建立對象![Overview badge](/help/main/assets/overview.png)

此影片包括關於建立對象的資訊。

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}

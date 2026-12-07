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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '544'
ht-degree: 18%
---
# 在[!DNL Target]中建立對象 {#create-audience}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解對象規則的運作方式，以及如何建立對象，或複製現有對象，並將其儲存至&#x200B;**[!UICONTROL 對象]**&#x200B;資料庫。

>[!ENDSHADEBOX]

儲存至[!DNL Adobe Target] **[!UICONTROL 對象]**&#x200B;資料庫的自訂對象可在任何活動中重複使用。 現有對象也可以複製和編輯以建立類似的對象，而多個對象可以是[組合](/help/main/c-target/combining-multiple-audiences.md)。

## 對象規則的運作方式 {#audience-rules}

客群是由可決定要從 [!DNL Target] 活動中包括或排除的規則定義。 對象定義可以包括多個規則，並且每個規則可以包括多個參數。 複雜的受眾定義會使用布林值運運算元AND和OR來結合規則和引數，以詳細控制將哪些網站訪客計為活動加入者。

| 運算子 | 符合下列條件時，會將潛在受眾成員納入為加入者： | 範例 |
| --- | --- | --- |
| AND | 訪客符合&#x200B;*所有*&#x200B;已定義的條件。 | 若使用作業系統規則和瀏覽器規則，則只有同時使用已定義作業系統&#x200B;*和*&#x200B;以及已定義瀏覽器的訪客才會納入活動中。 |
| OR | 訪客符合&#x200B;*任何*&#x200B;單一定義的條件。 | 若有多個OR連線的行動規則，活動中會包含符合已定義條件&#x200B;*任何*&#x200B;的訪客。 |

兩個布林運運算元都可以混合使用來建立複雜規則，但相同規則層級的運運算元必須相符。 使用者介面會自動套用至正確的運算子。

例如，下列規則會鎖定在[!DNL Windows]電腦上使用[!DNL Chrome] *或* [!DNL Firefox]的訪客：

![建立客群](assets/audience_create.png)

>[!NOTE]
>
>請小心，避免建立規則來排除所有可能的客群成員。 例如，某人無法同時使用[!DNL Chrome] *和* [!DNL Firefox]來造訪頁面。

## 建立客群 {#create}

建立受眾以定義應該看到體驗的人，並在&#x200B;**[!UICONTROL 受眾]**&#x200B;資料庫的其他活動中重複使用該定義。

1. 按一下頂端功能表列中的&#x200B;**[!UICONTROL 對象]**。

   ![受眾清單影像](assets/audiences_list.png)

1. 從&#x200B;**[!UICONTROL 對象]**&#x200B;清單中，選擇下列其中一個選項：

   * **建立新對象：**&#x200B;按一下&#x200B;**[!UICONTROL 建立對象]**。
   * **複製現有對象：**&#x200B;按一下對象要複製的&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallListVert.svg) ），然後按一下&#x200B;**[!UICONTROL 複製]**。 接著，您就可以編輯復本以建立類似的對象。

1. 輸入不重複、描述性的對象名稱和選擇性說明。 對象名稱必須符合下列規則：

   | 規則 | 個字元 |
   | --- | --- |
   | 名稱不能開頭為 | `=  +  -  !  @` |
   | 名稱不能包含下列任何字元順序 | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. 從左側的&#x200B;**[!UICONTROL 屬性]**&#x200B;清單將所需的屬性拖放至對象產生器窗格。

   ![拖放屬性](assets/drag-attribute.png)

   每個規則類型都有其專屬的參數。 如需詳細資訊，請參閱[對象的類別](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories)。

1. 定義規則參數。

   例如，下列對象會使用[!DNL Macintosh]作業系統鎖定來自猶他州的訪客。

   ![猶他州/Macintosh對象](assets/adience-builder.png)

1. （選用）繼續新增及定義所需的屬性。

   若要建立另一個容器，請按一下[新增容器] **&#x200B;**，或將另一個屬性拖曳到對象產生器窗格。 然後調整下拉式清單中的運運算元（AND或OR）。

1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

   新建立的對象會在處理延遲幾秒之後出現在清單中。 如果對象未立即顯示，請搜尋或重新整理清單。

## 訓練影片 {#training-video}

+++ 建立對象

此影片包括關於建立對象的資訊：

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}

---
keywords: 設定檔指令碼；設定檔指令碼屬性；互斥活動
description: 瞭解如何使用設定檔屬性在Adobe [!DNL Target]中設定測試，以比較多個活動但不讓相同的訪客參與每個活動。
title: 我可以使用個人資料指令碼來測試互斥活動嗎？
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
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
source-wordcount: '750'
ht-degree: 23%
---
# 使用用來測試互斥活動的輪廓指令碼 {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在[!DNL Adobe Target]中使用設定檔屬性，以設定比較兩個或多個活動的測試，而不讓相同的訪客參與每個活動。

>[!ENDSHADEBOX]

測試互斥的活動可避免某個活動中的訪客影響到其他活動的測試結果。 當訪客參與多個活動時，可能很難判斷提升度是正數還是負數源自於訪客在某個活動中的體驗，或是多個活動之間的互動會影響一或多個活動的結果。

例如，可以測試電子商務系統的兩個區域：將「加入購物車」按鈕變成紅色而不是藍色，以及新的結帳程式，將步驟數從五個減少到兩個。 如果兩個活動都有相同的成功事件（完成購買），就很難判斷紅色按鈕是否會改善轉換，或是這些相同的轉換是否也因改善結帳程式而增加。 將測試分隔為互斥活動，即可獨立測試每個變更。

## 開始之前 {#before-you-begin}

使用這些個人資料指令碼時，請記住下列資訊：

* 在活動啟動之前，必須執行設定檔指令碼，而且指令碼在活動期間必須維持不變。
* 此技巧可減少活動中的流量量，而這可能需要活動執行更長的時間。 在估計活動的持續時間時，請說明這個事實。

## 設定兩個活動 {#two-activities}

設定兩個分別顯示不同訪客群組的活動，讓所有訪客都不會同時參與這兩個活動。

1. 若要將訪客排序為各看到不同活動的群組，請建立設定檔屬性。 描述檔屬性可將訪客分到兩個或多個群組中的其中一個群組。 若要設定稱為 twogroups 的描述檔屬性，您可以建立以下指令碼:

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   指令碼的下列各行會決定訪客的群組：

   | 折線圖 | 作用 |
   | --- | --- |
   | `if (!user.get('twogroups'))` | 決定是否為目前訪客設定&#x200B;*twogroups*&#x200B;設定檔屬性。 如果屬性已設定，則不需要進行進一步的動作。 |
   | `var ran_number=Math.floor(Math.random() *100)` | 宣告名稱為ran_number的新變數，將其值設定為0到1之間的隨機小數，然後乘以100並舍去以建立一個100 (0-100)的範圍。 此範圍適合用於指定看到活動的訪客百分比。 |
   | `if (ran_number <= 49)` | 開始常式，判斷訪客屬於哪個群組。 如果傳回的數字是 0-49，那麼此位訪客會被指定至 GroupA。 如果該數字是 50-100，那麼此位訪客會被指定至 GroupB。 群組會決定訪客可看到的活動。 |

1. 建立設定檔屬性之後，請設定第一個活動，要求使用者設定檔引數`user.twogroups`符合為GroupA指定的值，以目標定位所需母體。

   >[!NOTE]
   >
   >在頁面上方的位置選擇一個 mbox。 此程式碼會判斷訪客是否體驗到活動。 只要瀏覽器會在先處理 mbox 的情況下，您便可以使用代碼來設定此值。

1. 設定第二個活動，讓使用者設定檔引數`user.twogroups`符合為GroupB指定的值。

## 設定三個或更多活動 {#three-or-more}

設定三個或更多互斥活動與設定兩個類似，但必須變更設定檔屬性JavaScript ，為每個活動建立個別群組，並決定誰會看到每個活動。 隨機數字的產生方式會有所不同，這取決於建立的群組是奇數還是偶數。

例如，若要建立四個群組，請使用下列 JavaScript:

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

在此範例中，用來產生隨機數字 (可將訪客指定至群組) 的算術會與只有兩個群組的情況下完全相同。 若隨機產生一個小數，那麼請將它無條件捨去後取整數。

### 使用奇數群組 {#odd-groups}

如果建立奇數群組，或是100未平均分割的任何數字，請勿將小數點往下舍入為整數。 不將小數點四捨五入會讓您指定非整數範圍。 要執行此操作，請變更下列行：

| | 折線圖 |
| --- | --- |
| 取代 | `var ran_number=Math.floor(Math.random()*100);` |
| 包含 | `var ran_number=Math.random()*100;` |

例如，若要將訪客平均放在三個群組中，請使用下列程式碼:

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}

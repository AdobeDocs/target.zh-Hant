---
keywords: 客戶關係管理；客戶記錄服務；crs；crm；mbox3rdpartyid；客戶屬性；鎖定目標；csv；crm；adobe experience cloud人員
description: 瞭解如何使用客戶關係管理(CRM)資料庫的企業客戶資料在[!DNL Adobe Target]中鎖定內容。
title: 什麼是客戶屬性？如何使用客戶屬性？
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 14%
---
# 客戶屬性 {#customer-attributes}

>[!BEGINSHADEBOX]

**在此頁面：**&#x200B;瞭解如何使用客戶關係管理(CRM)資料庫的企業客戶資料在[!DNL Adobe Target]中鎖定內容，以及如何解決最常見的問題。

>[!ENDSHADEBOX]

來自客戶關係管理(CRM)資料庫的企業客戶資料可以使用客戶屬性服務，在[!DNL Adobe Target]中鎖定內容。

透過多個來源收集並儲存在CRM資料庫內的企業客戶資料，可用於[!DNL Target]來策略性地傳延最相關的內容給客戶，特別是著重在回頭的客戶上。 受眾和客戶屬性將資料收集和分析與測試和最佳化結合在一起，讓資料和深入分析可行。

## 客戶屬性的運作方式 {#overview}

[客戶屬性](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=zh-Hant)服務是[!DNL Adobe Experience Cloud]的一部分，可提供企業工具來將其客戶資料推送至[!DNL Experience Cloud]平台。

上架到 [!DNL Experience Cloud] 的資料可供所有 [!DNL Experience Cloud] 工作流程使用。 [!DNL Target]使用此資料根據屬性來鎖定回頭的客戶。 [!DNL Adobe Analytics]會利用這些屬性，並可將這些屬性用於分析和劃分。

![crs範例](/help/main/c-target/c-visitor-profile/assets/crs.png)

## 開始之前 {#before-you-begin}

使用客戶屬性和[!DNL Target]時，請考慮下列資訊。

### 必要條件和上傳 {#prerequisites-uploads}

* 在使用&#x200B;**[!UICONTROL 客戶屬性]**&#x200B;服務之前，必須滿足某些先決條件需求。 如需詳細資訊，請參閱[客戶屬性](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=zh-Hant#section_BD38693AFBF34926BA28E964963B4EA0)。
* 請注意檔案上傳的限制，如[客戶屬性資料檔案和來源](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=zh-Hant)中所述。 最佳做法：

  * 上傳單一大型檔案（在指定的[限制內](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=zh-Hant)）。 單一大型檔案比多個較小檔案更適合。
  * 如果上傳必須分割成多個檔案，請先確定批次中的每個檔案都已完全處理，然後再提交批次中的下一個檔案。

### 資料可用性 {#data-availability}

* [!DNL Adobe]不保證CRM資料庫中100%的客戶屬性（訪客設定檔）資料會上線至[!DNL Experience Cloud]，因此可在[!DNL Target]中用於鎖定目標。 在目前的設計中，小部分資料（最多佔大型生產批次的0.1%）有可能不會上線。
* 從[!DNL Experience Cloud]匯入至[!DNL Target]的客戶屬性資料存留期取決於訪客設定檔的存留期，預設為14天。 如需詳細資訊，請參閱[訪客設定檔存留期](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime)。

### 訪客身分識別 {#visitor-identification}

* 如果`vst.*`引數是識別訪客的唯一專案，只要`authState`是UNAUTHENTICATED (0)，就不會擷取現有的「已驗證」設定檔。 只有在`authState`變更為AUTHENTICATED (1)時，設定檔才會生效。

  例如，如果使用`vst.myDataSource.id`引數來識別訪客（其中`myDataSource`為資料來源別名），並且沒有MCID或第三方ID，則使用引數`vst.myDataSource.authState=0`不會擷取可能已透過「客戶屬性」匯入建立的設定檔。 如果需要的行為是擷取驗證的設定檔，`vst.myDataSource.authState`的值必須為1 (AUTHENTICATED)。

* 下列字元無法在`mbox3rdPartyID`中傳送：加號(+)和正斜線(/)。

## 在[!DNL Target]中使用CRM資料 {#use-crm-data}

透過上傳客戶資料檔案至[!DNL Customer Attributes]服務並訂閱[!DNL Target]屬性，在[!DNL Target]中使用CRM資料。

完成下列步驟在 [!DNL Target] 使用 CRM 資料，如下圖所示:

![crm工作流程](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

您可以在[建立客戶屬性來源及上傳資料檔案](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=zh-Hant)中找到完成下列各工作的詳細指示。

1. 在[!DNL Experience Cloud]中，按一下功能表圖示（ ![功能表圖示](/help/main/c-target/c-visitor-profile/assets/menu-icon.png) ），然後按一下&#x200B;**[!UICONTROL 客戶屬性]**。

   ![People](/help/main/c-target/c-visitor-profile/assets/people.png)

1. 建立資料檔案。

   從CRM將客戶資料匯出為CSV格式，以建立.csv檔案。 此外，您也可以建立 zip 或 gzip 檔案進行上傳。 確保CSV檔案的第一列是標題且所有列（客戶資料）都有相同的專案數。

   下圖顯示一個範例企業客戶資料檔案：

   ![crs範例](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   下圖顯示一個範例企業客戶.csv檔案：

   ![csv範例](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. 建立屬性來源及上傳資料檔案。

   指定資料來源的名稱和描述，以及別名ID。 別名ID是用於`VisitorAPI.js`中客戶屬性代碼的唯一識別碼。

   >[!IMPORTANT]
   >
   >資料來源名稱和屬性名稱不得有英文句點。

   資料檔案必須符合檔案上傳要求，且不得超過100 MB。 如果檔案太大，或必須定期上傳資料，則可改為透過FTP上傳檔案。

   * **HTTPS：**&#x200B;拖放.csv資料檔案，或按一下&#x200B;**[!UICONTROL 瀏覽]**&#x200B;從檔案系統上傳。
   * **FTP：**&#x200B;按一下FTP連結以[透過FTP上傳檔案](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=zh-Hant)。 首先，提供Adobe所提供FTP伺服器的密碼。 指定密碼，然後按一下&#x200B;**[!UICONTROL 完成]**。

   然後將CSV、ZIP或GZIP檔案傳輸至FTP伺服器。 此檔案傳輸成功後，請建立具有相同名稱和`.fin`副檔名的檔案。 將此空白檔案傳輸至伺服器。 這表示傳輸已結束，[!DNL Experience Cloud]開始處理資料檔案。

1. 驗證結構。

   驗證程式可將顯示名稱和說明對應至已上傳的屬性（字串、整數、數字等）。 將每個屬性對應至其正確的資料型別、顯示名稱和說明。

   結構描述驗證完成後，按一下&#x200B;**[!UICONTROL 儲存]**。 檔案上傳時間因大小而不同。

   ![驗證結構描述](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. 設定訂閱及啟動屬性來源。

   按一下&#x200B;**[!UICONTROL 「新增訂閱」]**，然後選取要訂閱這些屬性的解決方案。 [設定訂閱](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=zh-Hant)設定[!DNL Experience Cloud]和解決方案之間的資料流。 啟動屬性來源可讓資料流向訂閱的解決方案。 已上傳的客戶記錄會與來自網站或應用程式的傳入ID訊號相符。 如需適用於此步驟的限制，請參閱[限制](#limits)。

### 限制 {#limits}

上傳資料檔案和訂閱屬性時，請留意下列限制：

| 限制 | 值 |
| --- | --- |
| 使用HTTP方法每次上傳的檔案大小上限 | 100 MB |
| 使用FTP方法每次上傳的檔案大小上限 | 4 GB |
| 允許訂閱的屬性數量 | [!DNL Target Standard]為5個，[!DNL Target Premium]為200個 |

## 在[!DNL Target]中使用客戶屬性 {#use-in-target}

客戶屬性可在[!DNL Target]中以下列方式使用。

### 建立目標定位對象 {#targeting-audiences}

在[!DNL Target]中，建立對象時，從&#x200B;**[!UICONTROL 訪客設定檔]**&#x200B;區段選取客戶屬性。 清單中的所有客戶屬性都會具備字首 &lt; data_source_name >。 視需要將這些屬性與其他資料屬性結合，以建立客群。

![目標客群](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### 使用Token建立設定檔指令碼 {#profile-scripts}

可在設定檔指令碼中使用格式`crs.get('<Datasource Name>.<Attribute name>')`參考客戶屬性。

可以直接在產品建議中使用此輪廓指令碼，用於傳遞屬於目前訪客的屬性。

### 在網站中使用mbox3rdPartyID {#mbox3rdpartyid}

若要成功實作，請將`mbox3rdPartyId`以引數的形式傳遞至`targetPageParams()`方法內的全域mbox。 `mbox3rdPartyId`的值應設為CSV資料檔案中顯示的客戶ID。

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### 使用Experience Cloud ID服務 {#experience-cloud-id}

如果使用Experience Cloud ID服務，客戶ID和驗證狀態必須設定為在定位中使用客戶屬性。 如需詳細資訊，請參閱[客戶ID與驗證狀態](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=zh-Hant)。

如需在[!DNL Target]中使用客戶屬性的詳細資訊，請參閱[建立和上傳客戶屬性資料](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=zh-Hant)。

## 經常遇到的問題 {#issues}

使用客戶屬性和[!DNL Target]時，可能會遇到下列問題。

| 問題 | 詳細資料 |
| --- | --- |
| 因為設定檔太大，已移除客戶屬性 | 在使用者設定檔中的特定欄位沒有字元限制，但如果設定檔大於64 K，則會透過移除最舊的屬性來截斷它，直到設定檔再次低於64 K。 |
| 即使在數天之後，[!DNL Target]的對象資料庫中亦未列出屬性 | 這通常是管道連線問題。 若要解決此問題，請要求客戶屬性團隊重新發佈摘要。 |
| 傳送未根據屬性運作 | Edge 上的設定檔尚未更新。 若要解決此問題，請要求客戶屬性團隊重新發佈摘要。 |
| 實作問題 | 未正確傳遞訪客ID （傳入`mboxMCGVID`而非`setCustomerId`的ID），或正確傳遞訪客ID，但AUTHENTICATION狀態未設定為Authenticated，或`mbox3rdPartyId`未正確傳遞。 |
| `mboxUpdate`未正確執行 | `mboxUpdate`未透過`mbox3rdPartyId`正確執行。 |
| 客戶屬性未匯入[!DNL Target] | 如果在[!DNL Target]中找不到客戶屬性資料，請確保在過去&#x200B;*x*&#x200B;天內發生匯入，其中&#x200B;*x*&#x200B;是[!DNL Target] [訪客設定檔存留期](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md)值（預設為14天）。 |

## 訓練影片 {#training-video}

+++ 使用客戶屬性上傳離線資料

此影片說明如何將離線CRM、服務檯、銷售點和其他行銷資料匯入[!DNL Customer Attributes]服務，並使用訪客的已知ID將其與訪客建立關聯。

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}

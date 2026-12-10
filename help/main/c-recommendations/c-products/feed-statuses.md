---
keywords: 建議摘要；摘要狀態；上傳錯誤；測試連線；疑難排解
description: 瞭解如何讀取摘要的狀態、瞭解上傳錯誤，以及修正[!DNL Adobe Target] [!DNL Recommendations]中常見的摘要失敗。
title: '[!DNL Target Recommendations]中的摘要狀態和上傳錯誤'
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=zh-Hant#premium newtab=true" tooltip="檢視Target Premium包含的內容。"
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: ca9a0f01ffff5c8a32c2a9d8d36c18042587c3fa
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 4%
---
# 摘要狀態和上傳錯誤 {#feed-statuses}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何讀取摘要的狀態、瞭解上傳錯誤，以及修正常見的摘要失敗。

>[!ENDSHADEBOX]

使用&#x200B;**[!UICONTROL 摘要]**&#x200B;清單中的摘要狀態和指示器來追蹤摘要的進度。 如需建立摘要的相關資訊，請參閱[摘要](/help/main/c-recommendations/c-products/feeds.md)。

## 摘要狀態 {#status}

摘要的可能狀態如下:

| 狀態 | 說明 |
|--- |--- |
| **[!UICONTROL 正在同步]** | 摘要設定詳細資料正在儲存至[!DNL Target]。 |
| **[!UICONTROL 同步處理失敗]** | 無法將摘要設定詳細資料儲存至[!DNL Target]。 再試一次。 |
| **[!UICONTROL 沒有執行的摘要]** | 您已建立摘要，但尚未排程（頻率設為「從不」）。 |
| 排定在&#x200B;*日期和時間* | 摘要尚未執行，但已排定在指定的日期和時間執行。 |
| **[!UICONTROL 正在等候下載]** | [!DNL Target]正在準備下載摘要檔案。 |
| **[!UICONTROL 正在下載摘要檔案]** | [!DNL Target]正在下載摘要檔案。 |
| **[!UICONTROL 正在匯入專案]** | [!DNL Target]正在從摘要檔案匯入專案。 |
| 已於&#x200B;*時間*&#x200B;成功匯入摘要 | [!DNL Target]已將摘要檔案匯入其內容傳遞系統。 已在內容傳遞系統中進行專案屬性的變更，這些變更很快會反映在已傳送的建議中。 如果您沒有看到預期的變更，請再試一次，然後重新整理包含建議的頁面。<br>注意：<ul><li>如果專案屬性的變更導致建議排除了該專案，則會立即反映排除。 如果專案是新增的專案，或屬性變更導致建議中不再包含&#x200B;*專案*，該專案要等到下次演演算法更新時才會反映出來，這會在24小時內發生。</li><li>顯示此狀態時，更新可能尚未反映在&#x200B;**[!UICONTROL 目錄搜尋]** UI中。 **[!UICONTROL 目錄搜尋]**&#x200B;中會列出另一個狀態，指出上次更新可搜尋目錄的時間。</li></ul> |
| **[!UICONTROL 已部分匯入]** | 並未上傳摘要檔案的所有列。 檢視[瞭解摘要失敗的原因](#upload-errors)。 |
| **[!UICONTROL 無法編列索引]** | 編列索引作業失敗。 再試一次。 |
| 找不到&#x200B;**[!UICONTROL 伺服器]** | FTP、SFTP或URL位置無效或無法連線。 |

## 瞭解摘要失敗的原因 {#upload-errors}

當摘要無法上傳或僅匯入其部分專案時，**[!UICONTROL 摘要]**&#x200B;清單的&#x200B;**[!UICONTROL 狀態]**&#x200B;欄會顯示&#x200B;**[!UICONTROL 上傳失敗]**、**[!UICONTROL 檔案剖析失敗]**&#x200B;或&#x200B;**[!UICONTROL 已部分匯入]**。 若要找出問題，請使用下列其中一個選項。

**選項1：開啟摘要詳細資料**

1. 在&#x200B;**[!UICONTROL 摘要]**&#x200B;清單中，選取&#x200B;**[!UICONTROL 上傳失敗]**、**[!UICONTROL 檔案剖析失敗]**&#x200B;或&#x200B;**[!UICONTROL 部分匯入]**&#x200B;狀態的摘要。

   詳細資訊對話方塊會顯示上次嘗試的日期和時間、來源型別、摘要檔案的位置，以及相對於檔案中的專案數所匯入的專案數。

1. 對於部分匯入的摘要，按一下&#x200B;**[!UICONTROL 檢閱失敗的專案]**&#x200B;以顯示無法匯入的專案以及每次失敗的原因，包含列和實體ID。

   ![建立摘要頁面](../assets/feeds_7.png)

1. 按一下&#x200B;**[!UICONTROL 檢視上傳記錄]**&#x200B;以顯示摘要的先前上傳。

1. 如果您的組織可以存取同事，您也可以按一下&#x200B;**[!UICONTROL 向同事尋求協助]**&#x200B;以取得協助以修正錯誤。

   ![建立摘要頁面](../assets/feeds_8.png)

**選項2：開啟上傳記錄**

1. 在&#x200B;**[!UICONTROL 摘要]**&#x200B;清單中，按一下摘要的&#x200B;**[!UICONTROL 更多動作]**&#x200B;圖示（![更多動作圖示](/help/main/assets/icons/MoreSmallList.svg) ），然後選取&#x200B;**[!UICONTROL 檢視上傳記錄]**。

   ![建立摘要頁面](../assets/feeds_5.png)

1. Select **[!UICONTROL 在執行上檢視錯誤]**，無法檢視原因。

   ![建立摘要頁面](../assets/feeds_6.png)

1. 如果您的組織可以存取同事，您也可以按一下&#x200B;**[!UICONTROL 向同事尋求協助]**&#x200B;以取得協助以修正錯誤。

找到原因後，請按一下[編輯摘要] **&#x200B;**，變更摘要設定或摘要檔案，然後按一下[儲存] **&#x200B;**。

如需常見錯誤的原因，請參閱[疑難排解摘要上傳錯誤](#troubleshoot-upload-errors)。


## 疑難排解摘要上傳錯誤 {#troubleshoot-upload-errors}

下表列出了當摘要無法上傳或僅匯入其部分專案時可能發生的錯誤，以及如何修復這些錯誤。

| 錯誤 | 解決方案 |
|---|---|
| **找不到檔案(404)** | 在摘要URL找不到檔案。 請檢查檔案路徑是否正確，以及檔案是否仍然存在。 |
| **拒絕存取(403)** | 裝載檔案的伺服器拒絕存取。 請確定檔案可公開存取，或允許[!DNL Target]下載。 |
| **驗證失敗（401或認證）** | [!DNL Target]無法登入裝載檔案的伺服器。 更新摘要的使用者名稱和密碼。 |
| **找不到伺服器(DNS)** | 找不到伺服器位址。 檢查摘要URL中的主機名稱。 |
| **連線已拒絕或逾時** | [!DNL Target]無法連線到主控檔案的伺服器。 請確定伺服器已上線並接受連線。 |
| **客戶伺服器錯誤** | 裝載檔案的伺服器傳回錯誤。 檢查伺服器是否正常運作。 |
| **FTP或FTPS下載失敗** | [!DNL Target]無法從您的FTP伺服器下載檔案。 檢查FTP主機、檔案路徑和認證。 |
| 無法擷取&#x200B;**檔案** | [!DNL Target]無法擷取檔案。 檢查摘要URL是否正確且可存取。 |
| **不支援的檔案格式** | 檔案的格式不受支援。 摘要必須是CSV或[!DNL Google Product Feed]檔案。 |
| **標頭遺失或無效** | 標題列遺失或不完整。 請確定第一行包含所有必要的欄名稱。 檢視[CSV格式](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA)。 |
| 找不到&#x200B;**FTP資料夾** | 找不到摘要設定中的FTP資料夾。 檢查資料夾路徑。 |
| 找不到&#x200B;**Analytics分類** | [!DNL Target]找不到摘要所使用的[!DNL Analytics]分類。 檢查摘要設定中的分類。 |
| **已部分匯入** | 已略過某些資料列，因為這些資料列無效，因此[!DNL Recommendations]可能遺漏某些專案。 檢閱失敗的專案，然後更正來源檔案。 檢視[CSV格式](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA)。 |
| **排清失敗** | 儲存摘要時，[!DNL Adobe]端發生錯誤。 建立客戶服務票證。 |
| **任何其他錯誤** | 如果您的組織可以存取同事，請按一下&#x200B;**[!UICONTROL 向同事尋求協助]**&#x200B;以疑難排解錯誤。 |

在您修正問題之後，請編輯摘要並使用&#x200B;**[!UICONTROL 測試連線]**&#x200B;來確認[!DNL Target]可以存取摘要，然後儲存摘要。

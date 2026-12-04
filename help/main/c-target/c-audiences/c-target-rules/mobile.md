---
keywords: 鎖定目標;行動裝置;目標行動裝置;deviceatlas;iphone;iphone 型號;device atlas;displaywidth;顯示寬度;裝置類型;displayheight;手機;平板電腦;裝置型號
description: 瞭解如何在[!DNL Adobe Target]中建立對象，以鎖定行動裝置。
title: 我可以根據行動裝置選項鎖定訪客嗎？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '829'
ht-degree: 31%
---
# 行動

在[!DNL Adobe Target]中建立受眾，根據行動裝置、裝置型別、裝置廠商、畫面維度等引數來鎖定行動裝置。

例如，您可能想要對使用電話造訪您頁面的使用者顯示與使用電腦造訪時顯示的不同內容。 在這種情況下，您可以選取&#x200B;**[!UICONTROL 行動裝置]**&#x200B;對象，然後選取&#x200B;**[!UICONTROL 是行動電話]**&#x200B;選項。 接著，您就可以新增您認為重要的任何特定詳細資料，例如手機型別、熒幕大小（畫素）等。

行動定位是由 [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester) 所提供，這是一項 DotMobi 服務。 DeviceAtlas 是全面性的行動裝置資料庫，其中包含從眾多來源 (包括製造商及網路營運商) 彙整而成的資料。 這些資料會經過確認、交叉參考及驗證，以建立準確的大型行動裝置資料庫。

裝置偵測是經由分析 User-Agent 字串來完成。 某些裝置製造商 (例如 Apple) 在 UA 中不提供足夠資訊，所以會停用此功能。

例如，Apple裝置不會在UA中共用裝置型號特有的權杖。 結果，無法使用簡單的關鍵字型方法偵測iPhone模型（例如iPhone 12 Pro、iPhone 12、iPhone 11 Pro Max等）。

為了解決此問題，[!DNL Target]會收集其他資料，以使用下列引數精確偵測iPhone和其他Apple裝置：

| 參數 | 類型 | 說明 |
|--- |--- |--- |
| devicePixelRatio | 字串 | 瀏覽器上實體畫素和裝置獨立畫素 (DIP) 之間的比例。 例如，「1.5」或「2」 |
| screenOrientation | 字串 | 裝置和瀏覽器的 JavaScript 引擎支援裝置方向切換。 可為橫向或縱向。 |
| webGLRenderer | 字串 | 顯示卡驅動程式的瀏覽器轉譯器。 |

>[!NOTE]
>
>使用Mobile SDK的客戶不需要採取任何動作，即可套用此功能。 使用 at.js 的客戶必須[升級至 at.js 版本 1.5.0](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank} (或更新版本)。

您可以選擇多個行動裝置屬性。 您可使用OR運運算元聯結多個選取專案。

使用自訂整合 (不使用 at.js 或 Mobile SDK) 的客戶可自行收集這些參數，然後以 mbox 參數傳遞。

1. 在[!DNL Target]介面中，按一下&#x200B;**[!UICONTROL 對象]** > **[!UICONTROL 建立對象]**。
1. 為對象命名並新增選擇性說明。
1. 將&#x200B;**[!UICONTROL 行動裝置]**&#x200B;拖放至對象產生器窗格。
1. 按一下&#x200B;**[!UICONTROL 「選取」]**，然後選取下列其中一個選項:

   * 裝置行銷名稱
   * 裝置型號
   * 裝置供應商
   * 是行動裝置
   * 是行動電話
   * 是平板電腦
   * 作業系統
   * 螢幕高度 (px)
   * 螢幕寬度 (px)

   >[!NOTE]
   >
   >您可以依行動裝置電信業者來鎖定目標，請使用[地理設定](/help/main/c-target/c-audiences/c-target-rules/geo.md#concept_5B4D99DE685348FB877929EE0F942670)。

1. （選用）為對象設定其他規則。
1. 按一下&#x200B;**[!UICONTROL 「完成」]**。

下圖顯示受眾鎖定目標訪客，這些訪客使用Google所製造的行動裝置。

![Target 行動裝置](assets/target_mobile.png)

## 考量事項

鎖定行動裝置為目標時，請考慮下列資訊：

### 鎖定執行iOS 12.2或更新版本的裝置

由於iOS 12.2中推出的新變更，若使用由&#x200B;**[!UICONTROL 裝置行銷名稱]**&#x200B;和指定iPhone模型的&#x200B;**[!UICONTROL 裝置模型]**&#x200B;定義的規則來建立對象，則會受到影響。 [!DNL Target]無法再鎖定已安裝iOS 12.2 （或更新版本）之iPhone的使用者。 不過，如果這些使用者沒有iOS 12.2 （或更新版本），則iPhone模型鎖定目標功能可繼續正常運作。

iOS 12.2 （或更新版本）更新不會影響下列模型的識別，因為這些模型不支援升級至iOS 12.2： iPhone、iPhone 3G、iPhone 3GS、iPhone 4、iPhone 4s、iPhone 5、iPhone 5c、iPad、iPad 2、iPad / Retina顯示器、iPad Retina （第4代）、iPod Touch 4和iPod Touch 5。

### 鎖定執行Safari 14.0.2 （或更新版本）的裝置

使用行動規則來鎖定在macOS上執行Safari 14.0.2版（或更新版本）的裝置時，由於Apple的使用者代理程式和DeviceAtlas發生已知問題，[!DNL Target]在Mac和iPad裝置上錯誤識別Safari。 此問題將在未來解決。

### 覆寫使用者代理的自訂指令碼 {#custom-scripts-overwrite-user-agent}

由於行動裝置目標定位需仰賴使用者代理字串，因此頁面上任何在[!DNL Target]讀取前修改`navigator.userAgent`的自訂指令碼都可能導致裝置目標定位失敗。

如果您的網站有自訂指令碼，可監聽所有事件，而不是它需要的特定事件，則可能會無意間攔截[!DNL Web SDK]事件並覆寫`navigator.userAgent`。 因此，[!DNL Target]會收到錯誤的裝置資訊，而不是訪客的實際裝置，而且不會提供預期的體驗。

如果行動裝置目標定位未如預期般運作，請檢查頁面上的任何自訂指令碼或事件接聽程式是否修改`navigator.userAgent`，並儘可能縮小這些接聽程式的範圍，以免無意中攔截[!DNL Target]或Web SDK事件。

## 訓練影片: 建立客群

此影片包括關於使用對象類別的資訊。

* 建立客群
* 定義對象類別

>[!VIDEO](https://video.tv.adobe.com/v/3507779?captions=chi_hant)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}

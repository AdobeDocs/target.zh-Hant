---
keywords: 變數;輪廓;參數;內建輪廓;方法;url 變數;地理輪廓;第三方輪廓;mbox 變數;促銷活動變數;客戶屬性
description: 檢視Adobe Target中適用於設定檔指令碼的各種設定檔、變數和引數的清單。
title: '[!DNL Target]中使用了哪些設定檔、變數和引數？'
feature: Audiences
role: User, Developer
level: Experienced
exl-id: 96ef9a56-fe76-428e-a164-c01829fdf45d
TQID: https://experienceleague.adobe.com/YMF4eXnu758kloK--c2mBzP-rwLBNRO2jLoV6s-P5JM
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 42%
---
# 輪廓和變數字彙表 {#profile-variable-glossary}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;在[!DNL Adobe Target]中尋找適合用於設定檔指令碼的內建設定檔、變數和引數。

>[!ENDSHADEBOX]

此頁面列出在設定檔指令碼中很實用的設定檔、變數和引數。

## 內建設定檔 {#built-in-profiles}

### 使用者設定檔 {#user-profiles}

| 個人資料 | 附註 |
|--- |--- |
| user.activeActivities<br>user.activeCampaigns | 即使使用者未在目前的工作階段與行銷活動/活動互動，仍傳回使用者所在的所有行銷活動/活動的行銷活動ID。 |
| user.pcId |  |
| user.sessionId |  |
| user.categoryAffinity |  |
| user.categoryAffinities | 傳回訪客已填入的相似性陣列 |
| user.isFirstSession |  |
| user.isNewSession |  |
| user.daysSinceLastVisit |  |
| user.browser | 使用者代理程式 |
| user.browserType | 傳回瀏覽器型別，例如safari、chrome等。 |
| user.parameter | 持續保存透過設定檔指令碼建立的設定檔屬性。 也會參照「系統」設定檔，例如地理位置、造訪次數等。 |

### 請求標頭設定檔 {#header-profiles}

| 個人資料 | 附註 |
|--- |--- |
| user.header | 所有 `user.header` 輪廓皆是由 mbox 請求標頭資料內建 |
| user.header(&#39;x-forwarded-for&#39;) | 訪客所在網路連線的公開顯示的 IP 位址。<br>此位址可以數種方式取得，例如[whatismyip.com](https://www.whatismyip.com/)。 IP位址不是NAT位址（內部位址），其開頭為10.、192.168.或172。<br>注意： user.header(&#39;x-cluster-client-ip&#39;)已過時。 |
| user.header(&#39;host&#39;) | 網站主機名稱 |
| user.header(&#39;cookie&#39;) | 訪客 cookie 資料 |
| user.header(&#39;user-agent&#39;) | 訪客瀏覽器使用者代理程式 |
| user.header(&#39;accept-language&#39;) | 訪客語言 |
| user.header(&#39;accept-encoding&#39;) | 訪客字元編碼 |
| user.header(&#39;accept&#39;) | 訪客語言和字元編碼 |
| user.header(&#39;connection&#39;) | 伺服器連線。 例如: keep-live |
| user.header(&#39;referrer&#39;) | 訪客目前頁面的網站 URL。 不適用於 Internet Explorer。 |

### 方法 {#methods}

| 方法 | 附註 |
|--- |--- |
| user.getLocal(&#39;param_name&#39;)； | 擷取使用`user.setLocal`設定的值。 |
| user.setLocal(&#39;param_name&#39;，&#39;value&#39;) | 在設定檔指令碼中建立持續存在的設定檔值。 這些值就像個人資料指令碼一樣持續存在，但只能在設定它們的指令碼中存取。 |
| user.get(&#39;param_name&#39;) |  |
| profile.get(&#39;param_name&#39;) | 取得要在設定檔指令碼中使用的設定檔引數的正確方式是profile.get(&#39;param_name&#39;)方法。 |
| profile.param(&#39;param_name&#39;); |  |
| profile.parameter(&#39;parameter_name&#39;); | 對 Mbox 參數持續保存是因為其profile.  首碼。 |

### 其他輪廓 {#other-profiles}

| 個人資料 | 附註 |
|--- |--- |
| profile.browserTime | 訪客的本機瀏覽器時間。 如需系統時間，請在描述檔指令碼中建立新的日期物件 |
| profile.averageDaysBetweenVisits |  |
| profile.sessionCount |  |
| profile.mobile.isTablet | 訪客裝置是平板電腦。<P>**注意**：此設定檔取代已棄用的舊版瀏覽器為iPad對象類別。 如需詳細資訊，請參閱[瀏覽器](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts)。 |
| profile.mobile.isMobilePhone | 訪客裝置是行動電話。<P>**注意**：此設定檔取代已棄用的舊版瀏覽器為iPhone對象類別。 如需詳細資訊，請參閱[瀏覽器](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts)。 |
| parameter= | 使用 mbox 傳遞之其他值的一般詞語，通常為名稱/值配對的形式。 除非使用 `profile.parameter` 或 `user.parameter`，否則不會持續保存。 |

## URL變數 {#url-variables}

| `landing` | `referrer` | `page` |
|---|---|---|
| `landing.url` | `referrer.url` | `page.url` |
| `landing.domain` | `referrer.domain` | `page.domain` |
| `landing.protocol` | `referrer.protocol` | `page.protocol` |
| `landing.param` | `referrer.param` | `page.param` |
| `landing.query` | `referrer.query` | `page.query` |

## 地理和行動電信業者設定檔 {#geo-profiles}

下列設定檔可供使用。 如需詳細資訊，請參閱[地理](/help/main/c-target/c-audiences/c-target-rules/geo.md#profile-scripts-tokens)。

* `profile.geolocation.country`
* `profile.geolocation.state`
* `profile.geolocation.city`
* `profile.geolocation.zip`
* `profile.geolocation.dma`
* `profile.geolocation.domainName`
* `profile.geolocation.ispName`
* `profile.geolocation.connectionSpeed`
* `profile.geolocation.mobileCarrier`
* `profile.geolocation.latitude`
* `profile.geolocation.longitude`

## Mbox變數 {#mbox-variables}

| 變數 | 附註 |
|--- |--- |
| `mbox.name` |  |
| mbox.param(&#39;param_name&#39;) |  |
| 自動和每個請求一併傳遞的參數:<ul><li>mbox.param(&#39;browserHeight&#39;)</li><li>mbox.param(&#39;browserTimeOffset&#39;)</li><li>mbox.param(&#39;browserWidth&#39;)</li><li>mbox.param(&#39;colorDepth&#39;)</li><li>mbox.param(&#39;mboxXDomain&#39;)</li><li>mbox.param(&#39;mboxTime&#39;)</li><li>mbox.param(&#39;screenHeight&#39;)</li><li>mbox.param(&#39;screenWidth&#39;)</li></ul> |  |
| 與訂單 mbox 一併傳遞的參數:<ul><li>mbox.param(&#39;orderId&#39;)</li><li>mbox.param(&#39;orderTotal&#39;)</li><li>mbox.param(&#39;productPurchasedId&#39;)</li></ul> |  |
| mbox3rdPartyId | mbox 參數，用來將客戶 ID 同步至 Target 的 mboxPCID。 客戶ID是公司用來追蹤訪客的ID，例如CRM ID、會籍ID或類似專案。 然後可以使用此ID透過設定檔API和[客戶屬性](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=zh-Hant){target=_blank}來新增資訊。 |
| mboxPageValue | 在每個 mbox 呼叫中，會指定一個值給頁面。 |
| mboxDebug | 僅用於除錯資訊。 新增至頁面URL，at.js會在此頁面尋找它。 |
| mboxOverride.browserIp | 設定和實際位置不同的地理位置，以測試在其他位置看起來如何。 請參閱下方的注意事項。 |

>[!NOTE]
>
>使用`mboxOverride`引數應僅在測試活動時完成，而不是在生產環境中完成。 使用任何`mboxOverride`引數可能造成使用[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)時的報表差異。 測試時使用[活動QA模式](/help/main/c-activities/c-activity-qa/activity-qa.md)，以確保活動在推播至即時環境之前能如預期般運作。

## 客戶屬性 {#customer-attributes}

可在輪廓指令碼中參考客戶屬性 ，格式為 `crs.get('<Datasource Name>.<Attribute name>')`。

這些屬性也可做為輪廓指令碼中的代號，以及直接用在產品建議中，不需要先使用輪廓指令碼。 Token的格式為： `${crs.datasourceName.attributeName}`。 請注意，應該從任何API呼叫中移除`datasourceName`中的空格。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-variables-profiles-parameters-methods.md}}

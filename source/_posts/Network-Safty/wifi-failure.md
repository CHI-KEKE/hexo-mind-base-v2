---
title: Wi-Fi 連不上，帳戶真的被鎖了嗎？
date: 2026-12-03 11:23:00
categories: network
description: 
top_img: https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ethic/network/network-landing.png
cover : https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ethic/network/network-landing.png
tags:
toc:
toc_number:
comments :
---

{% tabs Wifi 連線帳戶被鎖 %}

<!-- tab 一個 Wi‑Fi 網路-->
<div class="wf-heading wf-pink"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-wifi"></i></span><h2>一個 Wi‑Fi 網路</h2><span class="wf-heart" aria-hidden="true">♡</span></div>

<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-book-open"></i></span>[維根斯坦在《邏輯哲學論》](https://www.wittgensteinproject.org/w/index.php/Tractatus_Logico-Philosophicus_%28tree-like_view%29)區分名稱與陳述，名稱指向一個對象，陳述說出對象的狀態

<span class="wf-picto wf-pink" aria-hidden="true"><i class="fa-solid fa-wifi"></i></span>我在 Wi‑Fi 清單看到 `91APP-Private` 時，以為筆電掃得到就能連上，按下連線卻失敗


![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ethic/network/wifi-list.png)


<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-tower-broadcast"></i></span>清單上那串名字叫 **SSID**，它讓我知道附近有這個網路，而接下來筆電還要選基地台、進行身分驗證，同一個 SSID 可以由多台基地台提供，公司在不同樓層都設了 `91APP-Private`，筆電的 Wi‑Fi 清單仍列著這一個名稱，當我拿著筆電走到另一層樓，螢幕上的 SSID 還是 `91APP-Private`，筆電卻可能改連訊號較合適的基地台，查看 **BSSID** 才能辨認這次接觸的是哪個無線電端，SSID 沒變，BSSID 換了，這種切換叫 Wi‑Fi 漫遊（roaming）

<figure class="wf-visual wf-topology">
<figcaption>同一個網路名稱，可能通往不同樓層的基地台</figcaption>
<div class="wf-topology-name"><i class="fa-solid fa-laptop" aria-hidden="true"></i><span>筆電清單：<code>91APP-Private</code>（SSID）</span></div>
<div class="wf-topology-branches">
<div class="wf-topology-ap"><i class="fa-solid fa-tower-broadcast" aria-hidden="true"></i><strong>這一層的基地台</strong><small>有自己的 BSSID</small></div>
<div class="wf-topology-ap"><i class="fa-solid fa-tower-broadcast" aria-hidden="true"></i><strong>另一層的基地台</strong><small>另一個 BSSID</small></div>
</div>
<div class="wf-topology-next">掃到名稱 <span aria-hidden="true">→</span> 選擇基地台 <span aria-hidden="true">→</span> 身分驗證</div>
</figure>

<span class="wf-picto wf-emotion" aria-hidden="true"><i class="fa-solid fa-heart"></i></span>「漫遊」這個詞聽起來愜意，傷心的是，我再怎麼「漫遊」也沒有用，我連不上它！

![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ethic/network/wifi-roaming.png)



<!-- endtab -->

<!-- tab 無線網卡-->
<div class="wf-heading wf-green"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-microchip"></i></span><h2>無線網卡</h2><span class="wf-heart" aria-hidden="true">♡</span></div>

<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-eye"></i></span>書頁攤在眼前，光落到視網膜，[視網膜感光細胞把光轉成電訊號](https://www.nei.nih.gov/eye-health-information/healthy-vision/how-eyes-work)，視神經把訊號送往大腦，人才讀得出紙上的字，若這段傳遞出了問題，書頁還在眼前，字卻可能看不清



![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ethic/network/network-card.png)


<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-microchip"></i></span>我的筆電使用 `Intel Wi‑Fi 6E AX211 160MHz` 無線網卡搜尋附近網路、與基地台收發訊號，Windows 透過驅動程式操作它，讓它掃描網路、回報訊號強度，也能嘗試連接某個 BSSID，少了合適的驅動程式，Windows 可能連網路名稱都掃不到，現在清單列出了 `91APP-Private`，我知道搜尋這一關走通了

<figure class="wf-visual wf-parallel">
<figcaption>接收到了訊號，後面仍有工作要完成</figcaption>
<div class="wf-parallel-row"><strong>讀書頁</strong><span>光</span><b aria-hidden="true">→</b><span>視網膜</span><b aria-hidden="true">→</b><span>視神經</span><b aria-hidden="true">→</b><span>讀出文字</span></div>
<div class="wf-parallel-row"><strong>找 Wi‑Fi</strong><span>基地台訊號</span><b aria-hidden="true">→</b><span>無線網卡</span><b aria-hidden="true">→</b><span>驅動與 Windows</span><b aria-hidden="true">→</b><span>清單顯示名稱</span></div>
<div class="wf-parallel-pending"><i class="fa-solid fa-hourglass-half" aria-hidden="true"></i> 筆電接下來還有身分驗證</div>
</figure>

<span class="wf-picto wf-emotion" aria-hidden="true"><i class="fa-solid fa-circle-exclamation"></i></span>Windows 接著選擇基地台、依設定交換驗證訊息，驗證系統在另一端決定是否接受帳戶，到這裡，我認識了這張守在筆電裡的無線網卡，找出 `91APP-Private` 這一關，它盡了職責，可我還是連不上

<!-- endtab -->


<!-- tab Wi‑Fi 設定檔-->
<div class="wf-heading wf-yellow"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-file-lines"></i></span><h2>Wi‑Fi 設定檔</h2><span class="wf-heart" aria-hidden="true">♡</span></div>

<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-seedling"></i></span>[亞里斯多德在《形上學》區分「潛能」與「實現」](https://aristotle.johnhboyer.com/Meta/book/9/)，一顆種子埋在土裡，具備長成植物的潛能，嫩芽鑽出土、葉片展開，這份能力成了眼前看得見的植物

<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-file-lines"></i></span>打開 Windows 的 `91APP-Private` 設定檔，可以讀到安全模式與驗證方法，這些欄位寫的是電腦**準備怎麼連**，要看那次連線**發生了什麼**，得翻事件紀錄

<span class="wf-picto wf-pink" aria-hidden="true"><i class="fa-solid fa-terminal"></i></span>先用這個指令查看設定檔：

```bash
netsh wlan show profile name="91APP-Private"


## Profile 91APP-Private on interface Wi-Fi:
## =======================================================================
## 
## Applied: All User Profile
## 
## Profile information
## -------------------
##     Version                : 1
##     Type                   : Wireless LAN
##     Name                   : 91APP-Private
##     Control options        :
##         Connection mode    : Connect manually
##         Network broadcast  : Connect only if this network is broadcasting
##         AutoSwitch         : Do not switch to other networks
##         MAC Randomization  : Disabled
## 
## Connectivity settings
## ---------------------
##     Number of SSIDs        : 1
##     SSID name              : "91APP-Private"
##     Network type           : Infrastructure
##     Radio type             : [ Any Radio Type ]
##     Vendor extension          : Not present
## 
## Security settings
## -----------------
##     Authentication         : WPA2-Enterprise
##     Cipher                 : CCMP
##     Authentication         : WPA2-Enterprise
##     Cipher                 : GCMP
##     Security key           : Absent
##     802.1X                 : Enabled
##     EAP type               : Microsoft: Protected EAP (PEAP)
##     802.1X auth credential : Machine or user credential
##     Cache user information : Yes
## 
## Cost settings
## -------------
##     Cost                   : Unrestricted
##     Congested              : No
##     Approaching Data Limit : No
##     Over Data Limit        : No
##     Roaming                : No
##     Cost Source            : Default
```

<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-magnifying-glass"></i></span>輸出裡有一行 `Security key: Absent`，同一份輸出也列著 `WPA2-Enterprise`、`802.1X` 和 `PEAP`，這個網路讓每位使用者驗證自己的身分，沒有一組讓所有人共用的 Wi‑Fi 密碼，其他欄位放在下面這張表：

| 這份說明書記什麼 | `91APP-Private` 目前的設定 | 白話意思 |
|---|---|---|
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-wifi"></i></span>**找哪個網路** | 名稱／SSID：`91APP-Private` | 找這個名稱的網路，**沒有指定只能連某個 BSSID**，所以可在同名網路的基地台之間漫遊 |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-clock"></i></span>**何時連** | 手動連線；只連可偵測到的網路 | Windows 不把它當成要主動自動加入的網路 |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-arrows-rotate"></i></span>**是否換網路** | 不自動切到其他網路 | 這是指其他 **SSID**；不妨礙在 `91APP-Private` 內切換 BSSID |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-shield-halved"></i></span>**如何保護無線連線** | WPA2-Enterprise、AES、啟用 802.1X | 需要企業身分驗證；畫面中的「Security key: Absent」不表示漏設密碼，而是它沒有大家共用的一組 Wi‑Fi 密碼 |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-id-card"></i></span>**用哪類身分** | `machineOrUser` | 沒有使用者登入時可用電腦身分；使用者登入後用使用者身分，[Microsoft OneX 說明](https://learn.microsoft.com/en-us/windows/win32/nativewifi/onexschema-onex-element) |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-key"></i></span>**如何驗證使用者** | 外層 PEAP、內層 EAP-MSCHAPv2 | 先建立受保護的通道，再用使用者帳密完成驗證，[Microsoft EAP 方法說明](https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/network-access) |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-user"></i></span>**帳密從哪來** | `UseWinLogonCredentials=false` | 不直接取你目前的 Windows 登入帳密；Wi‑Fi 使用另外提供給 EAP 的認證，[Microsoft 設定說明](https://learn.microsoft.com/en-us/windows/win32/eaphost/mschapv2connectionpropertiesv1schema-usewinlogoncredentials-eaptype-element) |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-floppy-disk"></i></span>**下次是否沿用認證** | 是，`Cache user information: Yes` | Windows 可以保存你提供給 Wi‑Fi 的使用者認證，下次再使用，**實際密碼不以明文寫在這份設定檔裡** |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-gauge"></i></span>**加快重新連線** | PEAP 快速重連：開啟；PMK 快取：開啟，設定 720 分鐘、最多 128 筆 | 這兩項保存的是先前連線的會話／金鑰資料，**不是 128 次登入機會，也不是另一組 AD 密碼**，[Microsoft PMK 設定說明](https://learn.microsoft.com/en-us/uwp/schemas/mobilebroadbandschema/wlan/element-pmkcachettl) |
| <span class="wf-table-icon" aria-hidden="true"><i class="fa-solid fa-tower-broadcast"></i></span>**鄰近基地台預先驗證** | 關閉 | 不會預先對附近基地台做這項驗證；仍然可以漫遊 |

<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-arrows-rotate"></i></span>連線時，Windows 讀取這份設定檔，在附近的基地台中選擇一個可連的 BSSID，再按 `WPA2-Enterprise` 與 `PEAP` 的規則交換驗證訊息

<span class="wf-picto wf-pink" aria-hidden="true"><i class="fa-solid fa-user-lock"></i></span>而輪到使用者身分驗證時，Windows 可能拿出保存的認證資料，也可能在螢幕上請人輸入，驗證系統接受後，設備才能使用網路，另外，有注意到輸出裡的 `Cache user information: Yes` 嗎？在這裡，它說的是 Windows **允許保存使用者認證**，至於現在有沒有存、存了哪組帳密，這一欄沒寫

<span class="wf-picto wf-evidence" aria-hidden="true"><i class="fa-solid fa-floppy-disk"></i></span>所以我們要把設定檔上的 `Yes` 讀成**允許保存**，再比對 Event Viewer 的紀錄，09:57 的 EAP 事件留下 `User Uses Saved Credentials`，那一刻 Windows **用了保存的認證**

<figure class="wf-visual wf-evidence-lines">
<figcaption>同一件事，設定檔與事件紀錄各留下不同線索</figcaption>
<div class="wf-evidence-line"><span>設定檔</span><code>Cache user information: Yes</code><strong>允許保存</strong></div>
<div class="wf-evidence-line"><span>09:57 事件</span><code>User Uses Saved Credentials</code><strong>當時有使用</strong></div>
</figure>

<!-- endtab -->


<!-- tab 安全模式-->
<div class="wf-heading wf-pink"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-shield-halved"></i></span><h2>安全模式</h2><span class="wf-heart" aria-hidden="true">♡</span></div>


<span class="wf-picto wf-pink" aria-hidden="true"><i class="fa-solid fa-door-open"></i></span>我在 Wi‑Fi 清單上看見 `91APP-Private` 這塊招牌，筆電找到了入口，並且這個網路使用 `WPA2-Enterprise`，這表示每次連線都要驗證企業級的身分

<figure class="wf-visual wf-decision-flow">
<figcaption>從看見名稱到取得網路存取權</figcaption>
<div class="wf-flow-track">
<div class="wf-flow-node"><small>01 找到入口</small><strong>看到 SSID</strong></div>
<span class="wf-flow-arrow" aria-hidden="true">→</span>
<div class="wf-flow-node"><small>02 入口把關</small><strong><code>802.1X</code> 啟動驗證</strong></div>
<span class="wf-flow-arrow" aria-hidden="true">→</span>
<div class="wf-flow-node"><small>03 驗證身分</small><strong>基地台交給驗證伺服器</strong><small>帳密或憑證</small></div>
<span class="wf-flow-arrow" aria-hidden="true">→</span>
<div class="wf-flow-question"><span>接受？</span></div>
</div>
<div class="wf-flow-forks"><div class="wf-flow-yes"><b>接受</b><span>開放網路存取，建立後續無線傳輸使用的加密金鑰</span></div><div class="wf-flow-no"><b>拒絕</b><span>一般網路流量仍被擋在入口</span></div></div>
</figure>

<span class="wf-picto wf-evidence" aria-hidden="true"><i class="fa-solid fa-id-card"></i></span>這就是這個網路的安全模式設定，而我們使用公司的 AD 帳號進行驗證

<!-- endtab -->


<!-- tab IEEE 的 802.1X-->
<div class="wf-heading wf-green"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-door-open"></i></span><h2>IEEE 的 802.1X</h2><span class="wf-heart" aria-hidden="true">♡</span></div>



![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ethic/network/organization.png)



<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-door-closed"></i></span>`802.1X` 守在網路入口，我的筆電可以透過基地台交換驗證訊息，一般網路流量還停在入口外，身分被接受後才開放通行

<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-puzzle-piece"></i></span>`802.1X` 的名稱可以拆成三部分：

- <span class="wf-list-icon" aria-hidden="true"><i class="fa-solid fa-building-columns"></i></span>`IEEE`：制定標準的組織
- <span class="wf-list-icon" aria-hidden="true"><i class="fa-solid fa-diagram-project"></i></span>`802`：區域網路標準專案的編號，IEEE 說明它依當時的專案順序取得，並非「1980 年 2 月」的縮寫
- <span class="wf-list-icon" aria-hidden="true"><i class="fa-solid fa-door-closed"></i></span>`.1X`：這個系列中負責網路存取控制的標準代號

<span class="wf-picto wf-pink" aria-hidden="true"><i class="fa-solid fa-wifi"></i></span>`802.11` 是 Wi‑Fi 的無線網路標準系列，`802.1X` 管的是接入網路前的驗證與存取控制，有線網路也能使用 `802.1X`，這次筆電與基地台沿著下面的步驟交談：

<figure class="wf-visual wf-gate-map">
<figcaption><code>802.1X</code> 守住哪一道門</figcaption>
<div class="wf-gate-actors"><span><i class="fa-solid fa-laptop" aria-hidden="true"></i> 筆電</span><span><i class="fa-solid fa-tower-broadcast" aria-hidden="true"></i> 基地台：入口</span><span><i class="fa-solid fa-server" aria-hidden="true"></i> 驗證系統</span></div>
<div class="wf-gate-route"><b>驗證訊息</b><span>筆電 ⇄ 基地台（<code>EAPOL</code>）；基地台 ⇄ 驗證系統（轉送驗證）</span><strong>可交換</strong></div>
<div class="wf-gate-route wf-gate-closed"><b>一般網路流量</b><span>筆電 → 基地台 → 公司網路</span><strong>驗證前擋住</strong></div>
<div class="wf-gate-outcome">驗證成功才放行 <span aria-hidden="true">／</span> 驗證失敗就維持阻擋</div>
</figure>

<span class="wf-picto wf-evidence" aria-hidden="true"><i class="fa-solid fa-shield-halved"></i></span>`802.1X` 管的是入口何時放行，使用哪種身分資料、哪些帳號能進去，則由驗證設定與伺服器決定，這台筆電的設定檔選了 `PEAP` 與 `EAP‑MSCHAPv2`

<!-- endtab -->


<!-- tab 驗證協定-->
<div class="wf-heading wf-yellow"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-network-wired"></i></span><h2>驗證協定</h2><span class="wf-heart" aria-hidden="true">♡</span></div>

<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-tower-broadcast"></i></span>基地台公告 `91APP-Private` 和 `WPA2-Enterprise`，我在 Windows 的 Wi‑Fi 清單看見名字，`PEAP` 與內層的 `EAP‑MSCHAPv2` 則寫在本機設定檔裡，這台筆電收到公告後，Windows 依 `PEAP` 的規則處理驗證，網卡與驅動程式把訊息送到基地台，再把回覆帶回電腦

<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-lock"></i></span>`PEAP` 先建立受保護的通道，`EAP‑MSCHAPv2` 再在通道內處理帳密，這兩個名字寫在本機設定檔裡，Wi‑Fi 清單沒有列出這段安排，我翻開設定檔，才看見這台筆電準備用什麼方法驗證

<figure class="wf-visual wf-protocol-layers">
<figcaption>驗證方法是一層包著一層</figcaption>
<div class="wf-layer-outer"><strong><i class="fa-solid fa-lock" aria-hidden="true"></i> 外層 <code>PEAP</code></strong><span>先建立受保護的通道</span><div class="wf-layer-inner"><strong>內層 <code>EAP‑MSCHAPv2</code></strong><span>在通道裡處理帳密驗證</span></div></div>
<div class="wf-layer-source">這兩層寫在本機設定檔，Wi‑Fi 清單只讓我看見網路名稱</div>
</figure>

<!-- endtab -->


<!-- tab 驗證方法-->
<div class="wf-heading wf-pink"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-key"></i></span><h2>驗證方法</h2><span class="wf-heart" aria-hidden="true">♡</span></div>

<span class="wf-picto wf-pink" aria-hidden="true"><i class="fa-solid fa-key"></i></span>我想過是不是舊密碼害 Wi‑Fi 連不上，這個猜想可以擺上桌檢驗，先看電腦拿帳號與密碼做了什麼，再翻那次驗證留下的紀錄

<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-shield-halved"></i></span>`PEAP` 建好加密通道後，`EAP‑MSCHAPv2` 在通道裡處理帳密驗證，密碼不會以明文送到伺服器，電腦與伺服器透過挑戰與回覆交換資料：

<figure class="wf-visual wf-sequence-figure">
<figcaption>帳密驗證的往返，基地台轉送訊息，時間由上往下</figcaption>
<div class="wf-seq-head"><strong>Windows</strong><span>轉送</span><strong>驗證伺服器</strong></div>
<div class="wf-seq-row"><span>提供帳號</span><b aria-label="送往伺服器">→</b><span>接收帳號</span></div>
<div class="wf-seq-row"><span>收到隨機資料</span><b aria-label="送回電腦">←</b><span>送出隨機挑戰</span></div>
<div class="wf-seq-row"><span>用題目與密碼算出回覆</span><b aria-label="送往伺服器">→</b><span>檢查回覆</span></div>
<div class="wf-seq-row"><span>收到驗證結果</span><b aria-label="送回電腦">←</b><span>接受或拒絕</span></div>
</figure>

<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-arrows-rotate"></i></span>使用者改了 AD 密碼，Windows 若拿保存的舊 Wi‑Fi 認證計算回覆，伺服器可能拒絕這次驗證，要查是不是這件事害我連不上，先翻用戶端紀錄，看當時有沒有使用保存認證，再到伺服器端對照同一次驗證，看被拒的是哪個身分、拒絕原因寫了什麼

<span class="wf-picto wf-evidence" aria-hidden="true"><i class="fa-solid fa-circle-question"></i></span>保存的認證也可能是正確密碼，若伺服器寫著另一種拒絕原因，或兩端紀錄的身分與時間對不起來，「舊認證」這個猜想就要收回，眼下 09:57 的事件只寫了使用保存認證，沒有寫那是不是舊密碼

<!-- endtab -->


<!-- tab 查看連線紀錄-->
<div class="wf-heading wf-green"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-clock-rotate-left"></i></span><h2>查看連線紀錄</h2><span class="wf-heart" aria-hidden="true">♡</span></div>


![](https://pub-d7e550ef212547d888a6e01348459946.r2.dev/ethic/network/let-me-see-see.png)


<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-clock"></i></span>連線紀錄上，09:57 寫著使用保存認證，09:59 冒出帳戶問題，兩行相隔兩分鐘，我想知道它們是不是同一次驗證留下的痕跡，先把每一行攤開來看

<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-list-check"></i></span>Windows 的 EAP 事件可以到這裡查看：

<span class="wf-picto wf-pink" aria-hidden="true"><i class="fa-solid fa-folder-open"></i></span>`事件檢視器 → 應用程式及服務記錄 → Microsoft → Windows → EapHost → Operational`

<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-file-circle-question"></i></span>09:57 那行是 `User Uses Saved Credentials`，電腦在那一刻**用了保存的認證資料**，這行沒有密碼內容，現在電腦裡保存的資料是否相同，也看不出來，<span class="wf-breath" aria-hidden="true"></span>09:59 則顯示 `Root Cause String: 網路驗證因為使用者帳戶有問題而失敗`，這裡還看不出帳戶是否被鎖，<span class="wf-breath" aria-hidden="true"></span>把兩行放在一起，我還缺帳戶當時的狀態，以及伺服器端能否把它們對上同一次驗證

<figure class="wf-visual wf-event-timeline">
<figcaption>兩筆用戶端事件，相隔兩分鐘</figcaption>
<div class="wf-event"><time>09:57</time><div><strong><code>User Uses Saved Credentials</code></strong><span>當時使用保存的認證；內容未揭露</span></div></div>
<div class="wf-event wf-event-gap"><span>？</span><div>兩筆是否屬於同一次驗證，還要核對</div></div>
<div class="wf-event"><time>09:59</time><div><strong>使用者帳戶有問題</strong><span>事件沒有指出帳戶是否被鎖</span></div></div>
<div class="wf-event wf-event-pending"><span><i class="fa-solid fa-server" aria-hidden="true"></i></span><div>伺服器紀錄：核對身分、時間、拒絕原因與帳戶狀態</div></div>
</figure>

<span class="wf-picto wf-evidence" aria-hidden="true"><i class="fa-solid fa-magnifying-glass"></i></span>打開驗證系統或 AD 的紀錄，可以按這三個問題查：

1. <span class="wf-list-icon" aria-hidden="true"><i class="fa-solid fa-eye"></i></span>**觀察到了什麼？** 09:57 使用保存認證；09:59 出現帳戶問題訊息
2. <span class="wf-list-icon" aria-hidden="true"><i class="fa-solid fa-lightbulb"></i></span>**暫時推測什麼？** 保存的可能是舊密碼，但兩筆事件是否屬於同一次驗證、帳戶是否被鎖，仍待確認
3. <span class="wf-list-icon" aria-hidden="true"><i class="fa-solid fa-magnifying-glass"></i></span>**怎麼檢驗？** 對照公司驗證系統或 AD 的紀錄，核對身分、時間、拒絕原因與帳戶狀態

<!-- endtab -->


<!-- tab EAP-->
<div class="wf-heading wf-yellow"><span class="wf-heading-icon" aria-hidden="true"><i class="fa-solid fa-stethoscope"></i></span><h2>EAP</h2><span class="wf-heart" aria-hidden="true">♡</span></div>

<span class="wf-picto wf-green" aria-hidden="true"><i class="fa-solid fa-stethoscope"></i></span>診間裡有人說「我頭痛」，醫師會追問何時開始、看檢查結果、翻病史，[診斷需要整合不同來源的資訊](https://nap.nationalacademies.org/resource/21794/interactive/)，一個症狀背後可能有幾條不同的線索

<span class="wf-picto wf-pink" aria-hidden="true"><i class="fa-solid fa-wifi"></i></span>「連不上 Wi‑Fi」也是我眼前的症狀，網路名稱在不在清單、設定檔選了什麼方法、驗證訊息走到哪一步、伺服器為何拒絕，各有一份紀錄可以查

<span class="wf-picto wf-yellow" aria-hidden="true"><i class="fa-solid fa-diagram-project"></i></span>筆電靠網卡與驅動程式收發無線訊號，進入身分驗證後，Windows 透過 `EapHost` 執行 EAP 方法，網卡與驅動程式繼續把驗證訊息送出去、收回來，<span class="wf-breath" aria-hidden="true"></span>`EAP` 全名是 **Extensible Authentication Protocol**，框架裡可以放不同的驗證方法，這台電腦選了 `PEAP`，通道裡再用 `EAP‑MSCHAPv2` 驗證帳密，<span class="wf-breath" aria-hidden="true"></span>訊息送到公司驗證系統，由那一端決定接受或拒絕

<span class="wf-picto wf-evidence" aria-hidden="true"><i class="fa-solid fa-clipboard-list"></i></span>我手上有三個畫面：清單列著 `91APP-Private`，09:57 的事件寫著使用保存認證，09:59 的事件寫著帳戶問題，帳戶究竟有沒有被鎖、伺服器為何拒絕這次驗證，還要到伺服器紀錄裡找

<figure class="wf-visual wf-evidence-map">
<figcaption>每份紀錄能看到的範圍</figcaption>
<div class="wf-evidence-map-row"><span>Wi‑Fi 清單</span><strong>看見 <code>91APP-Private</code></strong><small>網路名稱</small></div>
<div class="wf-evidence-map-row"><span>設定檔</span><strong><code>PEAP</code>、<code>EAP‑MSCHAPv2</code></strong><small>準備採用的方法</small></div>
<div class="wf-evidence-map-row"><span>EAP 事件</span><strong>09:57 使用保存認證；09:59 帳戶問題</strong><small>用戶端線索</small></div>
<div class="wf-evidence-map-row wf-evidence-map-missing"><span>伺服器紀錄</span><strong>還要核對拒絕原因與帳戶狀態</strong><small>目前缺少</small></div>
</figure>




<span class="wf-picto wf-emotion" aria-hidden="true"><i class="fa-solid fa-heart-crack"></i></span>過十分鐘後，眼前螢幕上的 `91APP-Private` 還在，我的筆電也連上他了，使用的還是同一組帳密，完全法克...

<style>
@import url('https://fonts.googleapis.com/css2?family=Klee+One:wght@400;600&display=swap');

#article-container .tabs .tab-item-content {
  --wf-ink: #302b27;
  --wf-paper: #fbf7ef;
  --wf-line: #e9dfd0;
  color: var(--wf-ink);
  background: var(--wf-paper);
  border: 1px solid #eee4d6;
  border-radius: 0 0 22px 22px;
  padding: clamp(18px, 4vw, 42px);
  overflow-x: auto;
}
#article-container .tabs .nav-tabs {
  background: #fbf7ef;
  border-radius: 20px 20px 0 0;
  padding: 10px;
  gap: 6px;
}
#article-container .tabs .nav-tabs .tab {
  font-family: 'Klee One', 'Microsoft JhengHei', sans-serif;
  color: #514941;
  border-radius: 999px;
  padding: 8px 14px;
}
#article-container .tabs .nav-tabs .tab.active {
  background: #f4d5cf;
  color: #322722;
  box-shadow: none;
}
#article-container .wf-heading {
  --wf-swatch: #f5d2cf;
  position: relative;
  max-width: 780px;
  margin: 8px auto 32px;
  text-align: center;
  padding: 8px 0 22px;
  border-bottom: 1px dashed #d6c9b8;
}
#article-container .wf-heading.wf-green { --wf-swatch: #dce8cb; }
#article-container .wf-heading.wf-yellow { --wf-swatch: #f8e59e; }
#article-container .wf-heading .wf-heading-icon {
  display: inline-grid;
  place-items: center;
  width: 44px;
  height: 44px;
  margin-bottom: 6px;
  color: #665348;
  border: 1.5px solid #76665b;
  border-radius: 52% 45% 58% 43% / 44% 53% 47% 58%;
  transform: rotate(-8deg);
  background: #fffdf8;
  font-size: 18px;
}
#article-container .wf-heading h2 {
  position: relative;
  display: table;
  z-index: 0;
  margin: 8px auto 0;
  padding: 0 10px 5px;
  font-family: 'Klee One', 'Microsoft JhengHei', cursive;
  font-size: clamp(1.65rem, 4vw, 2.25rem);
  font-weight: 600;
  line-height: 1.5;
  letter-spacing: .045em;
  color: #2e2926;
  border: 0;
}
#article-container .wf-heading h2::after {
  content: '';
  position: absolute;
  z-index: -1;
  left: 1%;
  right: 1%;
  bottom: 7px;
  height: 38%;
  background: var(--wf-swatch);
  opacity: .88;
  border-radius: 36% 18% 30% 17% / 25% 35% 30% 45%;
  transform: rotate(-1.5deg);
}
#article-container .wf-heading .wf-heart {
  position: absolute;
  right: 9%;
  bottom: 8px;
  color: #a6746a;
  font-family: 'Klee One', cursive;
  font-size: 25px;
  transform: rotate(12deg);
}
#article-container .tabs .tab-item-content > p:has(> .wf-picto) {
  position: relative;
  max-width: 780px;
  margin: 0 auto 24px;
  padding: 3px 0 3px 54px;
  color: var(--wf-ink);
  font-size: 1rem;
  line-height: 1.94;
  letter-spacing: .012em;
  overflow-wrap: anywhere;
}
#article-container .tabs .tab-item-content > p.wf-emotion,
#article-container .tabs .tab-item-content > p:has(> .wf-picto.wf-emotion) {
  margin-top: 28px;
  padding-top: 13px;
  padding-bottom: 13px;
  border-top: 1px dashed #dcbeb6;
  border-bottom: 1px dashed #dcbeb6;
  color: #664f49;
}
#article-container .tabs .tab-item-content > p:has(> .wf-picto.wf-evidence) {
  border-left: 3px solid #b9cfa8;
  padding-left: 51px;
}
#article-container .wf-picto {
  position: absolute;
  top: 2px;
  left: 3px;
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  color: #55463f;
  background: #f5d6d1;
  border-radius: 45% 56% 46% 58% / 55% 44% 58% 43%;
  font-size: 17px;
  transform: rotate(-7deg);
}
#article-container .wf-picto.wf-green { background: #dce8cd; }
#article-container .wf-picto.wf-yellow { background: #f8e6a4; }
#article-container .wf-breath { display: block; height: 9px; }
#article-container .tabs .tab-item-content > p:has(> .wf-picto) strong {
  color: #2f3428;
  background: linear-gradient(transparent 53%, #e2ebd3 53%, #e2ebd3 91%, transparent 91%);
  padding: 0 .08em;
}
#article-container .tabs .tab-item-content > p:has(> .wf-picto) code,
#article-container .tabs .tab-item-content li code,
#article-container .tabs .tab-item-content > table code {
  color: #655044;
  background: #f7eddc;
  border-radius: 5px;
  padding: .08em .31em;
  white-space: normal;
  overflow-wrap: anywhere;
}
#article-container .tabs .tab-item-content a {
  color: #6c7154;
  text-decoration-thickness: 1px;
  text-underline-offset: 3px;
}
#article-container .tabs .tab-item-content > ol,
#article-container .tabs .tab-item-content > ul {
  max-width: 780px;
  margin: 18px auto 26px;
  padding: 2px 0 2px 42px;
}
#article-container .tabs .tab-item-content > ol { counter-reset: wf-step; list-style: none; }
#article-container .tabs .tab-item-content > ul { list-style: none; }
#article-container .tabs .tab-item-content > ol > li,
#article-container .tabs .tab-item-content > ul > li {
  position: relative;
  margin: 0 0 10px;
  padding: 6px 0 6px 35px;
  color: var(--wf-ink);
  line-height: 1.8;
}
#article-container .tabs .tab-item-content > ol > li::before {
  counter-increment: wf-step;
  content: counter(wf-step, decimal-leading-zero);
  position: absolute;
  left: -39px;
  top: 5px;
  display: grid;
  place-items: center;
  width: 31px;
  height: 31px;
  font: 600 13px 'Klee One', sans-serif;
  color: #5d5144;
  background: #f6e3a0;
  border: 1px solid #dcc999;
  border-radius: 50% 45% 55% 46%;
}
#article-container .tabs .tab-item-content > ul > li::before {
  content: '✦';
  position: absolute;
  left: -38px;
  top: 5px;
  display: grid;
  place-items: center;
  width: 30px;
  height: 30px;
  color: #5a6a4c;
  background: #e0ebd2;
  border-radius: 45% 55% 50% 52%;
}
#article-container .wf-list-icon,
#article-container .wf-table-icon {
  display: inline-grid;
  place-items: center;
  width: 28px;
  height: 28px;
  margin-right: 9px;
  color: #76604f;
  background: #f8e9c7;
  border-radius: 50%;
  vertical-align: middle;
  font-size: 13px;
}
#article-container .wf-table-icon {
  display: grid;
  margin: 0 0 5px;
}
#article-container .tabs .tab-item-content > figure.highlight {
  max-width: 780px;
  max-height: 370px;
  margin: 20px auto 24px;
  overflow: auto;
  background: #eeeae1;
  border: 1px solid #d8cfc1;
  border-radius: 16px;
  box-shadow: 0 7px 18px rgba(75, 58, 42, .06);
}
#article-container .tabs .tab-item-content > figure.highlight pre,
#article-container .tabs .tab-item-content > figure.highlight code {
  font-size: 12.5px;
  line-height: 1.65;
}
#article-container .tabs .tab-item-content > table {
  display: block;
  width: max-content;
  min-width: 680px;
  max-width: 100%;
  margin: 22px auto 28px;
  overflow-x: auto;
  border: 1px solid #e5dacb;
  border-radius: 15px;
  border-collapse: separate;
  border-spacing: 0;
  background: #fffdf8;
  font-size: .91rem;
  line-height: 1.7;
}
#article-container .tabs .tab-item-content > table th {
  color: #3f352c;
  background: #f2e5c0;
  font-weight: 700;
}
#article-container .tabs .tab-item-content > table th,
#article-container .tabs .tab-item-content > table td {
  min-width: 145px;
  padding: 13px 15px;
  border-bottom: 1px solid #eee5d9;
  vertical-align: top;
}
#article-container .tabs .tab-item-content > table tr:nth-child(even) td { background: #faf8f1; }
#article-container .tabs .tab-item-content > table tr:last-child td { border-bottom: 0; }
#article-container .tabs .tab-item-content > table td:first-child { min-width: 155px; font-weight: 600; }
#article-container .wf-visual {
  max-width: 780px;
  margin: 30px auto 34px;
  padding: 18px 4px 22px;
  border-top: 1px solid #d9cfbe;
  border-bottom: 1px solid #d9cfbe;
  color: #3c3730;
  font-size: .94rem;
  line-height: 1.7;
}
#article-container .wf-visual figcaption {
  margin: 0 0 19px;
  color: #67584c;
  font-family: 'Klee One', 'Microsoft JhengHei', sans-serif;
  font-size: 1.06rem;
  font-weight: 600;
  text-align: center;
}
#article-container .wf-visual code { overflow-wrap: anywhere; white-space: normal; }
#article-container .wf-topology-name {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  width: fit-content;
  max-width: 100%;
  margin: auto;
  padding: 9px 17px;
  background: #f4e1dc;
  border-radius: 999px;
}
#article-container .wf-topology-branches {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 22px;
  max-width: 620px;
  margin: 30px auto 14px;
  position: relative;
}
#article-container .wf-topology-branches::before {
  content: '';
  position: absolute;
  top: -17px;
  left: 25%;
  right: 25%;
  height: 17px;
  border: 2px solid #9bb396;
  border-bottom: 0;
  border-radius: 10px 10px 0 0;
}
#article-container .wf-topology-ap {
  display: grid;
  justify-items: center;
  gap: 2px;
  padding: 12px 8px;
  border-bottom: 3px solid #c3d6b7;
  text-align: center;
}
#article-container .wf-topology-ap i { color: #759776; }
#article-container .wf-topology-ap small { color: #70645b; }
#article-container .wf-topology-next { text-align: center; color: #695b50; }
#article-container .wf-topology-next span { padding: 0 8px; color: #b77b6b; }
#article-container .wf-parallel-row {
  display: grid;
  grid-template-columns: 92px repeat(3, minmax(0, 1fr) 18px) minmax(0, 1fr);
  align-items: center;
  gap: 5px;
  padding: 10px 0;
  border-bottom: 1px dashed #ded4c7;
  text-align: center;
}
#article-container .wf-parallel-row strong { color: #766251; text-align: left; }
#article-container .wf-parallel-row span { padding: 7px 3px; background: #f4f0e6; border-radius: 6px; }
#article-container .wf-parallel-row b { color: #a8816b; }
#article-container .wf-parallel-pending { padding: 12px 0 0 97px; color: #9a6659; }
#article-container .wf-evidence-line,
#article-container .wf-evidence-map-row {
  display: grid;
  grid-template-columns: 110px minmax(0, 1fr) 130px;
  align-items: center;
  gap: 14px;
  padding: 11px 8px;
  border-bottom: 1px dashed #d8d0c2;
}
#article-container .wf-evidence-line > span,
#article-container .wf-evidence-map-row > span { color: #8b675b; font-weight: 700; }
#article-container .wf-evidence-line > strong,
#article-container .wf-evidence-map-row > small { color: #59745b; text-align: right; }
#article-container .wf-evidence-map-missing { border-bottom: 0; background: #f9f2ed; }
#article-container .wf-evidence-map-missing > small { color: #a0645b; }
#article-container .wf-flow-track { display: flex; align-items: center; gap: 4px; }
#article-container .wf-flow-node { flex: 1; min-width: 0; padding: 11px 8px; border-bottom: 3px solid #bbceb2; text-align: center; }
#article-container .wf-flow-node small { display: block; color: #796c5c; }
#article-container .wf-flow-node strong { display: block; }
#article-container .wf-flow-arrow { color: #b97b68; font-size: 1.35rem; }
#article-container .wf-flow-question { display: grid; place-items: center; flex: 0 0 75px; width: 75px; height: 75px; border: 2px solid #bd8c78; transform: rotate(45deg); font-weight: 700; text-align: center; }
#article-container .wf-flow-question span { transform: rotate(-45deg); }
#article-container .wf-flow-forks { display: grid; grid-template-columns: 1fr 1fr; gap: 25px; margin: 27px 0 0 auto; max-width: 440px; }
#article-container .wf-flow-forks > div { padding: 7px 10px; border-left: 3px solid #a9c79f; }
#article-container .wf-flow-forks .wf-flow-no { border-color: #d49d8e; }
#article-container .wf-flow-forks b { display: block; color: #54725a; }
#article-container .wf-flow-forks .wf-flow-no b { color: #a0665d; }
#article-container .wf-gate-actors { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; padding: 0 0 12px; border-bottom: 2px solid #b7caaa; text-align: center; font-weight: 700; }
#article-container .wf-gate-route { display: grid; grid-template-columns: 115px minmax(0, 1fr) 90px; gap: 10px; align-items: center; padding: 14px 4px; border-bottom: 1px dashed #d7cbbd; }
#article-container .wf-gate-route b { color: #655b4e; }
#article-container .wf-gate-route span { text-align: center; }
#article-container .wf-gate-route strong { color: #57775b; text-align: right; }
#article-container .wf-gate-closed strong { color: #a06559; }
#article-container .wf-gate-closed span { text-decoration: line-through; text-decoration-color: #b77d6d; }
#article-container .wf-gate-outcome { padding-top: 11px; text-align: center; color: #766051; }
#article-container .wf-layer-outer { max-width: 650px; margin: auto; padding: 16px 20px 20px; border: 2px solid #a8bba4; border-radius: 24px; background: #f2f6ed; }
#article-container .wf-layer-outer > strong,
#article-container .wf-layer-outer > span,
#article-container .wf-layer-inner > strong,
#article-container .wf-layer-inner > span { display: block; }
#article-container .wf-layer-outer > span,
#article-container .wf-layer-inner > span { color: #6b6258; }
#article-container .wf-layer-inner { margin: 14px 0 0 28px; padding: 13px 18px; border: 2px solid #d7b9aa; border-radius: 15px; background: #fff9f3; }
#article-container .wf-layer-source { padding: 12px 0 0; text-align: center; color: #78695d; }
#article-container .wf-seq-head,
#article-container .wf-seq-row { display: grid; grid-template-columns: minmax(0, 1fr) 95px minmax(0, 1fr); gap: 6px; text-align: center; }
#article-container .wf-seq-head { padding-bottom: 10px; border-bottom: 2px solid #b6cbaa; }
#article-container .wf-seq-head span { color: #796b60; font-size: .82rem; }
#article-container .wf-seq-row { position: relative; min-height: 61px; align-items: center; border-bottom: 1px dashed #ded3c4; }
#article-container .wf-seq-row > span { padding: 8px; }
#article-container .wf-seq-row > span:first-child { border-right: 1px dashed #b8b6aa; }
#article-container .wf-seq-row > span:last-child { border-left: 1px dashed #b8b6aa; }
#article-container .wf-seq-row b { color: #aa7566; font-size: 1.4rem; }
#article-container .wf-event { display: grid; grid-template-columns: 76px minmax(0, 1fr); gap: 15px; margin-left: 33px; padding: 0 0 18px 17px; border-left: 2px solid #abc5a4; }
#article-container .wf-event > time,
#article-container .wf-event > span { position: relative; color: #855f53; font-weight: 700; }
#article-container .wf-event > time::before,
#article-container .wf-event > span::before { content: ''; position: absolute; left: -25px; top: 6px; width: 12px; height: 12px; border-radius: 50%; background: #b7d0a9; }
#article-container .wf-event div strong,
#article-container .wf-event div span { display: block; }
#article-container .wf-event-gap { border-left-style: dashed; color: #7e736b; font-style: italic; }
#article-container .wf-event-gap > span::before,
#article-container .wf-event-pending > span::before { background: #e5c5b4; }
#article-container .wf-event-pending { border-left-color: transparent; color: #825e52; }
@media (max-width: 600px) {
  #article-container .tabs .tab-item-content { padding: 18px 12px 26px; }
  #article-container .tabs .tab-item-content > p:has(> .wf-picto) {
    padding: 3px 0 3px 42px;
    font-size: .96rem;
    line-height: 1.86;
  }
  #article-container .tabs .tab-item-content > p:has(> .wf-picto.wf-emotion) { padding-top: 12px; padding-bottom: 12px; }
  #article-container .tabs .tab-item-content > p:has(> .wf-picto.wf-evidence) { padding-left: 39px; }
  #article-container .wf-picto { left: 2px; top: 2px; width: 29px; height: 29px; font-size: 14px; }
  #article-container .wf-heading { margin-bottom: 24px; }
  #article-container .tabs .tab-item-content > ol,
  #article-container .tabs .tab-item-content > ul { padding-left: 35px; }
  #article-container .tabs .tab-item-content > ol > li,
  #article-container .tabs .tab-item-content > ul > li { padding: 6px 0 6px 27px; }
  #article-container .tabs .tab-item-content > ol > li::before,
  #article-container .tabs .tab-item-content > ul > li::before { left: -32px; }
  #article-container .wf-list-icon { width: 23px; height: 23px; margin-right: 5px; }
  #article-container .wf-visual { font-size: .86rem; padding: 16px 0 18px; }
  #article-container .wf-visual figcaption { font-size: .98rem; }
  #article-container .wf-topology-branches { gap: 8px; }
  #article-container .wf-topology-ap { padding: 10px 2px; }
  #article-container .wf-topology-next span { padding: 0 2px; }
  #article-container .wf-parallel-row { grid-template-columns: 1fr; gap: 0; padding: 10px 0; }
  #article-container .wf-parallel-row strong { text-align: center; margin-bottom: 8px; }
  #article-container .wf-parallel-row b { line-height: 1; transform: rotate(90deg); }
  #article-container .wf-parallel-row span { max-width: 250px; width: 100%; margin: auto; }
  #article-container .wf-parallel-pending { padding-left: 0; text-align: center; }
  #article-container .wf-evidence-line,
  #article-container .wf-evidence-map-row { grid-template-columns: 1fr; gap: 2px; padding: 10px 5px; }
  #article-container .wf-evidence-line > strong,
  #article-container .wf-evidence-map-row > small { text-align: left; }
  #article-container .wf-flow-track { flex-direction: column; }
  #article-container .wf-flow-node { width: 100%; }
  #article-container .wf-flow-arrow { transform: rotate(90deg); }
  #article-container .wf-flow-question { flex: 0 0 62px; width: 62px; height: 62px; margin: 12px auto; }
  #article-container .wf-flow-forks { max-width: none; gap: 10px; margin-top: 12px; }
  #article-container .wf-gate-actors { font-size: .76rem; gap: 3px; }
  #article-container .wf-gate-route { grid-template-columns: 1fr; gap: 3px; text-align: left; }
  #article-container .wf-gate-route span,
  #article-container .wf-gate-route strong { text-align: left; }
  #article-container .wf-layer-inner { margin-left: 10px; }
  #article-container .wf-seq-head,
  #article-container .wf-seq-row { grid-template-columns: minmax(0, 1fr) 32px minmax(0, 1fr); gap: 0; }
  #article-container .wf-seq-row > span { padding: 6px 2px; }
  #article-container .wf-event { margin-left: 7px; grid-template-columns: 57px minmax(0, 1fr); gap: 5px; padding-left: 13px; }
  #article-container .wf-event > time::before,
  #article-container .wf-event > span::before { left: -21px; }
}
</style>

<!-- endtab -->


{% endtabs %}

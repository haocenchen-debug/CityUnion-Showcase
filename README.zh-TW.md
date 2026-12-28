[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

<p align="center">
  <a href="https://www.cityunion.link/"><img src="assets/cityunion-enterprise.png" width="380" alt="CityUnion"></a>
</p>

<h1 align="center">CityUnion · CNL 网联</h1>
<p align="center"><strong>網路維運與專案管理平臺</strong></p>
<p align="center">
  <a href="docs/operations.zh-TW.md">從告警到工費</a> ·
  <a href="docs/projects.zh-TW.md">從合約到收款</a> ·
  <a href="CHANGELOG.zh-TW.md">更新紀錄</a> ·
  <a href="https://www.cityunion.link/platform/zh-hant/">產品官網</a>
</p>

園區斷網，網管要找出受影響的線路，工隊要知道到哪裡搶修。客戶續約時，專案經理還得查清合約到期日、交付記錄和未收款。**CNL 网联**為專線接入、校園網營運和企業網路維護團隊提供這些工作所需的裝置、工單與專案記錄。

![AOS 監控大螢幕上的交換機、介面、VLAN 和雙向速率](assets/aos-wall.png)

*選中連線可以對照兩端介面。本文及配套截圖均使用示例資料。*

## 光纖終端恢復連線後，維修人員還要出發嗎？

確認同一故障已排除後，系統會自動撤銷尚未接單的工單並記錄原因。若已接單但尚未回報完工，系統會通知接單人本人確認。

[查看撤單條件與通知範例 →](docs/operations.zh-TW.md#recovery)

## 各模組能做什麼？

- **AOS · 採集中心**<br>輪詢交換機和 OLT，審核主動回報的 Panabit 裝置。檢視任務佇列、耗時、逾時和重試，按裝置分配同時採集的任務數。
- **AOS · 監控與工單**<br>按客戶關聯交付裝置和埠，在拓撲上核對光功率、VLAN、流量與 WAN 狀態。跟進派單、改派、返修和工費。
- **PMS · 專案履約**<br>擬約、簽章、歸檔，追蹤施工、驗收、帳期和續簽。掃描辨識的欄位可對照原件複核。
- **PMS · 收支**<br>按帳單核對開票、收款和餘額。管理供應商採購、發票、付款申請與返款審批。
- **IAM · 人員與權限**<br>維護人員檔案、帳號對應、角色、工隊、客戶綁定和審批記錄。管理 API 版本目錄、訊息場景及審計日誌。
- **微信協作**<br>服務號提供綁定指引和工單提醒，小程式支援接單、回單與專案查詢，企業微信支援自然語言追問。

## 同一個身份，怎樣進入不同工作臺？

```mermaid
flowchart TD
    A["網頁與小程式"] --> C["身份關聯與權限核對"]
    B["服務號與企業微信"] --> C
    C --> D["AOS 維運"]
    C --> E["PMS 專案"]
    D --> F["裝置、工單與工隊"]
    E --> G["合約、帳單與收付款"]
```

圖示為業務分工。IAM 維護人員與角色，AOS 按管理域和工單核驗權限，PMS 按專案和財務職責核驗。IAM 管理員不自動獲得業務審批權。訊息中心配置通知場景，來源系統按綁定和權限確定收件人。

[**網頁掃碼登入**](assets/web-login.png)　先選 AOS 或 PMS，再用微信掃碼。帳號唯一對應時直接進入，有衝突時由本人核實。

## 從告警到工費

東樓光纖數據機離線，上級 OLT 卻仍然線上。管理員確認建單後，工隊到場拍照並登記輔材。回單後，系統重新檢查**原來報障的光纖數據機**，滿足恢復條件才自動完結。符合計費條件的工單生成待結算記錄，財務另行付款。

企業微信每天於北京時間 09:00 彙整新增的黃色預警。線路中斷與恢復仍會即時通知。

[**檢視恢復、返修與人工核查的判斷依據 →**](docs/operations.zh-TW.md)

## 從合約到收款

一份專線合約分期收費，專案人員可以從合約查到當期帳單和每筆回單，也能從一筆到帳反查所屬帳期。系統核對金額與憑據，經辦人確認核銷。

![PMS 網路服務合約擬約介面](assets/pms-contract.png)

[**看一張 24,000 元帳單怎樣分兩次核銷 →**](docs/projects.zh-TW.md)

## 工隊、網管和客戶怎樣協作？

| 工隊接單 | 現場回單 | 員工查專案 |
| --- | --- | --- |
| <a href="assets/dispatch.png"><img src="assets/dispatch.png" alt="公共工單池中的光路故障" width="220"></a> | <a href="assets/field.png"><img src="assets/field.png" alt="帶定位的現場照片和輔材用量" width="220"></a> | <a href="assets/cnl-projects.png"><img src="assets/cnl-projects.png" alt="小程式專案列表示例" width="220"></a> |

在已綁定的維運群裡 @ 助手，或在企微私聊中引用告警。AI 結合上下文識別裝置和問題，按本人權限查詢取樣與工單。裝置重名時會要求補充地點或編號。

AOS 支援 Claude、OpenAI 和 DeepSeek。管理員可為每項功能選擇主要與備援模型，企業微信群組與私訊也能分別設定。 依功能選擇主要與備用 API、模型和思考強度後自動儲存。管理員可依模組與用途查看近 30 天的請求及 Token 用量。 支援貼上 New API 設定。 正常採集由本機規則判斷，複雜異常才觸發 AI。 [瞭解備援機制 →](docs/operations.zh-TW.md#ai)

> **網管**　東樓光纖數據機離線了多久？<br>
> **助手**　24 分鐘。09:12 離線，09:36 恢復。<br>
> **網管**　現在收光多少？<br>
> **助手**　09:40 測得 −22 dBm。缺少對端發光讀數，暫時無法計算光衰。

工隊在服務號「綁定說明」中檢視綁定指南，從「AOS 工單」接收任務。客戶進入「网联CNL」小程式的客戶中心，僅檢視獲授權的專案、合約、發票、帳單、附件和線路狀態。

## 客戶全鏈路追蹤

**隔離驗證中，尚未上線。** 目標是從客戶交付點追到實際 WAN 出口。證據缺失的環節保留為待核實。 [檢視鏈路判斷依據 →](docs/operations.zh-TW.md#wan)

---

本倉庫僅展示產品介面與業務流程，不含業務原始碼、部署配置或客戶資料。

[陕西城市网联网络科技有限公司](https://www.cityunion.link/)　·　[cswl@sxcswl.cn](mailto:cswl@sxcswl.cn)

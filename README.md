**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

<p align="center">
  <a href="https://www.cityunion.link/"><img src="assets/cityunion-enterprise.png" width="380" alt="CityUnion"></a>
</p>

<h1 align="center">CityUnion · CNL 网联</h1>
<p align="center"><strong>网络运维与项目管理平台</strong></p>
<p align="center">
  <a href="docs/operations.md">从告警到工费</a> ·
  <a href="docs/projects.md">从合同到收款</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="https://www.cityunion.link/platform/">产品官网</a>
</p>

园区断网，网管要找出受影响的线路，工队要知道到哪里抢修。客户续约时，项目经理还得查清合同到期日、交付记录和未收款。**CNL 网联**为专线接入、校园网运营和企业网络维护团队提供这些工作所需的设备、工单与项目记录。

![AOS 大屏上的交换机、接口、VLAN 和双向速率](assets/aos-wall.png)

*选中连线可以对照两端接口。本文及配套截图均使用示例数据。*

## 光猫已恢复，工队还要出发吗？

同一故障确认恢复后，未接单的工单自动撤销并记录原因。工队已经接单但还没回单，系统会通知接单人本人确认。

[查看撤单条件和通知示例 →](docs/operations.md#recovery)

## 各模块能做什么？

- **AOS · 采集中心**<br>轮询交换机和 OLT，审批主动上报的派网（Panabit）设备。查看任务队列、耗时、超时和重试，调整采集任务的并发数量。
- **AOS · 监控与工单**<br>按客户关联交付设备和端口，在拓扑上核对光功率、VLAN、流量与 WAN 状态。跟进派单、改派、返修和工费。
- **PMS · 项目履约**<br>拟约、签章、归档，跟踪施工、验收、账期和续签。扫描识别的字段可对照原件复核。
- **PMS · 收支**<br>按账单核对开票、收款和余额。管理供应商采购、发票、付款申请与返款审批。
- **IAM · 人员与权限**<br>维护人员档案、账号映射、角色、工队、客户绑定和审批记录。管理 API 版本目录、消息场景及审计日志。
- **微信协作**<br>服务号提供绑定指引和工单提醒，小程序支持接单、回单与项目查询，企业微信支持自然语言追问。

## 同一个身份，怎样进入不同工作台？

```mermaid
flowchart TD
    A["网页与小程序"] --> C["身份关联与权限核对"]
    B["服务号与企业微信"] --> C
    C --> D["AOS 运维"]
    C --> E["PMS 项目"]
    D --> F["设备、工单与工队"]
    E --> G["合同、账单与收付款"]
```

图示为业务分工。IAM 维护人员与角色，AOS 按管理域和工单核验权限，PMS 按项目和财务职责核验。IAM 管理员不自动获得业务审批权。消息中心配置通知场景，来源系统按绑定和权限确定收件人。

[**网页扫码登录**](assets/web-login.png)　先选 AOS 或 PMS，再用微信扫码。账号唯一匹配时直接进入，有冲突时由本人核实。

## 从告警到工费

东楼光猫离线，上级 OLT 却仍然在线。管理员确认建单后，工队到场拍照并登记辅材。回单后，系统重新检查**原来报障的光猫**，满足恢复条件才自动完结。符合计费条件的工单生成待结算记录，财务另行付款。

每天 09:00（北京时间），AOS 通过企业微信汇总新增黄色预警。线路中断和恢复仍会即时通知。

[**查看恢复、返修与人工核查的判断依据 →**](docs/operations.md)

## 从合同到收款

一份专线合同分期收费，项目人员可以从合同查到当期账单和每笔回单，也能从一笔到账反查所属账期。系统核对金额与凭据，经办人确认核销。

![PMS 网络服务合同拟约界面](assets/pms-contract.png)

[**看一张 24,000 元账单怎样分两次核销 →**](docs/projects.md)

## 工队、网管和客户怎样协作？

| 工队接单 | 现场回单 | 员工查项目 |
| --- | --- | --- |
| <a href="assets/dispatch.png"><img src="assets/dispatch.png" alt="公共工单池中的光路故障" width="220"></a> | <a href="assets/field.png"><img src="assets/field.png" alt="带定位的现场照片和辅材用量" width="220"></a> | <a href="assets/cnl-projects.png"><img src="assets/cnl-projects.png" alt="小程序项目列表示例" width="220"></a> |

在已绑定的运维群里 @ 助手，或在企微私聊中引用告警。AI 结合上下文识别设备和问题，按本人权限查询采样与工单。设备重名时会要求补充地点或编号。

AOS 支持 Claude、OpenAI 和 DeepSeek。管理员可以为每项功能选择主用和备用模型，企微群聊与私聊也可分别配置。 按功能选择主备 API、模型和思考强度后自动保存。管理员可按模块和用途查看近 30 天的请求和 Token 用量。 支持粘贴 New API 配置。 正常采集由本地规则判断，复杂异常才触发 AI。 [了解备用通道 →](docs/operations.md#ai)

> **网管**　东楼光猫离线了多久？<br>
> **助手**　24 分钟。09:12 离线，09:36 恢复。<br>
> **网管**　现在收光多少？<br>
> **助手**　09:40 测得 −22 dBm。缺少对端发光读数，暂时无法计算光衰。

工队在服务号「绑定说明」中查看绑定指南，从「AOS 工单」接收任务。客户进入「网联CNL」小程序的客户中心，仅查看获授权的项目、合同、发票、账单、附件和线路状态。

## 客户全链路追踪

**隔离验证中，尚未上线。** 目标是从客户交付点追到实际 WAN 出口。证据缺失的环节保留为待核实。 [查看链路判断依据 →](docs/operations.md#wan)

---

本仓库仅展示产品界面与业务流程，不含业务源码、部署配置或客户资料。

[陕西城市网联网络科技有限公司](https://www.cityunion.link/)　·　[cswl@sxcswl.cn](mailto:cswl@sxcswl.cn)

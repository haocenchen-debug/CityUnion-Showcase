[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md)

<p align="center">
  <a href="https://www.cityunion.link/"><img src="assets/cityunion-enterprise.png" width="380" alt="CityUnion"></a>
</p>

<h1 align="center">CityUnion · CNL 网联</h1>
<p align="center"><strong>Network operations and project management</strong></p>
<p align="center">
  <a href="docs/operations.en.md">From alarm to crew settlement</a> ·
  <a href="docs/projects.en.md">From contract to payment</a> ·
  <a href="CHANGELOG.en.md">Release notes</a> ·
  <a href="https://www.cityunion.link/platform/en/">Product site</a>
</p>

When a campus loses connectivity, the network team needs to identify the affected circuit and the crew needs a repair location. At renewal, the project lead needs the expiry date, delivery records and outstanding balance. **CityUnion** brings these records together for dedicated circuits, campus networks and managed enterprise networks.

![AOS topology with switches, VLANs and traffic rates in both directions](assets/aos-wall.png)

*Select a link to compare its endpoints. The examples and screenshots use sample data.*

## The ONU is back online. Should the crew still go?

Once AOS confirms recovery from the same fault, it cancels unclaimed tickets and records the reason. If a crew member has claimed the job but has yet to report back, AOS asks that person to confirm.

[See the cancellation rules and a sample notification →](docs/operations.en.md#recovery)

## What each team can do

- **AOS · Collection**<br>Poll switches and OLTs, approve reporting Panabit gateways, tune concurrency and inspect queues, run times, timeouts and retries.
- **AOS · Operations**<br>Link customers to handoff devices and ports. Check optical power, VLANs, traffic and WAN status. Assign, reassign and reopen jobs and track labor charges.
- **PMS · Delivery**<br>Draft, sign, seal and archive contracts. Review extracted fields against originals and track installation, acceptance, billing periods and renewals.
- **PMS · Finance**<br>Match invoices and receipts to bills. Track supplier purchases, invoices, payment requests and commission approvals.
- **IAM · Access**<br>Manage profiles, account links, roles, crews, customer access and approvals. Maintain the versioned API catalog, notification rules and audit log.
- **WeChat**<br>The official account provides setup instructions and ticket alerts. The mini program supports field reports and project lookup. WeCom handles follow-up questions.

## How access follows the user

```mermaid
flowchart TD
    A["Web and mini program"] --> C["Identity and permission checks"]
    B["Official account and WeCom"] --> C
    C --> D["AOS operations"]
    C --> E["PMS projects"]
    D --> F["Devices, tickets and crews"]
    E --> G["Contracts, bills and payments"]
```

This diagram shows responsibilities. IAM maintains identities and roles. AOS checks domain and ticket access. PMS checks project and financial permissions. IAM administration alone grants no business approval rights. The message center defines notification rules. Each source system checks bindings and permissions before choosing recipients.

[**Web sign-in**](assets/web-login.png)　Select AOS or PMS, then scan with WeChat. A unique match opens the workspace directly. Conflicts require verification.

## From alarm to crew settlement

The east building’s optical network unit goes offline while the upstream OLT stays reachable. An administrator confirms the ticket. The crew submits photos and materials used. AOS checks **the affected unit** again before closing the ticket automatically. Eligible work creates a pending settlement. Finance handles payment separately.

WeCom groups get a daily digest of new yellow warnings at 09:00 Beijing time. Link outages and recoveries are reported immediately.

[**See when to close, send back or review a ticket →**](docs/operations.en.md)

## From contract to payment

Start with a contract to see each bill and payment record, or follow a receipt back to its billing period. PMS checks amounts and supporting documents. An authorized user confirms how the payment is applied.

![Drafting a network service agreement in PMS](assets/pms-contract.png)

[**Follow two payments against one CNY 24,000 bill →**](docs/projects.en.md)

## Field teams, operators and customers

| Claim a job | Report a repair | Find a project |
| --- | --- | --- |
| <a href="assets/dispatch.png"><img src="assets/dispatch.png" alt="Fiber fault in the shared queue" width="220"></a> | <a href="assets/field.png"><img src="assets/field.png" alt="Location-tagged photos and materials" width="220"></a> | <a href="assets/cnl-projects.png"><img src="assets/cnl-projects.png" alt="Sample project list" width="220"></a> |

Mention the assistant in a linked WeCom group or quote an alarm in a private chat. The AI uses context to identify the device and fetch authorized readings and tickets. If names overlap, it asks for a location or ID.

AOS supports Claude, OpenAI and DeepSeek. Administrators can select primary and backup models for each task, with separate settings for WeCom groups and direct messages. AOS saves primary and backup APIs, models and reasoning settings as you select them. Administrators can review 30 days of requests and token use by module and purpose. You can paste a New API configuration. Local rules handle routine samples. AI reviews complex faults by default. [How failover works →](docs/operations.en.md#ai)

> **Operator**　How long was the east building’s ONU offline?<br>
> **Assistant**　24 minutes. It went down at 09:12 and recovered at 09:36.<br>
> **Operator**　What’s the receive power now?<br>
> **Assistant**　−22 dBm at 09:40. The far-end transmit reading is missing, so we can’t calculate loss yet.

Crews follow the official account’s linking guide and open AOS tickets. In the 网联CNL mini program, customers see only authorized projects, contracts, invoices, bills, attachments and line status.

## End-to-end customer path tracing

**In isolated testing, not released.** The aim is to trace a customer handoff to the actual WAN egress. Gaps remain unverified. [How the path is checked →](docs/operations.en.md#wan)

---

This showcase contains product screens and workflows only. Application source, deployment settings and customer records are excluded.

[陕西城市网联网络科技有限公司](https://www.cityunion.link/)　·　[cswl@sxcswl.cn](mailto:cswl@sxcswl.cn)

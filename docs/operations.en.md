[简体中文](operations.md) · [繁體中文](operations.zh-TW.md) · **English** · [日本語](operations.ja.md) · [한국어](operations.ko.md) · [Español](operations.es.md) · [Français](operations.fr.md)

[← Overview](../README.en.md)　·　[From contract to payment](projects.en.md)　·　[Release notes](../CHANGELOG.en.md)

# Repairing a campus fiber link

**Example** At 09:12 an optical network unit (ONU) in the east building goes offline. The upstream optical line terminal (OLT) is still reachable. Operators need to establish the impact and later confirm that this particular connection recovered.

## Can we trust the latest reading?

AOS polls devices using SNMP and other methods. Administrators tune concurrency across three switch queues, primary OLT polling and supplemental collection. Jobs for the same device do not run in parallel. Check duration and the last good sample after a timeout. Recoverable failures are retried.

A Panabit gateway’s first report goes to an approval queue. Only approved gateways appear in monitoring and on the wall. Missed reports trigger offline status. Reporting again restores it. WAN and virtual LAN interfaces can be grouped separately.

| Target | What to compare |
| --- | --- |
| ONU and OLT | Compare outage times and optical power across units on the same PON port to distinguish one affected subscriber from many. |
| Switch uplink | Check VLANs, port status, directional rates, byte totals and rated speed at both ends. A missing reading does not mean zero traffic. |
| Gateway | Compare WAN and dial-up status, CPU, memory, online devices and active connections. Available metrics vary by model and collection method. |

Look up a handoff by customer, contract number, circuit ID or IP address. When measured rates are unavailable, simulated arrows in both directions indicate connectivity only. Their speed does not measure traffic.

**Receive power and loss** For the same direction and interval, +2 dBm transmitted and −22 dBm received imply 24 dB of loss. A receive reading alone can be compared with a threshold but cannot establish end-to-end loss.

<a name="daily-warnings"></a>

## Which warnings go into the WeCom digest?

At 09:00 Beijing time, AOS sends the operations group one digest if there are new yellow warnings. It lists each warning type once per device and link, with the latest valid reading.

Low optical power warnings identify the receiving end (ONU or OLT) and distinguish the screening reference from the device threshold. Red alerts, power losses, link outages, updates on the cause and recovery notices still go out immediately.

## From alarm to field work

An administrator quotes the alarm and confirms ticket creation. AOS rechecks the alarm and avoids duplicate tickets. Dispatchers can assign a crew or let eligible staff claim a job from the shared queue.

The official account notifies linked recipients of assignments, reassignments, repair requests and closure.

```mermaid
flowchart TD
    A["Identify device and port"] --> B["Admin confirms ticket"]
    B --> C["Crew accepts and reports"]
    C --> D{"Recheck affected unit"}
    D -->|Recovered| E["Close automatically"]
    D -->|Fault persists| F["Send back"]
    F --> C
    D -->|Insufficient data| G["Manual review"]
    E --> H["Eligible labor pending settlement"]
```

| Claim a job | Report a repair |
| --- | --- |
| <a href="../assets/dispatch.png"><img src="../assets/dispatch.png" width="245" alt="Fiber fault in the shared queue"></a> | <a href="../assets/field.png"><img src="../assets/field.png" width="245" alt="Location-tagged photos and materials"></a> |

**Straight-line distance and installed cable length are recorded separately.** With location permission, the crew photographs the fault and repair sites. They are 111.2 m apart, but the route uses 127.5 m of cable. The crew adds required cable marker photos, splice enclosures and fiber splice counts.

## Recheck the original ONU

The ONU recovers at 09:36. The crew submits its report at 09:37. AOS checks a fresh sample collected after submission.

| Check at 09:38 | Action |
| --- | --- |
| Target online and recovery criteria met | Close automatically. Eligible charges stay with the original crew pending settlement. |
| Still offline or below the recovery threshold for a low-power fault | Return the job for more work and another report. |
| Only the upstream device is visible, the sample is stale or the target changed | Request manual review. |

The outage lasted **24 minutes**. Verification at 09:38 does not change the recovery time of 09:36.

<a name="recovery"></a>

## Reading a recovery notice

Alerts show the ONU description when available, otherwise the device name. Device events can identify a power outage or loss of optical signal. Signal loss alone cannot establish a fiber break. Inconclusive cases stay open for verification.

For example, the device went offline at 09:12 and recovered at 09:36, an outage of **24 minutes**. If polling first detected the fault at 09:13 and confirmed recovery at 09:38, the polling interval spans **25 minutes**. Without both device events, the outage duration is marked unverified.

## What if service returns before the crew reports back?

- **No ticket yet** → Close the suggestion
- **Unclaimed** → Cancel, log the reason and notify
- **Claimed, no report** → Ask the assignee to confirm
- **Reported, under review or in settlement** → Continue the existing workflow

**Claimed, no report**

```mermaid
flowchart TD
    A["Recovery confirmed for the same fault"] --> B["Ask the assignee to confirm"]
    B --> C{"Assignee confirmed?"}
    C -->|No| D["Keep the ticket"]
    C -->|Yes| E{"Identity, device and new sample match?"}
    E -->|No| D
    E -->|Yes| F["Cancel and log the reason"]
```

When the assignee confirms, AOS checks their identity, the affected device and the latest sample again. A recurrence or a replacement device blocks automatic cancellation. Cancelled tickets generate no pending labor charges.

<a name="ai"></a>

## When the AI service is unavailable

AOS supports Claude, OpenAI and DeepSeek. Administrators can select primary and backup models for each task, with separate settings for WeCom groups and direct messages.

Paste a trusted New API configuration to complete the chat endpoint and load the model list. Selecting a model saves a new connection without changing existing primary or backup assignments.

By default, AI reviews events such as simultaneous optical signal loss or repeated disconnections. Unchanged evidence for the same object does not trigger another request. Administrators can set the review scope, cooldown and daily token limit. Each request shows the device, interface, trigger and finding.

Check the full HTTPS endpoint to see its status and latency without sending a key. Search the provider’s model list and send a short test request to verify model access. Complete settings save automatically. Incomplete new connections stay on the current page.

AOS saves primary and backup APIs, models and reasoning settings as you select them. Administrators can review 30 days of requests and token use by module and purpose.

The monitor separates business requests, manual tests and recovery checks. Each entry shows the module, purpose, provider, model, latency and result. Missing input or output token counts are marked as unavailable. Records exclude prompts, replies and keys.

For example, DeepSeek Flash can back up ticket recovery checks. If the primary service fails, AOS tries the backup within the remaining request time, checks the primary every minute and switches back on recovery. Administrators can review failure counts and switch history. Access, evidence and approval requirements stay the same.

Fallback covers module Q&A, equipment label recognition, naming suggestions for ONUs and switch ports, fault analysis and recovery checks. In WeCom it also covers intent detection, read-only query selection, replies and review of field reports.

<a name="wan"></a>

## End-to-end customer path tracing

> **In isolated testing, not released.** The aim is to trace a customer handoff to the actual WAN egress. Gaps remain unverified.

Start at the linked fiber device. If the customer uses its own switch, start at the agreed handoff port and verified MAC address of the internet gateway.

```mermaid
flowchart TD
    A["Customer handoff"] --> B["ONU and OLT service VLAN"]
    A --> C["Customer switch port"]
    B --> D["Aggregation switch MAC table and uplink"]
    C --> D
    D --> E["Source address and active sessions"]
    E --> F["WAN egress per session"]
```

Different sessions may use different exits. The switch port alone cannot identify one. Conflicting addresses, missing sessions or stale samples require further checks.

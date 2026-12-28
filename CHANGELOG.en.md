[简体中文](CHANGELOG.md) · [繁體中文](CHANGELOG.zh-TW.md) · **English** · [日本語](CHANGELOG.ja.md) · [한국어](CHANGELOG.ko.md) · [Español](CHANGELOG.es.md) · [Français](CHANGELOG.fr.md)

[← Overview](README.en.md)　·　[Field repair example](docs/operations.en.md)

# CityUnion · Product updates

## 2026-12-28

### [AOS · Daily WeCom digest for yellow warnings](docs/operations.en.md#daily-warnings)

WeCom now groups yellow warnings at 09:00 Beijing time each day. The digest combines repeat warnings on the same link and identifies which end received a weak optical signal.

## 2026-12-25

### [AOS · Autosave and usage monitoring](docs/operations.en.md#ai)

AOS saves primary and backup APIs, models and reasoning settings as you select them. Administrators can review 30 days of requests and token use by module and purpose.

The monitor separates business requests, manual tests and recovery checks. Each entry shows the module, purpose, provider, model, latency and result. Missing input or output token counts are marked as unavailable. Records exclude prompts, replies and keys.

### [AOS · Choose AI models by task](docs/operations.en.md#ai)

AOS supports Claude, OpenAI and DeepSeek. Administrators can select primary and backup models for each task, with separate settings for WeCom groups and direct messages.

Paste a trusted New API configuration to complete the chat endpoint and load the model list. Selecting a model saves a new connection without changing existing primary or backup assignments.

By default, AI reviews events such as simultaneous optical signal loss or repeated disconnections. Unchanged evidence for the same object does not trigger another request. Administrators can set the review scope, cooldown and daily token limit. Each request shows the device, interface, trigger and finding.

Check the full HTTPS endpoint to see its status and latency without sending a key. Search the provider’s model list and send a short test request to verify model access. Complete settings save automatically. Incomplete new connections stay on the current page.

### [AOS · Alerts and tickets](docs/operations.en.md#recovery)

Alerts show the ONU description when available, otherwise the device name. Device events can identify a power outage or loss of optical signal. Signal loss alone cannot establish a fiber break. Inconclusive cases stay open for verification.

For example, the device went offline at 09:12 and recovered at 09:36, an outage of **24 minutes**. If polling first detected the fault at 09:13 and confirmed recovery at 09:38, the polling interval spans **25 minutes**. Without both device events, the outage duration is marked unverified.

Once AOS confirms recovery from the same fault, it cancels unclaimed tickets and records the reason. If a crew member has claimed the job but has yet to report back, AOS asks that person to confirm.

When the assignee confirms, AOS checks their identity, the affected device and the latest sample again. A recurrence or a replacement device blocks automatic cancellation. Cancelled tickets generate no pending labor charges.

### [AOS · AI center · WeCom](docs/operations.en.md#ai)

Fallback covers module Q&A, equipment label recognition, naming suggestions for ONUs and switch ports, fault analysis and recovery checks. In WeCom it also covers intent detection, read-only query selection, replies and review of field reports.

In WeCom groups and direct messages, staff can quote an alert and ask follow-up questions. If the primary model times out, hits a rate limit or becomes unavailable, AOS tries DeepSeek Flash within the remaining time. It checks the primary every minute and switches back on recovery. Valid findings such as “fault persists” or “inconclusive” stand. The same access, evidence and approval checks apply.

## 2026-12-24

### AOS · Monitoring and collection

The dashboard fetches data on entry and when the tab becomes visible again. It refreshes every 15 seconds while visible. Link animation and sidebar rendering have been optimized. OLT polling retries transient failures with backoff. Identity or permission mismatches still need review.

### [CityUnion · Product updates](https://www.cityunion.link/platform/en/)

Product guides and diagrams for field operations and project delivery are now available in seven languages.

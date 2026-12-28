[简体中文](CHANGELOG.md) · [繁體中文](CHANGELOG.zh-TW.md) · **English** · [日本語](CHANGELOG.ja.md) · [한국어](CHANGELOG.ko.md) · [Español](CHANGELOG.es.md) · [Français](CHANGELOG.fr.md)

[← Overview](README.en.md)　·　[Field repair example](docs/operations.en.md)

# CityUnion · Product updates

Dates use Beijing time. Development builds and verification entries do not indicate production releases. Early entries use archive dates.

## 2026-12-28

### [AOS · Daily WeCom digest for yellow warnings](docs/operations.en.md#daily-warnings)

WeCom now groups yellow warnings at 09:00 Beijing time each day. The digest combines repeat warnings on the same link and identifies which end received a weak optical signal.

### In production

- **PMS contract overview** Click a contract to open its overview. Click a branch to expand or collapse it. Double-click a card to open details on the right, or click once on a final item to act on it. Details fill the screen on mobile.
- **PMS attachment previews** New PDFs are converted to images in the background, starting with the first page. Older files are converted on first preview and cached for reuse. Originals and access rights stay unchanged.
- **PMS device handover** Choose a port for each device. Devices sharing a line can use the preceding device’s connection. Fill in missing ports later. The system links the devices together once all selections are complete.
- **PMS optical modem lookup** A full IP address returns exact matches. Enter the modem’s MAC to check the OLT, PON port and ONU number. PMS preselects a port only for a single device with one eligible match.
- **PMS projects and contracts** Projects are grouped by owner, with the newest project’s group first and projects without a visible owner last. Phone conflicts identify the field to correct. Monthly terms range from 1 to 18 months. Projects without network access retain billing and device history.
- **AOS device links** AOS checks each location after activation. Devices following the previous device share its line. A conflict cancels the whole batch. Retrying never reserves another port.
- **AOS management IP search** A full IP address must match the management address exactly. An OLT lookup by address shows a summary without listing other optical modems on the port.
- **AOS optical modem checks** Preselection requires one online match with a valid sample. After activation, AOS checks the contract version, MAC and location again. A replacement or port change puts linking on hold.
- **AOS monitoring wall** ONU cards show the customer name only to authorized viewers when the contract link is unique and verified. Otherwise, the card favors the device description. You can also search the inventory by description.
- **AOS offline names** If an ONU name is temporarily unavailable, the card shows the last verified name and sample time for that device. Replacing the unit or explicitly clearing its name stops reuse.
- **AOS fault types** Alerts and recovery notices distinguish devices, interfaces, links and ONUs. A switch port coming back online no longer triggers an ONU recovery notice.
- **AOS fault checks** A separate queue runs 2 checks in parallel by default, adjustable from 1 to 5. Checks take priority on the affected device while others continue polling. Compare the first and latest samples and track the cause for up to 15 minutes after recovery.
- **AOS recovery notices** Duration comes first, followed by the original fault, first detection and recovery times. Only confirmed ports are listed. Durations based on polling alone are marked as estimates.
- **PMS project cards** Web cards use the owner’s color at the top and a stable project color in the middle. Colors persist on return. The customer WeChat section keeps its light background.
- **AOS fault assessment** Alarm counts, old logs and a single offline ONU cannot establish a device-wide failure. Only specific problems reach the group. Recovery requires fresh management, uplink and alarm checks.
- **AOS link alerts** Initial reports, follow-ups and recovery notices identify both ends when known. Reconnecting on another port does not clear the original link fault.
- **AOS sampling** The monitor separates previous findings from missing samples. A scheduled skip keeps that PON port’s fault timer running without delaying checks on other ports.

### Mini program development builds

- **Mini program v1.0.10** Staff can find assigned work in My Tasks and handle activation, billing, invoicing and payments from the contract overview. The app supports per-device port selection and PDF page previews. Billing periods in the same year appear separately. Development build only.
- **Mini program v1.0.9** Staff project cards use the web colors. Tap the ID or its last digits to copy the full ID. Pending, completed, archived and search views group by owner before pagination. The newest project’s group appears first and projects without a visible owner come last.

## 2026-12-27

### In production

- **AOS device clocks** AOS checks clocks at enrollment and during routine collection for existing devices. It preserves raw timestamps and labels adjusted times using measured offsets, leaving device settings intact.
- **AOS outage notices** The first notice names the link and any known cause. A later finding updates a queued notice or triggers one follow-up after delivery. A new power loss counts as a separate incident.
- **AOS collection** Primary polls, supplemental reads and queues refresh automatically. Diagnostics distinguish SNMP timeouts from identity mismatches and identify stalled command steps. Timed-out concurrency changes are checked before retrying.
- **AOS tickets** Jump from an alert to the device and return with filters intact. Select a registered device and port or enter them manually, save drafts and locate missing fields. Cancellation has a separate control on narrow screens.
- **IAM** People and access lists remember your place. Bulk actions show their scope. Filter paged APIs by error, keep unsaved version labels after failures and save notification settings separately from review results.
- **PMS projects** Return to the same project and filters, keep unfinished corrections, resume contracts and see reasons for returns. Activation previews flag missing fields and duplicate MAC addresses. Failed billing period lookups can be retried.
- **PMS billing** When late activation puts two V2 annual installments in one year, each retains its amount, bill, invoice and payment reconciliation. Reconfirmation creates no duplicates. Existing bills stay unchanged.
- **PMS documents** Fixed scan review, amount units and serial number recognition. Switching documents clears previous attachments and selections. Expired notices no longer block payment alerts.
- **Shared sign-in and official account** Only the latest QR account check applies. Binding blocks duplicate submissions. Crews can retry guide videos and see errors for the current step only.
- **Platform** The AOS release tool limits operations to verifying, switching and rolling back versions.

### Mini program development builds

- **Mini program v1.0.8** Changing phones or identities clears the previous project number but preserves valid shared links. V2 contract drafts autosave and reopen across projects. QR invoice receipt remains disabled.

### Verification

- **AOS and shared sign-in** Tested per-switch public key sign-in and approval, activation and revocation for older crew applications. Switch key sign-in remains disabled.

## 2026-12-26

### In production

- **AOS optical access** Later evidence of power or signal loss updates the original alert without losing its acknowledgment. Recovery notices distinguish device timing from estimates and suppress duplicates. Low light warnings share a PON grouping.
- **AOS repeated outages** Three drops in 1 hour or five in 24 hours trigger a warning for the same ONU. Only confirmed online-to-offline transitions count. Repeated polls add nothing and the warning opens no ticket.
- **AOS and AI** Transient errors trigger retries for ticket checks. Insufficient evidence is recorded separately. If both models for a function fail for 5 minutes, linked admins get a private WeCom alert and one recovery notice.
- **AOS switches** SNMP polling and supplemental command results appear separately. A failed read shows the next retry time while collected ports remain visible.
- **AOS customer paths** Search by MAC in collection or customer records to see devices, ports, VLANs and timestamps. Local and learned addresses are distinct. The wall highlights verified links, AI respects access rights and unverified exits stay open for review.
- **PMS projects and IAM** The desktop opens on project operations. Creation and corrections check other project and customer names. Customer numbers can repeat within one project only. Checks cover staff, crews, landlines, archived projects and prior contracts.
- **PMS corrections** Eligible empty projects can be corrected or canceled with independent review where required. Work pauses during review. Canceled projects retain their number and history.
- **PMS new contracts** Select a project, reuse details and autosave the V2 form. Older drafts and contracts retain their format. Reviewers can preview submitted text and attachments but cannot approve their own work.
- **PMS signed copies and billing** Tasks open the relevant contract. After approval, the version’s submitter uploads the copy stamped by both parties. Prompts list view, create and edit rights. Contract terms trigger billing periods and invoice requests.
- **PMS and AOS handoff** Assign each step by project or override it for one contract version. Search by IP, model or description and verify the port before confirming activation. Sync checks the version and preserves conflicting links.
- **PMS port selection** One MAC with a unique eligible port allows preselection. Multiple MACs require manual selection. Missing ports can be added later. Live checks were read-only. Preselection and binding writes used isolated data.

### Mini program development builds

- **Mini program v1.0.6** Switch between pending and completed projects, contracts, invoices and rebates. Cards flag missing items. Project corrections include name and phone checks.
- **Mini program v1.0.7** A compact staff toolbar expands search on demand and keeps the keyword and stage filter visible.

### Verification

- **IAM** Verified API catalog entries for contract handoff, project workflows, MAC lookup and customer path tracing.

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

### In production

- **Shared sign-in and AOS** After WeChat phone authorization, confirm an existing identity by name or a customer by project number on one page. Permissions remain unchanged. New staff and crews apply via the official account.
- **Official account and PMS** Existing staff verify their account before linking. New staff request an account for PMS admin approval. Project access is granted separately.
- **PMS** Contract and approval centers share one unfinished draft per project for new, transferred or renewed contracts. New e-signing requests are closed. Historical documents remain downloadable with seal verification.
- **IAM** Added official account, contract processing, approval duty and AI settings to the API catalog.

### Mini program development builds

- **Mini program v1.0.5** Verify identity on one page, swipe through contract steps, preview attachments and check eligible rebates before applying.

## 2026-12-24

### AOS · Monitoring and collection

The dashboard fetches data on entry and when the tab becomes visible again. It refreshes every 15 seconds while visible. Link animation and sidebar rendering have been optimized. OLT polling retries transient failures with backoff. Identity or permission mismatches still need review.

### [CityUnion · Product updates](https://www.cityunion.link/platform/en/)

Product guides and diagrams for field operations and project delivery are now available in seven languages.

### In production

- **Service monitoring** When a receive timestamp is missing, the health check verifies the connection again to avoid reporting a healthy tunnel as down.

## 2026-12-23

### In production

- **AOS workspace** Menus follow tasks. WeCom supports follow-ups on quoted alerts and tickets. The wall adds fault halos, optional grid dots and themed controls while reducing navigation flicker.
- **AOS collection** View durations and timeouts, three switch queues and adjustable concurrency. Uplinks show directional rates. OLT ports and VLANs have more detail. Per-subscriber counters remain unavailable on some models.
- **PMS** Purchase attachments load by page with retry. Project and shared views recheck rebates against receipts, taxes and supplier costs. Signed files remain archived.
- **IAM and website** Expanded the operations and project API catalog. The site adds network services, troubleshooting FAQs and diagrams covering dispatch through payment.

### Mini program development builds

- **Mini program v1.0.1** Preview multipage documents, register rebates and request payment.
- **Mini program v1.0.2** A movable shortcut groups permitted projects, contracts, invoices and rebates.
- **Mini program v1.0.3** Improved the floating button at screen edges, grouped menus and button spacing.
- **Mini program v1.0.4** Review accounts use isolated data through regular sign-in. Later rebate checks were tested separately.

### Verification

- **AOS** Tested tracing from the customer handoff to the exit and a searchable gateway collection guide.

## 2026-12-22

### In production

- **Shared sign-in and IAM** Unified production domains. A unique QR match opens the selected workspace. Conflicts require personal verification. Each service delivers notifications according to identity links and access rights.
- **AOS and PMS** Migrated business services. WeCom groups and private chats share query handling while retaining each system’s permissions.

### Mini program development builds

- **Mini program v1.0** Connected production domains for tickets, projects, supplier payment edits and the customer center.

## 2026-12-21

### Development history

- **AOS and official account** Approved gateways enter monitoring and timeouts mark them offline. Dispatch and reassignment notices have separate checks from rework and completion.
- **PMS** Contracts distinguish tax-inclusive totals from amendments. Supplier payment edits require permission and renewed approval where applicable.
- **IAM** Added staff profiles, project access, WeChat link status, cross-client approval and API version management. Completed a recovery drill.

## 2026-12-20

### Development history

- **AOS** Unified web builds and separated deployment and rollback for the web, API and collector, with compatibility checks.
- **Shared sign-in and mini program** Linked staff, business accounts, crews and customers with an audit trail. Phone verification opens role-specific workspaces.

## 2026-12-19

### Development history

- **12/15–19 · Official account** Added crew applications and review, the ticket menu, dispatch, on-site location and job reports.
- **12/15–19 · Mini program and shared sign-in** Added operations and project workspaces, read-only access to authorized customer projects and an admin ticket entry.
- **12/15–19 · PMS** Added hardware requests, signed archives, WeChat linking and customer device status.
- **PMS and customer center** Authorized searches show contracting parties, effective renewals and equipment registration sources. Device status uses encrypted transport. Stamped originals support numbered retrieval, verification and WeCom notifications.

## 2026-12-18

### Development history

- **PMS contracts** Added guided drafting, autosave, time-limited collaboration, reusable details and payment schedules. Pages carry version and verification codes. Fulfillment documents reuse archived details and billing starts from actual activation.
- **Mini program and sign-in** Checked WeChat binding status and uniqueness. Project cards open mobile forms according to permissions.

## 2026-12-17

### Development history

- **PMS** Checked rebates by bill, month and actual receipts to prevent repeat requests. Cards flag missing proof and completion. Earlier signing workflows included separate approvals, page checks and signed archives.

## 2026-12-16

### Development history

- **PMS hardware** Each device links its nameplate, serial number and MAC. Select the correct address after scanning a barcode.

## 2026-12-15

### Development history

- **PMS fulfillment** Added multi-device requests, delegated entry, authorized pickup and returns, with part and serial number checks. Renewals update expiry dates. Projects can define rebate formulas.
- **PMS reconciliation** Added XLS statements. Emails distinguish statements and bank vouchers by period and preserve forwarded originals.

## 2026-12-14

### Development history

- **PMS email** Preset recipients receive only new reconciliation documents arriving after forwarding is enabled.

## 2026-12-11

### Development history

- **PMS projects** Added archives, project access and creation restrictions. Web and mini program cards share contract registers and copyable IDs. WeCom supports authorized private queries, sharing and approval alerts.
- **PMS accounts** Track invoices and partial receipts by parent bill. Reconciliation requires bank proof and tracks remaining balances separately. Supplier cards show documents, balances and payments. Corporate mail syncs, recognizes and forwards originals.
- **PMS rebates** Compute principal from contracts and purchase costs and distinguish approval from payment. Registration, payment, tax and duplicate checks use roles and valid records. Voided entries are excluded.

## 2026-12-10

### Development history

- **PMS V1.5** Added project permissions, scoped sharing, contract versions and forms. The contract view links acceptance, fulfillment, suppliers, periods and originals. Imported contracts retain transaction dates.
- **PMS recognition** Read selected regions of contracts, invoices and bank vouchers. Retain evidence per field, route conflicting amounts for review and reuse templates across projects.
- **PMS finance** Linked billing, invoices, receipts, settlement, rebates and gross margins. Purchases follow customer contracts and periods. Withdrawn invoices retain proof. Added scoped exports and data upgrades.

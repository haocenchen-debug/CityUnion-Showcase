[简体中文](projects.md) · [繁體中文](projects.zh-TW.md) · **English** · [日本語](projects.ja.md) · [한국어](projects.ko.md) · [Español](projects.es.md) · [Français](projects.fr.md)

[← Overview](../README.en.md)　·　[From alarm to crew settlement](operations.en.md)

# One circuit, two payments

**Example** A campus owes CNY 24,000 for the period. The customer pays CNY 5,000 and then CNY 19,000. The project lead needs the outstanding balance. Finance needs to trace each receipt to its contract and billing period.

## Agree on delivery and payment terms

Record the customer, service address, bandwidth, term, tax-inclusive price and payment schedule. Amendments show increases or decreases separately.

![Drafting a network service agreement in PMS](../assets/pms-contract.png)

Keep signed originals, acceptance documents and renewal history with the project. Check scanned fields against the originals and correct them as needed. Open the contract to find the period in question.

## Match receipts to a bill

```mermaid
flowchart TD
    A["Project and service agreement"] --> B["Acceptance and current bill"]
    B --> C["Invoice history"]
    B --> D["CNY 5,000 received"]
    B --> E["CNY 19,000 received"]
    D --> F["Check receipts and available balance"]
    E --> F
    F --> G["Confirm payment allocation"]
    G --> H["Update balance"]
```

Invoicing and collection are tracked separately. Even a fully invoiced bill needs its payments applied to the correct period.

| Stage | Applied | Balance |
| --- | --- | --- |
| Bill created | ¥0 | ¥24,000 |
| First payment applied | ¥5,000 | ¥19,000 |
| Second received, not applied | ¥5,000 | ¥19,000 |
| Second applied | ¥24,000 | ¥0 |

<a href="../assets/receipt.png"><img src="../assets/receipt.png" width="354" alt="Confirm CNY 19,000 against the linked bill"></a>

Payments recorded from a bill inherit its reference. For a manual entry, select the bill. PMS checks receipts, amounts and prior allocations, blocks duplicate allocations on a settled bill and reassesses its status after a reversal.

## Purchases, payments and commissions

The approval center separates pending and processed requests. Reviewers can approve or return a request with a reason. Editing requires both permission and an eligible document status.

| Task | Control |
| --- | --- |
| Procurement | Review purchase agreements, supplier invoices, payment progress and proof by project. |
| Edit a payment amount | Drafts remain drafts. Pending, returned or approved but unpaid requests need fresh approval after an edit. A paid amount with proof is locked. |
| Commission request | Record agency, brokerage, channel or referral fees against the contract. Check the eligible amount against payments actually applied before requesting approval. |

## Who can view these records?

Project leads track delivery, income and expenditure. Authorized finance staff confirm allocations. Customers see only permitted project information. Mini program actions depend on the released version and user permissions.

<p align="center"><img src="assets/cityunion-enterprise.png" width="420" alt="CityUnion"></p>

# CityUnion · Network Operations and Project Management

[中文首页](README.md) · [Product overview](https://www.cityunion.link/platform/) · [Contact](mailto:cswl@sxcswl.cn)

CityUnion connects the people running a network with the teams responsible for field repairs, service contracts and payments. It supports dedicated circuits, campus networks and managed enterprise networks.

![AOS topology showing the interfaces at both ends of a link, VLANs and traffic rates](assets/aos-wall.png)

## How do you know a repair worked?

When an optical network unit goes offline, the upstream terminal may still be healthy. AOS associates the alarm with the affected device and port. An administrator confirms ticket creation, then a dispatcher assigns a crew or makes the job available to eligible technicians.

The crew submits location-tagged photos with permission and records the materials used. AOS checks a fresh sample from the original fault target. Confirmed recovery can close the ticket and create a pending labor settlement. A persistent fault goes back to the crew. Inconclusive evidence requires manual review. Finance handles payment separately.

[Field workflow and verification examples in Chinese](docs/operations.md)

## Which bill did a payment settle?

PMS links service agreements, acceptance records, billing periods, invoices and receipts. For a ¥24,000 bill with ¥5,000 already applied, the remaining balance is ¥19,000. When a second payment arrives, the system checks the receipt and available balance. An authorized staff member confirms the allocation.

[Worked billing example in Chinese](docs/projects.md)

## Who sees what?

- **Network operators** can ask follow-up questions in WeCom about alarms, recent samples and ticket progress.
- **Crews** use WeChat to receive assignments and submit field reports.
- **Customers** see only authorized projects, contracts, bills and line status in the mini program.
- **IAM** links identities and roles. AOS and PMS enforce operational and project permissions.

Automatic path tracing from a customer handoff to the actual WAN egress is under isolated validation.

This public showcase contains illustrative screenshots and workflows. Application source, deployment configuration and customer records are excluded.

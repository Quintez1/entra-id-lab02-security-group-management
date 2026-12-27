# Microsoft Entra ID | Lab 02
## Security Group Management & Dynamic Membership Automation

**Quintez Pearson** · [GitHub @Quintez1](https://github.com/Quintez1) · December 27, 2026

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4?style=flat-square)
![Lab status](https://img.shields.io/badge/Group%20membership-Verified-24823D?style=flat-square)
![Application access](https://img.shields.io/badge/Application%20access-Not%20tested-6B7280?style=flat-square)

## Overview

I built a department-based identity group structure in a Microsoft Entra ID lab tenant and implemented attribute-driven security group membership. My objective was to compare manually assigned membership with automated membership as a user's department changes, and to demonstrate that the original membership state can be restored.

| Result | Observed outcome |
|---|---|
| Assigned security groups | 4 |
| Dynamic security groups | 1 |
| Entra ID P2 trial seats | 6 assigned / 100 total; 94 unassigned |
| Dynamic rule validation | 5 users evaluated; 5 expected results |
| Finance dynamic group lifecycle | 2 → 1 → 2 members |
| Application access | Not configured or tested |

## Architecture

![Architecture of assigned and dynamic security groups](assets/architecture.svg)

I used the Entra user department attribute as the source of dynamic membership. Assigned groups required direct membership administration; the dynamic group evaluated the attribute independently. Neither group model was connected to an application or resource entitlement in this lab.

## Implementation

1. I established a dedicated cloud-native administrative identity in my existing lab tenant and configured department-based assigned security groups.
2. I verified group inventory, corrected the HR group name, and checked membership from both the group and user perspectives where evidence was available.
3. I resolved a trial activation issue and assigned six P2 licenses.
4. I created a dynamic Finance security group with the following rule:

   ```text
   (user.department -eq "Finance")
   ```

5. I validated the rule against five test users, transferred Freddy Diaz from Finance to IT, observed automated removal from the dynamic group, and restored his department to Finance.
6. I verified that the original dynamic membership returned and that the assigned Finance group had retained Freddy during the transfer.

## Verified lifecycle test

| Stage | Freddy's department | Dynamic Finance members | Assigned Finance |
|---|---|---|---|
| Baseline | Finance | Felicia Dennis, Freddy Diaz | Felicia Dennis, Freddy Diaz |
| Transfer | IT | Felicia Dennis | Felicia Dennis, Freddy Diaz |
| Rollback | Finance | Felicia Dennis, Freddy Diaz | Not rechecked after rollback |

**Key finding:** I observed an attribute change automatically remove and subsequently restore dynamic group membership. The assigned Finance group retained Freddy during the transfer, demonstrating the potential for stale manual membership. I did not test whether either change affected application sign-in, roles, sessions, permissions, or downstream provisioning.

| Before | After transfer | After rollback |
|---|---|---|
| ![Two dynamic members](screenshots/07-dynamic-baseline.png) | ![One dynamic member](screenshots/09-dynamic-after-transfer.png) | ![Two dynamic members restored](screenshots/12-dynamic-membership-restored.png) |

## Repository guide

| Document | Purpose |
|---|---|
| [Technical implementation](docs/implementation.md) | Identity inventory, group configuration and lifecycle procedure |
| [Licensing troubleshooting](docs/licensing-troubleshooting.md) | Trial activation, billing issues and license verification |
| [Acceptance tests](docs/acceptance-tests.md) | Evidence-based outcomes, limitations and outstanding checks |
| [Rollback](docs/rollback.md) | Executed rollback and proposed cleanup safeguards |
| [Evidence index](docs/evidence-index.md) | Screenshot descriptions and privacy controls |
| [Group register](registers/group-register.csv) | Group types, membership and ownership verification notes |
| [Dynamic membership rule](rules/finance-dynamic-rule.txt) | Exact rule used |

## Scope and limitations

I intentionally left Caleb Dawson outside the IT assigned group because the access request had not been approved or completed. I did not simulate an approval or claim a grant. I also did not independently verify every named group owner, audit-log event, dynamic processing latency, trial renewal setting, or application entitlement. I treated these as follow-up work rather than completed controls.

This is a lab environment using simulated employee identities. I removed tenant-specific identifiers and other sensitive account details from the included evidence. The screenshots document observed portal state, not production access or compliance certification.

## Skills demonstrated

Microsoft Entra ID administration · Security groups · Dynamic user rules · Identity attributes · Membership lifecycle testing · License troubleshooting · Least-privilege considerations · Technical evidence and rollback documentation

**Author:** Quintez Pearson

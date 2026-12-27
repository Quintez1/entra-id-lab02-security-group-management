# Technical implementation

[Home](../README.md) · [Acceptance tests](acceptance-tests.md)

## 1. Environment and identities

I performed the lab in my existing Microsoft Entra ID tenant on December 27, 2026, with simulated employees and a dedicated cloud-native administrator. The original administrative account remained available. I did not create a separate tenant or change production resources.

| Simulated identity | Baseline department | Job title | P2 assigned |
|---|---|---|---|
| Caleb Dawson | IT | Contract Developer | No |
| Felicia Dennis | Finance | Finance Manager | Yes |
| Freddy Diaz | Finance | Senior Finance Analyst | Yes |
| Henry Dukes | Human Resources | Human Resources Advisor | Yes |
| India Douglas | IT | IT Analyst | Yes |
| Sally Davis | Sales | Sales Executive | Yes |

I assigned the sixth P2 license to my dedicated administrator, not to Caleb or my original administrator.

## 2. Assigned groups

In the Entra admin center, I navigated to **Groups → All groups → New group** and used security groups with assigned membership. I configured departmental membership through the member selector.

| Group | Members recorded at baseline | Intended owner |
|---|---|---|
| IAM Lab Finance | Felicia Dennis; Freddy Diaz | Felicia Dennis |
| IAM Lab HR | Henry Dukes | Original administrator |
| IAM Lab IT | India Douglas | India Douglas |
| IAM Lab Sales | Sally Davis | Original administrator |

I initially entered the HR group name as `LAM Lab HR`. I corrected the existing group's display name through its properties rather than deleting and recreating it; the group object remained the same. I also investigated a transient IT overview count of zero owners and zero members. The Members view showed India Douglas, and the refreshed overview showed one owner and one member.

I did not independently establish every named owner from the retained screenshots. The intended ownership values above are not a substitute for an owner-list audit.

[Initial identity inventory](../screenshots/13-identity-inventory.png) · [Finance](../screenshots/14-finance-assigned-baseline.png) · [Sales](../screenshots/15-sales-assigned-baseline.png) · [HR before naming correction](../screenshots/16-hr-assigned-before-name-correction.png) · [IT](../screenshots/17-it-assigned-baseline.png)

I checked Freddy Diaz's user-side Groups view as an additional verification of assigned Finance membership. The other assigned memberships were recorded through group-side views. I left Caleb outside the IT group pending an access request; no approval or subsequent grant was implemented.

[Assigned group inventory](../screenshots/01-assigned-groups.png) · [Freddy's user-side membership](../screenshots/02-freddy-assigned-membership.png)

## 3. Dynamic Finance group

After P2 provisioning, I created a security group using these settings:

| Setting | Value |
|---|---|
| Name | IAM Lab Finance Dynamic |
| Group type | Security |
| Membership type | Dynamic User |
| Attribute | user.department |
| Operator | -eq |
| Value | Finance |

The exact membership rule was:

```text
(user.department -eq "Finance")
```

I selected one owner during creation. The subsequent overview showed two owners; I did not independently verify their identities. I used the validation feature to evaluate five employees:

| User | Result |
|---|---|
| Felicia Dennis | In |
| Freddy Diaz | In |
| Henry Dukes | Out |
| India Douglas | Out |
| Sally Davis | Out |

[Rule builder](../screenshots/20-dynamic-rule-builder.png)

I did not include Caleb in the validator. I then verified the actual dynamic Members view contained two users, Felicia and Freddy. Rule evaluation alone would not have been sufficient proof of converged membership.

[Configuration](../screenshots/04-dynamic-group-config.png) · [Validation](../screenshots/06-rule-validation.png) · [Baseline](../screenshots/07-dynamic-baseline.png)

## 4. Transfer and restoration

1. I opened Freddy Diaz's user properties and changed his department from Finance to IT, leaving the remaining attributes unchanged for this test.
2. I saved the edit and checked the dynamic group's Members view after processing.
3. I observed that Freddy was removed, leaving Felicia as the only dynamic member.
4. I checked the assigned Finance group and observed that Freddy remained a member. I did not manually remove him or add him to the IT group.
5. I restored his department to Finance and checked the dynamic group's membership again.
6. I observed that both original Finance users were present again.

I did not measure processing time or verify an audit event. I did not recheck assigned Finance membership after rollback, nor test other membership changes or application access.

## 5. Security considerations and follow-up

I treated the department attribute as security-relevant input because changes influence group membership. In a production implementation, I would restrict attribute modification, define authoritative HR data ownership, review dynamic-rule processing and audit events, and establish a periodic access reconciliation process.

I would separately configure a test resource entitlement, take baseline evidence, and assess the consequences of an attribute change for access and active sessions. I did not carry out those steps in this lab.

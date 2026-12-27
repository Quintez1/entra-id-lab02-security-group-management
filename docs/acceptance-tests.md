# Acceptance tests

[Home](../README.md) · [Evidence index](evidence-index.md)

I used observable portal state to assess whether each test passed. A pass below applies only to the stated scope.

| ID | Test | Expected | Observed | Status |
|---|---|---|---|---|
| AT-01 | Assigned inventory | Four departmental security groups | Corrected inventory contained Finance, HR, IT and Sales | PASS — [01](../screenshots/01-assigned-groups.png) |
| AT-02 | Assigned Finance user membership | Freddy listed in assigned Finance | User-side Groups view showed membership | PASS — [02](../screenshots/02-freddy-assigned-membership.png) |
| AT-02a | Assigned group-side baseline | Verify expected membership in all four groups | Finance 2; Sales 1; HR 1 before rename; IT 1 | PASS — [14](../screenshots/14-finance-assigned-baseline.png), [15](../screenshots/15-sales-assigned-baseline.png), [16](../screenshots/16-hr-assigned-before-name-correction.png), [17](../screenshots/17-it-assigned-baseline.png) |
| AT-03 | P2 allocation | Six assigned licenses | 6/100 assigned, 94 available | PASS — [03](../screenshots/03-p2-license-assignments.png) |
| AT-04 | Dynamic security group configuration | Dynamic User with Finance rule | Configuration captured; fifth group present | PASS — [04](../screenshots/04-dynamic-group-config.png), [05](../screenshots/05-group-inventory.png), [06](../screenshots/06-rule-validation.png) |
| AT-05 | Rule validation | Finance users match; three non-Finance users do not | Five expected results | PASS — [06](../screenshots/06-rule-validation.png) |
| AT-06 | Dynamic baseline | Felicia and Freddy | Two members displayed | PASS — [07](../screenshots/07-dynamic-baseline.png) |
| AT-07 | Transfer | Freddy's department changes to IT | IT value displayed | PASS — [08](../screenshots/08-department-change-it.png) |
| AT-08 | Dynamic removal | Only Felicia remains | One member displayed | PASS — [09](../screenshots/09-dynamic-after-transfer.png) |
| AT-09 | Assigned comparison | Freddy remains in assigned Finance | Felicia and Freddy displayed | PASS — [10](../screenshots/10-assigned-group-after-transfer.png) |
| AT-10 | Rollback | Finance attribute restored; two dynamic members | Felicia and Freddy displayed after restoration | PASS — [11](../screenshots/11-department-rollback-finance.png), [12](../screenshots/12-dynamic-membership-restored.png) |
| AT-11 | Caleb access ticket | Approval and IT group addition | Not performed | OPEN |
| AT-12 | Full owner and membership audit | Verify every intended owner and member independently | Not all owners and user-side memberships verified | PARTIAL |
| AT-13 | Application authorization change | Test an explicitly assigned application before and after transfer | No application assignment or access test performed | NOT TESTED |
| AT-14 | Audit logs and convergence timing | Correlate attribute and membership events; measure timing | No evidence captured | NOT TESTED |

**Test boundary:** I verified the directory membership lifecycle; I did not verify effective access revocation, application authorization, token/session behavior, or downstream provisioning. The number of users displayed is not an application access test.

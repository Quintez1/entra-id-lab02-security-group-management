# Licensing and troubleshooting

[Home](../README.md)

## Problem

I needed access to dynamic membership functionality. During my initial trial activation attempt, the consumer account sign-in was rejected with error **100014**. I encountered additional billing permission and payment-related issues during checkout.

[Consumer account rejection](../screenshots/18-consumer-sign-in-rejection.png) · [Billing role options](../screenshots/19-billing-role-options.png)

## Resolution sequence

| Observation | Action I took | Verified result |
|---|---|---|
| Consumer account rejected | Switched to a dedicated cloud-native administrative identity in the same tenant | Microsoft 365 admin access became available |
| Billing permission warning | Selected Billing account contributor instead of Billing account owner | Warning cleared |
| Payment/checkout issue | Continued the trial activation workflow | Order eventually succeeded |
| Product not immediately visible | Allowed for provisioning and revisited licensing | Microsoft Entra ID P2 became available |
| Trial licenses available | Assigned P2 to my dedicated administrator and five selected employees | 6 assigned; 94 available; 100 total |

I did not establish the root cause of the initial payment issue, and I did not assume the billing role change by itself resolved every checkout error.

The checkout displayed a one-month, 100-seat trial at $0. I did not independently verify the exact end date, post-trial price, or renewal settings. I would check the subscription directly in the billing portal before expiry and cancel or transition it as appropriate.

## License allocation

I assigned P2 to Felicia Dennis, Freddy Diaz, Henry Dukes, India Douglas, Sally Davis and my dedicated administrator. Caleb Dawson and my original administrator were not included in this allocation.

![License evidence](../screenshots/03-p2-license-assignments.png)

I retained the sanitized assignment evidence but omitted billing, order, payment and account-identifying details. I verified license provisioning and the subsequent creation and successful evaluation of the dynamic group; I did not test every feature included with P2 or establish minimum licensing requirements for a production deployment.

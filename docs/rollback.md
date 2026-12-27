# Rollback and cleanup

[Home](../README.md)

## Executed rollback

I restored Freddy Diaz's **Department** attribute from IT to Finance in the Entra user properties and saved the change. I then revisited the dynamic Finance group after processing and verified both original users were present.

| State | Baseline | After transfer | After rollback |
|---|---|---|---|
| Department | Finance | IT | Finance |
| Dynamic Finance membership | 2 | 1 | 2 |
| Freddy in dynamic Finance | Yes | No | Yes |
| Freddy in assigned Finance | Yes | Yes | Not independently rechecked |

[Restored attribute](../screenshots/11-department-rollback-finance.png) · [Restored dynamic members](../screenshots/12-dynamic-membership-restored.png)

I did not manually add Freddy to the dynamic group. The rule produced the restored membership based on his department. I did not claim that restoring membership restored application access.

## Proposed recovery procedure if membership does not converge

I would confirm that the department value is correct, review the saved rule and processing status, confirm licensing, and allow time for the service to process the attribute. I would then inspect the member list and relevant audit logs rather than modifying a rule or creating a replacement group prematurely.

## Optional lab cleanup — not executed

I would first record the group inventory, rule, memberships, and owners; confirm that the groups have no dependencies or resource assignments; and retain a verified administrative recovery path. If the groups were no longer needed, I would remove them only after verifying that deletion would not affect resources. I would review and remove unnecessary trial license assignments, check billing terms and renewal settings, and cancel the trial if appropriate.

I preserved the lab groups and completed the attribute rollback only. No cleanup, application access recovery, or trial cancellation was demonstrated.

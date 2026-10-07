# Trace worksheet

Create columns: step, input ids, transaction client, return object, externally visible effect. Fill the
successful root trace from the lab's call array: channel access is outside `tx`; create through audit share the
supplied client; publish happens after `tx-done`. The returned message and the returned sync event serve different
consumers (HTTP response vs realtime cursor).

## Table A — lab scenarios

| Scenario | Last relevant boundary | Later operations absent |
|---|---|---|
| Guest | real role guard (`messageService.ts:77`) | channel and tx |
| Access adapter failure | channel (81) | tx and writes |
| Invalid thread parent | parent lookup (87-102) | increment and create |
| Audit failure | audit attempt (224) | tx-done and publish |
| Successful root | publish (242) | none |

## Table B — notification eligibility (private channel, from code)

| Candidate | In workspace | Channel member | Role | Notified? |
|---|---|---|---|---|
| peer (u2) | yes | yes | MEMBER | yes |
| outsider (u3) | yes | no | MEMBER | no |
| an admin, not a channel member | yes | no | ADMIN | yes (lines 152-154) |
| self | yes | yes | — | no (126-128) |

## Table C — who sees the sync event (from code)

| Viewer | Notification | Socket `syncEvent` | `GET /sync` |
|---|---|---|---|
| private-channel member | if mentioned | yes | yes |
| workspace member, not in channel | no | **yes** | **yes** |
| user of another workspace | no | no (room per workspace) | no (`requireWorkspaceContext`) |

Tables B and C are derived from code; only Table A is exercised by the lab.

## Exercise

**Goal:** Label each conclusion. **Check:** mark every row of Tables A-C as "actual service execution", "adapter
observation" or "unexecuted provider guarantee". Table C's rows are all "derived from code, unexecuted".

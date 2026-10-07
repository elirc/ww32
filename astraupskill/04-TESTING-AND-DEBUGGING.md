# Diagnose the first incorrect boundary

## Harnesses

| Harness | Files | Command |
|---|---|---|
| Vitest | `tests/services/channelService.permissions.test.ts`, `tests/services/messageService.transition.test.ts`, `tests/repositories/messageRepository.isolation.test.ts`, `tests/validation/messageSchemas.test.ts` | `npm test` |
| `node:test` VM lab | `tests/message-post-runtime.test.mjs` | `node --experimental-vm-modules --test tests/message-post-runtime.test.mjs` |

The lab resolves the project root with `path.resolve('.')` (line 10), so it must be run **from the project
directory**; run from anywhere else it will look for `src/services/messageService.ts` in the wrong place.

## Diagnosis ladder

- Guest refusal records a `channel` call: the policy check moved after access (`messageService.ts:77-81`).
- A foreign-channel parent reaches `create`: the `parentMessage.channelId !== channel.id` comparison (line 95)
  was weakened.
- A duplicate `THREAD_REPLY` appears: compare the condition at lines 136-140 with the mention list.
- An invisible member is notified: inspect the user-id to membership-id mapping (lines 172-176) before changing
  the expectation.
- A property is missing after `tx-done`: the adapter returned an incomplete contract; the service needs
  `syncEvent.id` for the cursor. Fix the double, not production.

Errors in the VM realm carry `status`, so assertions inspect `e.status` instead of `instanceof`.

## Database-level follow-up

Fail the audit insert against a real database and check, from a second connection, that no message, no
notification, no sync row and no reply-count change persisted. A rejected callback in the lab cannot prove that.

## Gaps across both harnesses

- No test exercises `markChannelRead` (which can move a read cursor backwards, see the review).
- No test covers the socket gateway or the sync endpoint's visibility.
- No test covers concurrent replies to the same root.

# Testing Rationale

`tests/services/channelService.permissions.test.ts` verifies that `channelService.createChannel()` rejects a `GUEST` context with a `403`. This matters because role regressions often happen during otherwise-innocent product changes, and channel creation changes shared workspace structure for everyone. A fuller production suite would also hit `src/app/api/workspaces/[workspaceId]/channels/route.ts` end-to-end and verify the HTTP response body shape.

`tests/validation/messageSchemas.test.ts` exercises `createChannelMessageSchema` in `src/lib/validation/messageSchemas.ts` and proves whitespace-only messages fail before business logic runs. That is worth protecting because the message-create path is high-volume, and boundary validation is cheaper and safer than letting every downstream layer rediscover the same problem. A more complete suite would cover oversized payloads, invalid attachment IDs, and malformed thread IDs.

`tests/services/messageService.transition.test.ts` targets the nested-thread rejection in `messageService.postChannelMessage()` from `src/services/messageService.ts`. This is a great production guard because thread-depth rules are easy to weaken accidentally while refactoring, and the rest of the code assumes Slack-style single-root threads. A broader suite would also assert that valid root-thread replies increment `threadReplyCount` and create the correct notification side effects.

`tests/repositories/messageRepository.isolation.test.ts` inspects the query shape produced by `messageRepository.searchMessages()` in `src/repositories/messageRepository.ts`. The exact risk here is a cross-tenant or cross-conversation leak through search, which is one of the highest-blast-radius bugs in a messaging app. A more thorough suite would run against a real test database and prove that inaccessible rows are absent even when matching content exists in another workspace.

`tests/message-post-runtime.test.mjs` is a `node:test` lab (run with `node --experimental-vm-modules --test` from the
project directory). It loads the real `postChannelMessage`, real role policy and error classes, records every
repository call, and covers the follow-ups suggested above for the transition test: valid thread replies increment the
root once, and notification side effects are filtered by visibility. It also pins post-commit publishing and
audit-failure ordering.

## Missing tests, each tied to a defect

| Test | Would expose | Location |
|---|---|---|
| Subscribe a non-member of private channel P, post in P, inspect socket events | Private-channel activity fan-out | `src/lib/realtime/socketServer.ts:143-150` |
| `GET /sync` as a non-member of P | Same, through replay | `src/repositories/syncRepository.ts:29-46` |
| `typing:update` with a foreign `channelId` | No channel check | `socketServer.ts:93-117` |
| Mark read at 50 then 10 | Cursor regression | `messageRepository.upsertChannelReadState` |
| Post with a foreign attachment id | Silent drop | `src/services/messageService.ts:203-221` |

**Exercise — Goal:** write the cheapest one. **Check:** the read-cursor test only needs a repository double that records
the `update` payload; assert the second call writes 10, then decide what it should write.

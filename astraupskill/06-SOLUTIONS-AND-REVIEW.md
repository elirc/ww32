# Solutions and review criteria

## Solutions

1. `content: "Hello"`, `normalizedContent: "hello"`; publish `cursor: 7` (the sync event id), `entityId: "m1"`.
2. 403 from the real `AuthorizationError`; nothing recorded.
3. Missing and foreign-channel parents -> 404; a reply parent -> 409. Each stops after `channel, tx, parent`.
4. One `{ recipientMembershipId: peer, type: "MENTION" }`. Duplicates collapse, self is removed, the outsider is
   filtered, and the mentioned thread author gets no extra `THREAD_REPLY`.
5. Lookup `{ workspaceId: "w", attachmentIds: ["owned","foreign"], uploadedByMembershipId: self }`; attach
   `["owned"]`. `foreign` is silently ignored and the response does not say so.
6. Calls up to and including `audit`; no `tx-done`; no `publish`. Rollback is unverified by the lab.
7. D's socket receives a `syncEvent` with `type: "MESSAGE_CREATED"`, the message id and P's channel id, because the
   gateway emits every bus event to the workspace room. D's next sync call returns the same event, because
   `listEventsAfter` filters only by workspace and cursor.
8. 10. `upsertChannelReadState` sets `lastReadEventId` unconditionally in its `update` branch, so the cursor can move
   backwards and unread counts reappear.
9. A sound answer: clients keep the last applied `SyncEvent.id`; on reconnect, and periodically, they call
   `GET /sync?after=<cursor>` until `latestCursor` is reached; events are applied idempotently by id. Tests: kill the
   socket mid-stream, post from another instance, verify replay; duplicate delivery is ignored.

## Grading

Exact ids, operation order, real error status, transaction-client reuse, and stated limits. Reject answers that
equate a sync row with network delivery, or copied permission logic with authorization coverage.

## Senior-review findings

1. **Private-channel activity leaks through the event stream** — `src/lib/realtime/socketServer.ts:143-150` emits
   every event to `workspace:<id>`; `src/repositories/syncRepository.ts:29-46` returns all workspace events. Payloads
   include `channelId` and `messageId` for private channels (`messageService.ts:194-198`) and read-state changes
   (`messageService.ts:275-278`).
2. **Typing indicators leak the same way** — `socketServer.ts:93-117` accepts any `channelId` from the client and
   broadcasts to the whole workspace without checking channel access.
3. **Room membership is never revoked** — a socket stays in `workspace:<id>` after the user is removed from the
   workspace; membership is only checked at subscribe time (`socketServer.ts:29-52`).
4. **Read cursor can regress** — `messageRepository.upsertChannelReadState` overwrites `lastReadEventId`
   unconditionally; nothing checks that the event id belongs to this channel or workspace.
5. **Foreign attachments are dropped silently** — `messageService.ts:203-221`; the client believes they were
   attached.
6. **Channel access is checked outside the transaction** — `messageService.ts:81` vs 83; a member removed from a
   private channel between the two can still post once. Low impact, but worth knowing.
7. **Single-process realtime** — `realtimeBus.ts:17-22`; the code comment acknowledges it.
8. **Socket CORS reflects any origin with credentials** — `socketServer.ts:66-69`. The `sameSite: "lax"` session
   cookie (`session.ts:46`) limits cross-site use, but the explicit allow-all should be narrowed.
9. **Test blind spots** — no tests for the gateway, the sync endpoint, read state, or concurrency.

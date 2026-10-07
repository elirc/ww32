# Worked addition: observe the real service

## No production diff

`snapshots/messageService.ts.original.txt` and `src/services/messageService.ts` differ only in line endings
(compare with `diff --strip-trailing-cr`). The worked change is the lab.

## How the fixture is built (`tests/message-post-runtime.test.mjs:7-23`)

- Fixed identities: `self`, `peer`, `outsider`, each `c` followed by 24 letters so they match the mention regex
  `/@\[(?<membershipId>c[a-z0-9]{24,})\]/g` (`messageService.ts:23`).
- `db.$transaction` records `tx`, runs the callback with a sentinel `tx` object, then records `tx-done`.
- Every repository adapter calls `record(name, data, client)`, which asserts `client === tx` and can throw an
  injected error for a named step (line 9).
- `channelService.requireChannelAccess` returns `{ id: 'ch1', visibility }` or throws.
- `createMessage` returns `{ id: 'm1', ...data }`; `appendEvent` returns `{ id: 7, ...data }`. Returning a realistic
  sync event matters: the service reads `syncEvent.id`, `type`, `entityId` and `payload` after the transaction.
- The workspace has three members (`u1`/self, `u2`/peer, `u3`/outsider); the private channel has `u1` and `u2`.

## What each case proves

| Case | Lines | Observation |
|---|---|---|
| member root post | 24-29 | exact call order; stored payload has trimmed and lower-cased text; publish cursor is 7, entity `m1` |
| guest / denied | 30-33 | real `canPostMessage` throws 403 with no calls; access failure records only `channel` |
| bad parents | 34-38 | three parent shapes each stop after `channel, tx, parent` with 404/404/409 |
| private mentions | 39-44 | only `peer` gets a `MENTION`; one `increment` |
| attachments | 45-49 | lookup scoped to `uploadedByMembershipId: self`; only `owned` attached |
| audit failure | 50-53 | last call is `audit`; no `tx-done`, no `publish` |

## What the lab deliberately does not prove

SQL filtering of attachments (the adapter returns `owned` by construction), Prisma rollback, concurrent reply
counters, websocket delivery, or reconnect replay.

## Exercise

**Goal:** Predict the call list for a valid reply in a public channel.
**Check:** `channel, tx, parent, increment, create, members, notify, sync, audit, tx-done, publish` — there is no
`private` call because the channel is public (line 157).

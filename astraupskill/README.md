# Message orchestration workshop

This course follows `postChannelMessage` in
[src/services/messageService.ts](../src/services/messageService.ts) (lines 73-251) inside Workspace Wire, a
Slack-like app (Next.js route handlers, Prisma/PostgreSQL, a Socket.IO gateway started from `server.ts`). One
post becomes a message row, optional thread-counter update, mention and thread-reply notifications, a sync
event, optional attachment associations and an audit entry — all in one `db.$transaction` (lines 83-240) —
followed by an in-process realtime publish (lines 242-248).

## What changed

No production code changed. The snapshot
[snapshots/messageService.ts.original.txt](snapshots/messageService.ts.original.txt) is identical to the current
service apart from line endings. The addition is a runnable lab,
[tests/message-post-runtime.test.mjs](../tests/message-post-runtime.test.mjs), that loads the real service, the
real role policy (`src/lib/permissions/policy.ts`) and the real error classes, and replaces repositories, channel
access, the transaction and the realtime bus with recording adapters.

The six cases (lines 24-53):

1. a member's ` Hello ` is stored as `Hello` / `hello`, and the call order is
   `channel, tx, create, members, notify, sync, audit, tx-done, publish`, with the sync id as cursor;
2. a guest is refused (403) before anything is recorded, and a channel-access failure stops before the transaction;
3. missing, foreign-channel and nested thread parents are refused (404, 404, 409) right after the parent lookup;
4. in a private thread, duplicate, self and invisible mentions collapse to one `MENTION` for the visible peer;
5. the attachment lookup is scoped to the sender, and only returned ids are attached;
6. an audit failure propagates and prevents both `tx-done` and `publish`.

## Course map

| File | Topic |
|---|---|
| [01-CODEBASE-MAP.md](01-CODEBASE-MAP.md) | Layers and a line-level walk of the post |
| [02-CONCEPTS.md](02-CONCEPTS.md) | Membership vs visibility, transactions vs delivery |
| [03-WORKED-CHANGE.md](03-WORKED-CHANGE.md) | Why the lab, and what each fixture proves |
| [04-TESTING-AND-DEBUGGING.md](04-TESTING-AND-DEBUGGING.md) | Harnesses and diagnosis |
| [05-PRACTICE.md](05-PRACTICE.md) | Exercises with Goal and Check |
| [06-SOLUTIONS-AND-REVIEW.md](06-SOLUTIONS-AND-REVIEW.md) | Answers and senior-review findings |
| [07-TRACE-LAB.md](07-TRACE-LAB.md) | Trace worksheet |
| [VERIFICATION.md](VERIFICATION.md) | What the evidence supports |

## The most important finding outside the lab

The notification step carefully avoids notifying people who cannot see a private channel (lines 147-187). The
realtime layer does not apply the same care: every sync event, including `MESSAGE_CREATED` for a private
channel with its `channelId` and `messageId`, is emitted to the whole workspace room
(`src/lib/realtime/socketServer.ts:143-150`) and returned by the sync endpoint to every workspace member
(`src/repositories/syncRepository.ts:29-46`). Message bodies are not in the payload, but private-channel
activity is visible. See [06-SOLUTIONS-AND-REVIEW.md](06-SOLUTIONS-AND-REVIEW.md).

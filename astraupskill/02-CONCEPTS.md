# Membership, visibility and durability

## Posting permission is not notification eligibility

`canPostMessage` only blocks guests. Who may **receive** a notification about a post depends on channel
visibility. For a private channel the eligible set is channel members plus workspace OWNER/ADMIN
(`messageService.ts:148-169`), which matches `canAccessChannel` (`policy.ts:27-31`) — an admin can open any private
channel, so notifying them is consistent. Candidate notifications are intersected with that set (lines 172-185).

Mentions use membership ids; the visibility set is built from user ids, then mapped back to membership ids via
the workspace member list (lines 172-176). These are related but distinct identities.

## Deduplication rules

- mentions go through a `Set` (lines 29-41);
- self-mentions are removed (126-128);
- the thread author gets `THREAD_REPLY` only if not self and not already mentioned (136-145).

The private-thread lab fixture exercises all of these at once (`message-post-runtime.test.mjs:39-44`).

## Transaction grouping

One client (`tx`) is passed through parent lookup, counter increment, message, member list, private membership,
notifications, sync event, attachments and audit. If any throws, Prisma rolls back the interactive transaction,
so a failed audit write should leave no message, no notifications and no sync row. The lab can check that the
same `tx` object is passed (it asserts `client === tx` on every recorded call, line 9) and that `publish` does not
happen; it cannot show a database rollback.

## Commit is not delivery

Publishing happens after the transaction resolves (lines 242-248), so a client never hears about a message that
was rolled back. But the bus is an in-process `EventEmitter` (`realtimeBus.ts:17-22`): with two server instances,
clients connected to the other instance hear nothing until they call the sync endpoint. The durable source of
truth is the `SyncEvent` table; the client is expected to replay from its last cursor on reconnect
(`syncRepository.ts:29-46`, `id > after`, ascending).

## Visibility of the event stream itself

The notification step filters by channel visibility. The event stream does not: sync events are workspace-scoped
only. Any member can learn that a message was created in a private channel (and its ids), and that someone
updated their read state there (`markChannelRead` appends `READ_STATE_UPDATED` with the `channelId`,
`messageService.ts:270-281`).

## Exercise

**Goal:** Classify recipients.
**Check:** For a private channel with members A and B, workspace admin C (not a channel member) and member D
(not a channel member), and a post by A mentioning B, C and D, list the notifications created: B (`MENTION`) and C
(`MENTION`); D is filtered out because D is neither a channel member nor an admin.

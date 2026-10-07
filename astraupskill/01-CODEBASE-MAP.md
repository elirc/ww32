# Source and responsibility map

## Layers

| Layer | Files |
|---|---|
| Server entry | `server.ts` boots Next and attaches the Socket.IO gateway |
| Routes | `src/app/api/workspaces/[workspaceId]/**/route.ts`, errors via `src/lib/routeHandler.ts` |
| Session | `src/lib/auth/session.ts` — 32-byte random token in an `httpOnly`, `sameSite: "lax"` cookie `ww_session`, SHA-256 hash stored, 7-day TTL (lines 14-15, 32-51) |
| Tenancy | `src/lib/tenancy/workspaceContext.ts:12-34` — session -> workspace membership -> `{ workspaceId, membershipId, userId, role }` |
| Policy | `src/lib/permissions/policy.ts` — `canPostMessage` (17-19), `canAccessChannel` (21-32) |
| Services | `messageService`, `channelService`, `directMessageService`, `searchService`, `syncService`, … |
| Repositories | `src/repositories/*.ts`, each accepting an optional transaction client |
| Realtime | `realtimeBus.ts` (in-process `EventEmitter`), `socketServer.ts`, `socketAuth.ts` |

## Walkthrough: `POST /api/workspaces/[workspaceId]/channels/[channelId]/messages`

Route (`.../messages/route.ts:28-46`): resolve workspace context (line 34), then read and parse the body with
`createChannelMessageSchema` (35-36), then call the service. Context comes **before** parsing.

`postChannelMessage` (`messageService.ts:73-251`):

1. Line 77 — `canPostMessage(context.role)`: everyone but `GUEST`.
2. Line 81 — `channelService.requireChannelAccess` (`channelService.ts:114-139`): load the channel with the
   caller's membership rows; public channels are open, private ones need a membership or an OWNER/ADMIN role.
   This runs **outside** the transaction.
3. Line 83 — transaction starts.
4. Lines 86-112 — optional parent: must exist in this workspace and channel (404), must itself be a root (409);
   then the root's reply count is incremented and its author becomes a `THREAD_REPLY` candidate.
5. Lines 114-124 — create the message with trimmed `content` and lower-cased `normalizedContent`.
6. Lines 126-145 — mention ids from `@[<membershipId>]` (regex at line 23) minus self; add the thread author unless
   they are self or already mentioned.
7. Lines 147-187 — compute who may see the channel (everyone for public; OWNER/ADMIN plus channel members for
   private), convert to membership ids, and create only notifications for those.
8. Lines 189-201 — append a `MESSAGE_CREATED` sync event.
9. Lines 203-222 — attach only pending attachments uploaded by the sender in this workspace.
10. Lines 224-237 — audit `message.created`.
11. Lines 242-248 — after commit, publish the sync event to the in-process bus; the gateway forwards it to the
    `workspace:<id>` room.

## Identifiers to keep apart

`workspaceId`, `membershipId` (per-workspace identity, used in mentions and notifications), `userId` (global
identity, used in channel memberships and the visibility set), `channelId`, `messageId`, and the sync event `id`
(numeric cursor). Lines 147-176 convert between user ids and membership ids; mixing them up would silently
filter out every recipient.

## Exercise

**Goal:** Locate the transaction boundary.
**Check:** Name the first and last statements inside the transaction (lines 84 and 239) and the two
side effects outside it (channel access at 81, publish at 242-248).

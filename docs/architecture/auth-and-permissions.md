# Auth And Permissions

Session auth is cookie-backed and database-backed. Login input is validated in `src/lib/validation/authSchemas.ts`, `src/app/api/auth/login/route.ts` calls `authService.login()` in `src/services/authService.ts`, and the session cookie plus hashed DB session are created in `src/lib/auth/session.ts` inside `createAppSession()`.

Every workspace API route resolves tenant context before touching business logic. `src/lib/tenancy/workspaceContext.ts` runs `requireWorkspaceContext(workspaceId)`, which calls `requireAppSession()` from `src/lib/auth/session.ts` and then `workspaceRepository.findMembershipByWorkspaceAndUser()` from `src/repositories/workspaceRepository.ts`. That membership lookup is the first-class tenant boundary.

Workspace-level RBAC is centralized in `src/lib/permissions/policy.ts`. `canCreateChannel()` allows `OWNER`, `ADMIN`, and `MEMBER`, while `canPostMessage()` blocks `GUEST`. `src/services/channelService.ts` uses `canCreateChannel()` inside `createChannel()`, and `src/services/messageService.ts` plus `src/services/directMessageService.ts` use `canPostMessage()` before message writes.

Channel-level authorization is explicit and separate from workspace membership. `src/services/channelService.ts` calls `channelRepository.findById()` from `src/repositories/channelRepository.ts`, then applies `canAccessChannel()` from `src/lib/permissions/policy.ts`. That second check matters because a user can belong to the workspace but still be blocked from a private channel.

Direct-message authorization is not inferred from workspace membership alone. `src/services/directMessageService.ts` calls `directConversationRepository.findByIdForUser()` from `src/repositories/directConversationRepository.ts`, which requires the caller to be a participant in the specific conversation.

Multi-tenancy applies here because the product is workspace-based. Tenant isolation is implemented through `workspaceId` on tenant-owned tables in `prisma/schema.prisma` and repeated in repository predicates such as `channelRepository.findById()`, `messageRepository.listChannelMessages()`, `messageRepository.searchMessages()`, and `notificationRepository.listUnreadForMember()`. A stronger engineer should notice that the workspace filter stays in the query even when an entity ID is globally unique, because URL-visible IDs are not a safe authorization boundary.

Websocket auth follows the same rules as REST instead of becoming a bypass path. `src/lib/realtime/socketAuth.ts` parses the `ww_session` cookie and calls `readAppSessionFromToken()` in `src/lib/auth/session.ts`. `src/lib/realtime/socketServer.ts` then resolves workspace membership with `workspaceRepository.findMembershipByWorkspaceAndUser()` before joining a socket to a workspace room.

## Line-level details

- Session tokens are 32 random bytes (`src/lib/auth/session.ts:33`); only the SHA-256 hash is stored (34); the cookie is
  `httpOnly`, `sameSite: "lax"`, `secure` in production, 7-day expiry (14-15, 44-50). `readAppSessionFromToken`
  (71-95) looks up the active session by hash.
- `requireWorkspaceContext` returns 403 `AuthorizationError` for non-members (`workspaceContext.ts:20-22`), so a
  guessed workspace id is distinguishable from a missing one (404 at 24-26 only when the membership row exists but
  the workspace does not).
- `canAccessChannel` (`policy.ts:21-32`): public channels are open to every workspace member including guests;
  private channels require a channel membership **or** OWNER/ADMIN. Search mirrors that: OWNER/ADMIN see every
  channel (`channelRepository.ts:61-63`).

## Where the websocket layer is weaker than REST

- Workspace rooms receive every event, including private-channel metadata (`socketServer.ts:143-150`).
- `typing:update` takes a client-supplied `channelId` and broadcasts it without a channel check (`socketServer.ts:93-117`).
- Room membership is checked once at subscribe time; removing a member does not remove their socket from the room.
- CORS is `origin: true, credentials: true` (`socketServer.ts:66-69`).

**Exercise — Goal:** compare REST and socket authorization. **Check:** for a workspace member who is not in private
channel P, state what `GET .../channels/P/messages` returns (403 from `channelService.requireChannelAccess`) and what
their socket receives when someone posts in P (a `syncEvent` with P's id).

If you wanted to add a higher-order platform tenant later, the least-invasive path would be to add a `platformTenantId` above `Workspace` in `prisma/schema.prisma`, extend `requireWorkspaceContext()` in `src/lib/tenancy/workspaceContext.ts`, and teach repositories to accept both tenant scopes. The current design is already service/repository-based, so that change would not require rewriting React components.

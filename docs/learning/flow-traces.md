# Flow Traces

## Flow: Channel Message Happy Path
1. `src/components/layout/workspace-shell.tsx` — `MessageComposer` submits and calls `useSendChannelMessage().mutateAsync()`
2. `src/hooks/useChannelMessages.ts` — `useSendChannelMessage()` fires `POST /api/workspaces/[workspaceId]/channels/[channelId]/messages`
3. `src/app/api/workspaces/[workspaceId]/channels/[channelId]/messages/route.ts` — `POST()` parses JSON and validates with `createChannelMessageSchema`
4. `src/lib/tenancy/workspaceContext.ts` — `requireWorkspaceContext()` verifies session and workspace membership
5. `src/services/messageService.ts` — `postChannelMessage()` checks posting rights, thread rules, mentions, attachments, and sync side effects
6. `src/services/channelService.ts` — `requireChannelAccess()` enforces private-channel access before the write
7. `src/repositories/messageRepository.ts` — `createMessage()` inserts the message and `incrementThreadReplyCount()` updates the thread root when needed
8. `src/repositories/notificationRepository.ts` — `createMany()` stores mention and thread notifications
9. `src/repositories/syncRepository.ts` — `appendEvent()` creates the durable cursor entry
10. `src/lib/realtime/realtimeBus.ts` — `publishWorkspaceRealtimeEvent()` fans the committed event toward websocket clients
11. Returns `201` with `{ message }`

## Flow: Private Channel Permission Rejection
1. `src/app/workspace/[workspaceId]/channel/[channelId]/page.tsx` — server page asks for `channelService.requireChannelAccess()`
2. `src/lib/tenancy/workspaceContext.ts` — `requireWorkspaceContext()` authenticates the caller into the workspace
3. `src/services/channelService.ts` — `requireChannelAccess()` loads the channel and checks visibility plus membership
4. `src/repositories/channelRepository.ts` — `findById()` fetches the channel with only the caller’s membership rows
5. `src/lib/permissions/policy.ts` — `canAccessChannel()` returns `false` for a private channel without membership
6. `src/lib/errors.ts` — `AuthorizationError` is thrown
7. Returns rejection before any message or search query runs

## Flow: Reconnect And Message Sync
1. `src/hooks/useWorkspaceRealtime.ts` — socket reconnect triggers `refreshWorkspaceQueries()`
2. `src/lib/fetcher.ts` — `apiFetch()` calls `GET /api/workspaces/[workspaceId]/sync?after=[cursor]`
3. `src/app/api/workspaces/[workspaceId]/sync/route.ts` — `GET()` validates cursor params via `syncQuerySchema`
4. `src/lib/tenancy/workspaceContext.ts` — `requireWorkspaceContext()` proves workspace membership
5. `src/services/syncService.ts` — `syncWorkspace()` requests events and latest cursor
6. `src/repositories/syncRepository.ts` — `listEventsAfter()` and `getLatestCursor()` read the workspace-scoped event stream
7. `src/hooks/useWorkspaceRealtime.ts` — invalidates React Query caches for messages and notifications
8. Returns `{ events, latestCursor }`

## Flow: Invalid Nested Thread Transition
1. `src/hooks/useChannelMessages.ts` — `useSendChannelMessage()` posts a message with `parentMessageId`
2. `src/app/api/workspaces/[workspaceId]/channels/[channelId]/messages/route.ts` — `POST()` validates with `createChannelMessageSchema`
3. `src/lib/tenancy/workspaceContext.ts` — `requireWorkspaceContext()` authorizes the workspace
4. `src/services/messageService.ts` — `postChannelMessage()` loads the parent message
5. `src/repositories/messageRepository.ts` — `findById()` returns a parent that already has `parentMessageId`
6. `src/services/messageService.ts` — throws `ConflictError("Replies must target the top-level thread message")`
7. `src/lib/routeHandler.ts` — `handleRouteError()` maps the conflict into an HTTP response
8. Returns `409` with the conflict message

## Flow: Search Only Accessible Messages
1. `src/components/chat/search-panel.tsx` — input changes call `useSearchMessages()`
2. `src/hooks/useSearchMessages.ts` — fires `GET /api/workspaces/[workspaceId]/search?query=...`
3. `src/app/api/workspaces/[workspaceId]/search/route.ts` — `GET()` validates query params with `searchMessagesSchema`
4. `src/lib/tenancy/workspaceContext.ts` — `requireWorkspaceContext()` resolves the member
5. `src/services/searchService.ts` — `searchMessages()` computes accessible channel IDs and DM IDs
6. `src/repositories/channelRepository.ts` — `listAccessibleChannels()` limits private-channel visibility
7. `src/repositories/directConversationRepository.ts` — `listForUser()` limits DM visibility
8. `src/repositories/messageRepository.ts` — `searchMessages()` searches only the accessible scoped IDs
9. Returns `200` with `{ results }`

## Flow: Websocket Workspace Subscription
1. `server.ts` — boots Next and calls `attachSocketServer()`
2. `src/lib/realtime/socketServer.ts` — `io.on("connection")` receives the socket
3. `src/lib/realtime/socketAuth.ts` — `authenticateSocket()` parses the session cookie and resolves the session
4. `src/lib/auth/session.ts` — `readAppSessionFromToken()` verifies the hashed session token
5. `src/lib/realtime/socketServer.ts` — `subscribeToWorkspace()` handles `workspace:subscribe`
6. `src/repositories/workspaceRepository.ts` — `findMembershipByWorkspaceAndUser()` verifies the user belongs to the requested workspace
7. `src/services/presenceService.ts` — `setPresence()` records the member as online
8. Socket joins `workspace:[workspaceId]` only after authorization succeeds
9. From then on, every bus event for that workspace — including private-channel `MESSAGE_CREATED` and
   `READ_STATE_UPDATED` events — is emitted to the socket (`src/lib/realtime/socketServer.ts:143-150`).

## Corrections to the happy path

- Steps 3 and 4 run in the opposite order: `requireWorkspaceContext()` is called before the body is parsed
  (`.../messages/route.ts:34-36`).
- Step 6 (channel access) runs before the transaction; steps 7-9 and the attachment and audit writes run inside one
  transaction (`src/services/messageService.ts:83-240`); step 10 runs after it commits.

## Flow: Typing indicator

1. Client emits `typing:update` with `{ workspaceId, channelId, isTyping }`.
2. `socketServer.ts:96-100` — ignored unless the socket subscribed to that workspace.
3. `presenceService.setTyping()` records it.
4. `socketServer.ts:112-115` — broadcast to the whole workspace room.

No step checks that the user can access `channelId`.

**Exercise — Goal:** compare with REST. **Check:** name the REST function that would have rejected the same channel id
(`channelService.requireChannelAccess`) and where you would call it in the socket handler.

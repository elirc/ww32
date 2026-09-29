# Source and responsibility map

[messageService.ts](../src/services/messageService.ts) begins posting with canPostMessage from [policy.ts](../src/lib/permissions/policy.ts). A guest is refused before channel access. The channel service resolves access before the transaction starts. Those are separate authorization boundaries; the runtime lab executes the role function but adapts channel lookup.

Inside the transaction, an optional parent is resolved using workspaceId and messageId. Missing or foreign-channel parents produce 404; a parent that is itself a reply produces 409. A valid root has its reply count incremented before the new message is inserted. Message content is trimmed, and normalizedContent also lowercases it.

Workspace members and private-channel memberships determine eligible notification recipients. The sync repository returns an event with an id used later as the realtime cursor. Attachment lookup receives the sender membership and workspace before associations are written. Audit follows these operations. Only after the transaction response does the service call publishWorkspaceRealtimeEvent. Follow workspaceId, membershipId, channelId, messageId and sync id separately: they identify different resources, and substituting one for another can hide a scoping error.

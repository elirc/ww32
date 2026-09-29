# Worked addition: observe the real service

The production snapshot is [messageService.ts.original.txt](snapshots/messageService.ts.original.txt). The new test loads that same service behavior through a TypeScript VM bridge. Its fixture supplies a transaction object, records operation arguments and returns realistic message and sync-event objects. Returning only a message is insufficient: after the transaction, the service reads the sync event id, type, entity id and payload.

For content ` Hello `, expect content `Hello` and normalizedContent `hello`. The successful root trace is channel, tx, create, members, notify, sync, audit, tx-done, publish. The published cursor is the event id, not the message id. Exact payload assertions verify workspace and author membership as well as text.

The private-thread case adds parent lookup, reply-count increment and private-membership lookup. It verifies one MENTION for the visible peer despite duplicate syntax and an existing thread relationship. The attachment case checks the query includes uploadedByMembershipId and only returned pending ids are associated. These additions teach orchestration through concrete observations instead of duplicating business rules in the fixture. All production source remains unchanged.

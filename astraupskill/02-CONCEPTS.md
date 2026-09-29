# Membership, visibility and durability

Permission to post does not imply that every workspace member may receive a notification. In a private channel, the service permits members represented by channel membership plus workspace owners and administrators. It intersects candidate notifications with eligible membership ids. Mention syntax uses membership identifiers, while the visibility calculation passes through user identifiers; these are related but distinct identities.

The service deduplicates mentions with a Set and removes self-mentions. If a thread author was already mentioned, it avoids adding a second THREAD_REPLY notification for that author. The private-thread fixture combines these rules: duplicated visible mention, self mention, invisible member and thread author.

Transaction grouping is another independent concept. The service passes one client through message, notification, sync, attachment and audit calls. The adapter can verify that discipline and error ordering. It cannot demonstrate a database rollback. Realtime publication is outside that callback, so a committed sync event and a delivered websocket update are different outcomes. A recovery design should name the durable source of truth and replay cursor rather than treating a publish call as proof every client received the message.

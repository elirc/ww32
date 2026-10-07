# Prediction and design exercises

For each, write a call sequence and expected payload; include the first call that must be absent on refusal.

1. **Goal:** stored text. A MEMBER posts ` Hello ` with no parent or attachments.
   **Check:** you give both stored fields and the cursor value used for realtime (lab line 27-28).
2. **Goal:** guest refusal. A GUEST posts the same.
   **Check:** you state the status and that neither `channel` nor `tx` is recorded.
3. **Goal:** parent validation. Reply to a missing parent, a parent in another channel, and a reply.
   **Check:** you give 404, 404, 409 and state that `increment` and `create` never run.
4. **Goal:** recipient filtering. In a private thread, mention the visible author twice, yourself once and an
   invisible member once. **Check:** you list exactly one notification and its type.
5. **Goal:** attachment scope. Ask for `owned` and `foreign`; the lookup returns only `owned`.
   **Check:** you write the lookup arguments and the attach list, and note what the client is told about `foreign`
   (nothing — no error is raised).
6. **Goal:** failure ordering. Inject an audit failure. **Check:** you mark attempted calls, `tx-done` and
   `publish` separately.
7. **Goal:** event-stream visibility. Member D is not in private channel P. Someone posts in P.
   **Check:** using `socketServer.ts:143-150` and `syncRepository.ts:29-46`, say what D's socket receives and what
   D's next sync call returns.
8. **Goal:** read cursor. Call `markChannelRead` with `lastReadEventId: 50`, then with `10`.
   **Check:** using `messageRepository.ts` `upsertChannelReadState`, state the stored value afterwards.
9. **Design.** Propose a durable replay mechanism for when realtime publication fails or the client is on another
   instance. Explain how the client cursor and the `SyncEvent` table cooperate, and list the integration tests you
   would need before claiming reliable delivery.

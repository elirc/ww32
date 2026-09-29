# Prediction and design exercises

Complete these before reading the solutions. Write a call sequence and expected payload for each; include the first call that must be absent on refusal.

1. A MEMBER posts ` Hello ` without a parent or attachments. Predict both stored text fields and the identifier used as realtime cursor.
2. A GUEST submits the same request. Predict the status and whether channel access or transaction creation occurs.
3. A MEMBER replies to a missing parent, a parent in another channel, and a reply rather than a root. Compare the three failures and any counter writes.
4. In a private thread, mention the visible author twice, yourself once and an invisible member once. Predict recipients and notification types.
5. Supply attachment ids owned and foreign, while the pending lookup returns only owned. Write its scope arguments and the eventual association list.
6. Inject an audit failure. Mark attempted operations, transaction completion and realtime publication separately.

For the design challenge, propose a durable replay mechanism after realtime publication fails. Explain how a client cursor and persisted sync event could cooperate, then identify the integration tests needed before claiming reliable delivery.

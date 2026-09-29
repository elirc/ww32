# Message orchestration workshop

This course follows [postChannelMessage](../src/services/messageService.ts), which turns a channel post into a message, notifications, a sync event, optional attachment associations and an audit entry. No production behavior changes. The improvement is a runnable actual-source lab that makes these responsibilities inspectable without installing the application stack.

Start by predicting the successful trace. Next run [the six-case lab](../tests/message-post-runtime.test.mjs) and compare payloads, not just the returned message id. Then attempt the refusal and failure exercises before opening the solutions. A final design exercise asks how persisted sync events could support recovery after realtime delivery fails.

The lab loads the real role policy and error classes. Repository, channel-access, transaction and realtime adapters expose control flow. It checks content normalization, guest refusal, parent validation, private-channel notification filtering, attachment ownership arguments and audit failure ordering. It does not open Prisma or establish network confidentiality, transaction rollback or exactly-once publication. This distinction is part of the lesson: senior review must identify what a test observes and what the persistence or transport layer must still guarantee.

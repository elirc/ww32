# Verification and limits

Command: `node --experimental-vm-modules --test tests/message-post-runtime.test.mjs` from this project directory. Six cases execute the production posting service, real role policy and real error classes. They cover normalized payload and post-transaction publish, guest/access refusal, invalid-parent matrix, private mention filtering, attachment scope arguments and audit failure ordering.

Channel access, repositories, transaction execution and realtime transport are explicit adapters. A shared client assertion ensures the service passes the same supplied object; it does not establish Prisma atomicity. The attachment adapter returns an owned row by construction, so the test proves forwarding of the ownership filter and returned ids, not SQL filtering. The private-channel fixture checks the service notification calculation, not the confidentiality of an actual transport connection.

No Next route, live Prisma, database rollback, concurrent thread counter update, network delivery or reconnect replay ran. Production code is unchanged and preserved in the linked source snapshot. Before a release, run provider-backed failure and concurrency tests and verify realtime replay semantics separately. The focused lab supports the specific six cases and the documented source call order only.

## Astra execution evidence

The captured focused production-source suite executed 6 tests: all passed, zero failed and zero skipped. Read the [captured output](evidence/crud-b06-astra-runtime.log) and [exact command and limits](evidence/results.json). Earlier check records remain preserved in the workspace.

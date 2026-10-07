# Verification and limits

## Recorded command and result (historical)

```text
node --experimental-vm-modules --test tests/message-post-runtime.test.mjs
```

Run from the project directory (the lab uses `path.resolve('.')`). [evidence/results.json](evidence/results.json)
records six tests passing. Earlier versions of this page linked a TAP capture (`crud-b06-astra-runtime.log`); that
file is not in this repository. Re-run before relying on the result.

## What the six cases establish

Real code: `postChannelMessage`, `canPostMessage`, and the error classes. Adapters: channel access, every
repository, the transaction, and the realtime bus. The cases cover normalized payload and post-transaction publish,
guest and access refusal, the invalid-parent matrix, private mention filtering, attachment scope arguments, and
audit-failure ordering. A shared-client assertion shows the service passes the same transaction object to each
write; it does not establish Prisma atomicity. The attachment adapter returns `owned` by construction, so the test
proves the ownership filter is forwarded, not that SQL applies it.

## Not verified

No Next route, live Prisma, rollback, concurrent reply counter, socket delivery, or reconnect replay ran. Production
code is unchanged (the snapshot differs only in line endings).

## Related findings (not addressed)

Workspace-wide fan-out of private-channel sync events and typing indicators, read-cursor regression, and silent
attachment drops — see [06-SOLUTIONS-AND-REVIEW.md](06-SOLUTIONS-AND-REVIEW.md).

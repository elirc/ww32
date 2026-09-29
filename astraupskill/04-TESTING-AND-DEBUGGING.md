# Diagnose the first incorrect boundary

Run `node --experimental-vm-modules --test tests/message-post-runtime.test.mjs` from the project directory. Each case creates its own fixture. The transaction adapter records tx-done only after the callback resolves; an injected audit exception therefore prevents both that marker and publish. It does not simulate database rollback.

If guest refusal records a channel lookup, inspect policy ordering. If a foreign-channel parent reaches create, inspect the parent channel comparison. If a duplicate thread notification appears, compare mention deduplication with the thread-author condition. If an invisible member is notified, inspect the user-id to membership-id filtering step before altering the expected result.

A missing property after tx-done usually means the adapter returned an incomplete contract. Read the production consumer first: syncEvent.id is required for the cursor. Do not patch production to accommodate an unrealistic test double. Likewise, the real errors carry status, so assertions inspect that field rather than introducing a different fake error shape. For a database follow-up, fail audit insertion and inspect persisted message, reply count and sync rows from another connection; a rejected callback alone cannot prove those rows rolled back.

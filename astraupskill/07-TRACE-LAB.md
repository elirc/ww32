# Trace worksheet

Create columns for step, input ids, transaction client, return object and externally visible effect. Populate the successful root trace using the runtime call array. The channel access step is outside tx; create through audit share the supplied client; publish occurs after tx-done. The returned message and returned sync event serve different consumers.

| Scenario | Last relevant boundary | Later operations absent |
|---|---|---|
| Guest | real role guard | channel and tx |
| Access adapter failure | channel | tx and writes |
| Invalid thread parent | parent lookup | increment and create |
| Audit failure | audit attempt | tx-done and publish |
| Successful root | publish | none in this flow |

For the private case, annotate how workspace user ids become a valid membership-id set. For attachments, annotate the difference between requested ids and returned owned ids. Compare your worksheet with [the source test](../tests/message-post-runtime.test.mjs), then label each conclusion as actual service execution, adapter observation or unexecuted provider guarantee. This exercise makes partial failures visible without pretending the fixture is a database. Extend it later with a genuine transaction trace and realtime reconnect experiment.

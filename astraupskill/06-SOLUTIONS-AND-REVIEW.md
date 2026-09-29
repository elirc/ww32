# Solutions and review criteria

The root post stores trimmed content Hello and lowercase normalizedContent hello. Its publish payload uses sync id 7 as cursor and m1 as entityId. Guest posting throws the real AuthorizationError with status403 before any recorded operation. Missing and foreign-channel thread roots return404; a reply parent returns409. All stop after parent lookup, before increment or create.

The private fixture produces one MENTION for the visible peer. Duplicate mentions collapse, self is excluded, the invisible member is filtered, and the mentioned thread author receives no additional THREAD_REPLY. Attachment lookup includes workspace w and the sender membership; only owned is associated from the returned fixture. These assertions verify service arguments, not the repository implementation.

An audit error preserves error identity and prevents tx-done and publish. Earlier calls have been attempted; persistence rollback remains unverified. Grade solutions on exact ids, operation order, real error status, transaction-client reuse and stated limits. Reject conclusions that equate a sync row with network delivery or copied permission logic with actual authorization coverage. A replay proposal needs durable cursor semantics, duplicate handling and reconnect integration tests, not just another publish invocation.

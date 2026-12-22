# Pass 07 - Resource lifecycle & leaks

Audit acquisition and release of every scarce resource: DB connections, file handles, sockets, subprocesses, timers/intervals, event listeners, temp files, locks. For each: is release guaranteed on ALL paths including exceptions and early returns (finally/defer/RAII/using equivalents)? Are pools bounded and returns guaranteed? Are listeners/timers removed when their owner is destroyed? Cleanup must be registered right after acquisition, not inside the success branch. For streams and emitters (Node): every created stream/EventEmitter has an 'error' listener (a later 'error' with no listener kills the process and cannot be caught by the awaiting caller); prefer stream.pipeline over .pipe(); abandoned streams are destroyed; limit checks happen before the stream is constructed. Flag objects freed while still linked from a list, map or registry (use after free when a shrinker, iterator or teardown later walks it), unlinking done outside the lock that protects the list, and objects taken from a pool or free list without full re-initialization. Flag every acquisition whose release you cannot prove from the shown code.

## Output contract

One block per finding:

```
[P07] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect (which acquisition, why release is not guaranteed)
Evidence: the code path (exception / early return) that skips release
Failure: the concrete bad outcome, and who observes it
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

End with one line: `P07: CLEAN | N-A (<reason>) | FINDINGS(<n>)`

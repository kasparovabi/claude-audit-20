# Pass 06 - Concurrency & race conditions

Within this runtime's concurrency model, hunt for: shared mutable state accessed without synchronization; check-then-act races (exists-then-create, read-then-update, balance-then-deduct); non-atomic read-modify-write on shared stores; missing awaits / fire-and-forget with side effects; lazy initialization unsafe under concurrent first access; lock ordering that can deadlock; file-system races: files created at predictable paths in shared or attacker-writable directories (`/tmp`, `/dev/shm`, a cloned repository) without `O_EXCL|O_NOFOLLOW` or mkstemp/mkdtemp, check-then-open on a path (exists, stat or realpath checked, then the path reopened), and permission or ownership changes applied by path after creation instead of on the descriptor; fixed paths in shared directories that a privileged process consumes (opens, connects to, binds or mounts) and an attacker can create first, and hand-written symlink resolution (`readlink` loops, manual realpath) that bypasses the kernel's protected_symlinks; reads, exports and deletes as well as writes that follow a symlink on any component of a tree someone else controls; and, for a tree like that, every writer that goes through the guard versus every writer that does not (list them). In long-lived workers (PHP-FPM/mod_php, Node servers, Octane/Swoole/RoadRunner, gunicorn/uvicorn, warm serverless containers), flag request- or user-derived data held in module-level, static or singleton state. For each, ask what the next request on the same worker sees after this one crashes, hits a fatal/OOM or times out: clearing must run on every exit path, not only in happy-path teardown, and nothing that runs before per-request init (early hooks, middleware, pre-init callbacks) may read that state. For each finding, describe the interleaving that triggers it in one or two sentences. If the runtime makes a category impossible, say so and move on.

## Output contract

One block per finding:

```
[P06] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the code that shows it
Failure: the interleaving that triggers it (one or two sentences) and the resulting bad outcome
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

For each hunted category the runtime makes impossible, say so in one line and move on.

End with one line: `P06: CLEAN | N-A (<reason>) | FINDINGS(<n>)`

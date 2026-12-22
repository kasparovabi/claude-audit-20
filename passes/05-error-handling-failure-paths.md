# Pass 05 - Error handling & failure paths

For every multi-step operation, ask: what happens when step N fails after steps 1..N-1 succeeded? Hunt for: empty or swallow-all catch blocks; errors logged and then execution continuing in an inconsistent state; partial writes with no rollback or compensation; error types collapsed so callers cannot distinguish retryable from fatal; failure paths that leak resources or hold locks. Also hunt for: state published before it is complete (counter incremented, entry registered, status set, slot exposed to other workers) ahead of a fallible step, so an exception, timeout or abort leaves a half-built entry that cleanup or the next request trusts; cleanup or compensation that deletes records it did not create; cached partial parse state kept after validation fails; security checks that fail open on async error, rejection, timeout or unknown status; parsers and state machines that map an invalid state to 'need more input' or retry, and fallible calls whose return value is dropped; signature or verification failures resolved by re-signing with another key instead of being raised as incidents; helpers whose failure reads as permission (`|| return 0`, an exception swallowed into the default 'allowed'); error sentinels (`-1`, NULL) used without a check; diagnostic, dump and timeout paths that skip the preconditions of the main path or keep its locks; non-local jumps (longjmp) without a recovery context on that entry point; records persisted on behalf of a sender before the sender is authenticated. Report the concrete inconsistent state each gap can produce.

## Output contract

One block per finding:

```
[P05] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the code or trace that shows it
Failure: the concrete inconsistent state this gap produces
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

End with one line: `P05: CLEAN | N-A (<reason>) | FINDINGS(<n>)`

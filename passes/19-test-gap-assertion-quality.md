# Pass 19 - Test gap & assertion quality

Map existing tests against risk, not coverage percentage. Identify: critical paths (auth, money, data mutation, the findings of previous passes) with no failing-path tests; tests asserting implementation details instead of behavior (break on rename, survive real bugs); tests with no meaningful assertions (run-without-error only); shared mutable fixtures causing order dependence; concurrency- and boundary-value blind spots. For security fixes in scope, require the original PoC as a regression test, tests on sibling APIs and transports with the same pattern, and one bypass attempt against the new guard (type change: [0], 0, true, {}, null, {"$ne":null}; alternate encoding; comment-split syntax; input split at chunk boundaries). Adversarial cases per sink: credential endpoints given non-string values must not reach the DB lookup; a revoked credential must be rejected on the next request; custom security callbacks (cert pinning, verify hooks) must be shown to run and to reject; parsers get input split at every boundary and trailing bytes after a compressed body; canonicalization gets non-canonical IPv4, fullwidth digits and NUL; binary-format parsers get a file that passes the format validator but carries one hostile field (index past the table, negative or `-1` alignment, offset past the buffer, wrapping length); URL allowlists get userinfo, prefix and suffix look-alikes and `javascript:`; config writers get a value with an embedded newline; file writes into an untrusted tree get a symlinked path component; side endpoints (autocomplete, export, count) get the request that the main endpoint's limit rejects; message listeners and IPC handlers get a message from a foreign origin or frame; deep-link handlers get a symlinked target and an unusual executable type; local servers get a GET and a WebSocket upgrade with a foreign Origin and Host, and a first-run setup call without the console secret; archive extractors get `../`, absolute and symlink entries; shape filters get the same data as a list of pairs; trust checks get a case-variant path on a case-insensitive file system; empty and missing tokens must come back with no role; each documented security option gets a test that shows it refusing; a crash found under a sanitizer is re-checked in a release build. Output a ranked list: the ten missing tests that would catch the most damage, each with the exact scenario to assert.

When findings from passes 1-19 are available in your input, treat them as critical paths that need tests.

## Output contract

One block per finding (weak/absent test):

```
[P19] <SEVERITY> <file>:<line or "missing">
Claim: one-sentence concrete gap
Evidence: the test (or its absence) that shows it
Failure: the real bug class that would ship undetected
Fix: the test to add or repair, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

Then the ranked list: the ten missing tests that would catch the most damage, each with the exact scenario to assert.

End with one line: `P19: CLEAN | N-A (<reason>) | FINDINGS(<n>)`

# Pass 02 - Authentication & session handling

Audit only how identity is established and maintained. Check: endpoints reachable without authentication that shouldn't be; token/session generation (entropy, expiry, rotation); credential storage and comparison (hashing algorithm, constant-time checks); logout and invalidation actually revoking access; password reset and account recovery flows (reset and sign-in links built from a configured base URL, never from Origin or Host); remember-me and refresh-token handling. Also check: token/session lookups by secret value without an exact-type check; tokens stored in plaintext or without expires_at, scope and owner; revocation whose effect is never asserted (`delete()` affecting 0 rows, a revoked credential still accepted on the next request); hand-rolled JWT claim checks (exp/nbf/iat compared without a numeric type check, exp not required, alg/iss/aud not pinned) and expiry checks present on one transport but absent on another; cryptographic domain separation (one key both encrypting stored user secrets and minting or validating tokens, no purpose/typ claim, any endpoint that seals or signs attacker-chosen plaintext under a credential-validating key, encrypted-but-unsigned cookies, `key = A or B` fallbacks between secrets; successful decryption is not proof of origin); identity linking or authorization keyed on mutable attributes (email, username, repo slug) instead of immutable IDs (sub+issuer, repository_id); secrets, IDs or nonces generated at module import, build, prerender or snapshot time; first-run bootstrap on local or self-hosted servers (claim the first admin, mint the first API key) that any caller, including a web page in the user's browser, can win without a one-time secret from the console. For each mechanism, state what you verified vs. what depends on framework behavior you cannot see.

## Output contract

One block per finding:

```
[P02] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the code or trace that shows it
Failure: the concrete bad outcome, and who observes it
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

Then, per mechanism inspected: what you verified directly vs. what rests on framework behavior you could not see.

End with one line: `P02: CLEAN | N-A (<reason>) | FINDINGS(<n>)`

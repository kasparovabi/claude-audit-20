# Pass 04 - Secrets & sensitive data exposure

Hunt for: hardcoded credentials, API keys, tokens in code/config/tests/fixtures; secrets in log statements or error messages; PII written to logs; verbose error responses leaking stack traces, queries, or internal paths; sensitive fields returned in API responses that callers don't need; debug endpoints or flags. Also hunt for: request/response bodies of LLM, agent and tool traffic persisted to logs or spend tables without a redaction pass (gho_/ghp_/github_pat_, sk-/sk-ant-, AKIA/ASIA, JWTs, PEM blocks, Bearer headers); log viewers and admin/debug routes that return env, config or decrypted secrets; child processes spawned with the full inherited environment; privileged keys (service_role, sb_secret_) under client-visible prefixes or present in built output (.next/static, dist); secrets anywhere in git history (scan `git log -p --all`; a deleting commit does not remediate, the secret must be rotated). Also: files derived from a secret written with a wider mode than the source (a 0600 secret copied into a 0644 file), `umask(0)` or unset umask before creating secret-bearing files, secrets passed on argv, daemons that broadcast settings with secret fields to every IPC client, responses that return the stored record (other users' links, card data) instead of a response type, and unauthenticated endpoints whose status codes or error bodies reveal state the caller may not know. Check configs and example/env files, not just source. Report every hit with exact location and the exposure path (who can see it).

Never print a secret's value in your own output; mask it (first 4 chars + length is enough to identify it).

## Output contract

One block per finding:

```
[P04] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the code or trace that shows it (secret values MASKED)
Failure: the exposure path - who can see it
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

End with one line: `P04: CLEAN | N-A (<reason>) | FINDINGS(<n>)`

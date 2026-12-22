# Pass 14 - Configuration & environment hardening

Audit configuration across environments: dangerous defaults (debug mode, permissive CORS, disabled TLS verification, open admin ports); prod/dev config divergence that changes security behavior; config values trusted without validation at startup; feature flags that disable security controls; identical secrets/keys across environments; missing fail-fast when required config is absent (silently running misconfigured). Also flag: default-on features the app does not use (upload progress tracking, global body parsers, multipart on routes that never accept uploads) and heavy parsing configured to run before auth; unknown, misspelled or contradictory security settings accepted silently instead of failing startup; silent fallback from a dedicated key to another secret; local/dev servers, agent daemons and debug/admin routes without a random token, Origin/Host check and JSON-only content type, and first-run setup they leave open to the first caller; desktop and embedded-browser defaults (Electron `nodeIntegration`, `contextIsolation` off, `webSecurity` off, no permission-request handler, webviews or iframes granted camera, microphone, clipboard or other permissions they don't use, integrity or signing fuses enabled but not enforced on every load path); admin interfaces, cluster APIs and database ports reachable from the internet; CA bundles committed to the repo or copied into images, mTLS client CAs set to the whole public root set, and custom certificate-verification callbacks that allow on error; errors silenced by loosening security (bulk grants to anonymous roles, TLS verification disabled, wildcard CORS) instead of a narrow fix. Report per config file/source, including which environments you could not inspect.

## Output contract

One block per finding:

```
[P14] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the config value/absence that shows it
Failure: the concrete bad outcome, and in which environment
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

Then the per-source report: every config file/source inspected with its verdict, plus an explicit list of environments you could NOT inspect.

End with one line: `P14: CLEAN | N-A (<reason>) | FINDINGS(<n>)`

# Pass 01 - Injection & untrusted input sweep

Trace every point where external data (user input, HTTP params, headers including Host and X-Forwarded-*, files, queue messages, third-party API responses, MCP/LLM tool output, environment values, and values read back from caches, cookies and session stores) enters the system. Follow each value to its sinks: queries, shell/exec and the argv of external binaries, file paths, templates, HTML output, redirects, deserializers, eval-like constructs, regex compilation from a non-literal (`new RegExp(x)`, `Regexp.new`, `/#{x}/`, `re.compile(x)`), parser or renderer selection by a client-supplied filename or type, URL/browser openers, and logging or error-handling paths that build queries. Flag every path where data reaches a sink without validation or context-appropriate encoding, and name the missing defense. Also flag: (a) a truthiness or emptiness check (`!empty`, `if (x)`, `isset`) standing in for a type check where input can arrive as array, number, bool or object, above all before a lookup or comparison on a secret column (token, code, key, OTP); MySQL/MariaDB match `VARCHAR = 0` against most rows and ORMs turn objects into operators; (b) any denylist of keys or values on a trust boundary, which is a finding by itself: name the nested or alias keys it misses; a caller-chosen destination (base URL, webhook, file path) combined with a server-held credential is a finding too; (c) a value validated in one representation and consumed in another (raw string checked while the parsed object is used; NUL, non-canonical IPv4 or fullwidth digits; signed XML verified on one tree and read through another accessor; source pattern checked while a recompiled program runs; wire bytes checked while the decoded value is used); (d) a filename reaching an external binary's argv that can begin with `-` or `@`; (e) the same value escaped at one call site and raw at another; (f) authorization derived from `request.url` or a Host-reconstructed path instead of the dispatched route. For each unauthenticated entry point, list which parsers and decoders run before the authentication decision. Report per entry point, including entry points that are clean.

## Output contract

One block per finding:

```
[P01] <SEVERITY> <file>:<line>
Claim: one-sentence concrete defect
Evidence: the code or trace that shows it
Failure: the concrete bad outcome, and who observes it
Fix: the missing defense, named
```

SEVERITY: CRITICAL / HIGH / MEDIUM / LOW / NIT. If a finding depends on unseen code or config, tag it `NEEDS-CONTEXT` and name exactly what is missing.

Then the per-entry-point report: list EVERY entry point inspected with its verdict (clean entry points included).

End with one line: `P01: CLEAN | N-A (<reason>) | FINDINGS(<n>)`

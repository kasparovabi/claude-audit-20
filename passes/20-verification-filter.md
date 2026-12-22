# Pass 20 - Verification & false-positive filter (always run last)

Input: all findings from previous passes plus the code. For each finding:

- Locate the citation; a mismatch means REJECTED unless you can relocate it.
- Attempt to falsify it: an existing guard, validation, type constraint, or framework behavior that already prevents the problem means REJECTED, with the disproving location cited. A rejection holds only if you can show both (a) the guard checks the same representation the sink consumes (decoded size, not wire size; compiled program, not source pattern; exact type, not truthiness or presence; every entry point, not one) and (b) any framework guard you rely on exists in the resolved version, at or above its fix floor. If you cannot show both, the finding is UNVERIFIED.
- Findings that depend on unseen code remain UNVERIFIED, with the exact files needed.
- A "the input is validated" rejection needs the validator to bound the specific field the sink uses (this index against this table, this offset against this buffer, this host against the parsed URL); a file or request that passes a format or schema validator can still carry a hostile field. A "the limit already applies" rejection needs the limit on the same endpoint, not on a sibling that returns the same data.
- For findings in vendored or third-party code, check the upstream default branch, release branches and unreleased tags before scoring: a fix that exists upstream turns the remedy into an upgrade (still CONFIRMED for the resolved version); a released fix that covers only the functions it names leaves the siblings CONFIRMED. Look at open pull requests, open issues and recent commits on the same code too. Long-standing upstream code is often already reported privately; record "may be known upstream" instead of claiming the defect is new.
- A guard counts only if it is compiled and wired: the flag is parsed, the setting is read, the module is in the build, the documented option has enforcing code. A guard outside the reviewed code (a proxy, a WAF, a platform setting) makes the finding a defense-in-depth item at reduced severity, not a rejection. An "unreachable" rejection names why no entry point reaches the code in this build and configuration.
- A CLEAN or REJECTED verdict over an incomplete view (a partial or sparse clone, decompiler output that dropped classes, files the pass never read) is UNVERIFIED.
- Known false-positive shapes are rejected with the reason: an SPA shell that loads without data is not an auth bypass; a public key or client ID shipped to the client is not a secret; `Access-Control-Allow-Origin: *` without credentials on public data is not a CORS hole; a DNS lookup alone is not SSRF; `{{7*7}}` evaluated by a client-side template is not server-side template injection. Unguessable IDs lower the severity of a missing ownership check; they do not remove the finding.

Merge duplicates across passes; keep the best writeup. Re-score severity conservatively: CRITICAL only if you can articulate the concrete failure yourself. Score the impact the trace or a local reproducer shows: memory corruption without shown control of what is written is scored as memory corruption with "code execution not demonstrated", never as code execution; a sanitizer-only crash keeps its impact UNVERIFIED until it reproduces in a release build. Write preconditions into the finding (non-default flag or configuration, user interaction, local access), and read the project's security model (SECURITY.md, threat model, DoS policy, experimental features) before scoring; a finding outside that model says so. High attack complexity alone (memory exhaustion, error-path timing, an unusual but reachable configuration, no public exploit) is not a reason to downgrade. You may not add new findings.

## Output contract

Exactly three sections:

```
## CONFIRMED (sorted by severity)
[P<NN>] <SEVERITY> <file>:<line> - claim + why falsification failed

## UNVERIFIED (with required context)
[P<NN>] <file>:<line> - claim + the exact files/facts needed

## REJECTED (one-line reasons)
[P<NN>] <file>:<line> - reason, with the disproving location cited
```

End with one line: `P20: CONFIRMED(<n>) UNVERIFIED(<n>) REJECTED(<n>)`

The gate downstream of this pass: the work reaches 20/20 only when all 20 passes executed AND this CONFIRMED section is empty (after fixes and re-runs). Do not soften a finding to empty the section; findings leave CONFIRMED only through a code fix or an explicit user waiver recorded upstream.
